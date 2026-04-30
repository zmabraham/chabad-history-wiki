# Chabad Wiki — Maintenance Log

## [2026-04-29 08:00] Wiki Lint

- **Files:** 196 total .md files (186 content pages + 10 index files)
- **Missing from index:** 0 (all section dirs have index pages now)
- **Orphan pages added:** 1 — created `entities/index.md` (was the only section missing an index)
- **Broken wikilinks:** 31 missing book stubs (same as previous lint — structural, cannot auto-create)
- **Thin pages:** 28 parsha stubs (expected); 1 likkutei-sichos volume with Hebrew summary (expected)
- **Cross-reference gaps fixed:** 7 concept pages now have "See also" sections with concept-to-concept links; 7 Tanya-only concept pages gained `[[books/Likkutei-Sichos]]` link
- **Action taken:** Created `entities/index.md`; added "See also" + Likkutei-Sichos links to beinoni, nefesh-habehamit, nefesh-haelokit, teshuva, simcha, tzaddik, galut-geulah, torah-study; rebuilt Quartz

### Still Broken — Missing Book Pages (31 stubs)
Same 31 from previous lint — books referenced but no .md file exists yet:
books/Biurei-Tanya, books/Emrei-Binah, books/Hemshech-Taarech, books/Igros-Kodesh-* (6 volumes), books/Kuntres-UMaayan, books/Likkutei-Taamim-UMinhagim-Haggadah, books/Maamarim-* (4), books/Ner-Mitzvah-VeTorah-Or, books/Or-HaTorah-Maggid, books/Pirush-HaMilot, books/Piskei-HaSiddur, books/Reshimos, books/Responsa-* (2), books/Sefer-HaChakirah, books/Sefer-HaMaamarim-Rayatz, books/Sefer-HaSichos-Rayatz, books/Shaarei-Orah, books/Shaarei-Teshuvah, books/Torat-Chaim, books/Torat-Shalom-Responsa, books/Torat-Shmuel, books/Yahal-Or-al-Tehillim

---

## [2026-04-29 00:00] Wiki Lint

- **Files:** 195 total .md files (186 content pages + 9 index files)
- **Missing from index:** 14 pages added to indexes (see below)
- **Orphan pages added:** 14
- **Broken wikilinks (fixed):** ~77 instances across 45+ files — author capitalization errors
- **Broken wikilinks (unfixable — missing book stubs):** 32 book pages referenced but not yet created
- **Thin pages:** 28 parsha stubs (39–52 words each) — expected; 8 book overview pages (93–138 words) — acceptable

### Fixes Applied

**1. Author capitalization (77 instances, 45+ files fixed)**
All links using capitalized author slugs were corrected to lowercase:
- `[[authors/Alter-Rebbe|...]]` → `[[authors/alter-rebbe|...]]`
- `[[authors/The-Rebbe|...]]` → `[[authors/the-rebbe|...]]`
- `[[authors/Baal-Shem-Tov|...]]` → `[[authors/baal-shem-tov|...]]`
- `[[authors/Mitteler-Rebbe|...]]` → `[[authors/mitteler-rebbe|...]]`
- `[[authors/Tzemach-Tzedek|...]]` → `[[authors/tzemach-tzedek|...]]`
- `[[authors/Maggid|...]]` → `[[authors/maggid-of-mezritch|...]]`

Affected files: all holiday pages, concept pages (bittul, sefirot, etc.), parshiyot/noach, mitzvot pages, all source pages.

**2. Holidays index expanded (holidays/index.md)**
Added 13 missing holiday pages organized by calendar section:
- Rosh Chodesh, Hoshana Rabbah, Shmini Atzeres
- Yud-Tes Kislev, Tu B'Shvat, Chof-Beis Shvat
- Yud-Aleph Nissan, Sefirat HaOmer, Lag B'Omer
- Yud-Beis Tammuz, Tu B'Av, Chof Av, Chof Cheshvan

**3. Histapkus added to concepts index (concepts/index.md)**
`entities/histapkus.md` (533 words — substantive page) was not linked from anywhere. Added to "Divine Service (Avodah)" section in concepts/index.md.

### Still Broken — Missing Book Pages (32 stubs)

These books are referenced by existing pages but have no .md file yet:

- books/Biurei-Tanya
- books/Emrei-Binah
- books/Hemshech-Taarech
- books/Igros-Kodesh-Alter-Rebbe
- books/Igros-Kodesh-Mitteler-Rebbe
- books/Igros-Kodesh-Rashab
- books/Igros-Kodesh-Rayatz
- books/Igros-Kodesh-Rebbe
- books/Igros-Kodesh-Tzemach-Tzedek
- books/Kuntres-UMaayan
- books/Likkutei-Taamim-UMinhagim-Haggadah
- books/Maamarim-Alter-Rebbe
- books/Maamarim-HaEmtzai
- books/Maamarim-Meluktim
- books/Maamarim-Tzemach-Tzedek
- books/Ner-Mitzvah-VeTorah-Or
- books/Or-HaTorah-Maggid
- books/Pirush-HaMilot
- books/Piskei-HaSiddur
- books/Reshimos
- books/Responsa-Alter-Rebbe
- books/Responsa-Tzemach-Tzedek
- books/Sefer-HaChakirah
- books/Sefer-HaMaamarim-Rayatz
- books/Sefer-HaSichos-Rayatz
- books/Shaarei-Orah
- books/Shaarei-Teshuvah
- books/Torat-Chaim
- books/Torat-Shalom-Responsa
- books/Torat-Shmuel
- books/Yahal-Or-al-Tehillim
- books/Or-HaTorah-Maggid

### Cross-Reference Health

Concept pages are generally well-connected. Most have 1–3 author links and 1–4 book links. Weakest: `nefesh-habehamit` and `nefesh-haelokit` (each only 1 author link). Could be improved with additional Tanya references.

### Action Taken
- Fixed 77 broken author links (sed replacement across content tree)
- Added 13 missing holiday pages to holidays/index.md with calendar-order sections
- Added histapkus to concepts/index.md under "Divine Service (Avodah)"
- Rebuilt Quartz (see build log below)

---

## [2026-04-29 12:00] Wiki Lint

- **Files:** 197 total .md files (187 content pages + 10 index files)
- **Missing from index:** 0 — all pages indexed
- **Orphan pages added:** 0 — no orphans found
- **Broken wikilinks:** 33 total
  - 32 missing book stubs (structural, same as previous lints — cannot auto-create)
  - 1 new: `concepts/hashgacha-pratis` referenced from `entities/igros-kodesh.md` → **FIXED** (created page)
- **Thin pages:** 45 pages under 200 words
  - 28 parsha stubs (43–57 words) — expected stubs
  - 5 sources pages (partially thin) — acceptable
  - 12 other pages (books, authors, mitzvot) — borderline but substantive
- **Cross-reference gaps:** None new found — concept pages remain well-connected
- **Action taken:** Created `concepts/hashgacha-pratis.md` (new substantive page, ~650 words); added to `concepts/index.md` under new "Faith and Providence" section; rebuilt Quartz (197 files → 657 output files)
