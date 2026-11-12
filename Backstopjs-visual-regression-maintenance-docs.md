Backstopjs visual regression maintenance docs - https://github.com/garris/backstopjs you should familiarize yourself with official documentation first before proceeding.

commands  : 
- npm run backstop:reference - capture the gold standard snapshots
- npm run backstop:test - to run tests

### Tests live in backstop_data folder. There are 3 tracked subfolders:
1.engine_scripts 
We chose playwright to run our tests. 
- playwright subfolder contains helper functions to customize interactions with the elements. We support click,key down, hover, scroll and focus. We also have a custom function to chain interactions ( e.g. when you need to first click on the element and then focus ( example: expand accordion and then click on element, (click->click) or expand and focus))
- onReady contains custom functions tailored for specific page needs. One example is enableBackToTop - we hide backtotop from all pages since its scroll state can interfere with clean visual results, except for one page where we explicitly test back to top - thats where we call the enableBackToTop function.
- cookies.json - use it to pass cookies to the browser context

2.reference
the reference images which tests compare against ( the gold standard, expected visual state). When you run generate refererence script it will create snapshots from your base env pages and will name images in the specific way - it appends scenario info as follows
example _backstop_default_NCIDS_home_page_eng__0_bodyhas-translated-content_1_desktop_ : NCIDS_home_page_eng - label, bodyhas-translated-content - passed selector to of area to capture, _desktop_ - breakpoint. If you need to have a different ref image for ACSF environment, you append _acsf manually to the file name, e.g. _backstop_default_NCIDS_home_page_eng_acsf_0_bodyhas-translated-content_1_desktop

3.scenarios
the directory for test scenarios. 
`{`
        `label: 'description of the test: in this case it would be focus on calendar link',`
        `testPath: '/about-cancer/coping/nci-workshop-event',`
        `focusSelector: 'a[href*="icalendar"]', -css locator of an element you need the focus on `
        `selectors: [ 'main#main-content'], - css locator of an area to capture snapshot of - if you don't specify, backstop will capture the entire page.`
        `postInteractionWait: 1000, - param to pause after an action performed on the page ( most commonly after click) `
        `viewports: [`
            `{`
                `label: 'desktop',`
                `width: 1025,`
                `height: 600,`
            `},`
`{`
                `label: 'tablet',`
                `width: 650,`
                `height: 900,`
            `},`
        `], - if you don't provide specific viewports it will default to all three ( it will create three images for each respective breakpoint) `
    `},`
`chainedActionSelectors: [`
            `{`
                `action: 'click',`
                `selector: '.cgdp-related-resources.list h2',`
            `},`
            `{`
                `action: 'hover',`
                `selector: '.cgdp-related-resources.list a',`
            `},`
        `], - example of custom command usage`

Once you run backstop test it will generate html-report and test folder that are not tracked and not committed to the repo. The overall test setup is following the official guide.

### The global config is managed in backstop.config.js file at the root of the repo.

refBaseUrl = the environment from which you capture reference images ( typically dev-ac or prod, but can be any that you need to compare to)

testBaseUrl = the test environment

ACSF sometimes renders elements slightly different from the lower environment, so isACSF flag was created for scenario to specify that it needs to use ACSF specific reference image ( see reference part above).

`const scenariosExpanded - default scenario global configs`
		`label: scenario.specific && isACSF ? scenario.label + '_acsf' : scenario.label,`
		`removeSelectors: scenario.enableBackToTop ? ['button[class="usa-button usa-button--slider-button usa-button--nci-icon"]'] : ['div[class*="usa-footer__nci-return-to-top"]','button[class="usa-button usa-button--slider-button usa-button--nci-icon"]'], - provide locators of elements to hide from snapshot`
	`}));`
	`return [...ac, ...cleanedScenarios];`
`}, []);`

`module.exports = {`
	`viewports: [ (default breakpoint sizes, applies to all scenarios) `
		`{`
			`label: 'desktop',`
			`width: 1025,`
			`height: 600,`
		`},`
		`{`
			`label: 'mobile',`
			`width: 320,`
			`height: 800,`
		`},`
		`{`
			`label: 'tablet',`
			`width: 650,`
			`height: 900,`
		`},`
	`]`
	






