# Sales Log

Phone app that logs player sales to a Google Sheet: https://xeinnex.github.io/notification-test/app/

Enter player name, RAX sold for (before tax) and total rating. Each save adds a row to the sheet, with sold per rating (before tax) and made per rating (after the 10% tax) as formulas in their own columns. The tax rate is `KEEP` in both files below.

- `docs/app/index.html`: the app. The script's web app URL is stored only on the phone, never in this public repo.
- `docs/app/sheet-script.txt`: the Google Apps Script to paste into the sheet (Extensions > Apps Script) and deploy as a web app (Execute as: Me, access: Anyone). After changing it, use Deploy > Manage deployments > Edit > New version, which keeps the same URL.
- Older apps: `backup-rax-calculator` (RAX calculator and Color Tap) and `backup-hoop-edge` branches.
