# SauceDemo tests for QECopilot

Run 33 browser tests against [SauceDemo](https://www.saucedemo.com/) with the [QECopilot CLI](https://qecopilot.com/). This repository contains the complete project, including 25 reusable actions, nine suites and test data for the public demo site.

## Run your first suite

Use Node.js 22 or later, a supported browser and a configured QECopilot model. The default browser is Microsoft Edge. Change `execution.browser` in `configs/ai-test-config.yml` if needed.

```bash
npm install -g @acr-edge/qecopilot
qecopilot init my-saucedemo-tests --starter saucedemo
cd my-saucedemo-tests
qecopilot validate
```

If you cloned this repository directly, skip `init` and copy `.env.example` to `.env` in the project root. Use `Copy-Item .env.example .env` in PowerShell or `cp .env.example .env` on macOS or Linux. The template contains the public SauceDemo accounts. Keep private credentials out of Git.

If you need a local model, start Ollama and run `qe ollama pull gemma4:e2b` followed by `qe ollama use gemma4:e2b`. Skip this step if you already have a working profile.

```bash
qecopilot run suite smoke
qecopilot run test TC-003
```

Smoke checks a locked account, signs out through **Open Menu → Logout**, then buys a backpack and signs out. Repeating TC-003 exercises the cached logout plan. Open `reports/latest/report.html` to see the results. Each run keeps screenshots, execution details and validator output in `runs/<run-id>/`.

## Choose a suite

Run `qecopilot run suite <name>` with a name from the table. Suites overlap. The regression suite includes every case once.

| Suite | Tests | Coverage |
| --- | ---: | --- |
| smoke | 3 | Locked account, menu logout, complete order |
| login | 3 | Successful login, locked account, logout |
| login-negative | 5 | Locked account, missing fields, unknown user, incorrect password |
| auth | 8 | Login and logout across demo accounts |
| inventory | 7 | Sorting, product details and the menu |
| cart | 8 | Product selection, removal and persistence |
| checkout | 10 | Required fields, cancellation, totals and order confirmation |
| e2e | 3 | Purchase, cart persistence and return home |
| regression | 33 | All cases |

## Explore the examples

```bash
qecopilot run test TC-004
qecopilot run test TC-005
qecopilot run suite login-negative
qecopilot compile --suite regression
qecopilot run suite regression
```

- [TC-004](testcases/checkout/TC-004.yml) buys a backpack, checks the price and confirmation, then logs out.
- [TC-005](testcases/cart/TC-005.yml) checks the cart after a refresh and a trip back to the catalog.
- [TC-028](testcases/checkout/TC-028.yml) checks the subtotal, tax and total for two items.

The [smaller project template](https://github.com/acr-edge/qecopilot) uses TC-002 for logout. In this project TC-002 covers a locked account and [TC-003](testcases/auth/TC-003.yml) covers logout.

## Verify the logout snapshots

TC-003 checks the inventory page before logout and the login form afterward. A line such as `snapshot[Logout] contains button "Login"` searches the last browser snapshot from the named action for that exact, case-sensitive text. A missing snapshot or missing text fails the check. The model evaluates ordinary plain-language expectations, such as the order confirmation in TC-004.

## Modify a test

Start with a case in `testcases/`. Follow its action names through [the catalog](actions/action-catalog.yml) to the action definitions. Product names, accounts and checkout details live in `testdata/`. Cart and checkout cases reset the demo cart before adding items. Run one suite at a time in the same browser profile.

This project sets `execution.planning: yaml` so the runtime expands the authored browser calls locally. The model checks expected outcomes against the evidence. When adding an action, supply each tool's required parameters. To try AI planning instead, remove the `planning` setting. Run `qecopilot validate` after changes and check the new plan with `qecopilot compile --suite smoke`.
