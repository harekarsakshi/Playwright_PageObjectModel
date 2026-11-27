# Playwright Page Object Model
 
UI test automation using Playwright and the Page Object Model (POM) pattern in JavaScript.
 
## Overview
 
- **Application under test:** [SauceDemo / app name and URL]
- **Language / framework:** JavaScript, Playwright Test
- **Pattern:** Page Object Model: locators and actions live in page classes, tests only describe behavior
## Test coverage
 
| Area | Tests |
|---|---|
| Login (valid and invalid) | [N] |
| Cart | [N] |
| Checkout | [N] |
| **Total** | **[N]** |
 
Browsers: [Chromium / Firefox / WebKit]
 
## Project structure
 
```
pages/        # Page Object classes (LoginPage, CartPage, ...)
tests/        # Test specs
playwright.config.js
```
 
Update the folder names above to match your repo.
 
## Setup and run
 
```bash
npm install
npx playwright install
npx playwright test
```
 
Open the HTML report:
 
```bash
npx playwright show-report
```
 
## Notes
 
- [Credentials handling, e.g. environment variables via dotenv, if used]
- [CI: add a GitHub Actions workflow, then link its status badge here]
## Author
 
Sakshi Harekar · [LinkedIn](https://www.linkedin.com/in/sakshi-harekar) · [Portfolio](https://github.com/harekarsakshi/QA-Portfolio)
 
