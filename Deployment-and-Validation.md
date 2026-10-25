[[Home]]

# Deployment and validation

Verified on **25 October 2026 (Brisbane)**. [Full validation record](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/docs/VALIDATION-2026-10-25.md) · [Development guide](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/docs/DEVELOPMENT.md)

## Working production prototype

- [Prototype](https://pulseband-steel.vercel.app/)
- [Physical-band companion](https://pulseband-steel.vercel.app/phone)
- [Immutable verified deployment](https://pulseband-jhr3y0qoe-andhikanayakaaws-projects.vercel.app)
- Existing project: `andhikanayakaaws-projects/pulseband`.
- Root-based source commit: `651432d`; deployment `dpl_61dvUJCc6Sn3Ax42WxA1ZL37Jp2H`, **Ready**.

There are now two explicit source configurations: `prototype/vercel.json` when deploying the app folder, and root `vercel.json` when importing the whole repository. The latter installs and builds inside `prototype/` and publishes `prototype/dist`. Both preserve the companion routes. `.vercelignore` excludes non-build material from a root CLI upload. The existing project has no automatic Git link; a push alone does not redeploy it.

## Checks actually performed

The locked install, **120 tests**, **18 local browser checks** and both cloud builds passed. All **18 live browser checks** passed after the USB case was corrected to select USB explicitly on hosted HTTPS. Public `/`, `/phone` and `/phone/` returned HTTP 200 and rendered without uncaught page errors. Hardware browser checks use protocol doubles, not physical radios. No firmware or saved band presets were changed in this audit.

The **20-page [submission PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/raw/refs/heads/main/16_DesignPrototypeDocs.pdf)** contains all supplied cover details and every text block from the two exported wiki sources, with five figures, 12 combined reference entries and 29 clickable links. Text is black, within the page margins, and pages were rendered for inspection. The current PDF text and metadata contain no em dashes or semicolons. The GitHub copy matched the local file byte for byte. Both video pages, poster, brochure and promotional website returned HTTP 200; [[Promotional Materials]] links each item. [[Design Frameworks]] and [[Exhibition]] now include the supplied framework image and both exhibit photographs. The PDF tables have black grid and column lines with white cells.

## Separate failing GitHub integration

The red GitHub `Vercel` status targets `serafina1/deco3500`, a different Vercel project. It still failed after the root build configuration change. The authenticated account cannot access that scope, so this session cannot inspect its logs or change its settings. The root-build correction was verified on the authorized PulseBand project; it is not claimed as the confirmed cause of the separate failure.

The owner must inspect the failing deployment logs, repair the remaining error or deliberately disconnect an obsolete integration, and verify a later push. [Issue #2](https://github.com/terserahdehh/DesignProposal---DECO3500/issues/2) tracks this. No failed status has been hidden, overwritten or replaced with an invented pass. The working public prototype remains at its established URL.

## Remaining account access

GitHub Project queries were rejected because the current token lacks `read:project` / `project` scope. The audit created [current repository issues](https://github.com/terserahdehh/DesignProposal---DECO3500/issues) but cannot link a Project with this credential. The team must complete that using an authorized account; no additional task board or historical meeting is invented.
