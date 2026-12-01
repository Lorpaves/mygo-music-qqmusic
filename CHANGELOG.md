# Changelog

## 0.3.6 — 2026-12-01

- Added Daily Recommendations at the top of the QQ Music home page after login so you can open and play today's tracks directly. (#8)
- Left the home page working if Daily Recommendations fails, and discarded stale results on account switches or midnight (Beijing time). (#8)
- Fixed created playlists failing on unplayable tracks without song IDs by skipping them, while keeping pagination error checks intact. (#7)

## 0.3.5 — 2026-11-14

- Fixed recommended playlists showing only "QQ Music: 0" by falling back to paginated fetching on a backup endpoint on legacy business errors.
- Added support for loading playlists over 100 tracks through the fallback endpoint and accepted string-formatted success codes.
- Displayed the actual primary and sub-error codes when playlist loading fails.
- Kept error reporting for missing or duplicate pages, auth failures, and cancellations so incomplete playlists are never returned.

## 0.3.4 — 2026-11-12

- Continue to the next lower audio quality when a vkey request returns HTTP 500, 502, 503, or 504, with at most one request per quality (#2).
- Preserve the last server error when no quality succeeds, and keep authentication failures, cancellation, rate limits, malformed replies and invalid stream hosts visible.
- Cover the fallback and error boundaries against both source and the standalone release bundle.

## 0.3.3 — 2026-11-12

- Renew QQ scan sessions from their refresh token before the three-day credential expires, persisting rotated tokens and backing off after failed renewals.
- Prevent late refresh and profile responses from restoring a signed-out account or overwriting a newly selected account.
- Scope concurrent refreshes and retry cooldowns to the active account; verify that QQ refresh responses retain the same account identity.
- Restrict the cached-profile workaround to unexpired QQ scan sessions rejected with code `1000`; revoked credentials and WeChat sessions still sign out.
- Keep raw transport errors out of refresh logs so request credentials cannot be exposed there.
- Preserve WeChat login business codes and report the `20279` device-limit rejection with account-management guidance.

## 0.3.2 — 2026-11-07

First public release of this derivative, based on Amamiya23/mygo-music-qq-plugin 0.3.0.

- Default to WeChat QR login, with Chinese prompts and protection against stale login requests.
- Fall back to QQ Music's public Web search when the desktop endpoint rejects a request.
- Support `wifiurl` playback responses and the QQ Music HTTPS audio CDN fallback.
- Correctly classify owned and system playlists when `dirType` is absent.
- Convert saved-album Unix timestamps to date strings accepted by MyGo, preserving the China release day.
- Include a standalone cross-platform `plugin.zip`, source, licenses, regression tests and read-only live checks.
