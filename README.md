<p align="center"><img src="assets/icon.svg" width="128" alt="TFO Production icon"></p>

<h1 align="center">TFO Production</h1>

<p align="center">A single-file web app to track TFO (two-for-one twister) machines: running sheet, ON/OFF history, expected-OFF report and production weight per TPM.<br>No install, no server, works offline.</p>

## Features

- **Running TFO Sheet** – today is always the first row, previous days by scrolling. Shows **ON** while a TFO runs and **OFF** while it is stopped. Click any cell (today or a past day) to turn a TFO ON or OFF with a date and time. Pick any month, including next month in advance.
- **Running TFO List** – ON/OFF per TFO with date and time, quality, denier, TPM and packing/weight. Values default to the TFO's previous run. Expected OFF date and time is calculated from packing, denier and TPM.
- **Reports** – expected-OFF report (with date/time filter), ON/OFF report in sheet layout (month or start–end date), and running TFO report by start and end date. CSV download and print on each.
- **Weight report** – kg per TFO, per TPM and for all TFOs, for a whole month or a start–end date.
- **Calculation** – the production sheet formulas (per spindle, per TFO, efficiency, hours, 28-day production, job value) with editable inputs.

## Use it

Open `index.html` in any modern browser. That is all.

Data is stored in your browser (`localStorage`). Use **Backup (download)** and **Restore** at the top to move data between computers or keep a copy.

### Host it on GitHub Pages

1. Push this repository to GitHub.
2. Open **Settings → Pages** and set **Source** to **GitHub Actions**.
3. The included workflow publishes the site on every push to `main`. On a phone you can then use *Add to Home Screen*.

## Automatic backup

Click **Backup settings** (top right). Every change is saved a few seconds later to:

- **A folder on your computer** – choose it once; it is remembered. Writes `tfo-backup-latest.json` plus one `tfo-backup-YYYY-MM-DD.json` per day. Needs Chrome or Edge. After the browser is restarted it may ask for permission again: click the green/red *Local* status at the top, or choose "Allow on every visit" in the browser prompt.
- **Google Drive** – enter your Google OAuth Client ID once and press *Connect*. Saves `tfo-production-backup.json` in My Drive (the `drive.file` scope, so the app only sees its own file). Needs the app to be opened from a web address such as GitHub Pages or `http://localhost`; Google sign-in does not work from a double-clicked file. If Google needs you to sign in again (about once an hour a token expires), click the *Drive* status to reconnect.

Tip: choosing a folder inside **Google Drive for desktop** as the local folder also puts the backup in Drive with no Google setup at all.

Both places can be restored from the same dialog.

## Formulas

```
Production per spindle (g/day) = RPM × 2 × minutes/day × denier / (TPM × 9000)
Production per TFO (kg/day)    = per spindle × spindles / 1000
Production (kg/day)            = per TFO × efficiency / 100
Hours to doff                  = packing (g) / per spindle (g/day) × 24
Expected OFF                   = ON date & time + hours
```

Efficiency is not applied to hours by default (as in the original sheet); there is a checkbox on the Calculation tab to include it.

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | The whole app (HTML, CSS, JS) |
| `assets/` | Icon (SVG and PNG sizes) and social preview image |
| `manifest.webmanifest` | Lets phones install it as an app |
| `.github/workflows/pages.yml` | Optional GitHub Pages deploy |

For the repository's social image, upload `assets/social-preview.png` under **Settings → General → Social preview**.

## License

MIT – see [LICENSE](LICENSE).
