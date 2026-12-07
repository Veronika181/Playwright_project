# Playwright E2E and API tests

End-to-end, API and BDD tests written with [Playwright](https://playwright.dev/) in JavaScript and TypeScript. Built while taking a Udemy Playwright course by Rahul Shetty Academy; the tests run against the course practice sites at [rahulshettyacademy.com](https://rahulshettyacademy.com).

> This is a course project. For my own Playwright work see [PortfolioTests](https://github.com/Veronika181/PortfolioTests).

<img width="120" alt="Playwright" src="https://github.com/user-attachments/assets/0dd36269-7f4f-4030-b98e-3b5b0ec878eb" />

## What is covered

| Topic | Where |
|---|---|
| Locators, UI controls, child windows, browser context | `tests/UIBasicstest.spec.js`, `tests/llc.spec.js` |
| Popups, frames, screenshots and visual comparison | `tests/MoreValidations.spec.js` |
| Calendar widget | `tests/Calendar.spec.js` |
| Page Object Model with a page object manager (JS and TS) | `pageobjects/`, `pageobjects_ts/`, `tests/ClientAppPO.spec.*` |
| Data-driven tests and custom fixtures | `utils/placeorderTestData.json`, `utils/test-base.js` |
| API testing and login via API token | `tests/WebAPIPart1.spec.js`, `tests/WebAPIPart2.spec.js`, `utils/APiUtils.js` |
| Network interception and mocking | `tests/NetworkTest.spec.js`, `tests/NetworkTest2.spec.js` |
| File download, Excel editing (ExcelJS) and upload | `tests/upload-download.spec.js` |
| BDD with Cucumber | `features/` |
| Mobile Safari configuration | `playwright.mobile-safari.config.js` |

## Running

```
npm install
npx playwright install

npm test                 # all Playwright tests (Chromium, headless)
npm run webTests         # tests tagged @Web
npm run APITests         # tests tagged @API
npm run mobileSafari     # WebKit with iPhone 11 emulation
npm run cucumber         # Cucumber scenarios
npm run report           # open the HTML report
```

The visual comparison test (`MoreValidations.spec.js › visual`) ships with a macOS baseline only. On Windows or Linux run it once with `--update-snapshots` to create a baseline for your platform.
