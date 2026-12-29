# Bahirab Stats

**Statistical & Econometric Workstation for Android** — independent, offline-first, Stata-compatible analysis built natively in Kotlin by **Abraham Amsalu Goshu (Bahirab / ባህርአብ)**.

- **Official Website & Live Docs:** https://bahirabstats.software/
- **Full Command & Help Reference (408 Sheets):** https://bahirabstats.software/commands.html
- **Structured Help JSON:** https://bahirabstats.software/help_docs.json
- **Token Audit JSON (770 Tokens):** https://bahirabstats.software/commands_audit.json
- **LLM Summary (`llms.txt`):** https://bahirabstats.software/llms.txt
- **Latest APK Download:** https://github.com/abrhamamsalu248-cpu/bahirab-stats/releases/latest/download/Bahirab.Stats.apk

## Verified Build & Architecture (v1.0.0, updated 2026-12-29)

| Property | Value |
| --- | --- |
| **Package ID** | `com.bahirab.stats` |
| **Platform** | Android 5.0+ (`minSdk 21`, `targetSdk 34`) |
| **Source Codebase** | 18 Kotlin files (72,224 lines) |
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
- **Native Save / Export:** `.dta` (118 & 114/`saveold`), `.xlsx` (`export excel`), `.csv`, `.tsv`, formatted `esttab`/`outreg2` tables (`.tex`, `.rtf`/`.doc`, `.html`, `.csv`, `.tsv`, `.txt`), `.png`, `.pdf`, `.gph`, Word (`.docx`, navy/maroon startup banner & up to 50 paired graphs), Results `.txt`, `.log`/`.smcl`, and `.do`.
- **Not Yet Native:** `.sas7bdat`, `.xpt`, `.rds`, `.rdata`, `.por`, `.xlsm`, `.xlsb`, `.dat`, `.raw`, and `.ado` do not currently open natively; `putdocx`/`putpdf`/`putexcel` scripting and SPSS `.sav` export are planned.

## Privacy, Pricing & Support

- Datasets and statistical computation stay locally on the Android device; website visit analytics use no ads or third-party trackers (truncated salted SHA-256 network hash with 72-hour diagnostic correlation). Details: https://bahirabstats.software/#transparency
- **3-day full free trial**; live pricing syncs with the app at https://bahirabstats.software/#access.
- **Citation:** `Goshu, A. A. (2026). Bahirab Stats (Version 1.0.0) [Android software]. Independent release. https://bahirabstats.software/`
- **Support:** https://t.me/Bahirab19 | Channel: https://t.me/BahirabStats | Email: abrahamamsalu211@gmail.com

`© 2026 Bahirab Stats — Abraham Amsalu Goshu (Bahirab). All rights reserved.` Not affiliated with StataCorp LLC, Bahir Dar University, or any other institution.
