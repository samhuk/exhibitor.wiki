Exhibitor allows you to end-to-end (e2e) test your components with [Playwright](https://playwright.dev/).

Playwright is a tool that lets you write e2e tests that use your component like a user would. You may have heard of or used similar tools like [cypress](https://www.cypress.io/) or [selenium](https://www.selenium.dev/).

Note that Playwright testing is a **beta feature** and is under active development.

### Setup

1. Install the required Playwright packages within your component library package:

    ```
    npm i --save-dev playwright-core @playwright/test
    ```

### Declaring Tests

2. Create a `.spec.ts` file for your component. For example:

    ```typescript
    // button.spec.ts

    import { test, expect } from '@playwright/test'
    import { preparePlaywrightTest } from 'exhibitor'

    test('has title (should pass)', async ({ page }) => {
      // This ensures that the browser page shows the correct component
      await preparePlaywrightTest(page)
      // Find the component
      const buttonEl = await page.$('.cl-button')
      // Measure a value/behavoir
      const buttonTextContent = await buttonEl.textContent()
      // Assert measured value/behavoir is correct
      await expect(buttonTextContent).toBe('Button Text')
    })
    ```
3. Reference your .spec.ts file within your component exhibit:

    ```typescript
    exhibit(Button, 'Button')
      .tests('./button.spec.ts')
    ```

### Running Tests

Once tests have been defined for your component, start Exhibitor if not already by running `npx exhibitor start` (or your script for doing so). Once Exhibitor has started, navigate to the component you would like to test and click the 
![image](https://user-images.githubusercontent.com/10605534/214673305-a115adaf-017f-4dd9-bdfe-74ec1b6d4af0.png) button in the bottom bar and click the run button:

<div align="center">
  <img src="https://user-images.githubusercontent.com/10605534/214673753-31279efe-109a-4c3f-bfaf-d82c9d925d69.png" />
</div>

### Test Results

Test results will appear once the tests have completed, including a report detailing the outcome of each test and the terminal output of Playwright:

<div align="center">
  <img src="https://user-images.githubusercontent.com/10605534/214674708-f7d9d8c9-970f-4e44-a94d-9bdc89c84bea.png" />
</div>
<div align="center">
  <img src="https://user-images.githubusercontent.com/10605534/214674884-139229bd-0915-4387-a349-2c0592a84b34.png" />
</div>
