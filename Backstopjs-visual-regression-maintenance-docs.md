<h1><span>BackstopJS Visual Regression Maintenance</span></h1><p><span>This guide describes our project’s BackstopJS setup, reference images, test scenarios, and configuration.</span></p><p><span>For general BackstopJS usage, see the </span><a href="https://github.com/garris/BackstopJS"><span>official documentation</span></a><span>.</span></p><h2><span>Commands</span></h2><p><span>Run these commands from the repository root:</span></p>
Command | Purpose
-- | --
npm run backstop:reference | Capture reference screenshots—the expected visual state, or “gold standard.”
npm run backstop:test | Capture test screenshots and compare them with the reference images.

<p><strong><span>BackstopJS distinction:</span></strong><span> </span><code><span>removeSelectors</span></code><span> applies </span><code><span>display: none</span></code><span>, removing elements from the layout. </span><code><span>hideSelectors</span></code><span> applies </span><code><span>visibility: hidden</span></code><span>, preserving their layout space.</span></p><h2><span>Maintenance Workflow</span></h2><ol start="1"><li><p><strong><span>Choose the environments.</span></strong><span> Set </span><code><span>refBaseUrl</span></code><span> and </span><code><span>testBaseUrl</span></code><span> in </span><code><span>backstop.config.js</span></code><span>.</span></p></li><li><p><strong><span>Add or update scenarios.</span></strong><span> Define the page path, capture area, interactions, and any viewport overrides.</span></p></li><li><p><strong><span>Prepare references when needed.</span></strong><span> Generate references from the intended baseline environment. For ACSF-specific scenarios, ensure the reference filename matches the expanded label.</span></p></li><li><p><strong><span>Run the tests.</span></strong></p><pre><code><span>npm run backstop:test</span></code></pre></li><li><p><strong><span>Review the HTML report.</span></strong><span> Compare the reference, test, and difference images to determine whether each change is expected.</span></p></li><li><p><strong><span>Commit the maintained files.</span></strong><span> Include relevant scenario, helper, configuration, and reference-image changes. Leave generated test screenshots and HTML reports untracked.</span></p></li></ol># BackstopJS Visual Regression Maintenance

This guide describes our project’s BackstopJS setup, reference images, test scenarios, and configuration.

