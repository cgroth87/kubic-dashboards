# kubic-dashboards
Kubic Transport Interstate &amp; Linehaul Dashboards

## Tools

- `kubic-fuel-levy.html` — fuel levy generator (data in `fuel-levy-data.json`, encrypted).
- `kubic-load-sheets.html` — carrier load order and proof of delivery generator. It has its own logins, separate from every other Kubic tool. Its logins, address book and history live encrypted in `load-sheets-data.json`, which the tool creates on first-time setup. PDFs are built in the browser with `vendor/pdf-lib.min.js`. Load restraint guides attached to a site are stored as separate encrypted files in `load-sheets-guides/`, also created by the tool.
- `kubic-rate-portal.html` — master rate portal (customer rate cards, lane finder, lane comparison). Own logins; master can edit, viewers are read-only. All rates live encrypted in `rate-portal-data.json`, which the portal creates on first-time setup. The page itself holds no rates.
