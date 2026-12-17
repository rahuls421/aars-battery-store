# AARS Enterprise (`aarsenterprise.in`) — Master Changelog & Emergency Recovery Guide

> **Safety Note:** No secret API keys, Razorpay secrets, or passwords are stored in this changelog. If you upload `CHANGELOG.md` to your public GitHub repository (`rahuls421/aars-battery-store`), add `Disallow: /CHANGELOG.md` to `robots.txt` if you prefer search engines not to index it.

## Emergency Rollback & Direct Version Access

1. **GitHub Commit History (Instant Rollback to Any Old Version):**
   * Open your repo commit list: `https://github.com/rahuls421/aars-battery-store/commits/main/`
   * Click any past commit date → click **Browse files** or **View code** → download the exact old `.html` / `.js` file and re-upload it to `main`.
2. **Direct Download of This Changelog (Once Uploaded to GitHub):**
   * View page: `https://github.com/rahuls421/aars-battery-store/blob/main/CHANGELOG.md`
   * Direct Raw download: `https://raw.githubusercontent.com/rahuls421/aars-battery-store/main/CHANGELOG.md`
3. **Mandatory Local Backup Rule (Before Uploading Any New HTML):**
   * Save a dated copy on your PC/Google Drive (e.g., `index_2026-12-17.html`) before replacing files on GitHub so you can restore in 10 seconds even offline.
4. **Quick Recovery Checklist After Any Restore:**
   * **Firebase Authorized Domains:** Confirm `aarsenterprise.in` and `aars-battery-store.firebaseapp.com` are listed under *Firebase Console → Authentication → Settings → Authorized domains*.
   * **Google Sheets Sync:** Confirm all 6 tabs exist (`Customer Leads`, `Confirmed Orders`, `Price Checks`, `Live Catalogue`, `Vehicle Fitment`, `Store Settings`) and `RAZORPAY_KEY_SECRET` is set in Apps Script *Project Settings → Script Properties*.
   * **Images Folder:** Confirm `amaron-pro.jpg`, `amaron-flo.jpg`, `amaron-go.jpg`, `amaron-pro-bike.jpg`, `amaron-current.jpg`, `amaron-hiway.jpg`, `exide-mileage.jpg`, `exide-xplore.jpg`, `exide-invatubular.jpg`, `jump-start-car-battery.jpeg`, and `inverter-battery-water.webp` exist with matching lowercase names.

## Version History (Newest First)

### **v2.9 — 2026-12-17 | Full `index.html` Live Audit & Clean URL Routing Merge (Zero Placeholders)**
* **Audited (`index.html` from live GitHub upload):** Verified 100% of prior fixes from `v2.1`–`v2.6` are intact — custom AARS SVG favicon, Kolkata LocalBusiness JSON-LD, hardcoded Firebase project config (`aars-battery-store`, credentials masked here), Google Sign-In (`Option C`), Admin panel & CSV exports, Razorpay + Firestore order saving, live Google Sheets smart-merge (`3-Wheeler`/`Commercial` mapping, `SRV-INV-HEALTH` deduplication, active dropdown guard), Kia Sonet exact code `AAM-FL-550114042` (removed from `DIN45`), case-insensitive series chip deduplication, strict Amaron/Exide image isolation, split 2-Wheeler home card, GPS distance slab restore, `data-*` attribute safety, and individual-vehicle Amaron PDF fitment.
* **Updated (`index.html`):** Merged full `v2.7` clean URL routing into the **complete, zero-placeholder file**:
  * Converted logo, desktop nav, mobile nav, Hero Jump-Start button, all 4 Home category cards, Commercial strip button, and Policies "Back to Home" button to semantic `<a href="...">` links (`./`, `#car-batteries`, `#bike-batteries`, `#inverter-batteries`, `#commercial-batteries`, `#services`, `#policies`) with Ctrl/Cmd/middle-click new-tab support.
  * Auto-strips `/index.html` to `/` via `history.replaceState` (`getCleanBasePath()`).
  * Syncs URL hash, `<title>`, nav highlights, and sub-page header on navigation and category tab switches (`setCategory`), with full Browser Back/Forward (`popstate` / `hashchange`) support.
  * Populates `#pageHeaderAction` with direct links to each standalone SEO `.html` guide page (`car-batteries.html`, `bike-batteries.html`, `inverter-batteries.html`, `jump-start.html`, `policies.html`).
