# Backlog

Open items for sirensong. Delete an entry when it ships — `git log` is the
history.

## Retire the free-plan (`billing_pick`) route

Starbucks PH venues are moving from Meraki's free-plan form to the click-through
grant link. Venues confirmed serving click-through:

1. 2026-12-15: the venue behind `d89fb59` (apac.network-auth.com).
2. 2026-12-18: a second venue, which signed in on the new route.

**Decision (user, 2026-12-18):** after a third venue confirms click-through,
remove the free-plan route: `billing_pick_form`, the form scrape and POST in
`http_login`, and the `Unusable` branch for an unparseable `authenticity_token`.
Removing it also settles "a broken free-plan form never rotates" below, because
that path goes away. After removal, a venue still serving the old form gets
`Login::Unusable` and is never signed in, so confirm no venue in regular use
still serves it.

## Starbucks network: Meta throttled, WireGuard blocked

Not a sirensong bug, but it surprises everyone who uses the venue Wi-Fi.
Measured from the T14 on "Starbucks Customer" on 2026-12-18:

- **Meta is throttled by SNI and by destination IP.** Google loaded in 0.25s;
  Facebook took 3-10s for TLS and timed out mid-page, Instagram never connected,
  and HTTP/3 failed to Facebook but worked to Google. A TLS handshake naming
  `www.facebook.com` sent to a Google IP stalled the same way, so the filter
  reads the SNI. ICMP to Meta was a normal ~22ms. Through an SSH SOCKS proxy to
  the Vultr VPS, both sites loaded in under 2s.
- **WireGuard is blocked, but Tailscale disco is not.** `tailscale ping` (disco)
  to Vultr succeeded direct, while `--tsmp` and `--icmp` (inside WireGuard)
  timed out. So the tailnet looks connected and carries nothing.
- **Unknown:** whether Starbucks' Meraki or their ISP (Rise) does the filtering.
  Both sit upstream of every test we ran.

Tailscale's public DERP relays are also blocked: the TLS connection to
`derp20*.tailscale.com` is reset, while headscale's embedded DERP on
`vultr.junji.sh` answers. So the tailnet cannot carry traffic from the venue
unless headscale serves only its own relay, which would change relaying for
every device. Declined for that reason, as was approving Meta subnet routes on
Vultr: with no headscale ACL policy, the routes reached the iPhone and
harryfocker too.

**Workaround in use:** `~/.local/bin/meta-tunnel` on the T14 (not in any repo;
the source of truth is that file). It runs `sshuttle` over SSH to Vultr for
Meta's prefixes only, so the portal stays direct, and it covers hotspot clients.
It also adds two iptables chains. `META_TUNNEL_GUARD` keeps the 0.0.0.0 listener
off the venue Wi-Fi. `META_TUNNEL_QUIC` rejects UDP 443 to Meta, so Chromium and
the apps fall back to TCP, which goes through the tunnel; without it, Chromium
stayed on throttled QUIC and Facebook still crawled. Verified 2026-12-18: Vultr
saw the tunneled connections, and the hotspot phone's Meta traffic used the
tunnel.

**Venue bandwidth is the remaining limit.** Through the tunnel and direct alike,
the T14 got about 250 KB/s (~2 Mbit/s), and hotspot clients share it. Vultr's
own link measured 32 MB/s, so the tunnel is not the bottleneck. Untested:
whether this is a per-device cap.

## Click-through portal: open questions

Raised during the 2026-12-15 review of the Meraki click-through support
(`grant_link` / `follow_grant` in `src/main.rs`).

### Is the splash session cookie required for the grant?

`follow_grant` always has one, because `http_login` must fetch the splash to
learn the `/splash/<id>/` path anyway, and the client is built with
`cookie_store(true)`. So "the GET authorises" and "the GET plus the
`clickthrough-sessions` cookie authorises" are indistinguishable from what was
observed. Nothing depends on the answer today; it matters only if someone later
tries to skip the splash fetch as an optimisation.

**To settle it:** from a blocked MAC with an empty jar,
`curl -A "<BROWSER_UA>" -b /dev/null -c /dev/null -i '<grant url>'`, then check
`generate_204` returns 204.

### What does Meraki serve at click-through quota exhaustion?

Unknown, and it decides whether rotation still works at a click-through venue.
If the exhausted splash still carries the grant anchor, `follow_grant` returns
`Submitted`, `wait_online` fails, and `reconcile` rotates — correct. If it
serves a page _without_ the anchor, `http_login` returns `Login::Unusable`,
`reconcile` returns `Outcome::Declined`, and **it never rotates** — the session
just ends. That would defeat the program's purpose at the author's own venue,
and contradicts the README's "the portal's per-device time limit never runs
out".

**To settle it:** run `--once` at the venue, let the session expire, capture
what the splash serves on the second interception, and check whether
`grant_link` still matches.

