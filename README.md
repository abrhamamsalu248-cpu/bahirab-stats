# Bahirab Stats

**Statistical & Econometric Workstation for Android** — independent, offline-first, Stata-compatible analysis built natively in Kotlin by **Abraham Amsalu Goshu (Bahirab / ባህርአብ)**.

- **Official Website & Live Docs:** https://bahirabstats.software/
- **Full Command & Help Reference (408 Sheets):** https://bahirabstats.software/commands.html
- **Structured Help JSON:** https://bahirabstats.software/help_docs.json
- **Token Audit JSON (770 Tokens):** https://bahirabstats.software/commands_audit.json
- **LLM Summary (`llms.txt`):** https://bahirabstats.software/llms.txt
- **Latest APK Download:** https://github.com/abrhamamsalu248-cpu/bahirab-stats/releases/latest/download/Bahirab.Stats.apk
- **Word (`.docx`) Export & Options:** https://bahirabstats.software/#docx-export
- **Sample Word Showcase (`.docx`, 92 outputs / 22 graphs):** https://bahirabstats.software/samples/Bahirab_Stats_Sample_Econometric_Visual.docx

## Verified Build & Architecture (v1.0.0, updated 2026-12-29)

| Property | Value |
| --- | --- |
| **Package ID** | `com.bahirab.stats` |
| **Platform** | Android 5.0+ (`minSdk 21`, `targetSdk 34`) |
| **Source Codebase** | 18 Kotlin files (73,068 lines) |
| **Dependencies** | 6 Gradle dependencies (`AndroidX Core/AppCompat`, `Material`, `junrar`, `xz`, `commons-compress`) |
| **Ads & Third-Party Trackers** | None (local-first computation; no Python, R, or Termux required) |
| **APK SHA-256 (Published Release)** | `327aef8240d3bf08268b14266bbfba49a71e945cf9979b8946c43c5399e72ad4` |
| **Distribution Status** | Direct signed APK release on GitHub Releases (Google Play Store release coming soon) |

## 770-Token Engine Breakdown (2026-12-27 Audit Baseline)

| Category | Count |
| --- | ---: |
| Core commands & routines | 310 |
| Abbreviations & aliases | 144 |
| Math, date, string & stat functions | 128 |
| Graph colors, line patterns & sizes | 64 |
| Subcommands, options & keywords | 119 |
| Built-in sample datasets (`addis_retail`, `credit_default`, `eth_macro`, `eth_wages`, `firm_panel`) | 5 |
| **Total Unique Tokens** | **770** |

Includes **386 merged in-app help sheets** (`341` command/topic + `43` `r(...)` return codes + `2` guide pages; **408 published web sheets** incl. combined aliases & search pages), plus built-in estimators that run offline without `ssc install`: `reghdfe`, `ivreghdfe`, `xtabond2`, `csdid`, `did_imputation`, `eventdd`, `rdrobust`, `synth`, `esttab`, `outreg2`, and `coefplot`.

## Benchmark & Side-by-Side Verification

Output is documented as verified to 7 significant digits against the **NIST Longley (1967)** macroeconomic benchmark (`regress`, `estat vif`, `estat dwatson`, `estat bgodfrey, lags(1/2)`). See https://bahirabstats.software/#comparison.

## File Formats: Open vs. Save / Export

- **Native Import / Open:** `.dta`, `.xlsx`, `.xls`, `.ods`, `.csv`, `.tsv`, `.txt`, `.sav`/`.zsav`, `.json`/`.jsonl`/`.ndjson`, `.xml`, `.do`, and archives `.zip`, `.rar`, `.7z`, `.tar`, `.gz`, `.bz2`, `.xz`.
- **Native Save / Export:** `.dta` (118 & 114/`saveold`), `.xlsx` (`export excel`), `.csv`, `.tsv`, formatted `esttab`/`outreg2` tables (`.tex`, `.rtf`/`.doc`, `.html`, `.csv`, `.tsv`, `.txt`), `.png`, `.pdf`, `.gph`, editable Word (`.docx`, A4 default, 1.0" PC-default margins, 7 command colors, 4 boldness modes, Dashed/Solid rules, long-command wrap & up to 50 paired graphs), Results `.txt`, `.log`/`.smcl`, and `.do`.
- **Not Yet Native:** `.sas7bdat`, `.xpt`, `.rds`, `.rdata`, `.por`, `.xlsm`, `.xlsb`, `.dat`, `.raw`, and `.ado` do not currently open natively; `putdocx`/`putpdf`/`putexcel` scripting and SPSS `.sav` export are planned.

## Word (.docx) Export Options & Sample

Pure-Kotlin OOXML export via *File → Export → Results document (.docx)...* producing unlocked `.docx` files (`word/styles.xml`, `word/settings.xml`, no `documentProtection`, aspect-locked `noChangeAspect="1"` images) compatible with Microsoft Word, WPS Office, LibreOffice, and Google Docs.

- **Page Size:** `A4` 210 × 297 mm (`11906 × 16838` twips, **Default**) or `US Letter` 8.5" × 11" (`12240 × 15840` twips).
- **Editable Margins (Edge Distance):** `Normal` 1.0" / 2.54 cm all sides (**PC Default**), `Moderate` 1.0" T/B & 0.75" L/R, `Narrow` 0.5" / 1.27 cm, `Wide` 1.0" T/B & 2.0" L/R, or `Custom` (`0.25"–2.50"` per side).
- **Command Text Colors (7):** Dark Navy (`#0A2656`, **Default**), Black (`#000000`), Dark Blue (`#0046A0`), Dark Green (`#0F5F32`), Dark Red (`#871919`), Purple (`#581C87`), Dark Gray (`#414141`).
- **Text Boldness (4):** Extra Bold (**Default**), Bold, Bold Commands Only, Normal (Regular).
- **Table Horizontal Lines (2):** Dashed / Default (`----`) or Solid (exact width continuous vector rules & junctions).
- **Layout & Pairing:** Optional header (Title, Name, ID, Course, Section), toggleable navy (`#1A476F`) & maroon (`#90353B`) startup banner, multi-line wrapping for long `. ` command lines (tables untouched), up to 50 paired graphs in chronological command order (skipping `nodraw`/`nograph`, pairing `graph combine`), and editable `Interpretation:` slots beneath every output and figure.
- **Sample File:** `samples/Bahirab_Stats_Sample_Econometric_Visual.docx` (5,960,494 bytes; 92 outputs, 22 graphs; `A4`, `Narrow 0.5"`, `Dark Navy`, `Extra Bold`, `Dashed`, banner ON).
- **PC Tip:** When MS Word opens a `.docx` downloaded from Telegram in Protected View, tap **Enable Editing** at the top bar to edit text, margins, or resize images.

## Privacy, Pricing & Support

- Datasets and statistical computation stay locally on the Android device; website visit analytics use no ads or third-party trackers (truncated salted SHA-256 network hash with 72-hour diagnostic correlation). Details: https://bahirabstats.software/#transparency
- **3-day full free trial**; live pricing syncs with the app at https://bahirabstats.software/#access.
- **Citation:** `Goshu, A. A. (2026). Bahirab Stats (Version 1.0.0) [Android software]. Independent release. https://bahirabstats.software/`
- **Support:** https://t.me/Bahirab19 | Channel: https://t.me/BahirabStats | Email: abrahamamsalu211@gmail.com

`© 2026 Bahirab Stats — Abraham Amsalu Goshu (Bahirab). All rights reserved.` Not affiliated with StataCorp LLC, Bahir Dar University, or any other institution.
