# using Playwright

[@see Playwright](https://github.com/weknow-network/wk-plan/wiki/playwright) documentation form more information & techniques.

## Configuration (playwright.config.ts)

- Set base URL under `baseURL` entry.

## Operations

- On the first time: `npx playwright install`

- Execute e2e tests:
  `yarn playwright:test`
  - Visual Tests
    `yarn playwright:test-visual`

- Record a test 
  `yarn playwright:codegen-prod`

- Reset visual baseline:
  `npx playwright test --update-snapshots`

### Reporter

- `npx playwright test --reporter=html`

## Visual test

- [Visual comparisons](https://playwright.dev/docs/test-snapshots)

