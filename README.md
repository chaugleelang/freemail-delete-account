## What is in here

`index.html` is the public account and data deletion page for Freemail, the page linked from the Freemail listing on Google Play.

It documents, in one place:

- How to delete a whole Freemail account in Settings, in the app or in webmail
- How to delete some data (mail, contacts, tasks, notes) without deleting the account
- How to request deletion if you cannot sign in
- What is deleted, what is kept, and for how long (backups up to 14 days, security and audit records up to 90 days)

## Use in Google Play Console

Paste the live URL of this page in both places that ask for it:

- Play Console > Data safety > Delete data URL
- Play Console > App content > Account deletion URL

## Scope

This repo holds only this one static page. It has no scripts, no trackers and no Freemail service code. The Freemail service itself is not in this repo.

Deletion itself already works inside Freemail: Settings > Delete account, confirmed with your password, your typed email address, and a two-factor code if you use one.