**Decision needed if it is the second shape:** whether `Unusable` should rotate
when it occurs on the configured network. Today `Unusable` deliberately never
rotates, which is right for voucher/SMS venues and wrong for this one.

### A grant answered with `200` is a guess, not an observation

`follow_grant` treats a `200` whose body still offers the control as a refusal.
The live venue granted on the first attempt and answered with a `302`, so the
refusal shape has never been seen. The discriminator is sound against the one
real pair that exists (the post-grant page carries no grant href), but the
branch guards a plausible shape rather than a reproduced one.

### `is_redirection()` is the live success path and no test covers it

Verified by tracing: on the real portal the bounce to `continue_url` leaves the
portal, `portal_redirect_policy` stops on that hop, and the `30x` is handed back
as the response. Every grant test instead lands in the `is_success()` arm,
because a wiremock server on `127.0.0.1` cannot satisfy `is_known_portal`, so
the policy follows the hop instead of stopping. Deleting the `is_redirection()`
arm leaves the suite green while breaking the live venue.

**To close:** either make the harness serve from a host that satisfies
`is_known_portal`, or extract the status classification into a pure function and
test it directly — the move already used for `grant_allowed`, which was
untestable for exactly the same reason.

### Four of `follow_grant`'s terminal arms are mutation-green

Measured in round 3 by mutating each arm and running the suite: deleting the
`is_redirection()` arm, or flipping the `text()`-error, non-2xx/3xx and
transport-error arms to `Submitted`, each leaves the suite fully green. Only the
"2xx with the control still present" and off-origin arms are pinned. The
`html_unescape` call in the 200 recheck is also mutation-green. These are
diagnostic-quality gaps rather than wrong behaviour — every one of them still
reaches rotation via `wait_online` — but nothing would catch a regression in
them.

### The grant's redirect chain is unrestricted when the splash host is not a portal

`grant_allowed` gates the first request only. `portal_redirect_policy`'s
`leaving_portal` test is false whenever the previous host is not
`*.network-auth.com`, so from a non-portal splash the grant's 30x chain is
followed for up to ten hops to arbitrary hosts, and a final 2xx with no control
in the body reports `Submitted`. Cookies are host-scoped so nothing leaks; the
gate's invariant simply holds for hop zero only. Reachable because `reconcile`
checks the portal host on the `Reach::Intercepted` path but not on `Reach::Down`
(`src/main.rs` call sites in `reconcile`).

### `Login::Unusable`'s description does not fit the no-token path

`Unusable` arises two ways now: no form and no grant link (the doc is accurate),
and a `billing_pick` form whose `authenticity_token` will not parse with no
grant link. The second emits `the Meraki splash markup has likely changed` — a
code-fix condition — and then `reconcile` reports "this portal offers nothing we
can submit", which is false: there is a form, it just no longer parses. It also
returns `Declined`, so nothing escalates. Deciding whether that path should be
`Failed` means deciding whether a broken free-plan form should rotate.

### Document order is not what picks the control

`grant_links` tries the whole double-quote pattern before the single-quote one,
so a double-quoted match anywhere beats a single-quoted match earlier in the
document. Benign on the live page (the control is double-quoted; the script's
single-quoted URL carries no `href` keyword), but the ordering rationale in the
doc comment is not the mechanism actually in force.

### A `&quot;` in the grant query silently truncates the URL

Because the query tail is optional, `href="/splash/x/grant?c=a"b"` yields
`/splash/x/grant?c=a` — truncated, still on-origin, still fetched.
`html_unescape` is what can introduce the quote. No such entity occurs on the
live page.

### `<base href>` is ignored when resolving the grant link

The live splash carries
`<base href="https://apac.network-auth.com/splash/<id>/asset/">`. `follow_grant`
resolves with `splash_url.join(&href)`, so a _path-relative_ grant href would
resolve against the splash URL where a browser would use the base. Latent only:
the live anchor is absolute, and the existing test uses a root-relative href,
which is base-independent either way. The same gap exists on the free-plan
`action` join, so it predates click-through support.

### Shutdown does not interrupt a sign-in in flight

`http_login` and `wait_online` never check `shutdown_requested()`. A Ctrl-C
between the splash fetch and the grant GET still issues the grant — a
state-changing request that spends the click-through allowance — then burns
`wait_online`'s poll budget before the shutdown is noticed in `connect_to_wifi`.
The form POST has the same shape, so this is pre-existing, but the grant path
adds another instance of it.

### `consecutive_failures` is not reset on `Outcome::Declined`

Only `Outcome::Online` resets it. A venue alternating `Failed` and `Declined`
escalates the backoff monotonically, so a later failure can jump straight to
`MAX_BACKOFF` instead of the short first step. Pre-existing; the new off-origin
`Failed` creates another way to oscillate into it.

## Not reviewed

The 2026-12-15 review covered the click-through diff only. The hotspot path, the
GL.iNet/`gl-repeater` backend, argument parsing and the watch loop were read
only where the new branch touches them — their own behaviour was not reviewed or
tested in that pass.