For general BackstopJS usage, see the [[official documentation](https://github.com/garris/BackstopJS)](https://github.com/garris/BackstopJS).

## Commands

Run these commands from the repository root:

| Command | Purpose |
| --- | --- |
| `npm run backstop:reference` | Capture reference screenshots—the expected visual state, or “gold standard.” |
| `npm run backstop:test` | Capture test screenshots and compare them with the reference images. |

> **Before regenerating references:** Confirm that `refBaseUrl` points to the intended environment. BackstopJS’s reference command replaces existing references by default, unless configured to run incrementally.

## Directory Structure

Tests and supporting files live in `backstop_data/`. Three subfolders are tracked in Git:

| Folder | Contents |
| --- | --- |
| `engine_scripts/` | Playwright helpers, page-specific setup functions, and cookies. |
| `reference/` | Reference screenshots used as the expected visual state. |
| `scenarios/` | Test scenario definitions. |

Running tests also generates an HTML report and test screenshots. These generated outputs are not tracked or committed.

## Engine Scripts

We use **Playwright** to run our tests.

### Interaction helpers

The `playwright/` subfolder contains helper functions for:

- Click
- Key down
- Hover
- Scroll
- Focus
- Chained interactions

Chained interactions let a scenario perform multiple actions before capturing a screenshot. For example:

- Expand an accordion, then click a link inside it.
- Expand an accordion, then focus an element inside it.

### Page-specific setup

The `onReady` scripts contain custom functions for specific page requirements.

For example, we normally hide the **Back to Top** control because its scroll-dependent state can interfere with consistent screenshots. The scenario that explicitly tests this control uses `enableBackToTop` to keep it available.

### Cookies

Use `cookies.json` to provide cookies to the browser context.

## Reference Images

The `reference/` folder contains the screenshots that tests compare against.

Running `npm run backstop:reference` captures screenshots from the environment configured in `refBaseUrl`.

### Filename structure

Screenshot filenames include scenario, selector, and viewport information.

Example:

```text
_backstop_default_NCIDS_home_page_eng__0_bodyhas-translated-content_1_desktop_
```

The relevant parts are:

| Filename component | Meaning |
| --- | --- |
| `NCIDS_home_page_eng` | Scenario label. |
| `bodyhas-translated-content` | Filename representation of the selector identifying the captured area. |
| `desktop` | Viewport label. |

### ACSF-specific references

ACSF sometimes renders elements differently from lower environments. Scenarios that need a separate ACSF reference use an `_acsf` suffix in the scenario-label portion of the filename.

For a manually prepared ACSF reference, insert `_acsf` after the scenario label:

```text
_backstop_default_NCIDS_home_page_eng_acsf_0_bodyhas-translated-content_1_desktop
```

Keep the rest of the filename and its extension unchanged.

See [[ACSF scenario selection](https://github.com/NCIOCPL/cgov-digital-platform-acceptance-tests/wiki/Backstopjs-visual-regression-maintenance-docs/_edit#acsf-scenario-selection)](#acsf-scenario-selection) for the configuration that selects this reference.

## Test Scenarios

The `scenarios/` folder contains the test scenario definitions.

Each scenario describes the page to visit, any interactions to perform, the area to capture, and any viewport overrides.

### Example: focus a calendar link

```js
{
    label: 'Focus on calendar link',
    testPath: '/about-cancer/coping/nci-workshop-event',
    focusSelector: 'a[href*="icalendar"]',
    selectors: ['main#main-content'],
    postInteractionWait: 1000,
    viewports: [
        {
            label: 'desktop',
            width: 1025,
            height: 600,
        },
        {
            label: 'tablet',
            width: 650,
            height: 900,
        },
    ],
}
```

### Scenario properties

| Property | Purpose |
| --- | --- |
| `label` | Describes the test and contributes to the screenshot filename. |
| `testPath` | Project-specific path for the page under test. |
| `focusSelector` | Project-specific CSS selector for the element to focus before capture. |
| `selectors` | CSS selectors identifying the areas to capture. If omitted, BackstopJS captures the document. |
| `postInteractionWait` | Wait after an interaction. The example uses a 1,000 ms pause; execution depends on the configured interaction script. |
| `viewports` | Overrides the global viewports for this scenario. If omitted, the scenario uses all three project defaults. |

> **Custom settings:** `testPath`, `focusSelector`, `chainedActionSelectors`, `enableBackToTop`, and `specific` belong to this project’s configuration or helpers. They are not standard BackstopJS scenario options.

### Example: chained interactions

Add `chainedActionSelectors` to a scenario to perform actions in sequence:

```js
chainedActionSelectors: [
    {
        action: 'click',
        selector: '.cgdp-related-resources.list h2',
    },
    {
        action: 'hover',
        selector: '.cgdp-related-resources.list a',
    },
],
```

This example clicks the heading first, then hovers over a link before the screenshot is captured.

## Global Configuration

The global configuration lives in `backstop.config.js` at the repository root.

### Environment URLs

| Setting | Purpose |
| --- | --- |
| `refBaseUrl` | Environment used to capture reference images. Typically `dev-ac` or production, but it can be any environment needed for comparison. |
| `testBaseUrl` | Environment under test. |

These are project-specific configuration values.

### Default viewports

The project defines the following global viewports:

| Label | Width | Height |
| --- | --- | --- |
| `desktop` | 1025 px | 600 px |
| `mobile` | 320 px | 800 px |
| `tablet` | 650 px | 900 px |

The viewport portion of `backstop.config.js` looks like this:

```js
module.exports = {
    // Other configuration properties...

    viewports: [
        {
            label: 'desktop',
            width: 1025,
            height: 600,
        },
        {
            label: 'mobile',
            width: 320,
            height: 800,
        },
        {
            label: 'tablet',
            width: 650,
            height: 900,
        },
    ],
};
```

A scenario’s own `viewports` array overrides these defaults.

### ACSF scenario selection

During scenario expansion, the configuration adds `_acsf` to the label when **both** conditions are true:

- The scenario has `specific` enabled.
- The environment flag `isACSF` is enabled.

The relevant property in the expanded scenario is:

```js
label: scenario.specific && isACSF
    ? scenario.label + '_acsf'
    : scenario.label,
```

This label selects the matching ACSF-specific reference image.

### Elements removed before capture

The expanded scenario also sets `removeSelectors`:

```js
removeSelectors: scenario.enableBackToTop
    ? [
        'button[class="usa-button usa-button--slider-button usa-button--nci-icon"]',
    ]
    : [
        'div[class*="usa-footer__nci-return-to-top"]',
        'button[class="usa-button usa-button--slider-button usa-button--nci-icon"]',
    ],
```

The behavior is:

| Setting | Elements removed |
| --- | --- |
| `enableBackToTop` enabled | The matching slider button. |
| `enableBackToTop` omitted or disabled | The Back to Top container and the matching slider button. |

**BackstopJS distinction:** `removeSelectors` applies `display: none`, removing elements from the layout. `hideSelectors` applies `visibility: hidden`, preserving their layout space.

## Maintenance Workflow

1. **Choose the environments.** Set `refBaseUrl` and `testBaseUrl` in `backstop.config.js`.
2. **Add or update scenarios.** Define the page path, capture area, interactions, and any viewport overrides.
3. **Prepare references when needed.** Generate references from the intended baseline environment. For ACSF-specific scenarios, ensure the reference filename matches the expanded label.
4. **Run the tests.**

   ```bash
   npm run backstop:test
   ```

5. **Review the HTML report.** Compare the reference, test, and difference images to determine whether each change is expected.
6. **Commit the maintained files.** Include relevant scenario, helper, configuration, and reference-image changes. Leave generated test screenshots and HTML reports untracked.