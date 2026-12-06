# MoneyWise — Pocket Money & Savings Tracker

MoneyWise is a responsive, browser-based personal finance tracker built for students to record pocket money received and daily expenses, visualize category-wise spending, and track progress toward a dated savings goal—with zero login or backend required.

## Live Demo
- **Live App:** https://tarunshankarkm2010-sys.github.io/moneywise-tracker/index.html

## Key Features
- **F1 — Add Entry with Validation:** Log transactions with date, Money In/Out, category, positive rupee amount (`₹`), and optional notes. Rejects blank fields, zero/negative amounts, invalid calendar dates, and future dates.
- **F2 — Persistent Saved History:** Displays all entries newest-first and stores data locally in the browser using `localStorage` across page refreshes.
- **F3 — Edit & Delete Entries:** Modify or delete any transaction with instant updates across totals, charts, goal progress, and alerts.
- **F4 — Search & Filter:** Filter records by category and custom date range (`From` / `To`), or search by keyword.
- **F5 — Savings Goal & Dashboard:** Displays Total Received, Total Spent, Current Balance, an interactive category donut chart, and a goal progress bar.
- **F6 — Dynamic Smart Alerts:** Calculates daily savings needed to hit a target date, top spending category share percentage, and 7-day weekly spending.
- **Extras:** Customizable local student profile menu, animated background financial trend lines, and an in-app Information & Saving Tips guide.

## Screenshots
![Dashboard](Capture.JPG)
![Dashboard](Capture1.JPG)
![Dashboard](Capture2.JPG)
![Dashboard](Capture3.JPG)
![Dashboard](Capture4.JPG)
![Dashboard](Capture5.JPG)
![Dashboard](Capture6.JPG)
![Dashboard](Capture7.JPG)
![Dashboard](Capture8.JPG)
### Desktop Dashboard & Smart Alerts
![Dashboard](Capture.JPG)

### Mobile Responsive View
![Mobile View](<img width="738" height="1600" alt="capturemobile" src="https://github.com/user-attachments/assets/550e2b81-88d5-473c-9173-56951cb81492" />
)

## Tools, Libraries & AI Used
- **Languages & Web Standards:** HTML5, CSS3, Vanilla JavaScript (ES6+), HTML5 Canvas API, Browser `localStorage` API (no external third-party JS/CSS libraries used).
- **AI Tools Used:** Gemini (assisted with code generation, responsive layout structuring, and documentation).
- **Hosting:** GitHub & GitHub Pages.
