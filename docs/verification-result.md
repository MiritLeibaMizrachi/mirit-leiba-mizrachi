# Historical verification — 2026-11-24

These results refer to the earlier deployment, not this repository’s current Pages URL. [Original report and measured URLs](https://github.com/MiritLeibaMizrachi/mirit-leiba-mizrachi/blob/dbda891f577e4dc986a4e486cad5ba5c0deecfb9/docs/verification-result.md) remain in Git history. For the current deployment, follow [the live publication check](verification.md).

## Executed checks

`npm ci` completed from the lockfile. `npm run verify` passed with the explicit browser override below. That command ran Astro's checker and the production build, then exercised current content, a forced placeholder, and a supplied geometric photo at widths 320, 390, and 1440 pixels under the earlier project subpath.

All nine browser cases passed the exact-name, Hebrew RTL, dedication, placeholder/photo state, asset-loading, zero-client-script, zero-external-request, overflow, and automated WCAG A/AA checks. All three variants remained readable with JavaScript disabled. The actual production build rejected a missing photo, changed name, and unsafe photo path. Fixture changes were isolated; deployable `dist` still contains only the approved minimal content.

Desktop and mobile screenshots were inspected visually. The portrait remains intentional and empty in the real build. The test-photo screenshot shows only two colored rectangles. An independent architecture review found and resolved two verification issues: current-content assumptions that would reject later valid family edits, and an omitted generated-evidence ignore rule. No further architecture refactor was warranted.

## Browser runtime substitution

The Playwright-managed Chromium download returned HTTP 403 in this environment. Installed desktop Chromium could not start because Unix profile sockets are unavailable. A temporary `@sparticuz/chromium@153.0.0` headless runtime successfully ran the same checks, reporting Chromium `153.0.8010.0`. It ran in single-process mode with a fresh browser per case. This changed only the test runtime, not the website or its package dependencies.

The executed command was:

```sh
PLAYWRIGHT_CHROMIUM_EXECUTABLE=/tmp/memorial-browser/chromium-launcher \
ASTRO_TELEMETRY_DISABLED=1 npm run verify
```

The temporary launcher used `/tmp/chromium --single-process --no-zygote --disable-gpu`. It is not part of the repository. On a normal development machine or GitHub runner, use the documented Playwright installation and `npm run verify` without the override. The same checked-in CI workflow subsequently passed on GitHub with the normal Playwright-managed Chromium runtime.
