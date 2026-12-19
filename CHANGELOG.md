# Changelog

All notable changes to Grade Calculator. Newest first. Versions follow `manifest.json`.

## 1.2.0 - 2026-12-19

Five new features, plus ten languages.

### Added

- **Ten languages.** English, Español, Français, Deutsch, Português (Brasil), Italiano, Русский, 简体中文, 日本語 and 한국어.
  - The default is **Automatic**: it follows the browser's language (its interface language first, then its preferred-language list). A regional variant uses its base language, and an unsupported language falls back to English.
  - A new **Language** menu at the top of Settings lets you pick one yourself. The choice is saved and applies instantly.
  - The export image labels, dates and untitled-row names are translated as well. Numbers keep a dot as the decimal separator in every language, and typing a comma still works.
  - The extension name, description and toolbar tooltip are translated too, so the browser's extension page and the stores show them in your language. The name stays "Grade Calculator".
  - The translations were written without a native-speaker review. Corrections are welcome.
- **Target grade: "What do I need on the final?"** A collapsible card under the result.
  - Enter a goal (a percentage or a letter) and, optionally, the weight still to come. It tells you the minimum percentage you need on the remaining work.
  - If you leave the weight blank, it uses whatever is left of 100%.
  - It says so when your goal is already secured, and flags it (without blocking anything) when it would take more than 100%.
  - The goal and weight are saved with your draft.
- **Points mode.** Type a grade as points, like `18/20`, and it counts as 90%. Extra credit (`22/20`) works, and a total of zero is flagged on the row. Points show an `≈90%` hint next to the box, the same as letter grades. The export keeps the points as you typed them.
- **Scale presets.** A menu above the letter scale with US (with +/-), US (no A+), US letters only (A-F), UK degree classes and Pass/Fail. The menu switches to **Custom** when you edit the scale by hand. Choosing a preset over a custom scale asks before replacing it.
- **Keyboard shortcut.** Open and close the calculator with **Alt+G** (Option+G on Mac) from any page.
  - Settings has an on/off switch and shows the key currently assigned. When the switch is off, the shortcut does nothing, but the toolbar button still works.
  - Chrome and Edge do not let an extension change its own shortcut, so **Change shortcut** opens the browser's shortcuts page (`chrome://extensions/shortcuts`, or `edge://` in Edge), where you can set any key you like.
  - The browser keeps the key reserved while the switch is off, so clear it on that page too if you want it back for other things.
- **Backup and restore.** Settings has **Save backup**, which downloads your settings and saved calculations as a `.json` file, and **Restore backup**, which reads one back (after asking first). A backup is checked and cleaned up on load: unknown files are refused, and entries older than the backup's own retention window are dropped. Restoring is not available in the toolbar dropdown, because the browser closes the dropdown when a file picker opens.

### Changed

- The About tab mentions points, and has a "Project page" card that points to the GitHub page, where the change log and privacy policy are published (translated; a plain "View on GitHub" link that opens in a new tab).
- The browser's shortcuts page lists the command as "Open or close the calculator" (translated).
- Settings sections are reordered: Language, Keyboard shortcut, Offset, Letter scale, History, Backup.

### Notes for developers

- Still Manifest V3 with the same three permissions (`activeTab`, `scripting`, `storage`), no host permissions and no network requests. The shortcut is a manifest `commands` entry, which needs no extra permission.
- New grade math (`targetNeeded`, `SCALE_PRESETS`, `matchPreset`, points parsing) is in `src/grade.js` and unit tested. Backup helpers are in `src/storage.js`. UI text lives in `src/locales/`, read through `src/i18n.js`.
- The validator now resolves `__MSG_x__` strings against `_locales/` and checks every locale folder.

## 1.1.0

### Changed

- **Pages where the panel cannot be injected** (the New Tab page, `chrome://` and `edge://` pages, the Web Store, the PDF viewer, `file://` without access) now open the calculator as a **dropdown under the toolbar icon**, instead of a separate window. The window remains as a fallback if the browser refuses to open the dropdown.
- **Toolbar icon not pinned:** the first click now focuses the page and retries, so the dropdown opens reliably when the icon lives in the Extensions (puzzle) menu.

- The dropdown is sized to the panel from inside the page (it measures the panel and resizes to fit; it never uses viewport units, which would feed back into the size).

## 1.0.0

First complete version. Chrome and Edge, Manifest V3, vanilla JavaScript with no dependencies.

### Calculator

- Click the toolbar icon to open a panel on top of the current tab. Esc or a second click closes it.
- Rows with three columns: **Assignment / Test / Exam**, **Grade** and **Weight**. Add Item adds a row and each row has a delete button. The panel starts with a few empty rows.
- Grades can be a percentage or a letter (`B+`, case and spacing do not matter). Unknown letters are flagged on the row, and extra credit over 100 is allowed.
- The total grade and its letter grade update live as you type, with no Calculate button. The average is `sum(grade x weight) / sum(weight)` over rows that have both a valid grade and a weight, so blank rows are ignored, not counted as 0.
- Weights do not need to add up to 100. The result uses the weights you entered and shows a subtle hint ("weights total 85%"). It is never blocked.
- Results show one decimal, rounded half up. The reference example is exactly 60.35, and it shows `60.4 (D-)`. The letter comes from the unrounded average.
- **Save** stores a calculation in History, with an optional name. An unnamed save is labeled by its timestamp. A duplicate name asks whether to replace the old one, keep both (`Name (1)`, `Name (2)`, ...) or cancel. Unsaved work is autosaved as a draft.
- **Export** downloads the calculation as a clean table image, **PNG** (default) or **JPG**, drawn on a canvas at 2x with no library.

### History

- Saved calculations, newest first. Reopen one to load it into the Calculator, export it, or delete it.
- Entries older than the retention window (default 6 months) are deleted automatically when the panel opens.

### Settings

- **Letter grade scale**: edit each letter's minimum percentage, with reset to defaults.
- **Offset (curve)**: shifts every threshold by N points. A threshold you edit directly stops following the offset.
- **Letter to percent conversion**: a typed letter counts as the midpoint of its band, unless you set your own value for that letter.
- **History retention**: keep for N days, weeks, months or years (1 to 999). A shorter window that would delete entries asks first. **Clear history** wipes everything at once.

### Look and feel

- Dark by default, with a soft pastel **light theme** and a light/dark switch in the header. Both are remembered.
- A header size control (`-` / `+`; 60% to 115%, default 85%) scales the panel and is remembered.
- Tab and PNG/JPG selectors use a "stretchy slide": the leading edge moves first and the tail follows. It respects reduced motion.
- Keyboard friendly, with real labels and visible focus.
- A small "Made By" credit at the bottom of every tab.
- **About** tab: what the extension is, who made it, and a gentle "Keep it free and ad-free" banner with a plain link to Buy Me a Coffee. It is a link, not their embedded script, which Manifest V3 forbids.

### Under the hood

- The panel lives in a closed Shadow DOM, so page styles cannot affect it and it cannot affect the page. It never reads or changes the page's content.
- Permissions: `activeTab`, `scripting` and `storage` only, with no host permissions. All data stays on the device in `chrome.storage.local`, with debounced writes. No network requests, analytics or remote code.
- Grade math lives in one pure, unit-tested module (`src/grade.js`).
- Chrome Web Store preparation: validator (`npm run validate`), packager (`npm run package`), listing text, privacy policy and screenshots under `store/`.
