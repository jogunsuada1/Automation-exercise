# Automation Exercise – Playwright Test Suite

End-to-end UI tests for [automationexercise.com](https://automationexercise.com), written in TypeScript with Playwright.

## Coverage (26 test cases)
- **Account:** register, login (valid/invalid), logout, existing email
- **Products:** listing, details, search, categories, brands, reviews, recommended items
- **Cart:** add, remove, quantity
- **Checkout:** order placement, address verification, invoice download
- **Other:** contact form, subscription, test cases page, scroll behaviour

## Tech Stack
Playwright, TypeScript, GitHub Actions (runs on push and pull request, uploads HTML report)

## Run Locally
    npm ci
    npx playwright install
    npx playwright test
    npx playwright show-report
