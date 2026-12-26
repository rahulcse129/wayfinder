# Real-browser reproduction for Wayfinder issue #892

Observed on 2026-12-26, using installed Google Chrome 142.0.7444.176 in headless mode on Windows 10 (OS build 19045). Browser automation used Chrome DevTools Protocol. Each comparison used an isolated temporary Chrome profile; no application code or Storage methods were mocked or replaced.

Target: https://wayfinder.soundtransit.onebusawaycloud.com/

## Result

With Chrome's native on-device site data setting allowing storage, the deployed application renders the map, stop markers, search controls, and Plan a Trip tab. With the native setting blocking storage before navigation, the same deployment renders a **500 / Server error / Internal Error** screen and trip planning is inaccessible.

This is a user-selected, restrictive Chrome setting, not Chrome's default. It is different from simply blocking third-party cookies or using Incognito. This does not establish how often riders encounter it.

## Manual steps

1. Use a temporary Chrome profile to avoid changing your normal browser settings.
2. Open `chrome://settings/content/siteData`.
3. Select **Allow sites to save data on your device**.
4. Navigate to https://wayfinder.soundtransit.onebusawaycloud.com/ and allow it to finish loading. The control screenshot shows a working map and stop markers.
5. In Chrome settings, select **Don't allow sites to save data on your device (not recommended)**. Ensure the target site has no allow exception.
6. Reload the Wayfinder page (or open it in a fresh profile with that setting already selected).
7. Observe the **500 — Server error** screen. Open DevTools Console to inspect the native localStorage SecurityError.
8. Restore **Allow sites to save data on your device** and reload when finished.

The automated comparison created Chrome profile preferences with `profile.default_content_setting_values.cookies` set to `1` (control) or `2` (blocked), then launched the actual Chrome executable. The settings screenshots verify the corresponding native radio-button state. The captured page states were recorded after 45 seconds. The only storage probe was a read of a missing key to record the native access result; no stored value was changed by that probe.

## Screenshots

Working control:

![Working map with storage allowed](live-allowed.png)

Actual browser setting:

![Chrome setting blocking on-device site data](live-blocked-settings.png)

Failure on the deployed site:

![Wayfinder showing 500 Server error](live-blocked.png)

## Console and source evidence

The captured error is:

```text
SecurityError: Failed to read the 'localStorage' property from 'Window': Access is denied for this document.
    at https://wayfinder.soundtransit.onebusawaycloud.com/_app/immutable/nodes/2.MCjC6b0f.js:6:12104
```

Inspection of that publicly served bundle finds the trip-options initializer `As()`, which directly calls `localStorage.getItem("tripOptions_wheelchair")`, followed by reads of `tripOptions_optimize`, `tripOptions_maxWalkDistance`, and `tripOptions_distanceUnit`. The captured location is the module-level `const Et=As()` call. This matches the initializer addressed in #892.

`live-blocked.json` contains the browser version, URL, visible text, native storage probe result, and console events. It also records a separate uncaught localStorage SecurityError in the root layout bundle (`0.CaDRjmve.js:1:69802`). Therefore this evidence does **not** establish that the current PR by itself fully restores the whole application under this setting. The deployed commit is unknown; the asset hashes identify the observed deployment.

## Additional save-flow experiment

In a separate allowed-storage profile, the automation opened Plan a Trip and Options, changed the native setting through Chrome's internal settings API in a second tab, and attempted a wheelchair preference change without reloading the original page. The original document still reported storage as allowed, saved the preference, and closed the dialog. This did **not** reproduce a write failure. Do not present this experiment as proof of quota or save failure. Its artifacts are `live-flow-before.png`, `live-flow.png`, `live-flow-settings.png`, and `live-flow.json`.

## Limits and next step

- The real-browser evidence supports the storage-denied initialization case, not the mocked quota/removal-only scenarios.
- No end-to-end before/after validation of our fix has been completed. Other unguarded storage access may also need handling.
- A local original-code worktree was attempted, but its control remained loading, so the local screenshots are inconclusive and should not be used as proof.
- Ask the maintainer whether this supported browser-setting reproduction warrants reopening #892 and what scope they want. Wait for assignment before reopening or submitting another PR.

Automation source: `capture.mjs`. The live runs were `node capture.mjs --live` and `node capture.mjs --live --blocked` (run sequentially with the same debugging port). The optional `--flow` experiment is separate from the successful load-failure reproduction.
