# safari-verify

Real Safari checks for web apps, run on GitHub Actions macOS runners. It drives desktop Safari through `safaridriver` (WebDriver) and mobile Safari in the iOS Simulator, using real element clicks and pointer actions instead of synthetic JS clicks.

It exists to catch problems that only show up in Safari, such as canvas and WebGL rendering, touch input, and layout.

## What is here

| Path | Purpose |
| --- | --- |
| `safari-check.mjs` | Main desktop Safari check. Opens each app in the `APPS` list and records PASS/FAIL lines plus screenshots in `results/`. |
| `ios-check.sh` | iOS Simulator run: boots a simulator, then reuses `safari-check.mjs` in mobile mode through Appium XCUITest. |
| `cv-matrix.mjs`, `cv-cpu-diagnostic.mjs`, `cv.html`, `probe.html` | Canvas diagnostics: compare Safari GPU settings and probe canvas, WebGL and `toDataURL` behavior. |
| `diag-*.mjs`, `cv-diag-*` | Narrow, read-only diagnostics for specific app interactions. |
| `meta-check.mjs`, `nd-npc-check.mjs` | Smaller targeted checks. |

## Workflows

All jobs run on `macos-15`.

| Workflow | Trigger | What it does |
| --- | --- | --- |
| `safari-verify` | push, manual | Wakes the hosted apps, runs a canvas probe, the desktop check, then the iOS Simulator check. Manual inputs: `only` (comma-separated app filter) and `skip_ios`. |
| `ghibli-verify` | manual, edits to its workflow file | Desktop-only run for one app. |
| `cv-matrix` | edits to `cv-matrix.mjs` or `cv.html` | Canvas config matrix plus an iOS Simulator screenshot. |
| `current-maps-mac-safari` | manual | Runs `cv-cpu-diagnostic.mjs`. |
| `nd-npc-safari` | manual, edits to `nd-npc-check.mjs` | NPC data check for one app. |
| `diag-tap` | push | Tap diagnostics. |

Results are uploaded as workflow artifacts (7 day retention on most jobs).

## Run locally

On a Mac with Safari remote automation enabled (`sudo safaridriver --enable`):

```sh
node safari-check.mjs
ONLY=ghibli-travel node safari-check.mjs   # filter by app name
```

The `ONLY` variable filters apps by substring. The app list lives in `APPS` in `safari-check.mjs`. The iOS leg needs Xcode, a simulator and Appium, so it is easiest to run through the workflow.

## Notes

The target URLs are free-tier Render deployments, so the first request can be slow. The workflows send wake-up requests before testing.
