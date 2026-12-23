# SHG SmartSakhi

Offline-first SHG records, double-entry accounting and smart tools for DAY-NRLM groups.
Developed by Anil Sharma, Former General Manager, Central Bank of India.

## Files (all in ONE folder, no sub-folders)
index.html, styles.css, app1.js, app2.js, app3.js, manifest.webmanifest, sw.js, icon-192.png, icon-512.png

## Deploy on GitHub Pages
1. Upload all ten files to the repository's main folder (replace the old ones).
2. Settings > Pages > Deploy from branch `main`, folder `/ (root)`.
3. Open the Pages link. On a phone choose "Add to Home Screen" to install it as an app.
4. When you change any file, edit `CACHE='smartsakhi-v1'` in sw.js (for example to v2) so phones fetch the new files.

Single-file option: `SHG-Records-Accounting-Suite.html` works alone (no install/offline cache), rename to index.html.

## Your data
Stored in this browser's localStorage (key `shg_suite_db_v1`). Old backups still restore: new fields are added on load.
Always take a backup (Backup menu) before replacing files.

## Testing checklist
- Open Dashboard: health score, reminders and warnings show.
- SmartSakhi menu: Health & Early Warnings, Bank Loan Readiness, Member Financial Passport, Notifications, Literacy Academy.
- Smart Tools: Loan Health, WhatsApp Passbook, Speak the Meeting, Bank-Ready Package, Evidence Register, Compare Groups, Year in Review, Practice Mode.
- Daily Entries Upload with the template; Trial Balance stays balanced; Data Quality has no red items.
- Switch EN / Hindi / Punjabi; Easy Mode on and off.
- Turn off network: the installed app still opens (needs the first online visit).
- Practice Mode: nothing is saved; leaving restores real books.

## Honest limits
- No server: no real login or multi-user roles, no sync between phones, no cloud AI, no background alerts when the app is closed.
- Scores (group health, loan readiness) are app-calculated indicators from your own books. They are not official grades or bank scores.
- No LokOS, bank, UPI, Aadhaar or credit-bureau connection exists. The LokOS CSV export is unchanged.
- Hindi and Punjabi wording should be reviewed by native speakers.
