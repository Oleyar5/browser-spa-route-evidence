### TL;DR

- A single-page route check should require the expected URL and the expected view marker together.
- This project records bounded click and Back transitions without copying observed URLs or page text into its reports.
- The original dashboard demonstrates path changes, hash navigation, delayed content, stale content, and missing transitions.
- Local Chromium runs without a service key; optional Nstdata Cloud Browser mode uses the same transition contract over CDP.

## A changed address does not establish a changed view

A route transition succeeds under this contract only when the browser reaches the expected address components and exposes the expected content marker. A page can update its address before its application view is ready. A broken handler can also leave an old view behind indefinitely.

The repository keeps those observations separate. Its pipeline is `approved transition → one browser action → URL and marker observations → accepted or review`. The code does not decide whether an arbitrary application is correct. You supply the small set of transitions and the evidence each one must produce.

The original fixture uses the [History pushState API](https://developer.mozilla.org/en-US/docs/Web/API/History/pushState) to change the current history entry sequence without requiring a full document reload. Its deliberately stale action updates the path while preserving the old content marker. That case gives the checker a concrete failure to explain.

## Describe the transition before driving the browser

The transition manifest defines an initial URL, marker selector, bounded timeout, and one to ten ordered steps. Each step has a unique ID, a `click` or `back` action, an expected path, an expected hash, and an expected `data-view` value. Click steps additionally name an explicit trigger selector.

The [example configuration](config.example.json) shows the supported shape. Paths and marker values use deliberately narrow syntax. The initial URL cannot contain credentials, a query, or a fragment. Every observation must stay on its original origin, and any unexpected query prevents acceptance.

The checker requires exactly one trigger before a click and exactly one matching content-marker element during observation. An ambiguous match is useful review evidence. Automatically choosing the first matching button or view could make a different application state look correct.

## Prepare a local Chromium run

The local demonstration requires Node.js 22.12 or later and the exact dependency lockfile. The project pins `playwright-core` to 1.62.1. Install from the repository root:

```bash
npm ci
```

A cached Chromium executable was used for the executed package checks. You may set `PLAYWRIGHT_CHROMIUM_EXECUTABLE` to an approved installed executable. **Fresh-download gap:** the next command is an optional first-time browser installation; a fresh download was not executed for this package.

```bash
npx --no-install playwright-core install chromium
```

A remote run additionally needs a valid Nstdata API key, available service access, and a reachable page you are authorized to test. Authenticated provider CDP was not run. Local tests and fictional HTTP responses establish the implementation contracts without pretending to be a cloud account run.

## Exercise seven original dashboard transitions

The demo launches a local server and Chromium, loads the fictional dashboard, and applies seven ordered steps. Run it with:

```bash
npm run demo
```

Four steps are accepted: entering the Alpha view, opening its summary hash, returning with Back, and waiting for a delayed view marker. Three remain in review: a changed path with stale content, an action that makes no transition, and a missing trigger.

The [committed Markdown report](example-output/report.md) provides the readable result; the [JSON report](example-output/report.json) preserves each evidence boolean. These files come from actual local execution against the original fixture. The local page is an application model, not a measurement of an external site's reliability.

The Back step matters because the fixture's `popstate` handler must restore the corresponding marker. A correct address with the wrong restored view should not pass merely because a browser history action completed.

## Inspect evidence without hiding timeouts

The observation loop checks origin equality, path equality, hash equality, query absence, marker uniqueness, and marker equality. All six conditions must hold together before a step is accepted. The loop has a finite per-step budget; its short polling interval is an implementation detail rather than a performance result.

Playwright's [navigation guidance](https://playwright.dev/docs/navigations) explains why an action and its resulting navigation need explicit coordination. This repository adds an application-specific marker to the address expectation. It does not use network idleness as proof that the intended view exists.

A trigger error becomes `action_or_observation_failed`; a missing or duplicated trigger has its own reason. A completed action whose expectations never converge becomes `url_or_view_expectation_not_met`. The tool records the actual evidence available at the end instead of fabricating a successful transition.

Reports contain step IDs, action kinds, reasons, and booleans. They omit the observed URL values and marker text. Configuration and real captures can still reveal application structure, so review those files before sharing a run outside your team.

## Keep runs and browser ownership explicit

Every execution needs a new output directory. The demo uses `runs/demo`; repeat it with a different path:

```bash
node run.mjs demo --out runs/repeat
npm test
```

The test suite checks the original accepted/review outcomes, delayed content, Back restoration, duplicate markers, missing triggers, and unexpected queries. Ten additional tests make real requests to an original loopback HTTP service to check API-key headers, temporary credentials, bounded state polling, and owned-session cleanup.

The local command owns its Chromium process. The cloud command creates a managed session, disconnects its client, requests session stop, and waits for an ended state. A browser disconnection alone does not establish that the cloud session stopped. Inspect `lifecycle.json` if cleanup remains unconfirmed.

## Attach the same contract to an approved hosted fixture

Nstdata Cloud Browser supplies the managed browser and temporary connection described in its [CDP workflow](https://docs.nstdata.io/docs/cloud-browser/browser-automation/overview?utm_source=github-post&utm_content=browser-spa-route-evidence). Transition policy and evidence collection remain ordinary repository code. Use an approved public copy of the original fixture or adapt the manifest to another authorized application.

Copy `config.example.json` to `config.json`, set its real approved URL and transitions, and configure a private `.env` file from `.env.example`. A personal key can select an eligible team through `NSTDATA_TEAM_ID`; keep the same workspace for the lifecycle requests.

**Provider credential gap:** the next command requires your own valid key and reachable fixture. Authenticated cloud CDP has not been executed for this article.

```bash
node --env-file=.env run.mjs cloud --config config.json --out runs/cloud
```

Cloud mode exits 2 when the workflow completes with review outcomes. Exit 1 indicates execution failure. The local demo exits 0 after reproducing its intentional failure cases. Keep the detailed report beside the transition configuration when deciding what needs investigation.

## FAQ

**Q: Is the expected URL enough to accept a route?**

No. The checker also requires a unique view marker with the configured value. The stale-content fixture demonstrates why an address-only check is insufficient.

**Q: Does this test every route in an application?**

No. The tool evaluates the explicit bounded manifest. It discovers no routes and makes no whole-application coverage claim.

**Q: Does Back require a full page reload?**

No. The original history fixture restores its marker during same-document history traversal. The checker evaluates the resulting URL and marker rather than requiring a reload.

**Q: Can the local demo run without Nstdata access?**

Yes. The fixture server, Chromium, reports, and loopback transport tests need no real provider key. Only optional cloud mode requires account access.

**Q: Why does a missing button remain in review?**

A missing trigger gives the workflow no approved action to perform. The checker records that gap and does not substitute another element or retry an uncertain operation.

**Q: Can the manifest drive actions on any public website?**

Use only pages and actions you are authorized to test. The example is designed for harmless original dashboard controls, and its selectors and markers require deliberate adaptation.
