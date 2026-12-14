# E-Learning Platform – QA Automation Framework

A portfolio demonstration for a fictional B2C e-learning platform. The sample project demonstrates Playwright UI automation with JavaScript, Page Object Model, test organization, and a GitHub Actions workflow.

> **Transparency:** This repository is a learning/portfolio sample, not source code from Elumina, Allsec Technologies, AXA Health, Capital One, or any other employer/client. The included UI tests use a mock page created by the test itself.

## Scope
- Learner sign-in and course enrollment UI examples
- Page Object Model structure
- Cross-browser-ready Playwright configuration
- Cucumber/Gherkin scenario example
- API testing plan and test case ideas
- GitHub Actions CI workflow

## Stack
JavaScript · Playwright · Node.js · GitHub Actions · Gherkin

## Run locally
```bash
npm install
npx playwright install
npm test
```

## Repository structure
```text
tests/                  Playwright UI tests
pages/                  Page Object Model classes
features/               Gherkin feature examples
step-definitions/       Cucumber step-definition starter
api-tests/              API testing plan and examples
test-data/              Non-sensitive sample data
.github/workflows/      GitHub Actions workflow
playwright.config.js    Playwright configuration
```

## Test scenarios included
1. Learner can sign in and see a welcome message (mock UI).
2. Learner can enroll in a featured course (mock UI).

## Suggested extensions
- Add authorized test-environment URL and real page locators.
- Add API tests against a permitted sandbox API.
- Add negative login, validation, and access-control cases.
- Add assessment, progress tracking, notifications, and payment sandbox scenarios.
- Add tags, test data fixtures, and environment configuration.
- Publish HTML reports as CI artifacts.

## Security
Do not commit credentials, tokens, client data, production URLs, payment details, proprietary code, or confidential screenshots. Use environment variables and authorized test systems only.
