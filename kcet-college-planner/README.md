# KCET College Planner

A static KCET counselling tool built on KEA's 2026 provisional allotment cutoffs (242 colleges, 1,668 college-branch options).

- **Rank estimator**: KCET marks + board PCM to an expected rank range
- **College Planner**: every seat you qualify for, marked Safe / Likely / Borderline / Reach
- **Top colleges**: all colleges ranked by 2026 GM closing rank
- **Round guidance**: which of KEA's four choices to pick after each allotment

## Folders

| Path | What |
|---|---|
| `web/` | The website: `index.html` + data JSON. Host on Netlify, Vercel, GitHub Pages or Cloudflare Pages. |
| `KCET College Planner.html` | Single-file version with the data built in. Double-click to open. |
| `android/` | Android Studio project (WebView app). Open it and use Build > Build APK(s). |

## Run the website locally

```
cd web
jwebserver -p 8000        # or: npx serve -l 8000   or: python -m http.server 8000
```

## Settings

At the top of the script in `web/index.html` (`CONFIG`):

- `PAYMENTS: false` - set to `true` to turn on the Rs 99 paywall, Unlock tab and counsellor section
- `UPI_ID`, `UPI_NAME`, `WHATSAPP`, `FREE_SEATS`, `FREE_COLLEGES`

The login list with plain passwords (`KCET logins.csv`) is intentionally **not** in this repo.
