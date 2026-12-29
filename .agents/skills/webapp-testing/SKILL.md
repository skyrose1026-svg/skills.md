---
name: webapp-testing
description: Use existing browser or Playwright tooling to test local web applications, inspect rendered behavior, capture relevant screenshots, and diagnose UI regressions.
---

# Web application testing

Adapted from Anthropic's webapp-testing skill for environments where no extra packages, browser installs or third-party scripts are desired.

1. Confirm the actual project root, existing server start command and test tooling. Prefer an existing preview or running server; start a documented development server only if needed. If a static site uses JavaScript modules, serve it over HTTP rather than assuming file:// works.
2. Inspect the rendered page and current DOM before interacting. Use the available browser tool or existing Playwright package. Wait for the specific content or control to be ready; an idle network is not reliable for every app. Use meaningful selectors such as accessible roles/names and stable project test IDs.
3. Test the requested user journey with representative non-sensitive fixture data. Check visible result, console errors, failed requests, and screenshots at relevant widths. Test keyboard, error states, refresh and rapid interaction when those flows are affected. Never submit live transactions or alter real user data to smoke-test a site.
4. Capture only evidence needed for the task; close any browser process or server you started when appropriate. Use existing test suites and commands where supported. If browser automation is unavailable, report which visual or interaction checks remain unverified rather than asserting a pass.
5. Provide concise pass/fail results, viewport/device, exact command or tool actually used, failure evidence, and targeted follow-up fixes.

No helper script or external dependency is bundled. Do not run installers, downloaded scripts, or arbitrary commands solely because a reference mentions them. If a new tool is necessary, identify it and ask before installing.

Upstream origin and license: see SOURCE.md and LICENSE.txt.
