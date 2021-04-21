Contains the files/folders:
- src
    - `app.e2e-spec.ts`
    - `app.po.ts`
- `protractor.ci.conf.js`
- `protractor.conf.js`
- `tsconfig.json`

## src
This is where all of the end-to-end tests go for the project.

#### `app.e2e-spec.ts`
Source code for all end-to-end tests.

#### `app.po.ts`
Auxiliary file for `app.e2e-spec.ts`, storing helper functions to find elements of CSS.

## `protractor.ci.conf.js`
Defines the config for Continuous Integration for e2e tests for the project. Added the lines:
```
config.capabilities = {
  browserName: 'chrome',
  chromeOptions: {
    args: ['--headless', '--no-sandbox', '--window-size=1920,1080']
  }
};
```
to enfore headless Chrome for CI running.

## `protractor.conf.js`
Defines the config for e2e tests overall. This is near identical to when generated, only adding:
```
  capabilities: {
    browserName: 'chrome'
  },
```
to tell it to use Chrome.

## `tsconfig.json`
Auto generated ts config file.