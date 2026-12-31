[![QECopilot — Write tests in YAML. Run them in a browser. The SauceDemo starter includes 33 tests across 9 suites.](https://repository-images.githubusercontent.com/1271032286/b716130c-a528-4072-a631-8af57971faba)](https://qecopilot.com/)

# SauceDemo tests for QECopilot

[![QECopilot on npm](https://img.shields.io/npm/v/@acr-edge/qecopilot)](https://www.npmjs.com/package/@acr-edge/qecopilot)
[![Monthly CLI downloads](https://img.shields.io/npm/dm/@acr-edge/qecopilot)](https://www.npmjs.com/package/@acr-edge/qecopilot)
[![Apache 2.0 license](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)

Can a shopper buy a backpack, see the order confirmation and sign out? Run that journey against [SauceDemo](https://www.saucedemo.com/) with the QECopilot CLI. This standalone starter includes **33 tests, 25 reusable actions and 9 suites**. Start with three smoke tests, then explore the rest by feature.

[Website](https://qecopilot.com/) · [Quick start](#quick-start) · [Suite guide](#choose-a-suite) · [Project template](https://github.com/acr-edge/qecopilot) · [Discussions](https://github.com/acr-edge/qecopilot/discussions)

## Quick start

Use **Node.js 22 or later**, npm and a browser. The default is Microsoft Edge. For Chrome, set `execution.browser` to `chrome` in [the project configuration](configs/ai-test-config.yml) before running the suite.

```bash
npm install -g @acr-edge/qecopilot
qecopilot init my-saucedemo-tests --starter saucedemo
cd my-saucedemo-tests
qecopilot validate
```

Validation should find 25 actions, 33 tests and 9 suites. `init` downloads the project from its GitHub release and creates `.env` from [`.env.example`](.env.example) using public demo accounts.

<details>
<summary>Already cloned this repository?</summary>

Install the CLI, skip `init` and work from the repository root. If you have no `.env` file yet, run `Copy-Item .env.example .env` in PowerShell or `cp .env.example .env` on macOS or Linux. Then run `qecopilot validate`. Keep real credentials out of Git.

</details>

**Choose a model.** If you already have a working QECopilot profile, skip this block. To use a local model, start [Ollama](https://ollama.com/) and run the following commands. `qe` is shorthand for `qecopilot`. The `use` command changes your active profile across projects.

```bash
qe ollama pull gemma4:e2b
qe ollama use gemma4:e2b
```

**Run the smoke suite** from the project directory.

```bash
qecopilot run suite smoke
```

Open `reports/latest/report.html` to review the results and screenshots. The report should cover three cases.

| Case | What to check |
| --- | --- |
| [TC-002](testcases/auth/TC-002.yml) | The locked account gets an error. |
| [TC-003](testcases/auth/TC-003.yml) | The user opens the menu, signs out and sees the login form again. |
| [TC-004](testcases/checkout/TC-004.yml) | The shopper buys a backpack, sees the confirmation and signs out. |

Run `qecopilot run test TC-003` again to exercise the saved logout plan. The [smaller project template](https://github.com/acr-edge/qecopilot) uses **TC-002** for logout. Test IDs are local to each project.

## Inside the checkout test

This excerpt from [TC-004](testcases/checkout/TC-004.yml) shows the steps and expected results. The complete file also supplies the account, product and checkout details from [test data](testdata/).

```yaml
test_case:
  steps:
    - Login
    - Reset Cart
    - Add Product
    - Start Checkout
    - Submit Information
    - Finish Order
    - Logout
  expected:
    - Checkout Overview lists Sauce Labs Backpack at $29.99.
    - The confirmation says "Thank you for your order!".
    - The final page shows the login form after logout.
```

Follow **Add Product** from the [action catalog](actions/action-catalog.yml) to [the cart actions](actions/cart/cart.yml). To check a different product, change the product reference in `step_params` and update the expected name and price together. Then run `qecopilot run test TC-004`.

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

### Run more examples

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

## Check an outcome

[TC-003](testcases/auth/TC-003.yml) uses browser snapshots to check the page before and after logout.

```yaml
expected:
  - 'snapshot[View Products] contains button "Open Menu"'
  - 'snapshot[Logout] contains button "Login"'
```

Each line looks for exact, case-sensitive text in the last snapshot from the named action. A missing snapshot or missing text fails the check. The model evaluates plain-language expectations such as the order confirmation in TC-004.

## Modify and troubleshoot a test

- **Planning.** This starter sets `execution.planning: yaml` in [the configuration](configs/ai-test-config.yml). The runtime expands the authored browser calls locally. To try AI planning, remove the `planning` setting.
- **After an edit.** Run `qecopilot validate` and then `qecopilot compile --suite smoke` to check the smoke plans. Use `qecopilot compile status` to check freshness.
- **Unexpected cart contents.** Cart and checkout tests reset the cart before adding items. Run only one suite at a time in the same browser profile.
- **A failed step.** Open `reports/latest/report.html`, then inspect the screenshots, execution details and validator output in `runs/<run-id>/`.

## Community

[Introduce yourself](https://github.com/acr-edge/qecopilot/discussions/3), [ask a question](https://github.com/acr-edge/qecopilot/discussions/categories/q-a) or [suggest a feature](https://github.com/acr-edge/qecopilot/discussions/categories/ideas). Both projects share the QECopilot discussion board.

For a reproducible bug, [open an issue](https://github.com/acr-edge/qecopilot-saucedemo/issues/new/choose) with the CLI version, browser, test ID and steps to reproduce. Remove credentials and private data from logs and screenshots before sharing.

[Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [Apache License 2.0](LICENSE)
