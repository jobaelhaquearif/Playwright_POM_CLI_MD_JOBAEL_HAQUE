# Playwright POM CLI Practice

A JavaScript and Playwright practice project focused on browser test automation using the Page Object Model (POM) pattern.

## Project Structure

```text
.
├── data/                 # Test data
├── pages/                # Page Object classes
├── tests/                # Playwright test specifications
├── .gitignore
├── package.json
├── package-lock.json
├── playwright.config.js
└── README.md
```

## Prerequisites

- Node.js (LTS recommended)
- npm

## Setup

```bash
npm install
npx playwright install
```

## Run Tests

The current package scripts include:

```bash
npm run test:login
```

Or run the Playwright suite directly:

```bash
npx playwright test
```

View the HTML report after a run:

```bash
npx playwright show-report
```

## Notes

- Review the test files and selectors before running against a target environment.
- Keep credentials and environment-specific values outside source control.
- Do not commit `.env`, test results, browser binaries, or confidential test data.

## Maintainer

**MD Jobael Haque** · [GitHub Profile](https://github.com/jobaelhaquearif)