* **No Changes Needed:** `car-batteries.html` (`v2.8`), `bike-batteries.html`, `inverter-batteries.html`, `jump-start.html`, `policies.html`, `google_sheets_sync.js`, `sitemap.xml`, and `robots.txt` remain ready for upload.

### **v2.8 — 2026-12-17 | Full Repo Audit & `car-batteries.html` Hotfix + Changelog System**
* **Fixed (`car-batteries.html`):**
  * Repaired corrupted `<div>` nesting inside the **Amaron PRO** card (removed misplaced/duplicate `Check PRO/FLO/GO Prices` buttons and restored proper closing tags so all 4 series cards align cleanly).
  * Replaced remaining `href="index.html#car-batteries"` links on the **Amaron FLO** and **Amaron GO** buttons with clean root links (`href="./#car-batteries"`).
* **Verified Clean (No Changes Needed):**
  * `bike-batteries.html` — Zero `index.html` links, strict Amaron/Exide image isolation, PDF-verified TZ4L/TZ5L/TZ7L/TZ9R fitment guide.
  * `inverter-batteries.html` — Zero `index.html` links, clean brand-isolated fallbacks, ₹3,800–₹4,700 exchange rebates, GST & servicing link.
  * `jump-start.html` — Zero `index.html` links, ₹500 jump-start + ₹750 inverter check JSON-LD offers, distance slabs intact.
  * `policies.html` — Zero `index.html` links, cancellation/forfeiture/100% unavailability refund/re-visit fees intact.
  * `google_sheets_sync.js` — Zero ES2020 `??` / `?.` operators, all 6 tabs, HMAC-SHA256 Razorpay verification, smart-append `seed_store_data` intact.
  * `sitemap.xml` & `robots.txt` — All 6 URLs valid and pointing to `https://aarsenterprise.in/`.
* **Added (`CHANGELOG.md`):** Created persistent versioned changelog and emergency rollback guide.

### **v2.7 — Previous Update | Clean URL Routing & Section Hash Sync**
* **Changed (`index.html`, all 5 standalone `.html` pages):**
  * Auto-stripped `/index.html` to `/` via `history.replaceState` on live load (`getCleanBasePath()`).
  * Updated all logo, nav, and "Back to Home" links from `index.html` to `./`.
  * Enabled live URL hash updates (`#car-batteries`, `#bike-batteries`, `#inverter-batteries`, `#commercial-batteries`, `#services`, `#policies`), live `<title>` changes, and browser Back/Forward (`popstate` / `hashchange`) support.
  * Added direct section-banner links from interactive views to their standalone SEO `.html` guide pages.

### **v2.6 — Previous Audit | 7-Point Stability, Order Sync & 2W Fitment Audit**
* **Fixed (`index.html`):**
  * Ensured verified Razorpay orders also save to Firestore `orders` (restoring *My Profile → My Orders* and *Admin → Download Orders CSV*).
  * Unstacked remaining grouped models in `VEHICLE_FITMENT_LIST`.
  * Mapped Google Sheet `"3-Wheeler"` / `"Commercial"` categories and `"BLACK (Old)"` series so they never get hidden.
  * Fixed checkout GPS distance slab UI/fee reset mismatch.
  * Upgraded Home page 2-Wheeler card to side-by-side **Amaron Pro Rider + Exide Xplore** split with strict brand-only fallbacks.
  * Switched series chips & image fallbacks to `data-*` attributes to prevent apostrophe breakage; prevented live Sheet reload from clearing an active brand selection.
