# Cypress Test Framework: Setup and Maintenance

This page explains how the CGov Digital Platform acceptance test framework is organized, how to run it locally and in GitHub Actions, and how to maintain its tests and configuration.

The framework tests public-facing pages, analytics, application integrations, and Drupal CMS content workflows. It uses Cypress to drive the browser and `cypress-cucumber-preprocessor` to turn Gherkin scenarios into executable tests. BackstopJS handles visual regression separately.

Repository: [NCIOCPL/cgov-digital-platform-acceptance-tests](https://github.com/NCIOCPL/cgov-digital-platform-acceptance-tests).

## Framework components

| Component | Purpose | Configuration |
| --- | --- | --- |
| Cypress | Browser automation and assertions | `cypress.config.js` |
| `cypress-cucumber-preprocessor` | Runs `.feature` files with JavaScript step definitions | `package.json`, `cypress/plugins/index.js` |
| `cypress-real-events` | Native browser interactions used by tests | Loaded by `cypress/support/e2e.js` |
| GitHub Actions | Runs suites against selected environments | `.github/workflows/` |
| BackstopJS | Compares page screenshots with reference images | `backstop.config.js` |

At the time this page was prepared, `.nvmrc` specifies Node.js 20. `package.json` declares Cypress `^15.10.0`, `cypress-cucumber-preprocessor` `^4.3.1`, and `cypress-real-events` `^1.15.0`. The exact installed dependency versions come from `package-lock.json`; check these files when updating the framework.

## Repository layout

```text
cypress.config.js          Cypress defaults, environment values, and Node events
package.json               Suite commands, dependencies, and Cucumber settings
package-lock.json          Locked dependency versions
.nvmrc                     Node.js version used locally and in CI
cypress/
  e2e/
    Example.feature        Example Gherkin scenario
    Example/index.js       Steps specific to that feature
    common/                Reusable step definitions shared across features
    CMS/                   Content creation, editing, and cleanup tests
    ProductionSmokeTests/  Production smoke scenarios
    CTS/, NCIDS/, ...      Tests grouped by application or site capability
  fixtures/                Images and documents uploaded or used by tests
  plugins/index.js         Cucumber preprocessor and deleteFolder task
  support/e2e.js           Support initialization and custom commands
  support/commands.js      Shared failure handling
  utils/                   Analytics, URL, and image helper functions
.github/workflows/         CI suite definitions
backstop_data/             Visual scenarios, engine scripts, and reference images
```

### How a feature becomes a test

1. Cypress loads `cypress.config.js` and resolves the selected specs and configuration.
2. `setupNodeEvents` registers shared-value tasks, normalizes the base URL, and calls `cypress/plugins/index.js`.
3. The plugin registers the Cucumber file preprocessor and the `deleteFolder` task.
4. Cypress loads `cypress/support/e2e.js`, which imports shared commands and `cypress-real-events`.
5. The preprocessor connects each feature's Gherkin steps to feature-specific JavaScript and shared definitions in `cypress/e2e/common/`.

The Cucumber configuration uses `nonGlobalStepDefinitions` with `stepDefinitions: "cypress/e2e"` and `commonPath: "cypress/e2e/common"`. Follow the matching feature/directory convention when adding tests.

## Local setup

Clone the repository and install dependencies from the lockfile:

```sh
git clone https://github.com/NCIOCPL/cgov-digital-platform-acceptance-tests.git
cd cgov-digital-platform-acceptance-tests
nvm use
npm ci
```

`nvm use` assumes nvm is installed. Otherwise, select the Node.js version in `.nvmrc` using your preferred version manager.

The tests require a reachable target environment with the content expected by the chosen suite. This repository runs acceptance tests against an existing site; its npm scripts do not start the application.

### Environment configuration

| Setting | Default | Purpose |
| --- | --- | --- |
| `baseUrl` | `https://www-dev-ac.cancer.gov` | Cypress navigation target; use the CMS URL for CMS tests |
| `front_end_base_url` | `https://www-dev-ac.cancer.gov` | Public site used for front-end checks, including checks after CMS changes |
| `admin_username` | `admin` | Available CMS username setting; individual scenarios can specify other users, such as `author` |
| `admin_password` | Empty | Password consumed by the shared CMS login steps |
| `ocpl_username` | `ocpl-test` | SSO username setting |
| `ocpl_password` | Empty | Password used by SSO tests |
| `test_site_section` | `/about-cancer/understanding` | Site section used by CMS test content |
| `trackingServer` | `2o7.net`, `metrics.cancer.gov` | Analytics tracking hosts |

Pass overrides using the `CYPRESS_` environment variables shown below. `CYPRESS_baseUrl` sets a Cypress configuration value; values such as `CYPRESS_admin_password` supply test environment settings.

Credentials can also be supplied in a local `cypress.env.json`, which is ignored by Git. Keep actual credentials out of documentation and commits. GitHub Actions uses repository secrets named `admin_password` and `ocpl_password` where required.

### Open the interactive runner

```sh
CYPRESS_baseUrl='https://www-dev-ac.cancer.gov' \
CYPRESS_front_end_base_url='https://www-dev-ac.cancer.gov' \
npm run cypress:open
```

Add `CYPRESS_admin_password` or `CYPRESS_ocpl_password` for tests that require authentication.

### Choose a suite

| Command | Specs selected by the current script |
| --- | --- |
| `npm test` | Feature filenames that do not start with `$`; underscore-prefixed features are included |
| `npm run cypress:acsf` | Feature filenames whose first character is not `$`, `_`, or `\|`, according to the current glob |
| `npm run cypress:cms` | All `.feature` files under `cypress/e2e/CMS/` |
| `npm run cypress:smoke` | `.feature` files directly under `cypress/e2e/ProductionSmokeTests/` |
| `npm run cypress:run` | All features matching `cypress/e2e/**/*.feature`, including CMS and production smoke tests |

Filename prefixes affect script selection. A leading `_` does not disable a test for every command, and a leading `$` does not prevent the general Cypress runner from finding it. Production smoke filenames currently start with `$`, so `npm test` excludes them. Their feature hooks set production URLs when they are selected by the smoke command or the general Cypress runner.

Run functional regression against a chosen environment:

```sh
CYPRESS_baseUrl='https://www-dev-ac.cancer.gov' \
CYPRESS_front_end_base_url='https://www-dev-ac.cancer.gov' \
CYPRESS_admin_password='<password>' \
CYPRESS_ocpl_password='<sso-password>' \
npm test
```

For ACSF functional tests, point both URL settings at the site's `/automation-installed` path and use `npm run cypress:acsf`.

Run CMS regression against a test environment where content changes are expected:

```sh
CYPRESS_baseUrl='https://cms-test.example.gov' \
CYPRESS_front_end_base_url='https://public-test.example.gov' \
CYPRESS_admin_password='<password>' \
npm run cypress:cms
```

Replace the example URLs and password before running. CMS tests create, modify, publish, and delete content. For ACSF CMS runs, supply the CMS and front-end roots without `/automation-installed`, as the CMS workflows specify.

To run one feature:

```sh
npm run cypress:run -- --spec 'cypress/e2e/Article.feature'
```

Set the same environment overrides as needed. Quote paths containing spaces or `$` to avoid shell expansion.

## Writing and updating tests

1. Find the appropriate capability folder and check for existing shared steps in `cypress/e2e/common/`.
2. Create a `.feature` file describing observable behavior with `Feature`, `Scenario`, and Given/When/Then steps. Use `Scenario Outline` and `Examples` when the same behavior applies to multiple inputs.
3. Put new feature-specific definitions in a directory with the same name as the feature, without `.feature`. For example, `Article.feature` uses `Article/index.js` and `Article/beforeEach.js`.
4. Import step functions from `cypress-cucumber-preprocessor/steps`. Add `/// <reference types="Cypress" />` to JavaScript files for editor support, as documented in the README.
5. Add fixtures under `cypress/fixtures/` when the scenario needs uploads or fixed input data.
6. Run the feature locally, then the relevant suite to check for shared-step and setup interactions.

For example, this feature can reuse existing shared navigation and title steps:

```gherkin
Feature: Article page title

  Scenario: The article displays its heading
    Given user is navigating to "/path-to-existing-test-article"
    Then page title is "Expected article heading"
```

Replace the example path and heading with content available in the target environment. If a step is specific to this feature, define it alongside the feature:

```js
/// <reference types="Cypress" />
import { Then } from 'cypress-cucumber-preprocessor/steps';

Then('the article summary contains {string}', (summary) => {
  cy.get('main').should('contain.text', summary);
});
```

Put reusable steps in `common/` only when their wording and behavior apply across features. Shared-step changes can affect many suites. Prefer assertions that wait for the expected state and network aliases over adding fixed delays.

### CMS setup, state, and cleanup

The CMS suite includes `$ACreationOfTestResources.feature` to create reusable resources ( runs first)  and `WYSIWYG/$ZCleanUpTestContent.feature` to remove shared test content (runs last). If ACreationOfTestResources fails every CMS test will fail as well. When you run an individual cms test feature locally, make sure to run ACreationOfTestResources first. Other features also create and remove their own content. Preserve setup and cleanup dependencies when renaming files, selecting individual features, or splitting runs. 

`randomStr` is generated as a five-character suffix when the Cypress configuration loads and is used in test content names and paths. A new run gets a new suffix, so cleanup in a later run may not find content left by an interrupted run. Inspect leftover test content after failures.

The `setSharedValue` and `getSharedValue` tasks store values in the Cypress Node process. They are not persistent storage and do not share data between separate jobs or Cypress processes. Some CMS scenarios depend on values or resources created earlier; account for those dependencies before running a scenario alone or introducing parallel execution.

### Analytics and browser helpers

Analytics tests use helpers in `cypress/utils/` to intercept and interpret load and click beacons. Some feature-local `beforeEach.js` files install `InitializeAnalyticsInterceptingImage` on `window:before:load`; retain that initialization when moving or extending those tests.

Custom commands such as `getIframeBody`, `getNthIframe`, and `hasPseudoElement` are currently registered in `cypress/support/e2e.js`. `cypress/support/commands.js` currently contains the failure handler that suppresses failures whose messages include `ResizeObserver`. Review that handler when investigating unexpected passing results or changing error handling.

## Running in GitHub Actions

Open the repository's **Actions** tab, select a workflow, choose **Run workflow**, select the branch, and supply its requested URLs. Regression workflows install Node using `.nvmrc`, run `npm ci`, and execute the corresponding npm scripts.

| Workflow file | Purpose and inputs |
| --- | --- |
| `run-functional-regression.yml` | Functional regression against an ODE or AC base URL; supplies both password secrets |
| `run-functional-regression-acsf.yml` | ACSF functional tests; input includes `/automation-installed`; optional Akamai staging routing |
| `run-cms-regression.yml` | CMS tests with separate CMS and front-end root URLs |
| `run-ode-regression.yml` | Functional regression followed by CMS regression against one base URL |
| `run-acsf-regression.yml` | ACSF functional tests followed by CMS tests; appends `/automation-installed` for the functional phase |
| `production-smoke-test.yml` | Production smoke suite, manually or on cron `0 12 * * *` |

The smoke schedule is 12:00 UTC daily: 7:00 a.m. Eastern Standard Time or 8:00 a.m. Eastern Daylight Time. The workflow comment saying 7 a.m. does not reflect the daylight-saving shift.

The combined ODE and ACSF workflows use `if: always()` for their CMS phase, so CMS tests can run even when functional tests fail. Regression workflows upload screenshots on failure. The production smoke workflow currently does not include a screenshot-upload step.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Missing password error or login failure | Supply the required password; verify the account named by the scenario exists and can log in |
| Page not found or unexpected content | Check the target environment, seeded content, site section, and whether `/automation-installed` belongs in the URL |
| CMS saves successfully but front-end checks fail | Verify `front_end_base_url`, publication status, and the generated path and suffix |
| A step is undefined | Check exact step wording, parameter types, matching feature-directory names, and Cucumber settings in `package.json` |
| A scenario passes in the suite but fails alone | Check setup resources, previous scenario actions, and shared task values |
| Analytics assertions receive no beacon | Check the tracking hosts and feature's image-interception initialization |
| A test runs in an unexpected suite | Check the script's spec glob and filename prefix |
| CI differs from a local run | Compare the branch, Node version, lockfile, target URLs, secrets, and viewport |

The default viewport is 1025 × 600, the default command timeout is 10 seconds, and headless runs retry a failed test once. Interactive runs have no retries. Video recording is disabled. For regression failures in CI, inspect both the job log and the uploaded screenshot artifact.

## Maintaining the framework

For test changes:

- Keep expected content, URLs, selectors, analytics values, and fixtures aligned with the application change.
- Run the affected feature and relevant regression suite. If changing shared steps or support code, include representative consumers from multiple feature groups.
- Preserve CMS setup and cleanup behavior, and check for content left by an interrupted run.
- Update suite commands and CI workflows together if test selection changes.

For dependency or configuration changes:

- Update `package.json` and regenerate `package-lock.json` together. Use `npm ci` to verify a clean install from the resulting lockfile.
- Check `.nvmrc`, Cypress, the Cucumber preprocessor, `cypress-real-events`, and CI actions for compatibility as part of an upgrade.
- Review the existing `@cypress/request` override under `overrides.cypress` before changing or removing it.
- Verify feature preprocessing, interactive startup, a headless feature run, and representative authentication, CMS, and analytics scenarios when those areas could be affected.
- Update this page when commands, environment settings, folder conventions, or CI behavior change.

These are maintenance recommendations. The current npm scripts do not define a separate lint command or framework unit-test suite, and the Cypress regression workflows listed above are manual rather than pull-request triggers.

## Related visual regression tests

BackstopJS uses its own scenarios under `backstop_data/scenarios/` and reference images under `backstop_data/reference/`. It does not execute Cypress Gherkin features.

```sh
refBaseUrl='https://reference-test.example.gov' npm run backstop:reference
testBaseUrl='https://candidate-test.example.gov' npm run backstop:test
```

Review differences before using `npm run backstop:approve` to replace reference images with test results. The repository also provides workflows to generate references, run visual regression, and generate references followed by a comparison. The combined workflow currently limits its scenarios to `backstop_data/scenarios/AppModules.js` through `BACKSTOP_SCENARIO_GLOB`.

## Source files

Use the repository files as the source of truth when this page and implementation differ:

- [Cypress configuration](https://github.com/NCIOCPL/cgov-digital-platform-acceptance-tests/blob/HEAD/cypress.config.js)
- [Scripts, dependencies, and Cucumber configuration](https://github.com/NCIOCPL/cgov-digital-platform-acceptance-tests/blob/HEAD/package.json)
- [Shared step definitions](https://github.com/NCIOCPL/cgov-digital-platform-acceptance-tests/tree/HEAD/cypress/e2e/common)
- [Support initialization](https://github.com/NCIOCPL/cgov-digital-platform-acceptance-tests/blob/HEAD/cypress/support/e2e.js)
- [CI workflows](https://github.com/NCIOCPL/cgov-digital-platform-acceptance-tests/tree/HEAD/.github/workflows)
- [Repository README](https://github.com/NCIOCPL/cgov-digital-platform-acceptance-tests/blob/HEAD/README.md)
