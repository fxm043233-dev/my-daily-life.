# FXM LIFE COMMAND

A premium, responsive personal life-management workspace for Deen, FXM Digital Services, trading development and personal discipline.

## Included files

- `index.html` — application structure and all modules
- `style.css` — responsive premium design with Midnight Royale, Sapphire Atelier and Emerald Noir themes
- `script.js` — application logic, local persistence, forms, calculations, charts and backup/restore

## Run locally

1. Download and extract the ZIP.
2. Open the extracted `FXM_LIFE_COMMAND` folder.
3. Double-click `index.html` to open it in a modern browser.

No installation, account, backend, API key or subscription is required. The app stores records in the browser's LocalStorage.

## GitHub Pages deployment

1. Create a GitHub repository.
2. Upload the four project files to the repository root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. Open the published Pages URL.

## Data and privacy

- Records remain in the browser profile on the device where they were entered.
- Use **Settings & Backup → Export full backup** to download a JSON backup.
- Use **Import backup** to restore a previously exported file. Import replaces the current workspace.
- Clearing browser site data can remove locally stored records. Keep backups in a safe location.
- There is no login or server-side data storage.

## Modules

- Overview dashboard with daily and weekly progress
- Islamic routine checklist, editable prayer times and du'a tracker
- FXM CEO prospect tracker, client CRM, projects, financial ledger and monthly goal
- Trading SMC learning tracker, backtesting, trade journal, R:R / win-rate analytics, prop accounts and payouts
- Daily tasks, categories, completion history and reset
- Personal journal with editable searchable entries
- Productivity, finance and trading analytics
- Profile, three persistent luxury themes, export, import and reset settings

## Notes

- Prayer times are editable manual values. Verify actual daily prayer times with a trusted local mosque or timetable.
- Charts are rendered with the browser Canvas API and require no charting library.
- Google Fonts are optional; system fallbacks are provided.
