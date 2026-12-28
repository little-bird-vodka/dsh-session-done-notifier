# Roadmap

## Current

- 0.3.0 adapts the plugin to DSH `0.4.0-rc.1`: `engines.dsh` is `^0.4.0-rc.1`, the Client associated service key is `uiSession:sessionStatus`, and `dsh.client.inject` names the Session, Session-status, and Workspace Client packages.
- 0.2.3 remains the current published release at `https://github.com/little-bird-vodka/dsh-session-done-notifier`, tag `session-done-notifier@0.2.3` (commit `4bb44bb`). It is superseded for DSH 0.4 use by local 0.3.0.
- Install of the published release is Git-only for now: `dsh plugin --profile desktop add github:little-bird-vodka/dsh-session-done-notifier`. Both community indexes still hold 0.2.0 at commit `76852da`, verified against `0.2.2-rc.1`; the 0.2.3 updates were requested on 2026-11-25:
  - Open Plugin Market: update comment in https://github.com/polang233/dsh-plugin-index/issues/290#issuecomment-7154729400 (the original issue is closed, which the contribution guide allows for pinned-Git upgrades)
  - dsh.works: re-verification PR https://github.com/dshworks/awesome-dsh-plugins/pull/258 (admitted earlier through PR #223, not #222)

## Done

- 2026-12-28: 0.3.0 — DSH `0.4.0-rc.1` compatibility: widen `engines.dsh` to `^0.4.0-rc.1`, migrate the Client inject key to `uiSession:sessionStatus`, and declare the ui-session/ui-session-status/ui-workspace Client dependencies. Verified on the running `0.4.0-rc.1`: bundle and Host row active, `conversation.input.right` occupant active, both composer toggles persisted; a temporary Host-level harness covered settings auth, question/plan-review/completed/error/approval popups, approval dedupe, subagent silence, and activation-file consumption. Live after the update: a real completion popup appeared, its click activated the source Session's file and foregrounded the DSH window, and a live question popup was observed. User confirmed the build works.
- 2026-11-25: 0.2.3 — separate the sound channel from the popup: a `-SoundOnly` helper path plays the chime when the bell is off and the speaker is on; popups, questions and approval reports follow the same rule. Playback is synchronous so the immediate exit cannot truncate the 1.29 s chime.
- 2026-11-25: 0.2.2 — use the route's admitted Peer instead of the removed `connection.requestRejection`; verified both composer toggles persist and a pending activation file is consumed on DSH `0.2.3-alpha.2`; `main` and the tag pushed.
- 2026-11-25: 0.2.1 — inject `uiSession.sessionStatus`; narrow `engines.dsh` to `>=0.2.3-alpha.2 <0.3.0`; declare `dsh.bundle.platforms: ["win32"]`; `main` and the tag pushed (superseded by 0.2.2 because the routes still failed).
- 2026-11-07: admitted to dshopen (issue #290) and dsh.works (PR #223) from commit `76852da`, `verifiedAgainst: 0.2.2-rc.1`.
- 2026-11-06: split from the `dsh-plugins` monorepo; package metadata, MIT license, publishing notes.
- 2026-11-06: authenticated `webServer` routes (`connection.requestRejection`); popup activation moved from an unauthenticated POST to a per-process `%TEMP%` file plus an authenticated GET.
- 2026-11-06: verified on DSH `0.2.2-rc.1` — install/load, unauthenticated 401, authenticated Client GET/POST, question popup, both toggles, cross-session click navigation.

## Next

- Commit, tag `session-done-notifier@0.3.0`, and push the verified build.
- Live spot check: an approval card while the approval policy asks the user.
- Update the dshopen comment in issue #290 and dsh.works PR #258 to 0.3.0 with `verifiedAgainst: "0.4.0-rc.1"` once 0.3.0 is pushed.
- Optional: publish to npm as `dsh-session-done-notifier`, then switch the markets from the pinned Git commit to the npm release (dshopen follows npm `latest`).
