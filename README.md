# Week 2: Write Test Cases — SauceDemo

Software Testing Internship, Week 2 work by **Anjani Jaiswar**, TY BSc Computer Science, Lords Universal College, Mumbai University.

## About this project

In Week 1, I selected the demo shop **SauceDemo (Swag Labs)** — https://www.saucedemo.com/ — and studied its features. In Week 2, I wrote and executed **20 manual test cases** for its login, search, cart and checkout features.

Each test case has an ID, scenario, steps, test data, expected result, actual result and Pass/Fail status. The test cases include **12 positive tests** (correct use) and **8 negative tests** (wrong password, empty fields, locked user, empty cart, very long text).

## Results

| Item | Count |
|---|---|
| Total test cases | 20 |
| Positive tests | 12 |
| Negative tests | 8 |
| Passed | 18 |
| Failed | 2 |
| Pass percentage | 90% |

## Defects found

1. **TC16 (Medium):** Checkout is allowed with an empty cart. The Checkout button stays enabled and opens the Your Information page instead of blocking the user.
2. **TC19 (Low):** No length validation on the First Name field. A 100-character first name was accepted without any error.

One more observation: SauceDemo has no search box on the Products page, so product finding was tested using the sorting options and product detail page.

## Files in this repository

- `Week2_Write_Test_Cases_Report.docx` — 3-page report (Word)
- `Week2_Write_Test_Cases_Report.pdf` — same report (PDF)
- `test-cases.csv` — all 20 test cases in spreadsheet format

## How the tests were run

All 20 tests were run manually on the live SauceDemo website using the demo accounts shown on its login page. Actual results were recorded exactly as the website behaved. A complete valid checkout (Backpack $29.99 + Bike Light $9.99) showed Item total $39.98, Tax $3.20 and Total $43.18, and finished with the message "Thank you for your order!".