* **Fixed (`bike-batteries.html`):**
  * Corrected Quick Fitment Guide to match the official 9-page Amaron Application Chart PDF (`TZ5L` for Hornet 160 / Unicorn BS6; `TZ9R` for Apache RTR BS6 & RR 310; `TZ7L` for Apache BS4).

### **v2.5 — Image Brand Isolation Fix**
* **Fixed (`index.html`, `bike-batteries.html`):**
  * Removed cross-brand fallback (`images/exide-xplore.jpg` no longer triggers on missing Amaron 2-wheeler photos, and vice versa).
  * Added multi-filename/extension fallback probing (`amaron-pro-bike`, `amaron-pro-rider`, `amaron-bike`, `amaron-2w` across `.jpg/.jpeg/.png/.webp`) with brand-colored text badge fallback.

### **v2.4 — Pre-Launch Code Audit & Apps Script Compatibility**
* **Fixed (`google_sheets_sync.js`):**
  * Replaced ES2020 `??` operators inside `parseNum` with standard JavaScript checks.
  * Upgraded `seed_store_data` to smart-append missing part codes & fitment rows without overwriting custom edited prices.
* **Fixed (`index.html`):**
  * Commercial/3W filter alignment and `"3-Wheeler"` auto-routing.
  * Deduplicated Inverter Servicing (`SRV-INV-HEALTH` ₹750).

### **v2.3 — Firebase Google Sign-In Restoration**
* **Fixed (`index.html`):**
  * Restored full Option C Google Sign-In (`signInWithPopup`), one-time mobile/vehicle profile completion, My Profile & Order History modal, and Owner Admin CSV downloads.
  * Hardcoded project config for `aars-battery-store` (credentials masked here for safety) and removed the yellow Firebase setup helper box.
* **Restored:** Missing core runtime blocks (`BUSINESS`, `CATEGORY_RULES`, `DISTANCE_FEES`, `SERIES_IMAGES`, `CATALOGUE`, `VEHICLE_FITMENT_LIST`, `seedCatalogueToGoogleSheet`).

### **v2.2 — Official 9-Page Amaron Application Chart PDF Rebuild**
* **Added (`amaron_application_chart_individual.csv`):** Rebuilt full dataset directly from the official 9-page `Amaron Application Chart.pdf` covering 4-Wheelers, 2-Wheelers, 3-Wheelers, Commercial LCV/HCVs, and Tractors.
* **Updated (`google_sheets_sync.js`):** Added live **`Vehicle Fitment`** tab (`get_store_data` + `seed_store_data`) so vehicle fitment is 100% editable inside Google Sheets.

### **v2.1 — Kia Sonet Exact Part Code & Series Chip Deduplication**
* **Fixed (`index.html`):**
  * Added exact official part code **`AAM-FL-550114042`** (DIN50L, 50Ah) for **Kia Sonet** and removed it from `DIN45` results.
  * Merged duplicate case-sensitive series chips (e.g., `Mileage` / `MILEAGE`).

### **v2.0 — Technical SEO Launch & Google Search Console**
* **Verified Live:** `robots.txt` and `sitemap.xml` (all 6 URLs discovered in Google Search Console on Dec 12, 2026).
* **Added Supporting Guides:** `seo_launch_checklist.md`, `gbp_ai_automation_guide.md`, `make_vs_gemini_explained.md`, `fix_zero_clicks_action_plan.md`, `jump_starter_buying_guide.md`.

## Remaining Minor Items to Keep on Radar (Non-Breaking)
* **`amaron_application_chart_individual.csv`:** A few rows still combine multiple models that share the *exact same battery* (e.g., `Bolero / Scorpio / Xylo / Thar / Camper (Diesel)`). If you want every single model name on its own separate Excel row for dropdown purity, let me know and I will split them cleanly.
* **Live Google Sheet Check:** If you previously seeded old grouped rows into the `Vehicle Fitment` tab, clear rows 2+ once before clicking **📊 Admin → ☁️ Sync Prices, Fitment & Settings to Google Sheet** so your sheet updates cleanly.