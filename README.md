# MoneyWise — Pocket Money & Savings Tracker

A responsive, browser-based student finance tracker. It stores transactions and savings goals locally in the browser; no account, backend, or API key is required.

## Features
- Add income and expense records with validation.
- Persistent transaction history using `localStorage`.
- Edit and delete records; dashboard updates immediately.
- Search by note/category and filter by category/date range.
- Dashboard totals, category spending chart, savings goal and progress bar.
- Smart alerts: daily savings amount for a dated goal and highest spending-category share.
- Responsive layout for phones and laptops.

## Run locally
Open `index.html` in a modern browser. For the best experience, use a local static server or deploy the folder as a static website.

## Publish with GitHub Pages
1. Create a **public** GitHub repository.
2. Upload `index.html` and this `README.md` to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish and open the URL shown on the Pages settings screen.
6. Test the published URL in a private/incognito window and on a phone.

## Tools and technologies used
- OpenAI ChatGPT (AI-assisted planning and code generation)
- HTML5
- CSS3
- Vanilla JavaScript
- Browser `localStorage` (data persistence)
- No external libraries, frameworks, APIs, or backend services

## Demo data
The app starts empty. Use fictional/sample entries only for judging or screenshots. Data is stored in the current browser on the current device and does not sync between devices.

## Notes
- This is an educational demo, not a bank account or financial advice tool.
- Transactions dated in the future are rejected.
- Savings progress is calculated from net recorded balance (income minus expenses).
