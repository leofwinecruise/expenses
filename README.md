# expenses
Expense-Tracker-App
EXPENSE TRACKER – standalone app (no Claude / internet account needed)

FILES
  index.html            the whole app
  manifest.webmanifest  makes it installable on a phone
  sw.js                 lets it work offline
  icon-192.png, icon-512.png, apple-touch-icon.png   app icons

TRY IT ON A COMPUTER
  Open index.html in Chrome/Edge/Safari. It works right away, but
  "Install"/offline only work when the files are served over HTTPS
  (or http://localhost).

INSTALL ON A PHONE
  1. Put all the files in one folder on any static host over HTTPS
     (GitHub Pages, Netlify, Cloudflare Pages, your own server).
  2. Open the web address on your phone.
  3. iPhone (Safari): Share > Add to Home Screen.
     Android (Chrome): menu > Install app / Add to Home screen.

YOUR DATA
  Stored only on the phone (browser storage). Nothing is uploaded.
  Use Settings > "Save backup file" regularly, and "Restore from backup"
  to move to a new phone or recover data. Using the home-screen icon
  (instead of a browser tab) keeps iPhone from clearing old data.
  Settings > "Export CSV" opens in Excel or Google Sheets.

EDIT
  Starting categories, budgets and income are in index.html (search "DEF=").
  Or just change them inside the app under Settings.
