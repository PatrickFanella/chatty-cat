# Live testing deployment

> This is a record of the October 2026 live test. Production no longer runs as
> `chatty-cat.service`; it runs as a Compose container on the production server and deploys
> automatically from `main`. See [deploy/nuc/README.md](../deploy/nuc/README.md)
> for the current setup and rollback.

The owner authorized deploying the current build on October 11, 2026 after
Twitch rejected the preview browser.

Release `20261011T232722Z` runs on the production server as `chatty-cat.service`, listening on
`192.0.2.56:3075`. Only the edge server is allowed through its ingress firewall rule.
The edge server's Caddy routes `chat.subcult.tv` through the existing wildcard tunnel.
OAuth uses the registered `https://chat.subcult.tv/api/auth/callback`.

The release directory is `/srv/apps/projects/chatty-cat/releases/20261011T232722Z`.
Its SHA-256 manifest identifies base commit `531e45d` and records inclusion of
the tested uncommitted changes. Binary, assets, license and source are retained.
Credentials are separate in a root-owned mode-600 environment file. The public
`/source.tar.gz` excludes credentials and host deployment configuration.

Verified: 210 frontend tests, strict production build, Go race/coverage tests,
vet, transferred release hashes, enabled/active service with zero restarts,
Caddy validation/reload and the LAN health route. The public browser rendered
live chat and received health/session responses. OAuth redirects to Twitch with
the exact public callback; the source download returned HTTP 200. Reboot and
regular-browser consent have not been tested. No live message or moderation
action was sent. Sessions end on service restart.

Raw Python HTTPS requests received an edge 403 while the browser received the
app and API responses. This distinction is retained in the evidence rather than
treated as an application failure.

## Rollback

The edge server retains the previous Caddyfile and post-deployment hash under
`$SERVER_ROOT/management/data/chatty-cat-recovery/20261011T232722Z`. Its rollback
guard passed in `--check` mode and refuses subsequent unrelated Caddyfile edits.
The production server's service rollback check also passed. Actual rollback has not been executed.

```sh
# On the edge server: withdraw the route first.
sudo SERVER_ROOT=$SERVER_ROOT python3 $SERVER_ROOT/management/data/chatty-cat-recovery/20261011T232722Z/rollback-edge.py 20261011T232722Z
# On the production server: stop this service and remove only its ingress rule.
sudo /srv/apps/projects/chatty-cat/recovery/rollback-service.sh
```

Rollback retains releases, credentials and user browser storage.

The owner subsequently reported that public login worked in their regular
browser. This confirms login/consent from the owner's test; it does not verify
sending, logout, expiry recovery, whispers or moderator actions.

The owner later sent `Chatty Cat parity test` and a reply through Chatty Cat in
their approved `patrick__eff` channel and confirmed that the reply appeared.
An independent public preview observed the parent message with its broadcaster
and subscriber badges and name color. Local-echo adoption, rejection handling,
logout, expiry recovery, whispers and moderation remain separate checks.

## October 11 evening update

The production server now runs release `20261012T000818Z` (UTC), retaining the prior release.
It includes four public metadata adapters, rate/burst details, page-observation
gaps and the other tested continuation changes. The service is active with zero
restarts after activation; auth remains enabled. Tests: 229 frontend tests,
strict build, full Go race suite, vet and golangci-lint. Public browser requests
returned Wikipedia and YouTube cards with ten-minute TTLs.

Frontend revision `20261012T001230Z` added a source-download footer link keyed by
the current bundle. The same backend SHA-256 was verified before this static
update; PID 3277827 was preserved. Previous assets/source/manifest are retained
under `/srv/apps/projects/chatty-cat/recovery/frontend-20261012T001230Z`.
The public footer download returned HTTP 200 and 354228 bytes, matching SHA-256
`083f9535d05c0bdbecc1476ab3f1e52cb6faeab43c7d3a29980201c40ab46229`.
The unversioned archive URL can retain the earlier edge cache until it expires;
the footer's bundle-specific query bypasses that copy. `scripts/build-release.py`
now places corresponding source inside the served asset directory and records
all release hashes. Source excludes credentials and private deployment files.

Release rollback: first verify `current` still points to
`releases/20261012T000818Z`, then atomically replace that symlink with the retained
`releases/20261011T232722Z` and restart `chatty-cat.service`. Verify health and the
public bundle afterward. Actual rollback has not been run. The earlier edge and
service withdrawal scripts remain available. Backend restart requires sign-in
again; the frontend-only correction did not restart it.

## Native Twitch controls fix

Frontend revision `20261012T002528Z` removes the SDK script dependency after the
owner reported it failing to load. The video panel uses Twitch's official iframe
and native controls. Public browser verification started live video at 1080p60,
with no SDK request; closing removed the frame. All 231 frontend tests and the
production build pass. The Go sources matched the existing release before the
static update, which preserved PID 3277827 and authenticated sessions. Its prior
assets/source/manifest are retained in
`/srv/apps/projects/chatty-cat/recovery/frontend-20261012T002528Z`.
The footer source download returned 353260 bytes and SHA-256
`eb552fa7a3e713d86e326e1f0cefe77a16ab4c21419970d65e05e43e281d6c7c`.
The owner also confirmed subscriber emotes in the live picker and autocomplete.
