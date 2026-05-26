# Lab 8 — UI Testing

UI automation tests for [Magento Software Testing Board](https://magento.softwaretestingboard.com/) using Playwright and Puppeteer.

## Structure

- `ui-testing/playwright/` — Playwright tests
- `ui-testing/puppeteer/` — Puppeteer tests

## Setup

```bash
cd ui-testing
npm install
```

## Run Playwright tests

```bash
cd ui-testing
npx playwright test playwright/
```

## Run Puppeteer tests

```bash
cd ui-testing
node puppeteer/ui/addToCartButton.test.js
```
