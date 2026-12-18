# The Church in Colorado Springs

A lightweight, static website for **The Church in Colorado Springs**, designed for GitHub Pages hosting with live announcements, weekly readings, and upcoming meetings powered directly by Google Sheets.

## Live Site

- **GitHub Pages:** `https://esakcodeprojects-hue.github.io/church-in-cos-web/`

## Features

- **4-Tab Editorial Layout:** Clean navigation across **Home**, **Statement of Faith**, **Our Beliefs**, and **Contact** (with URL hash support like `#statement-of-faith`, `#beliefs`, `#contact`).
- **Live Google Sheets Integration:** Announcements, *Currently Reading*, and Upcoming Events load live from a shared Google Sheet—no code changes or redeploys needed for weekly updates.
- **Automatic Next-Date Calculation:** Enter a day of the week (e.g., `Friday`, `Sunday`, `Wednesday`) to automatically display the next upcoming date, or enter a specific date (e.g., `12/30/2026`) for special events.
- **One-Click Calendar Invites:** Each upcoming meeting includes an `+ Add to Calendar` button that downloads a `.ics` file.
- **Inline Expandable KJV Verses:** All Scripture citations in the Statement of Faith (and `2 Cor. 4:7`) expand inline to display the full KJV verse text without leaving the page.
- **Mobile Responsive:** Verified across desktop and mobile viewports with zero external frameworks or build steps.

## Updating Content (Google Sheets)

All dynamic content is managed in the shared Google Sheet:

- **Announcements (`Anouncements Title` / `Text`):** Add one or more rows to display an announcement strip below the hero. Clear all announcement rows to hide the strip automatically.
- **Currently Reading (`Title` / `Week/Chapter` under `Currently Reading`):** Displayed in the Upcoming Meetings sidebar.
- **Upcoming Events (`Events Type`, `Description`, `Date/Day of Week`, `Time (military)`, `Address`):**
  - **Date/Day of Week:** Supports recurring days (`Sunday`, `Wednesday`, `Friday`) or specific dates (`12/30/2026`). Past one-off dates are automatically hidden.
  - **Time (military):** Supports 24-hour military times (`1000` → `10:00 AM`, `1900` → `7:00 PM`, `400` → `4:00 AM`) as well as `7:00 PM` / `19:00`.
  - **Address:** Street addresses (e.g., `5550 Tech Center Dr`) automatically link to Google Maps.

## Project Structure

```text
.
├── index.html                        # Complete static site (HTML, CSS, JS)
├── .nojekyll                         # Disables Jekyll processing on GitHub Pages
└── assets/
    └── images/
        ├── hero-pikes-peak.jpg       # Pikes Peak sunrise hero
        ├── earthen-vessel.jpg        # Earthen vessel & Bible still life
        ├── scripture-light.jpg       # Ponderosa pine morning light
        └── fellowship-table.jpg      # Sunlit fellowship table
```

## Running Locally

```bash
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080).

## Deploying on GitHub Pages

1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select **Branch:** `main` and folder **`/ (root)`**, then click **Save**.
