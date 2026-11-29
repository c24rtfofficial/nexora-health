# NEXORA Health

A responsive personal wellness tracker built with **HTML, CSS and vanilla JavaScript**.

## Features
- Dashboard with daily calories, water, exercise and sleep summaries
- Food & calorie tracker with a small built-in food reference list and manual kcal entry
- Water intake tracker with quick-add buttons and custom amounts
- Exercise duration log
- Sleep duration calculator (supports crossing midnight)
- Editable daily routine list
- Weight history and BMI calculator
- 7-day and current-month summaries
- JSON data export
- Browser `localStorage` persistence
- Responsive layout for mobile and desktop

## Run locally
Open `index.html` in a modern browser. No build step or dependencies are required. Google Fonts are loaded from Google Fonts when internet is available; system fonts are used as fallback.

## Publish with GitHub Pages
1. Create a new GitHub repository, for example `nexora-health`.
2. Upload `index.html`, `style.css`, `app.js`, and this `README.md` to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then click **Save**.
6. Wait for GitHub Pages to publish. Your site URL will look like `https://YOUR-USERNAME.github.io/nexora-health/`.

## Important data notes
- Entries are stored in the browser on the device where the site is used. They do not automatically sync between devices or browsers.
- Clearing browser site data may delete locally stored entries. Use **Export my data** regularly to download a JSON backup.
- This is a wellness tracking tool, not a medical device or substitute for professional medical advice.
- Food calorie estimates are approximate. For foods not in the built-in list, enter the kcal value from a reliable nutrition label or source.
- BMI is a screening measure and is not a diagnosis.
NEXORA Health - Website Deployment
