# Fintant

A private-in-browser monthly budget dashboard for a little more clarity around money. Start without an account and keep your local budget in the browser.

[Open Fintant](https://suhanijadhav14.github.io/budget/)

## Features

- Switch between monthly budgets and track income, expenses and savings separately.
- See income, expenses, savings and remaining balance at a glance.
- Add dated entries with categories, amounts and optional notes; delete entries when needed.
- Explore expense breakdowns, income versus expenses and savings trends.
- Track savings goals.
- Export and import JSON backups.
- Import CSV or text-based PDF statements, map columns and review transactions before adding them.
- Light and dark appearance options.

## Data and privacy

Local mode does not require an account. Its budget data is stored in this browser, so clearing browser storage or changing devices can remove access to that local copy. Export backups regularly.

The current implementation also includes **optional account sync**. That is separate from local mode: choosing it can sync budget data across devices. This README does not claim that data always stays on-device when optional sync is enabled.

Savings are tracked separately. Remaining balance is calculated as income minus expenses.

## Run locally

Open `index.html` in a browser for the local dashboard. No app code was changed as part of this documentation update.

Built by Suhani Jadhav as a personal finance tool, not financial advice.
