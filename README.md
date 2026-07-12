# Ledger web app

This repository contains only the compiled static Ledger application used by
GitHub Pages. The Flutter source remains in a separate private repository.

No accounts, transactions, balances, recurring items, backups, or databases
are included. Personal finance data stays in the browser storage of the device
where Ledger is used.

The production bundle is built with its service worker disabled and includes
`noindex` metadata. Fonts and rendering assets are bundled locally so the app
does not depend on Google or another runtime CDN. Do not add backup or database
files to this repository.
