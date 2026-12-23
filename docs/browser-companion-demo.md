# Watched-channel browser companion (#36)

The optional Chromium and Firefox Manifest V3 companion in `companion/browser` reads the active Twitch tab URL only after **Send watched channel**. It stages a validated channel login in a paired Chatty Cat tab. The web app then requires a destination review and **Open reviewed channel**; pairing, polling and receiving a channel do not change local workspaces.

## Install and pair

Open the browser's extension manager, enable developer mode and load `companion/browser` unpacked. The Chromium extension requests `activeTab` and `storage` only. It has no content scripts, persistent Twitch host permission, cookie access or native-messaging permission. Its externally-connectable allowlist is `https://chat.subcult.tv/*`; the protocol additionally accepts only that exact origin, the top-level app root and the paired tab. See Chrome's [external messaging](https://developer.chrome.com/docs/extensions/develop/concepts/messaging) and [activeTab permission](https://developer.chrome.com/docs/extensions/develop/concepts/activeTab).


### Firefox

Download `chatty-cat-firefox-unsigned.xpi` from the latest
[desktop release](https://git.subcult.tv/subculture-collective/chatty-cat/releases),
or build a Firefox package from the repository root:

```sh
python3 scripts/package-browser-companion.py --browser firefox /tmp/chatty-cat-firefox.xpi
```

For a temporary installation in Firefox 142 or newer, open
`about:debugging#/runtime/this-firefox`, choose **Load Temporary Add-on…**, and
select the XPI. Firefox removes temporary add-ons when it closes. A permanent
installation in regular Firefox requires Mozilla signing; this package is
unsigned and has not been submitted to addons.mozilla.org. Mozilla's signing
process is separate from Apple's developer program.

Allow the add-on access to `https://chat.subcult.tv` when Firefox asks. Open or
reload Chatty Cat in Firefox after installation. Use the popup's fixed ID,
`chatty-cat-companion@subcult.tv`, and a fresh pairing code in the app's
**Installed browser companion ID** field. The app must include the Firefox
bridge update. Pair, send and review follow the same steps as Chromium.

Firefox does not support webpage `runtime.sendMessage` through
[`externally_connectable`](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/externally_connectable),
so this package uses a content script restricted to
the top-level app root at `https://chat.subcult.tv/`. It relays explicit protocol
messages to the background page, which checks Firefox's real sender URL, frame
and tab before applying the existing pairing checks. It does not inject into
Twitch pages or read their DOM. The active Twitch URL is read only after the
popup's Send action. The manifest declares browsing-activity transmission
because the selected channel is sent to the paired app; no Twitch cookies,
OAuth credentials or private messages are forwarded.

The browser companion pairs with a web tab in the same browser. It does not
connect Firefox to the separate Electron desktop app or to localhost.

In the extension popup, **Generate new pairing code (unpairs)** displays its extension ID and a five-minute one-use code. In the signed-in app's **Browser companion** panel, enter both and pair. No app CSRF value, OAuth secret, workspace record, private message or embedded-player identity is forwarded. A capability and account ID bind one app tab. The pairing capability stays in extension session storage and the app page's memory; it is not synced or stored in app profiles. The extension's session storage uses its default restriction to trusted extension contexts.

The app can optionally remember up to eight compatible extension IDs by a local name for the current signed-in account. **Remember browser companion ID** saves only the ID/name; selecting a saved record fills the ID/name fields and clears the temporary code. Manual ID entry remains available. Registration, selection and forgetting make no extension request, install nothing and grant no permission. The registry is account-local, bounded to 4 KiB and excluded from workspace export and device sync. Codes, capabilities and app authentication data are never saved in it.

One bridge remains active at a time. Identity/registry fields lock while pairing or paired; unpair before choosing or editing another companion. Reopening an active bridge retains its selected ID. Account/session changes and privacy clear registry controls as well as pairing; saved records remain in their own account store. Stale edits/selections report another-tab changes and retain that tab's data. Unreadable or invalid records remain untouched, and the manual pairing flow remains available. A saved ID must still belong to an installed compatible Chromium or Firefox companion and requires its fresh one-use code.

Choose a saved destination workspace. Switching away from the active workspace is off until **Allow switching to the selected workspace** is checked. Pair and use **Return to chat; keep browser bridge connected** to keep the app's five-second poll alive. Ordinary close disconnects. Pairing expires after eight hours, or if the app heartbeat is absent for two minutes. The heartbeat lease allows minute-long background timer delays with scheduling margin; popup sends do not renew it. Account/session change, privacy, explicit unpair, tab removal and detected extension removal clear the bridge. With companion 0.1.3 a reload of the paired tab resumes it (see below); with an older companion a reload still disconnects. Revocation on page teardown is best effort; the heartbeat expiry is the fallback. A frozen or discarded app tab can still lose pairing.

On a Twitch channel page, open the extension and click **Send watched channel**. Only a canonical HTTPS `www.twitch.tv/<channel>` page is accepted; reserved routes, other hosts, credentials and arbitrary URLs are refused. Queries/fragment are not forwarded. The popup's **Focus paired Chatty Cat tab after sending** preference defaults off and is saved only in extension-local storage. It requests tab/window focus only on that explicit send action.

The app stages the latest channel for review. There is no automatic approval popup: reopen **Browser companion**, choose **Review received watched channel**, then **Open reviewed channel**, even if the channel is already in the workspace. Confirming adds it to the selected saved workspace without removing existing channels, selects that send target, reconciles bounded panes and reloads the selected workspace. Existing reader records and preferences remain. Concurrent workspace edits or a changed account/destination invalidate review. No chat message is sent. Extension popup errors and app connection failures require explicit reconnect; no native process is available through this bridge.

Companion **0.1.2 or newer** resumes pairing after that explicit confirmation. Before navigating, the app arms a one-use handoff valid for 30 seconds in the extension and saves its code, destination, extension/account IDs and a session fingerprint in this tab's `sessionStorage`. No pairing token, CSRF value or OAuth credential is written there, sent in the URL, or synced. The new page consumes the record, checks the same authenticated account/session and destination, and resumes only in the original top-level app tab. The extension rotates the pairing token, clears the consumed handoff and retains the original eight-hour expiry. Other tabs, destinations, accounts, expired codes and replays are refused. Failed preparation or a changed review cancels navigation; unavailable tab storage prevents handoff rather than navigating with an unverified bridge. Updating both the app and the unpacked extension is required.

Companion **0.1.3 or newer** also resumes pairing after an ordinary reload of the same tab. While paired, the app arms one reload code in the extension and keeps it, with the extension/account IDs and session fingerprint, in this tab's `sessionStorage`. As with the navigation handoff, no pairing token, CSRF value or OAuth credential is stored. When the page unloads, the app leaves that session in place instead of unpairing. The reloaded page sends the code; the extension accepts it once, only from the same top-level tab and account, rotates the token and keeps the original eight-hour expiry. The two-minute heartbeat lease still applies, so a tab that stays away longer must pair again. Closing the tab ends the session through the extension's tab-removal listener. Explicit unpair, privacy and account/session change clear the code and revoke immediately. Other tabs, other accounts or sessions, and replayed codes are refused. If the extension cannot arm a code (0.1.2 or older), a reload disconnects as before.

## Verification and limits

Regression tests exercise the actual extension protocol and web controller/UI: exact origin/tab/account binding, one-use code, pairing/heartbeat expiry, poll cooldown, URL rejection, no secret forwarding, no mutation on pair/poll/review, stale-destination refusal, privacy/session revocation, channel-capacity refusal and layout/reader preservation. Registry tests additionally cover eight-ID/size limits, strict ID/name-only records, account isolation, stale edits, selection without requests, paired-field locking and active-selection retention. The extension worker serializes session-storage changes across popup and external messages. Only the latest watched channel is retained for two minutes, with a bounded sequence number.

The automated browser-runtime fixture is synthetic. The installed-extension
owner checks below are separate evidence. The owner reached delivery and review
with 0.1.1; its confirmation reload ended pairing. PR #193's deployed handoff
addresses that reload path with companion 0.1.2. Firefox 0.1.4 uses the restricted
content-script relay described above. Safari remains unsupported. Installing an extension does not make the embedded Twitch player
share the app's OAuth account. Chat and native playback work without the extension.

### Owner acceptance, October 25, 2026

After receiving the deployed app and companion 0.1.2 retest instructions, the
owner explicitly confirmed two installed-browser outcomes in
[#36 comment 38918](https://git.subcult.tv/subculture-collective/chatty-cat/issues/36#issuecomment-38918):

- **Repeated confirmed sends passed:** send and confirm a first channel, then
  successfully send a second channel without generating another pairing code.
- **Explicit Unpair passed:** click Unpair in Chatty Cat, then observe the
  extension refuse the next send.

These are owner-reported results. The browser/version, extension manifest and
network traffic were not independently captured during this retest. Manual
refresh still requires pairing again, matching the documented lifecycle; the
confirmed-navigation handoff does not provide general refresh persistence.

Keep #36 open for these remaining installed-browser checks:

| Check | Action | Expected result |
| --- | --- | --- |
| Destination workspace | Select a different saved workspace and try review with switching disabled; then explicitly enable switching and confirm. | The first review refuses the switch. Confirmation after enabling it opens the selected workspace, preserves its existing channels and receives a later send without pairing again. |
| Focus preference | Send once with **Focus paired Chatty Cat tab after sending** off, then once with it on. | Off leaves focus on Twitch. On selects the paired Chatty Cat tab. Both sends still require in-app review. |
| Account/session revocation | Pair, keep the panel open, then sign out or switch accounts and try sending from the extension. | The bridge disconnects and cannot deliver to the previous account or mutate a workspace. |
| Extension removal | Pair, keep the panel open, then remove the companion in the browser's extension manager. | The app detects removal on its next poll and reports disconnection; no reviewed action remains enabled. |

Re-pairing after an intentional unpair, logout or removal is expected. No
passwords, pairing codes, capabilities or private message bodies belong in the
acceptance record. Record the observed result and browser/version when available.

### Firefox 0.1.4 verification

On November 4, 2026, an unsigned temporary install in Firefox 153.6.0 ESR on
the monitoring host passed a native extension round trip: the real popup generated a pairing
code, the content-script relay paired the app tab, the popup staged `#hasanabi`
from an active Twitch tab, the app page received it, and explicit unpair succeeded.
The test used synthetic account 42 and direct protocol messages on the real app
origin; it did not authenticate to Twitch or apply a workspace change. It does
not establish Mozilla signing or owner acceptance in an updated signed-in UI.

`web-ext` 10.8.0 reported zero errors, warnings and notices. The frontend suite
passed 1,041 tests with a 15-second local timeout; the unchanged whispers render
test exceeds the default five-second limit on the monitoring host. The production build and
bundle-budget checks passed. Tests cover the Firefox relay's origin/frame/ID
checks, popup-only actions, pairing and receipt, plus the existing Chromium
lifecycle and review checks.

### Synthetic regression evidence

The navigation fixture at `http://127.0.0.1:5187/test-support/browser-handoff.html` uses the real web controller/panel and pure extension protocol, with synthetic extension state held in fixture-local storage across actual page navigation. Pair once, stage a channel with `window.fixtureSend('patrick__eff')`, review/confirm, then stage another channel after the page resumes. `window.fixtureTrace()` records request kinds and navigation destinations without credentials. The fixture does not contact Twitch or an installed extension.

On October 20, 2026, the T3 browser fixture completed two confirmed navigations
after one pairing: first within the current workspace, then into a different
workspace with switching explicitly allowed. Both new pages resumed the bridge
and consumed their handoff record. An ordinary reload produced an unpair request;
that was the 0.1.2 behaviour.
The [bounded trace](browser-handoff-evidence-2026-10-20.json) preserves these
synthetic-browser limits. The full frontend suite passed 952 tests; focused
checks cover one-use/token rotation, wrong tab/account/workspace/code, expiry,
session mismatch, storage failure and a review changed during handoff. A stale
review cancels preparation and restarts polling after its normal interval.

On November 4, 2026, the same fixture, with its reload path added, ran in real
Chromium against companion 0.1.3's protocol. Pairing armed a reload code, and a
browser reload produced no unpair request. The new page traced `resume-reload:ok`
and `arm-reload:ok`, and received a second channel without pairing again. After an
explicit Unpair and another reload, the reload code was gone, the new page did not
resume, and the next send was refused. The full frontend suite passed 1,036
tests; focused checks cover one-use rotation, wrong tab, account and session,
replay, an older companion that cannot arm a code, and teardown without a page
unload, which still unpairs. Installed-extension acceptance of 0.1.3 has not been
run. Its five-file package has SHA-256
`7b149ff0b04533fc0674f1cbe2316d866531bd0ff2e5da03708c3c00c1f3019d`.

For the local registry fixture, run Vite on 5174 and open `http://127.0.0.1:5174/test-support/browser-registry.html` in a separate browser profile. It uses synthetic account 42, two IDs and a fixture runtime. Selecting the second record fills the corresponding fields with zero runtime messages. Pair with any valid synthetic 64-hex code; identity controls lock and all fixture polls target only that ID. An account change clears the controls. These native T3 browser checks passed on October 14, 2026, with the full 767-test frontend suite and strict build. This fixture does not establish installed-extension acceptance or native-messaging host registration.
