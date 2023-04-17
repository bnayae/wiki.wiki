- [Docs](https://playwright.dev/docs/intro)
- Videos:
  - [Playwright: A New Test Automation Framework](https://www.youtube.com/watch?v=_Jla6DyuEu4)
  - [Playwright Masterclass - Playwright Test](https://www.youtube.com/watch?v=VKvZSpSWDZw)
- [e2e visual testing](End-to-End-Tests)
- [CLI](https://playwright.dev/docs/test-cli)
- [Install browsers](https://playwright.dev/docs/cli#install-browsers)
- [Release Notes](https://playwright.dev/docs/release-notes)
- [Eligible Emulators](https://github.com/microsoft/playwright/blob/main/packages/playwright-core/src/server/deviceDescriptorsSource.json)


## Context

- Tracing

```ts
await context.tracing.start({ screenshots: true, smapshots: true });
```

follow by: `npx playwright show-trace trace-file.zip`

## Config

playwright.config.js

```js
const config: PlaywrightTestConfig = {
  use: {
    baseURL: 'https://weknow.network/'
  }
}
```


## Features

- Headful

```ts
const browser = await chromium.launch({})
  headless: false
;
```

- Use storage information for credentials  
`npx playwright open --save-storage=reuse.json weknow.network`  
`npx playwright codegen --load-storage=reuse.json weknow.network`

- Choosing Browser `npx playwright test --browser=firefox`
  - headful: `npx playwright test --browser=firefox --headed`
  - allbrowsers: `npx playwright test --browser=all`



## Useful tricks
- beforeEach: resuse commands
```ts
test.beforeEach(async ({ page }) => {
  await page.goto('/test-target');
})
```

- nest test with groups

```ts
test.describe('Root level', () {
  test.describe('Nest level', () {
    test('first test', async () => {
    }

    test('second test', async () => {
    }
  });
});
```

## Snippets

- Wait for opacity

```ts
await page.waitForSelector('#nav1[style="opacity: 1;"]');
```

## Commands

- Open Apple WebKit browser 
  - Chrome: `npx playwright cr`.
  - Safari: `npx playwright wk`.
  - Firefox: `npx playwright ff`.
- Debug mode: [see VS Code extension](https://marketplace.visualstudio.com/items?itemName=ms-playwright.playwright)
  - headful: `PWDEBUG=1 node gt.js`
  - headless : `PWDEBUG=pw:api node gt.js`
  - powershell: (`npx playwright` with environment sets)
    - `$env:PWDEBUG=1`
    - `$env:PWDEBUG="console"`
    - diagnostic: 
       - `$env:EBUG="pw:api"`
       - `$env:PWDEBUG="pw:api"`
    - clear it: 
       - `$env:DEBUG=""` + `$env:EBUG`
       - `$env:PWDEBUG=""` + `$env:PWDEBUG`
- Show trade: `npx playwright show-trace {path}`

## Tools

- [Playwright Test for VSCode (extension)](https://marketplace.visualstudio.com/items?itemName=ms-playwright.playwright)
