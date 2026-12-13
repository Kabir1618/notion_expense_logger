# notion_expense_logger

An iPhone shortcut that logs each Apple Pay payment as a row in a Notion database. Apple Intelligence picks the category on the phone.

## How it works

```mermaid
flowchart LR
    A[Apple Pay payment] --> B[Wallet automation]
    B --> C[Log Expense to Notion shortcut]
    C --> D[On-device model picks category]
    C --> E[Notion API: read Accounts]
    D --> F[Notion API: create Transactions row]
    E --> F
```

- The Wallet automation passes the merchant, amount and card name to the shortcut.
- Payment details go only to Notion and to the run log in iCloud Drive.
- The account is the first row in Accounts whose name appears in the Wallet card name. For example, an account named `Revolut` matches the card `Revolut Mastercard`. An unmatched card leaves the account empty for you to fill in.
- After logging, the shortcut asks for a note. The row already exists, so you can ignore the prompt.

## Requirements

- An iPhone with Apple Intelligence turned on (the on-device model needs iOS 26 or later).
- A Notion account.

## Set up

1. Duplicate the [Notion template](https://useful-dingo-ff9.notion.site/Finance-Tracker-4357b43900aa812da967e6182237dae9). Follow the Set up list on that page to name your accounts and opening balances.
2. Create an internal integration at notion.so/profile/integrations and copy its secret. On the duplicated page, open ••• → Connections and add the integration.
3. Copy the ID of the Transactions and Accounts databases. Open each one as a full page; the ID is the 32 characters in the link before `?v=`.
4. Install the shortcut from [this iCloud link](https://www.icloud.com/shortcuts/e66a91c52740415e914f9ffb366aa900). Open it in Shortcuts and fill the first three Text actions, in order: the secret, the Transactions ID and the Accounts ID.
5. Run the shortcut once by hand, enter a test payment, and allow every permission it asks for. Check that the row appears in Notion, then delete it.
6. In Shortcuts, open Automation → New Automation → Transaction. Pick your cards, choose Run Immediately, and add Run Shortcut → the shortcut you imported, with Shortcut Input as the input.

## Checking it worked

Each run appends lines to `expense-log.txt` in iCloud Drive → Shortcuts.

| Line | Meaning |
| --- | --- |
| `start` | The shortcut ran. It shows the card, merchant and amount. |
| `logged` | The row was created. |
| `FAILED` | Notion rejected the row, or the amount couldn't be read. The line has the details. |
| `WARNING` | The Accounts query returned nothing, or the category wasn't recognised. |
| `start` with nothing after it | The run stopped part-way (no network, or the model was unavailable). Log that payment by hand. |

## Limits

- Only Apple Pay payments trigger it. Log transfers, income and loans in Notion with the database templates.
- Amounts are logged as positive numbers in one currency; refunds go in by hand as Income.
- The category list in the shortcut matches the template's Expense categories. If you rename categories in Notion, change the list in the shortcut's model prompt and allow-list (or in `log_expense.cherri` before building).
- Once imported, your copy of the shortcut holds your Notion secret. Don't share that copy.

## Build from source

The shortcut is written in [Cherri](https://cherrilang.org), a language that compiles to Apple Shortcuts.

```sh
brew tap electrikmilk/cherri
brew install electrikmilk/cherri/cherri
cherri log_expense.cherri
```

On macOS, `cherri` signs the output with your Apple ID, which must be signed into iCloud. A build from source asks for the secret and the two IDs when you import it.
