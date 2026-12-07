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
version 2026120701

# Line rule: for "Label: value" messages, chosen by the first line (digits removed)
rule DEBIT <first line of the SMS>
<line label><TAB><AMOUNT|SHOP|DATE|CARD|ACCOUNT|BALANCE|FEES|SERVICE|REFERENCE|COUNTRY>
end

# Sentence rule: placeholders {amount} {currency} {shop} {date} {card} {account}
# {balance} {balcur} {country} {ref} {service};  * = any text;  [ ... ] = optional
pattern DEBIT Card ({card}) [from ({account})] was used at {shop} for {currency} {amount} on {date}

# Not transactions: messages containing the text
otp <text>
declined <text>
notice <text>
ignore <first line of a kind of SMS that is never a transaction>
```
Order the app uses: formats taught on the phone → line rules → patterns (top to bottom) →
the app's built-in readers. Unknown lines are skipped, so older app versions still use the rest.

**Keep the app's copy in step:** the app ships a copy of this file
(`bank-sms-expenses/app/src/main/assets/rules.txt`) and uses whichever version is higher.
