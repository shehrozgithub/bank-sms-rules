# bank-sms-rules

Reading rules for the **Bank SMS Expenses** app (`shehrozgithub/bank-sms-expenses`).

Each rule describes one kind of bank SMS — which line holds the amount, shop, date, card,
account and balance, and whether it is money in or out. The app downloads these rules (only if
the user switches it on in Settings) so new bank formats work without installing a new app.

## Privacy and safety
- **Rules only.** No SMS, names, account numbers or amounts are ever stored here. The publish
  check refuses a file with long numbers in it.
- **Download only.** The app never uploads anything.
- **Signed.** Every published `rules.txt` is signed (`rules.sig`, ECDSA P-256). The app checks the
  signature with the public key built into it (`public-key.pem`) and ignores any file that isn't
  signed by this repo's key, or whose `version` is not newer than the one it has.
- **Data, not code.** Rules can only say "this line is the amount"; they can't run anything.

## Adding formats
1. In the app: Review → **Teach this format**, then Settings → Taught formats → **Share**.
   The shared text is already in this file's format, with numbers and names hidden.
2. Paste the `rule … end` blocks into `rules.txt` and raise `version` (e.g. `2026120302`).
3. Commit. The **Sign and publish rules** workflow signs the file and publishes it to the
   `rules-latest` release, where the app picks it up.

## One-time setup: signing key
Add the private key as a repository secret: **Settings → Secrets and variables → Actions →
New repository secret**, name `RULES_SIGNING_KEY`, value = the whole contents of
`rules-signing-key.pem` (including the BEGIN/END lines). Keep a safe copy of that file; it is
never stored in this repository.

## File format
```
BANK-SMS-RULES 1
version 2026120301
rule DEBIT <first line of the SMS, digits removed>
<line label><TAB><AMOUNT|SHOP|DATE|CARD|ACCOUNT|BALANCE>
end
ignore <first line of a kind of SMS that is never a transaction>
```
