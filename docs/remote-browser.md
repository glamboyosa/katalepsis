# An externally managed browser in `katalepsis run`

`run` executes the project's own Playwright test runner and ingests its results. A project that already supplies a browser fixture can keep managing that browser itself. This is different from the built-in agent checks (`verify`), which are not part of this example.

A limited compatibility check used katalepsis 0.1.0 (commit `5374833`), Playwright Test 1.63.0 and a disposable Chrome session owned by the contributor. The browser had outbound website access disabled. The runner probed a loopback static HTML server, while the two tests rendered the same HTML fixture directly inside the externally managed browser. The expected heading assertion passed; an intentionally absent button failed. The CLI exited with status 1, reported one pass and one failure, and bundled a failure screenshot and trace. The browser remained running after the test client disconnected. Its owner revoked the temporary connection and deleted the browser afterwards.

The test used a browser fixture with a user-supplied authenticated CDP endpoint from the environment, and explicitly disabled video. It did not navigate the external browser to the runner's loopback server. For actual navigation tests, the preview needs to be reachable independently from both the runner and the browser. Keep connection credentials out of test names, logs and evidence bundles. Review the bundle before sharing it; traces and screenshots may contain private data.

This is an observation about the deterministic test runner and the evidence it received, not a claim that all CDP providers, browser engines, video capture or preview network conditions behave the same way. katalepsis does not create, pause, resume or delete the external resource; use only a browser you own or have explicit permission to test with.

## Reproducing the report-ingestion check

In a temporary copy of the demo-form project, put these three files in a `remote-smoke/` directory. This does not need a public preview or an AI provider key. Use a separate disposable test browser you own; provide its CDP URL privately in `OWNED_BROWSER_CDP_URL`, and do not pass it on the command line. Do not attach to a personal browser profile.

`index.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <title>Signup form fixture</title>
  </head>
  <body>
    <h1>Signup form fixture</h1>
    <button type="button">Save draft</button>
  </body>
</html>
```

`playwright.config.ts`:

```ts
import { defineConfig } from "@playwright/test";
export default defineConfig({
  testDir: ".",
  testMatch: "*.spec.ts",
  workers: 1,
  retries: 0,
  use: {
    baseURL: process.env.KATALEPSIS_BASE_URL,
    screenshot: "only-on-failure",
    trace: "retain-on-failure",
    video: "off",
  },
});
```

`remote.spec.ts`:

```ts
import { test as base, expect, chromium } from "@playwright/test";
import { readFileSync } from "node:fs";
const markup = readFileSync(new URL("./index.html", import.meta.url), "utf8");
const test = base.extend({
  browser: [
    async ({}, use) => {
      const endpoint = process.env.OWNED_BROWSER_CDP_URL;
      if (!endpoint) throw new Error("Missing test browser endpoint");
      let browser;
      try {
        browser = await chromium.connectOverCDP(endpoint);
      } catch {
        throw new Error("Test browser attach failed");
      }
      try {
        await use(browser);
      } finally {
        await browser.close();
      }
    },
    { scope: "worker" },
  ],
});
test("synthetic form shows expected heading", async ({ page }) => {
  await page.setContent(markup);
  await expect(page.getByRole("heading", { name: "Signup form fixture" })).toBeVisible();
});
test("synthetic fixture retains deliberate failure evidence", async ({ page }) => {
  await page.setContent(markup);
  await expect(page.getByRole("button", { name: "Continue" })).toBeVisible({ timeout: 1000 });
});
```

Serve the static fixture on loopback for the runner's reachability probe. For example, from the demo-form project run `python3 -m http.server 48173 --bind 127.0.0.1 --directory remote-smoke`. In a second terminal run:

```sh
katalepsis run --cwd . --url http://127.0.0.1:48173/ --config remote-smoke/playwright.config.ts
```

The expected command exit code is 1, not 0: one assertion intentionally fails. Confirm the result and failure evidence in the manifest, then stop the local server and use the browser owner's normal controls to revoke its connection and remove the disposable test resource.
