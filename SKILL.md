---
name: bundle-enter-check
description: "Check EDI for a bundled ENTER: one PDF that combines many forwarders' forms. Splits it page by page, reads each page with the reader for its form, compares everything with the MF / MANIFEST (.xls or MF PDF) and writes the colour-coded EDI.xlsx. Pages of forwarders that have a dedicated reader (Sinotrans, LX Pantos, Freight Links, Shipco, Planet, Union World, AGN, Handle Inter, Able, Quality, MAC-NELS, CMS / THE M CORP / Eastern Air / Penanshin, DSV) are detected and read with that reader automatically. Other known forms: Heung-A arrival notices / B/L copies + ATTACHED RIDER, MARK&NO. sheets, AMENDMENT tables (Cargoport / ASIA ATLANTIC / INITIAL / Handle / UNION WORLD / UNICORN), free-text amendment letters, letter forms with a saved profile (H&FRIENDS, BILLION, LOGISALL, YOUR SHIPPING, ACE INTER FREIGHT, Gebruder Weiss, HIPPO, VISION, T.V.L.), MAC-NELS, THE M CORP/CMS, DSV, sideways pages, scanned/outlined pages via OCR. This is also where every NEW ENTER form the user shows is saved. Use whenever the user says \"check-edi input\" / \"edi input\" for a bundled ENTER, \"ENTER ชุดรวม\", \"ENTER หลายฟอร์ม\", \"เทียบ MF กับ ENTER ชุดรวม\", \"จำฟอร์มนี้\" / \"เพิ่มแบบฟอร์ม ENTER\", or points to a job folder whose input/ ENTER PDF bundles several forwarders. Separate from manifest-enter-edi-check: never edit that skill or other forwarders' checks for this."
---

# ENTER ชุดรวมหลายฟอร์ม × MF → EDI.xlsx

An ENTER that is **one PDF combining many forwarders' forms**. The program identifies each page's form,
reads it with that form's reader, and compares everything it actually sees with the MF (MANIFEST).
The user keeps adding ENTER forms; **every form is remembered here** (section "Form registry") — this
skill is the single home for all of them.

**Rules from the user**
- Do not change or upload anything for the other forwarders' EDI checks (`manifest-enter-edi-check`,
  its websites/repos). Fix and extend only this skill's `scripts/bundle_edi.py` (and its own
  `scripts/build_edi.py` copy).
- Do not bring up the old job/website this skill started from; it was deleted on purpose (2026-11-06).
- **User rule for this check (2026-11-27), overrides the global ENTER-only / SHED rules here:** "การตรวจ m/f
  แยกละฟอร์ม เราจะไม่ตรวจจับ SHED และหาก BL ไหนไม่มี ENTER ให้ใส่สีเหลืองช่อง B/L NO. เรียงลำดับตาม m/f" →
  - **SHED is not checked**: the SHED column just shows the MF value (no colour, no note, not counted);
    do not ask the user for a SHED.
  - **Every MF B/L is listed, in MF order** (split B/Ls `…A/…B` right after their main B/L).
  - An MF B/L with no ENTER: **only its B/L NO. cell is dark yellow `FFD966`** (user: "ขอเหลืองเข้ม", 2026-11-27; web class `yeldk`) (the rest of the row stays white; the whole
    row is orange only when its container points at an unreadable scan page). The TOTAL row's MF sums leave
    those B/Ls out, and its note says how many.
  - An ENTER B/L missing from MF is still a red critical row at the end.
- **User rule (2026-11-27, same day):** "UN CLASS ตรงกันไม่ต้องแจ้งเตือน ; TEMP ต้องกัน ไม่ต้องแจ้งแต่หาก m/f VENT
  ไม่มีต้องแจ้งเตือน ; … ถูกต้องตามกฎ = แสดง - (แสดงค่าจริงเฉพาะตอนไม่ตรง/ต้องตรวจ) … แค่ตัดเรื่องตรวจ shed ออกไปเท่านั้น" →
  - **DG**: ENTER and MF give the same UN numbers (and the same CLASS when both sides give one; CLASS only = same
    CLASS) → white, no warning, not counted; cell shows the value. One side only / different = red as before.
    MF / ENTER `CL9` is read as CLASS 9 (`find_dg`).
  - **REEFER**: same TEMP on both sides → white, cell `-` (was `0°C  (VENT 15CBM/H)` until the later update); but **MF text has no `VENT`** → red
    `… (MF ไม่มี VENT)`. One side only / different TEMP = red as before.
  - **TRANSIT/TRANSHIPMENT**: both sides give the same transit and MF ประเทศปลายทาง is correct and CARGO MOVEMENT
    is not wrong → `-` (note keeps `TRANSIT ตรงกันและถูกต้องตามกฎ (…)`); otherwise red as before.
  - SHED / ประเทศปลายทาง / CARGO MOVEMENT / TAX ID: correct = `-` (SHED is always `-`, not checked); real value
    only when wrong / to check — same as the other forwarder checks.
- **User rule 2026-12-03 (replaces the DG-only rule below): SHED is checked in 6 cases only**
  ("0126/0124, 0332/0110/0302/2826(LCH) นอกเหนือจากนี้ไม่ต้อง"): port of discharge THLKR = 0332, BMT = 0110, SCT = 0302;
  DG (MF has CLASS/UN) at DISCHARGE LAEM CHABANG = 2826; LAOS at DISCHARGE BANGKOK = 0124; USED ENGINE at DISCHARGE
  BANGKOK = 0126. UNITHAI 0113 and every other B/L: not checked (cell blank). Correct = `-`, wrong = red
  `<MF value>  (ต้องเป็น … — <case>)`. Column renamed `SHED (M/F)`; TOTAL row `SHED ไม่ตรง n B/L`. No test job has
  THLKR / BMT / SCT / LAOS / USED ENGINE, so the cases were tested with sample records (all 6 + UNITHAI + other = blank).
- **User rule (2026-11-27, later): SHED is checked for one case only — DG at DISCHARGE LAEM CHABANG must be 2826.**
  "เพิ่มกฎการตรวจ SHED 2826 DG สำหรับ DISCHARGE LAEM CHABANG เท่านั้น หาก M/F ปรากฏ dg class un แล้วใส่ shed ไม่ถูกให้
  แจ้งเตือน เพิ่มหัวข้อ SHED (MANIFEST) และหาก ENTER ไม่มี class un ให้แจ้งเตือน" →
  - **Update (same day): "ตอนนี้ให้ว่าง SHED อื่นไปก่อน ตรวจเฉพาะ DG ย้าย SHED (MANIFEST) ไปไว้ก่อน DG"** — the column
    sits between REEFER TEMP and DG (`_OLD_TO_NEW` 24→23, DG 22→24, TRANSIT 23→25) and is **blank** for every B/L
    that is not checked; only DG at LAEM CHABANG shows the MF SHED (red if ≠ 2826). Regression by column name: only
    SHED cells changed in job-01…07.
  - **Update 2: "ถ้ามันถูกต้องและตรงให้ใส่ - ถ้ามันไม่ตรงก็แจ้งเตือน"** — DG SHED 2826 correct → `-`; DG that matches
    (CLASS/UN complete) → `-`; wrong/missing → red with the values. REEFER that matches (TEMP same + MF has VENT) also shows `-` ("REEFER ที่ตรงกันให้ใส่ - ด้วย").
- **Every matching pair = `-` (2026-11-27, "ช่องที่ตรงกันอื่นๆ ให้ใส่ - ด้วย"):** CNEE, CNTRS NO., TOTAL PKG, PKG.,
  G.W., MEAS., MARKS, DESC. — when ENTER and MANIFEST match, both cells show `-` (`build_report`, before `_reorder`);
  a mismatch keeps both values (red / orange). Rows read by OCR keep their values (check by eye); MF B/Ls without
  ENTER are unchanged; notes (red box / extra text / unboxed numbers) stay. `annotate_report` no longer writes the
  full ENTER MARKS/DESC over a `-`. Regression: every changed cell in job-01…07 became `-`, no fill changed.
- **CNTRS NO. (ENTER) empty (2026-11-27, "ไม่มีต้องแจ้ง (ไม่ระบุใน ENTER)"):** the red cell now reads `⚠ (ไม่ระบุใน ENTER)` (was blank); note `CONTAINER ไม่ตรง (ENTER: ไม่ระบุใน ENTER / MANIFEST: …)`. Regression: 11 cells in job-02 / 04 / 06, nothing else.
- **STATUS (2026-11-27):** "STATUS (ENTER) / STATUS (MANIFEST) status เดียวกัน เช่น ลากตู้, CY ตรงกับ m/f ที่เป็น CY
  เปลี่ยนเป็น -" → when both sides give a STATUS and they mean the same (CY,CY/CY,FCL,ลากตู้=CY ; LCL,ขน(ส่ง)=LCL ;
  CFS,LCL/CFS,เปิดตู้=LCL/CFS) **both cells show `-`**; the customer's own wording (ด่วน / HOT BOX / เร่งเปิดตู้) moves
  to the note `STATUS ตรง (CY) — ENTER: …`. Different = red with both values; ENTER without STATUS still shows
  `(ไม่ระบุใน ENTER)` + the MF value. Regression: only the two STATUS cells (+ note) changed in job-01…07.
  - **Update 3: header renamed to `SHED (DG_M/F)`** ("SHED (MANIFEST) เปลี่ยนเป็น SHED (DG_M/F)").
  - (Before the update) the column was **SHED (MANIFEST)** and always showed the MF value. When MF port of discharge is LAEM CHABANG
    and MF has DG (CLASS or UN), SHED ≠ 2826 → red `… (ต้องเป็น 2826 — DG LAEM CHABANG)`; every other B/L is not
    checked (white). TOTAL cell `SHED DG ไม่ตรง n B/L`.
  - DG passes only when ENTER gives **every** CLASS and UN the MF gives, with the same values; a missing one →
    red `DG ENTER ไม่ระบุ CLASS / UN`.
  - `DG_RE` / `find_dg` now read `CLASS: 9`, `UN: 3077` and `UN: 3077HS CODE` (colon / glued HS) — MF of SWDN
    1001886 was not seen as DG before.
  - Regression: no wrong DG SHED in job-01…07 (job-02 / job-07 DG at Laem Chabang all 2826, job-06 DG is BANGKOK
    0121 = not checked); newly seen DG B/Ls (CLASS:/UN: with colon) mostly pass; OCR / one-sided ones warn.
- **User rule (2026-11-27, SWDN 1100797):** "enter ไม่ได้ใส่กรอบแสดงว่าไม่ใส่ข้อมูลนั้น ถ้าหากมีกรอบแสดงว่าเอาส่วนนั้น"
  → on a Heung-A B/L page (BLFORM), when a red box covers one of the number cells (TOTAL PKG / G.W. / MEAS.),
  the number cells **outside** any red box were not given by the customer: they are not checked (ENTER value
  replaced by the MF value; note `MEAS. ไม่อยู่ในกรอบแดงของลูกค้า = ไม่ได้แจ้ง ไม่ตรวจ (ENTER พิมพ์ 55.000)`).
  **No red box on the page (e.g. FreeText `ตามหน้า BL  CY`) = every value on the B/L page is the customer's
  data and is checked in full** (user confirmed 2026-11-27 with `HASLC…797_ตามหน้า BL .pdf` / `_CY.pdf`: MEAS. 55
  vs MF 0.000 stays red). A short FreeText ending in `CY` / `CY/CY` / `FCL` / `LCL` (≤ 30 characters) is the
  customer's STATUS (regression: 8 STATUS cells in job-02 / job-06 went from "(ไม่ระบุใน ENTER)" to CY, all = MF).
  **Customer markings (2026-11-27, SWDN 1002637 + "MARKS อยู่นอกกรอบหรือขีดเส้นใต้, ป้ายสี ถือว่าลูกค้าไม่ได้แจ้ง
  ขึ้นเตือนด้วย"):** a red box, a **highlight** (ป้ายสี), an **underline** and a **pen line (Ink)** all mean "this is
  what the customer declared" — `mark_rects()` = `red_boxes()` + Highlight / Underline / Squiggly / Ink annots +
  strong-colour fills / thin colour lines printed in the page; it replaces `red_boxes()` for BLFORM pages. A mark over
  part of a line counts (number cells: overlap; text: word by word). When anything in the cargo area is marked:
  MARKS / DESC = the marked text (must equal MF); TOTAL PKG not marked = not checked; G.W. always checked; MEAS. not marked = MF must
  be 0.000 only when G.W. is marked (both unmarked = both per B/L page, 2026-12-24); **MARKS not marked = not declared → MF must have no MARKS** (cell `(ลูกค้าไม่ได้แจ้ง MARKS)`, red) —
  except when the B/L page's MARKS is `AS PER ATTACHED RIDER/SHEET` (marks are on the rider). MARKS takes every marked
  line (not only the box over its first line). Container-count lines `20'X1/40'HQX1` are not MARKS.
  **Priority (user, 2026-11-27): (1) markings first** — if the cargo area has a red box / highlight / underline / pen
  line, the marking rules apply even when the page says "ENTER ตามหน้า BL"; **(2) only without markings**, "ENTER
  ตามหน้า BL" (`ตามหน้า B/L` / `ตามหน้าBL` / `ตามหน้าบีแอล` / `ตามหน้าเอกสาร` / `AS PER B/L`) = the whole B/L page is
  declared, every field checked (note `ลูกค้าแจ้ง "…" = ตรวจทุกช่องตามหน้า B/L`). `rec['cargo_marked']` decides.
  **FLEXIBAG ≠ FLEXITANK** (ENTER `1 FLEXIBAG` vs MF `1 FE (FLEXITANK(s))` = PACKAGING red; the earlier FLEXI→TANK
  mapping was wrong). Regression: 10 B/Ls changed in job-01…07, all by these rules (marked text shorter than MF,
  MEAS. marked ≠ MF 0.000, unmarked MEAS. vs MF value, FLEXIBAG).
  **Boxed MARKS/DESC = what the customer declared (2026-11-27, SWDN 1002618 "ENTER มีตีกรอบ คือสิ่งที่ลูกค้า ENTER
  ไม่ตรงกับ M/F ขึ้นเตือนด้วย"):** the MF must **equal** the boxed text (before: it was enough that the MF contained
  it). Not counted on either side: TEMP / VENT / HS CODE, DG tokens (`_DG_TOK`: UN NO: 2265, CLASS:8+6.1, CL9,
  9/3082 — checked in DG), the MF package prefix `(15 METAL BOXES)`, the transit sentence (`_TR_TOK`, checked in
  TRANSIT). Boxes over **part of a line** are read word by word (`parse_blform(words=page.get_text('words'))`, word
  centre inside a red box that overlaps a MARKS/DESC line) — p.9 boxes half of one line + the next line.
  Regression: 8 B/Ls in job-01…07 now warn DESC, each a real difference (MF lists more products / text than the
  box: a second product, a grade / model suffix, quantity and packing lines);
  other changes are notes only (newly found partial boxes that match).
  **G.W. and MEAS. both outside the box (user, 2026-12-24, overrides the rule below for this case):** the customer wants
  both **as printed on the B/L page, always** → both are compared with MF (note `G.W. / MEAS. ไม่ได้ตีกรอบ = ใช้ตามหน้า
  B/L (ตรวจกับ MF)`). G.W. must always be there, so it is checked even when unmarked. MEAS. = 0.000 is expected only
  when G.W. **is** marked and MEAS. is not. TOTAL PKG not marked = still not checked.
  **MEAS. outside the box (2026-11-27, SWDN 1002364 "enter ไม่ได้ตีกรอบ แต่ M/F เป็น 60.000 MTQ มันผิดต้องแจ้งเตือน"):**
  the customer did not declare MEAS., so the MF must be **0.000** — ENTER MEAS. is set to 0 and compared: MF 0.000 =
  `-`, MF 60.000 = red; note `MEAS. ไม่อยู่ในกรอบแดงของลูกค้า = ไม่ได้แจ้ง → MF ต้องเป็น 0.000 (ENTER พิมพ์ 60.000)`.
  TOTAL PKG outside the box is still not checked (MF value used). Regression: only SWDN 1002364 (MF 60) and
  1002539 (MF 40) turned red; every other unboxed MEAS. in job-01…07 has MF 0.000.
  `red_boxes()` now also finds red boxes drawn as plain red lines in the page (`get_drawings`, no fill,
  > 25×10 pt), not only Square annotations. Regression: 50 B/Ls in job-01…07 changed, all by this rule (mostly
  MF MEAS. 0.000 with an unboxed ENTER MEAS. → pass); no new mismatch.
  - Regression 2026-11-27: only summary / REEFER / DG / TRANSIT / SHED / note cells changed in job-01…07;
    the warnings left are one-sided DG/TEMP, MF without VENT (job-01 x2, job-04 x1) and transit whose MF rule
    lines are missing (job-04).
- Other global rules still built in: **WOODEN CASE ≠ CASE**; Laos = **(LA)**.

## GitHub repo (2026-11-27)

The program is published at **https://github.com/Rattanao/Various-forms** (local clone `Downloads/Various-forms`,
branch `main`; guide page https://rattanao.github.io/Various-forms/ — live 2026-11-27; Pages serves `main` / root,
so the page is the root `index.html` (+ `.nojekyll`); keep `docs/index.html` identical). It holds `SKILL.md`, `scripts/`, `README.md`,
`run-check-edi.bat` (asks SHED, writes `output/EDI-<date-time>.xlsx`), `requirements.txt`, `.gitignore`
(input/, output/, tests/, *.xls, *.xlsx, *.pdf never go up).

**job-13 (2026-12-03, SAWASDEE DENPASAR recheck, LCH):** the same ENTER as job-07 with the corrected MF (X1/X2
removed from DESC, MEAS. 0.000 where the customer did not box it, one PKG unit changed). Real points: FLEXIBAG vs
FLEXITANK; one MF B/L without ENTER (MF unit BOX while its DESC says WOODEN CASES); two B/L numbers
typed wrong in ENTER (an extra A, a missing digit). OCR rows only.

**job-12 (2026-12-02, SAWASDEE BALTIC 2619S, BKK):** 1 MF (22 B/Ls) + 1 ENTER PDF of 24 pages: Maxtop (2), ARRIVAL
NOTICEs with red boxes / highlights, 1 scan with red boxes + pen ticks, VELO GLOBAL, EMPIRE (TABLE), CRANE, LOGWIN (2),
QUANTERM, a customer's own letter. Real points: 1100832 ENTER 1200 BOXES vs MF CARTON; 1100828 Logwin sheet gives no
container; 1102011 ENTER 25.0000 CBM vs MF 0.000 (REEFER -18); scan 1007398 (OCR: consignee name misread by OCR, the
package count under the box line is lost, pen tick on MEAS.).

**job-11 (2026-12-01, TS CHIBA 2625S, LCH):** 1 MF (34 B/Ls) + 1 ENTER PDF of 32 pages: ARRIVAL NOTICEs with
red boxes, Union World, CONNEXT LOG, ALISPED, ASAP, CHU KONG, TRIPLE I, H.I.T. INTERCON (AGN), ACCORD PILOT, Buddy
Freight, ITI, H2O, 3 scans (Xyz letter scan). Real points: 4 MF B/Ls without ENTER; 1101546A consignee
ABC (ENTER) vs XYZ (MF); 1102043 consignee ABC (ENTER scan) vs XYZ (MF); MEAS. not boxed but
MF has a value (1101209, 1101391); DG in ENTER but not in MF (1100886), MF CLASS 9 without UN (1101187).

**job-10 (2026-11-30, SAWASDEE INCHEON 2613S from Ho Chi Minh, BKK):** 1 MF (31 B/Ls) + 1 ENTER PDF of 40 pages:
ARRIVAL NOTICEs with red boxes, 5 scans with pen boxes, AGN / Handle Inter / Consol Link, Konoike, db group, Phoenix,
DSV, Expeditors, SANKYU-THAI, Bugatti, Worldwide Logistics (4 p.), WIDE LOGISTICS (screenshot). Real points: Expeditors
1101447 waits for a revised ENTER (19 PALLETS vs MF 1109 CARTON, MF DESC starts with STATIONERY, no container given);
1000607 REEFER -18 without VENT in MF; 1101493 scan: only the package count is pen-marked → MEAS. counted as not
declared (MF 60.000) — ask the user if a pen tick next to a number means "declared". OCR rows stay orange.

**job-09 (2026-11-30, SAWASDEE INCHEON 2613S):** 2 MFs (CFS forwarder 53 B/Ls + CY 9) + 2 ENTER PDFs (Quality text 4 p.
+ bundle 40 p.: NIPPON EXPRESS, Heung-A notices + riders, AC Service, G3 Glogistics, scans incl. sideways Quality copies
and a REVISED Gateway sheet, Gateway MARK&NO. sheets, Shipco). Real points: MF consignee missing its first letter, MF DESC cut
off mid-word, a sub-B/L container differs, one MF B/L without ENTER. Regression: job-01…08 only the AS PER
ATTACHED SHEET rows turned orange + OCR-row consignee spelling; forwarder test 138/138. Web = PC on text pages.

**job-08 (2026-11-30, KMTC ULSAN 2618S, LCH):** 26-page bundle, 34 MF B/Ls (13 have no ENTER — not in the PDF at all).
New forms KODAI, HITACHI VANTEC, DSV WT&DIMS, MJ LOGISTICS, WIDE LOGISTICS (screenshot pasted over the table), rider
container list. Regression after these changes: job-01…07 only improvements (thin boxes now found, consignee + MF
address, no MEAS. + MF 0.000) ; forwarder test 138/138.

**Web vs PC test 2026-11-27 (SWDN, job-07):** every text page identical to the PC report; only the 5 scanned
(orange) B/Ls differ (Tesseract vs Windows OCR) plus the totals that follow from them. Found on the way: Pyodide's
PyMuPDF 1.26.3 keeps double spaces inside a line (`Gross Weigh  Volume`) where the PC's 1.28.2 has one, so
`apply_profile` now matches header titles with spaces collapsed — any new matching on raw line text must do the same.
Test recipe: copy the clone's `index.html`, `app/`, `scripts/` + `testdata/{MANIFEST.xls,ENTER.pdf,pc.xlsx}` into a
scratch `site/`, serve it on localhost, `CheckVarious.run(mf, en)`, then compare `/work/output/EDI.xlsx` with pc.xlsx.

**Online checker (the link to send to friends): https://rattanao.github.io/Various-forms/** (2026-11-27).
`index.html` + `app/app.js` run the *same* `scripts/bundle_edi.py` + `build_edi.py` in the browser with Pyodide
0.28.3 (`loadPackage(['pymupdf','xlrd','micropip'])` + `micropip.install('openpyxl')`); nothing is uploaded.
Scanned pages: pass 1 runs with `bundle_edi.BROWSER_OCR = {}` and collects `OCR_WANTED` page numbers; the page
renders each at 300 dpi gray (Python `_png`), OCRs it with Tesseract.js 5 (`blocks:true`), splits each Tesseract line
at word gaps > 1.1 × line height and at lone `:`/`|` (Tesseract joins columns that Windows OCR keeps apart), maps
`©`→0, then pass 2 runs with `BROWSER_OCR = Map{page: lines}` (number keys!). Test 2026-11-27 on job-05: text pages
identical to the PC run, 16/16 B/Ls found; scan pages differ (Tesseract is weaker on some fields, better on others) —
they stay orange. Big scan-heavy bundles are slow online; the PC version (Windows OCR) is the accurate one.
Look = the other forwarder pages (M INTER etc.): navy header + `app/hal-logo.png` + "Project by …", one drop zone
with MANIFEST/ENTER chips, SHED (one number or LCL/CFS + CY), result card with VESSEL/ENTER/OCR info, count chips,
colour legend, search + "only mismatches", table read back from the EDI.xlsx (`_table`), download button.
`window.CheckVarious.run(mfFile, enterFile, {shed})` / `.boot()` / `.py()` are test hooks. Bump `app.js?v=` in
`index.html` when app.js changes. `guide.html` (= `docs/index.html`) is the guide + ZIP download. **To update the repo after changing this skill:** copy `SKILL.md` + `scripts/*.py|ps1`
into the clone, run the sanitizer (customer names used as examples → ABC/XYZ, real B/L digits → 0, real
container digits → 0000000; regexes are untouched), check `ast.parse`, re-run one test job from the clone and
compare with the skill's own output (must be 0 differences), then commit + push. Customer files never go up.

**Web OCR, second pass (2026-12-25):** a scan page with coloured pen boxes is also OCRed with the coloured ink removed
(`noink_pix`, key `-(page+1)` in `BROWSER_OCR`, two Tesseract workers at once). `_ocr_fill_ink` uses the ink-free pass as the
base and adds lines only the normal pass has; if the ink-free pass loses the SHIPPER'S LOAD row the normal pass is used.
`_rb_of` runs on both and empty fields are filled from the other. Pyodide's older MuPDF decodes ลากตู้ as `ลากต`; the PC gives
`ลากตต` — keep both patterns (`ลากตตดรวน` = ลากตู้ด่วน in old jobs).

## Files

- `scripts/bundle_edi.py` — the bundle reader (page types, form profiles, OCR) + report post-processing.
- `scripts/build_edi.py` — this skill's own copy of the shared checker (`parse_manifest`, `build_report`,
  MAC-NELS / CMS / DSV page parsers). Loaded before any other copy, so the folder works alone on another PC.
  Changes that live **only in this copy**: MF PDF header labels dropped and `1)…4)` rule lines go to
  column 15; the B/L prefix guess needs ≥5 digits (2026-11-03); `canon_pkg` keeps `WOODEN CASE` and the
  PACKAGING check never matches WOODEN CASE with CASE (2026-11-06); DSV layout G takes the B/L from
  `MB/L NUMBER :` when the B/L CHANGED cell is empty, and `find_temp` reads MF `TEMP: +2CVENT: 25 CBM/H`
  (C glued to VENT) (2026-11-24); report rows sorted by B/L so split B/Ls stay together, and `canon_pkg` knows
  PAIL / TRAY / TANK (2026-11-25). Every such change is marked `[bundle-enter-check]` in the code.
- `scripts/verify_trace.py` — proves the comparison is real (below).
- `scripts/win_ocr.ps1` — Windows' built-in OCR for pages with no text layer.

Requirements: Python 3.10+, `pip install pymupdf openpyxl xlrd`. OCR needs Windows 10/11.

## Run

From the job folder (the one that contains `input/`):

```bash
python ~/.claude/skills/bundle-enter-check/scripts/bundle_edi.py --name EDI.xlsx
```

- Finds `input/MANIFEST*.xls` (or MF PDF) and `input/ENTER*.pdf` automatically (or `--manifest` / `--enter`).
- An **Excel ENTER** (`.xlsx` with `CONSIGNEE :` / `B/L NO.:` blocks, e.g. `AMENDMENT # <MB/L>.xlsx` from Quality) in `input/` is found automatically, kept out of the MF list, and its B/Ls replace the OCR of the scanned pages (SWVG 2026-12-18: the user sent it for the HASLK00000000000 set instead of checking it with edi-Quality).
- `--skip-bl HASLS,HASLK00000000000` = leave out every B/L starting with these, in ENTER **and** MF (not in the report
  at all). User 2026-12-17: "HO CHI MINH ไม่ต้องตรวจ" (ENTER for the whole vessel, MF for BUSAN only) and
  "HASLK00000000000 ไม่ต้องตรวจ" = the whole set, master + A–I (the user checks that Quality sheet with the edi-Quality
  web page). ENTER is still read with the full MF first so scans match the right B/L. Only when the user says so.
- No SHED check (user rule 2026-11-27). `--shed …` is accepted but ignored. Old behaviour only if the user
  asks: `--check-shed --shed 0141` (or `--shed-lcl X --shed-other Y`).
- Every MF B/L is listed in MF order; the console lists the MF B/Ls with no ENTER (yellow B/L cell).
  `--enter-only` = old behaviour (only B/Ls in ENTER). `--all-mf` is still accepted (now the default).
- Writes `output/<name>`; it never overwrites an existing report (pick a new `--name`). If Excel has the
  file open the save fails — use another name/outdir.

**Trace check (prove the comparison is real):**

```bash
python ~/.claude/skills/bundle-enter-check/scripts/verify_trace.py input/MANIFEST.xls input/ENTER.pdf
```

Every value the report uses is looked up again in the raw files (ENTER values on the page(s) listed for
that B/L, MF values in the B/L's raw rows); "not found" should be 0. Values stated once per document
(sheet-top STATUS, header container) list that page too. Reads only an .xls MF. Values fixed on purpose
(Thai font repair, OCR) do not trace literally — explain them.

Relay to the user: DG / REEFER / STATUS first, then MF B/Ls with no ENTER (yellow), MEAS. 0.000 in MF, MARKS/DESC, then pages that
could not be read.

## How the bundle is read (page types)

| Type | Recognised by | Reader |
|---|---|---|
| BLFORM | `SHIPPER'S LOAD` (Heung-A ARRIVAL NOTICE / B/L COPY, also no-space text) | coordinates relative to the SHIPPER'S LOAD row |
| RIDER | `== ATTACHED RIDER ==` | its marks replace `AS PER ATTACHED RIDER` |
| MARKNO | `MARK&NO.` + `CNTR :` + `B/L NO. :` (2 B/L per page) | own |
| TABLE | header row CONSIGNEE / QUANTITY / DESCRIPTION / GROSS WEIGHT | columns = header x − 45; split B/L (`…104` + `9`) joined; STATUS/container stated once apply to all rows; containers also from the HB/L column |
| LETTER | anything else with text | form profile if one matches, else label/value (`CNEE`, `CONTAINER NO`, `Status` …) or a small MARKS/PKGS/DESCRIPTION table; MARKS/DESC mismatch = orange |
| SHARED_MACNELS / CMS / DSV | MAC-NELS ATTACHED SHEETS / INBOUND CARGO MANIFEST / AMENDMENT OF MANIFEST + B/L CHANGED | only those pages go to `build_edi.parse_enter` |
| SCAN | no text layer | OCR (below); always orange, check by eye |

`page_lines()` / `page_annots()` first turn **sideways-drawn pages** (text direction (0,±1) while
`page.rotation == 0`) back to reading orientation.

## Form registry — every ENTER form remembered

When the user shows a new form (screenshot with arrows, or a PDF page), add it here **and** in the code,
then run the regression (end of this section). Prefer **one `FORM_PROFILES` entry** over a new parser.

| Form (forwarder) | How it is read | Added |
|---|---|---|
| Heung-A ARRIVAL NOTICE / B/L COPY + ATTACHED RIDER | BLFORM + RIDER | 2026-10-26 |
| MARK&NO. / NO. OF PKGS / DESCRIPTION OF GOODS sheet | MARKNO | 2026-10-26 |
| Cargoport, ASIA ATLANTIC, INITIAL FREIGHT, Handle Inter AMENDMENT | TABLE | 2026-10-26 |
| UNION WORLD AMENDMENT (sideways page) | TABLE + rotation fix | 2026-11-03 |
| UNICORN (single-B/L table) | TABLE + profile | 2026-11-03 |
| MAC-NELS ATTACHED SHEETS | SHARED_MACNELS | 2026-10-26 |
| THE M CORP / CMS INBOUND CARGO MANIFEST (+ cover letter "AS PER ATTACHED SHEET") | SHARED_CMS + LETTER | 2026-10-26 |
| DSV AMENDMENT OF MANIFEST | SHARED_DSV | 2026-10-26 |
| Free-text amendment letters (Lux/Nippon, APC, Freight Rangers, Uni-Global, Together …) | LETTER label/value | 2026-10-26 |
| H&FRIENDS, BILLION, LOGISALL (KAE LAT), YOUR SHIPPING, ACE INTER FREIGHT, Gebruder Weiss, VISION, T.V.L., HIPPO | LETTER + `FORM_PROFILES` | 2026-11-03 |
| Scanned / outlined-text pages | SCAN + OCR | 2026-11-03 |
| **Sinotrans** (MB/L NO. letter) | SHARED_SINOTRANS → layout L | 2026-11-06 |
| **LX Pantos** (AMENDMENT OF MANIFEST OF) | SHARED_LXPANTOS → layout J | 2026-11-06 |
| **Freight Links** (IMPORT CARGO MANIFEST + cover page) | SHARED_FREIGHTLINKS → layout M | 2026-11-06 |
| **Shipco** (CUSTOMS IMPORT MANIFEST) | SHARED_SHIPCO → layout E (+ customer's typed STATUS, which layout E alone misses) | 2026-11-06 |
| **Planet / UNITEX** (B/L CHANGE NO. + HB/L NO + `CNTR NO.:`) | SHARED_PLANET → layout K | 2026-11-06 |
| **Union World** (B/L CHANGE NO. + HB/L NO + `STATUS =`) | SHARED_UNIONWORLD → layout I | 2026-11-06 |
| **AGN / Handle Inter** (B/L CHANGE NO., no HB/L NO) | SHARED_AGN → layout D (+ every container on a single-B/L page) | 2026-11-06 |
| **Able / Quality** (MARKS & NOS / DESCRIPTIONS OF GOODS / GROSS WT.& MEAS) | SHARED_LAYOUTB → layout B; a page with this header starts a new document | 2026-11-06 |
| **T.V.L. INWARD FOREIGN MANIFEST** (landscape table NEW HB/L / Shipper / Consignee (`C :` + name) / Packages / Marks and Nos / Description / Remarks / Kg / M3; under it `STATUS:  ลากตู้`, `CONT : ABCU0000000/20'GP`) | profile `T.V.L. INWARD FOREIGN MANIFEST` (placed before the older T.V.L. profile, same company name; `C :` label skipped) | 2026-12-08 (job-15) |
| **Top World Logistics** `AMENDMENT` (one B/L per page: MARKS & NO. / PACKAGES / DESCRIPTION OF GOODS / one title `G.W.  MEAS.` over `3,118.240 KGS.  6.000 M3` — `M3` may wrap; `STATUS :` `"CFS/CFS"`, `CONSIGNEE :`; **no container given** — user 2026-12-10: "เจ้านี้จะไม่โชว์ CNTR แค่แจ้งเตือนปกติ" = keep the normal red `⚠ (ไม่ระบุใน ENTER)` warning, no special handling; user confirmed the field map by arrows: MARKS & NO. → MARKS, PACKAGES → PKG, DESCRIPTION OF GOODS → DESC, G.W. → GW, MEAS. → MEAS, STATUS → STATUS, CONSIGNEE → CNEE; `**เร่งเปิดตู้เข้าโกดังด่วน**` goes to the STATUS note; ATTACHED SHEET = picture with marks) | profile `TOP WORLD` (`rx` GW = number with 3 decimals before `KGS.` — the DESC/MARKS hold `GROSS WT:25.1KGS` / `*6000KG`, which the letter reader took as G.W.) | 2026-12-10 (SAWASDEE ALTAIR 2612S) |
| **Hellmann Worldwide Logistics** letter (logo is an image; "PLEASE AMEND CONSIGNEE NAME AND DELIVERY ORDER COVERED"; MARK / NO PACKAGES / DESCRIPTION OF GOODS; `G.W:` + `CBM`, `CONSIGNEE :`, `CONTAINER NO :`, `STATUS :` under the table). **MARKS are pasted pictures** | profile `HELLMANN` + `img_marks`: `_img_marks_lines` OCRs the pictures in the MARKS column (page joins IMG_OCR_PAGES → row orange, check by eye). The typewriter font OCRs badly at 300–600 dpi (`1A~10A` → `IA-IOA`), so a MARKS mismatch there is expected — compare the picture by eye | 2026-12-08 (job-15) |
| **LPK GLOBAL TRADE** "AMENDMENT OF MANIFEST" (MARKS / NO.OF P'KGS / DESCRIPTION OF PACKAGES AND GOODS / WEIGHT AND MEAS `3,036.000 KGS.` + `11.326 CBM`; `CONSIGNEE :` and `CONTAINER NO:` under the table). The same form with `CONSIGNEE AS PER ATTACHED SHEET` is the cover of an INBOUND CARGO MANIFEST and still reads as before | profile `LPK GLOBAL TRADE` (sig = the sentence "AMEND THE FOLLOWING MANIFEST AS PER FOLLOWING MARKS") | 2026-12-11 (job-16) |
| **DIMERCO** "AMENDMENT / CONFIRMATION D-O" (boxed form: `Consignee’s Name` + large name 6pt higher, `STATUS :  CY/CY`, table Marks & No. / Qty & Kind of (2-row) Package / Description of Goods / G.W. / CBM, `Container & Seal No.`) | profile `DIMERCO` with `row_tol: 7` (rx rows joined with a wider y tolerance) and fixed `xcuts` (short left-aligned DESC lines such as `A-BC`) | 2026-12-11 (job-16) |
| **H&FRIENDS newer layout** (Marks and Numbers / Packages / Descrip@on of goods / WEIGHT / CBM.) — the font turns the `ti` ligature into `@` | `page_lines` turns `@` between lower-case letters before `on/ons/ty/ties` back into `ti`; H & FRIENDS GTL profile got the new titles | 2026-12-11 (job-16) |
| **ORIENT STAR** amendment table with the customer's red container numbers + `40hq` typed under it | TABLE: a FreeText line that is only a container no. or size (`40hq`, `1X40'HC`) goes to containers, never to DESC/MARKS | 2026-12-11 (job-16) |
| **ASIA FORWARDING** letter (`DESCRIPTION OF GOODS: AS PER ATTACHED SHEET`, red FreeText `CY/CY`) + an **ATTACHED SHEET whose description is a picture** | letter: a FreeText `CY/CY` / `CFS/CFS` alone is the customer's STATUS. Attached sheet: `_attached_img_desc` OCRs the text under the `DESCRIPTION` heading and uses it instead of `AS PER ATTACHED SHEET` (page in IMG_OCR_PAGES → row orange) | 2026-12-11 (job-16) |
| **Heung-A ARRIVAL NOTICE printed with a Type3 font** (text layer is codes like `!"#!`) | `_garbled_text`: a LETTER page whose text is under 60% letters/digits → SCAN → OCR (BLFORM reader) | 2026-12-11 (job-16) |
| Scanned ARRIVAL NOTICE OCR fixes | `_ocr_join_sl` joins `SHIPPER '` + `S LOAD…`; `KGSX25.e000 CBM` → KGS goes to the weight; `5,752. lee` → 5,752.100; two pieces of one name 2pt apart are joined; pen ticks `/` at line end dropped; `20 •x2` (container size × count) is not MARKS; `-e33` → `-033`; `I-UP` → `1-UP` | 2026-12-11 (job-16) |
| **RENOWN TRANSPORT** letter (`O B/L NO.`, table MARKS & NO. / NO. OF PKGS / DESCRIPTION OF GOODS / GROSS WEIGHT / CBM, `CY-CY ABCU0000000 20'` and `CONSIGNEE:` under the table) | profile `RENOWN TRANSPORT` (STATUS + container from the `CY-CY …` line) | 2026-12-11 (job-17) |
| **All-Ways Logistics** "AMENDMENT OF MANIFEST" (MARKS AND NOS. / NO OF PACKAGES / DESCRIPTIONS / CONSIGNEE table, `TOTAL GROSS WEIGHT 1,234.00 KGS 12.00 CMB`, `STATUS: CY-CY`, container as FreeText) | profile `ALL-WAYS LOGISTICS` (rx GW/MEAS from the TOTAL line, `CMB` = CBM) | 2026-12-11 (job-17) |
| ARRIVAL NOTICE with a **STATUS stamp** (Acrobat Stamp annotation, Subject `STATUS`, the text `STATUS : ลากตู้` is a picture) | `stamp_status`: OCR of the stamp only (Windows OCR is English only → Thai unreadable). Unreadable → STATUS (ENTER) cell orange `⚠ ตรายาง STATUS (อ่านไม่ได้)`, summary `⚠ STATUS ตรายาง — ตรวจด้วยตา`. Web: no OCR of stamps → same orange cell | 2026-12-11 (job-17) |
| ARRIVAL NOTICE `AS PER ATTACHED CONTAINER` with **no container list** in ENTER | count from `SAY : TEN (20'X10)`; equal to the MF container count → MF numbers used, ENTER cell orange `AS PER ATTACHED CONTAINER (10 ตู้ — ไม่มีใบแนบ)` + note; not equal → stays a container mismatch | 2026-12-11 (job-17) |
| ARRIVAL NOTICE with **several red boxes** in the goods column (`ABC PP …` box + `XYZ PVI …` box, packing lines between them unboxed) | DESC in-box text = every boxed line, not only the first box | 2026-12-11 (job-17) |
| FreeText `ENTER AS BL**CY**` | a short FreeText ending in `CY` with `*` around it is the customer's STATUS | 2026-12-11 (job-17) |
| Transit clause `CARGO IN TRANSIT FROM LAEM CHABANG … PORT ONLY.` in MF DESC (customer boxed only the goods) | `_TR_TOK` also takes the leading `CARGO` (checked in the TRANSIT column) | 2026-12-11 (job-17) |
| MF DESC `… H1234UN 3077` / `CLASS 9` (UN glued to the code, CLASS on the next line) | `DG_RE` / `_DG_TOK` accept `UN` right after a digit; build_edi.py joins UN and CLASS from separate MF lines | 2026-12-11 (job-17) |
| Scanned ARRIVAL NOTICE: weight read `12,39ø` (slashed 0 read as 9 at 300 dpi) | a G.W. / MEAS. / PKG that differs from MF is OCR'd again at 200 and 400 dpi; a value read the same at least 2 times wins (Windows only) | 2026-12-11 (job-17) |
| **Intention Freight** "AMENDMENT" (letterhead is a picture; `B/L Change no.` + 2-column table CONSIGNEE / MARKS / QUANTITY / DESCRIPTION / GROSS WEIGHT / Measurement / STATUS / CONT NO.) | profile `INTENTION FREIGHT` (`cells`, sig from the label rows); not routed to the AGN reader (AGN signature skips pages with `QUANTITY` + `MARKS` + `CONT NO.` label lines) and not TABLE (a `cells` profile makes the page LETTER) | 2026-12-11 (job-18) |
| **UNITED MARINE LOGISTIC (UMAC)** "AMENDMENT OF MANIFEST" (table MARKS / NO. OF PKGS / DESCRIPTION OF GOODS / WEIGHT & MEAS., `CONSIGNEE :` and `STATUS : CY / CY` under it) | profile `UNITED MARINE LOGISTIC` | 2026-12-11 (job-18) |
| **Scan Global Logistics** "CORRECTION INWARD MANIFEST" (landscape, B/L at `OB/L NO.:`, table BL CHANGE NO. / CONSIGNEE NAME / PACKAGES / SHIPPING MARKS / DESCRIPTION OF GOODS / G.W./KGS / M3/CBM, red `"ลากตู้"` in the TOTAL row, no container) | profile `SCAN GLOBAL LOGISTICS`; new profile option `hdr_tol` (10) = only the first header row counts (the cell word `PACKAGES` under `2` is not a header) | 2026-12-11 (job-18) |
| **Vanguard Logistics** "Amendment Form" (logo is a picture → sig `vanguardlogistics.com`; `Consignee :` left, name right; Marks & Nos. / Packages No. & Description of goods / G.W. & Meas(cbm); `STATUS:` + `** CY/CY **`) | profile `VANGUARD LOGISTICS` (`** CY/CY **` printed a little above the STATUS label is a stop line, not DESC) | 2026-12-11 (job-18) |
| **Uni-Global** letter `AS PER ATTACHED SHEET` + **ATTACHED SHEETS with several B/Ls** (per B/L: goods row MARKS NO. / PACKAGES / DESCRIPTION OF GOODS, FreeText `STATUS: CY`, `CONSIGNEE [n] :`, `CTRN NO : ABCU0000000/40'HQ` + `G.W.:`, `B/L NO : HASL…` + `MEAS:`) | `parse_label_attached` (one record per `B/L NO` block). The sheet overrides the cover letter's fields (the letter's container belonged to the A B/L) | 2026-12-11 (job-18) |
| **ATTACHED RIDER with red boxes** (customer boxed the product-name lines in << Description Information >>) | `rider_desc_boxed` → DESC checks only the boxed lines; a box edge that runs through the next line's letters does not take that line | 2026-12-11 (job-18) |
| TABLE (Unique Freight Services) with Thai `ลากตู้` printed under the table | Thai-only status word below the rows = page STATUS | 2026-12-11 (job-18) |
| MF `… *AS PER ATTACHED SHE ET*` (MF wraps the line inside SHEET) | the AS PER ATTACHED SHEET rule accepts spaces inside `SHEET` | 2026-12-11 (job-18) |
| Scanned B/L COPY whose scanner put an **invisible OCR text layer** (render mode 3) that reads as junk (`5LHIP.PER'S 4tg.4PjL`) | `scanner_text_only`: a page with only invisible text that is not recognised as a form → SCAN, read with our OCR (orange). Faint underlined number row still unreadable → empty cells, check by eye | 2026-12-11 (job-18) |
| Scan with **pen boxes drawn tight around printed lines** (blue box around the DESC line made it vanish from OCR) | `_ocr_fill_ink`: OCR again with coloured ink whitened, lines inside the pen boxes come from that pass (Windows only) | 2026-12-11 (job-18) |
| **EXIM LOGISTICS** "AMENDMENT" letter (label left, value right: CONSIGNEE / COMMODITY on 2 lines / QUANTITY / G.W. / VOLUME / SHIPPING MARK; FreeText `(Temp -18.0 / Vent Close)`) | profile `EXIM LOGISTICS` (rx only); new profile option `rx_ml` = regex over all rows joined with a line break, for a value on several lines | 2026-12-17 (job-19) |
| **THE M CORP** letter "AMENDMENT OF MANIFEST" (not their INBOUND CARGO MANIFEST: table MARKS / NO . OF P ' KGS / DESCRIPTION OF PACKAGES AND GOODS / WEIGHT AND MEAS, `CONSIGNEE :` under it) | profile `THE M CORP AMENDMENT` (the count `1,234 CARTONS` was read as DESC before) | 2026-12-17 (job-19) |
| **Sky Inter Freight** letter (email skyinterfreight.com; Marks & Nos. / P’Kgs / Description of goods, `Total Gross Weight;` with a semicolon, `Consignee’s name :`; no MEAS printed) | profile `SKY INTER FREIGHT` | 2026-12-17 (job-19) |
| Red FreeText **`Temp -18.0`** with no unit (EXIM, M CORP, Freight Rangers) | `find_reefer` reads `Temp -18.0` / `(Temp -18.0 / Vent Close)` as -18°C | 2026-12-17 (job-19) |
| MF DESC ending `TEMPERATURE OF -18 DEGREES OF CELSIUS` vs a red box on the B/L | the red-box DESC compare removes that temperature text from MF first (`_TEMP_TOK`) | 2026-12-17 (job-19) |
| **WIDE LOGISTICS** letter with a pasted table picture where the customer's **red boxes are inside the picture** (around MARKS, the goods lines, the count and G.W./CBM) | `_img_letter_boxes`: strict red-pixel boxes (`_img_red_rects`, 150 dpi, touching pixels only — `ink_rects` merged neighbouring boxes into one); boxes holding a count / KGS / CBM are skipped; MARKS/DESC compared only inside the boxes. OCR text: Ø = 0, O/0 and I/l/1 equal; still different → the boxes are read again at 200 / 400 dpi and a reading equal to MF counts (row stays orange). Count split by OCR (`18` + `PALLETS`) is joined; DG from the picture (`UN NO/CLASS:1993/3`) | 2026-12-17 (job-20) |
| DG written `UN NO/CLASS:1993/3` | `find_dg` (this skill's `build_edi.py`) = CLASS 3 UN 1993 (was CLASS 1, no UN) | 2026-12-17 (job-20) |
| DG typed with an extra S, `CLASSS 3 / UN 1234` (red FreeText on an ARRIVAL NOTICE) | user: "CLASS เท่านั้น" — only `CLASS` is correct. `find_dg` keeps the word as typed (`CLASSS 3 UN 1234`) and build_report marks DG ⚠ `DG สะกดผิด (ต้องเป็น CLASS)`, on whichever side (ENTER or MF) has it. `_DG_TOK` (`CLASS+`) still removes it from DESC so DESC is not flagged twice | 2026-12-17 (job-20, recheck) |
| **Excel ENTER** `AMENDMENT # <MB/L>.xlsx` (Quality "= AS PER ATTACHED SHEET =": per B/L a block — count row B=number C=unit D=G.W. E=KGS, CBM row, MARKS in column A, DESC in B–C, then `CONSIGNEE :` / `CONT.NO.:` / `B/L NO.:`) | `is_xlsx_attached` takes it out of the MF list; `parse_xlsx_attached` reads it and its B/Ls **replace** the OCR records of the scanned pages (not orange; note `[ENTER ไฟล์ Excel … (หน้าสแกน n ใน PDF)]`) | 2026-12-18 (job-21) |
| **DP WORLD** letter (`CNEE :` value 8pt above the label; Marks and Nos / DESCRIPTION OF GOODS with the count as first line / Gross Weight / MEASUREMENT; `"CY-CY"`) | profile `DP WORLD` (`row_tol` 10, QTYDESC) | 2026-12-18 (job-21) |
| **MTB LOGISTICS** "AMENDMENT" (label x 52, value x 300 on the same row; DESCRIPTION on 2 lines; no container) | profile `MTB LOGISTICS` (rx + rx_ml) | 2026-12-18 (job-21) |
| **MACPRO EXPRESS** "INWARD MANIFEST" (landscape; `S :` / `C :` 3-line consignee / `N:`; `10` + `PALLETS` on 2 lines; row `CONTAINER: …/0 PACKAGES/0.000 KGS` is not cargo) | profile `MACPRO INWARD MANIFEST` (xcuts; sig with look-aheads because line order varies) | 2026-12-18 (job-21) |
| **SAMSUNG SDS** "Amendment of Manifest" (`CONSIGNEE : name`; `1,234.000` `KGS. 12.340` `CBM.` on one row; `CONT:`; `STATUS : ลากตู้ D/O PAY …`) | profile `SAMSUNG SDS` | 2026-12-18 (job-21) |
| **Expeditors** with a 40-line SHIPPING MARK cell and the STATUS box on page 2 (no "Page 2 of 2") | `_apply_cells`: a cell taller than 300pt is used when no other label is inside it ; a no-B/L page with the same profile as the page before belongs to that B/L | 2026-12-18 (job-21) |
| **DSV** AMENDMENT with `PKGS TYPE` / `WT & DIMS` routed to SHARED_DSV (count read, weight not) | profile `DSV WT&DIMS` now also runs when only G.W. is missing; consignee cut before `HOUSE B/L NO.` | 2026-12-18 (job-21) |
| **LX Pantos**: count `123` right-aligned left of the `NO PACKAGES` header; `ลากตู้` printed on the CONTAINER NO row (no STATUS label) | layout J (`build_edi.py`): a bare number ≤45pt left of the column with text in the column on that row = count ; status from the CONTAINER NO row | 2026-12-18 (job-21) |
| DG written `UN NO: 1234CLASS 8` (CLASS glued to the UN number) or `CLASS NO.:6.1  UN NO.:1234` in MF | `DG_RE` / `find_dg` (`build_edi.py`) accept `UN NO`, `CLASS NO.` and CLASS right after a digit ; ENTER DG is also read from its own (boxed) DESC when no red note gives it — was a false "MF has no DG" (SWVG) and missed DG in job-06 | 2026-12-18 (job-21) |
| DESC with a transit sentence (`“ INTRANSIT CARGO TO LAOS VIA …”` vs MF `IN TRANSIT SHIPMENT FROM … TO LAOS …`) | the transit sentence is removed on both sides before the DESC compare (checked in TRANSIT / CARGO MOVEMENT) | 2026-12-18 (job-21) |
| **NAMYONG WORLDWIDE EXPRESS** (box CONSIGNEE with the name under the label, BILL OF LADING NO. / CONTAINER STATUS `CY---CY` on the right, yellow `Class` / `UN` cells, table MARKS & NUMBERS / QUANTITY / DESCRIPTION / GROSS WEIGHT / MEASURMENT without units) | profile `NAMYONG WORLDWIDE EXPRESS` with `letter: True` (page_kind → LETTER, because the B/L is not in the table); `rx_ml` now also takes CONS and DG. The DG cells were empty in the sample: DG reading not yet proven on a real page | 2026-12-22 (job-22) |
| **CPS Shipping** ATTACHED SHEETS (title, table header and red `TERM CY/CY` are drawn, no text; `CONSIGNEE [n]` / `CTRN NO` / `B/L NO`, several B/Ls per page) | `parse_label_attached` works without the header (columns from the first `n CARTONS` row); drawn STATUS read by OCR inside that B/L's block | 2026-12-22 (job-22) |
| ARRIVAL NOTICE / B/L COPY with a red `CY/CY` printed in the middle of the cargo area | counted as the customer's STATUS (the form's own CY/CY sits on the Total row) | 2026-12-22 (job-22) |
| Scan quirks: `ENTER B/L STATUS :` with a Thai value → STATUS unreadable, orange (not the text `ENTER STATUS`); `20. eeee` without CBM right of G.W. = MEAS; `sø.øeøø CBM` = 50; `03 PIECE` (first digit lost) → `TOTAL: 123 PIECES` of the rider if it ends with the digits read, else empty | `_ocr_blform_lines` + OCR merge | 2026-12-22 (job-22) |
| MF `TEMPERATURE OF 2'C DEGREES OF CELSIUS` in DESC | `_TEMP_TOK` accepts `'C` before DEGREES | 2026-12-22 (job-22) |
| B/L number with a letter inside (`HASLJ0J000000000`, Japanese port code) | `BL_TXT_RE` / `BL_IN_TXT_RE` accept digit+letter after `HASLJ`; before, the page was read but its B/L showed as "no ENTER" | 2026-12-24 (job-23) |
| Text in the cargo area **struck out** with a red line through the letters (or StrikeOut) | `drop_struck`: not compared, note `ลูกค้าขีดฆ่า: …`; a line under the letters is still an underline mark. MARKS struck out completely = no MARKS (MF empty / N/M / NO MARKS is a match) | 2026-12-24 (job-23) |
| Red-boxed goods name with 1–3 more words than MF (`ABC SCRAP` vs `ABC`) | DESC mismatch (MF is missing a word); quantities, labels, totals, `PAY DO …` are still allowed extras | 2026-12-24 (job-23) |
| **LX Pantos** with the CONSIGNEE label indented (x 83) | layout J (`build_edi.py`): labels up to x 100 | 2026-12-24 (job-23) |
| **NIPPON EXPRESS** letter drawn as outlines (no text layer) | `_ocr_nippon_lines` repairs the OCR (pieces read the same at 200 and 400 dpi, missing `W/T:` label), then profile `NIPPON EXPRESS` | 2026-12-24 (job-23) |
| `ENTER : CY 21/12/26` = STATUS CY ; boxed `SOC` in the MARKS column = MARKS ; MF unit `CA (CAN, RECTANGULAR(s))` = `TIN CANS` ; count unreadable on a scan → `TOTAL PACKAGES: n TIN CANS` in DESC | `STATUS_KW` / `clean_status`, `parse_blform`, `canon_pkg`, OCR merge | 2026-12-24 (job-23) |
| MF as **.xlsx** (or .xlsx content named .xls) | `_xlsx_rows` in `build_edi.py`; same result as .xls | 2026-12-24 |
| An EDI **report** put in as the MF | `is_edi_report`: skipped with a message; no MF left = clear Thai error, not a traceback | 2026-12-24 |
| Summary cell of an OCR row | only `⚠ อ่านด้วย OCR/ตรวจด้วยตา` (user, 2026-12-24); the rest moves to the start of the note as `สรุป: …`. B/L not in MF = `⚠ ไม่มี M/F` (critical, red), MF B/L without ENTER = `⚠ ไม่มี ENTER` | 2026-12-24 |
| **LA ONG P LOGISTICS** letter (label / `:` / value, table MARKS / NO.OF PKGS. / DESCRIPTION OF GOODS / GROSS WEIGHT with CBM under the weight) | profile `LA ONG P LOGISTICS` | 2026-12-25 (job-24) |
| **OCEAN AIR INTERNATIONAL** letter (`** CY/CY **` at the end of the description, text after the dashed line is still goods) | profile `OCEAN AIR INTERNATIONAL` | 2026-12-25 (job-24) |
| Heung-A **CARGO DELIVERY ORDER** used as ENTER (no SHIPPER'S LOAD; a big typed text box over the goods, e.g. `status as CFS to CFS`) | BLFORM; weight row + `Kind of packages` label replace the SHIPPER'S LOAD row; only the box's own text is dropped, form lines under it are kept; `TO ORDER OF` bank = Notify name | 2026-12-25 (job-24) |
| **H & FRIENDS** with `WEIGHT:` / `CBM.:` titles; short first description line (`n BUNDLES OF`) | profile `H & FRIENDS GTL` (`hdr_tol`, `desc_left`) | 2026-12-25 (job-24) |
| Typed `CY-CY` (dash) on a B/L page | STATUS CY | 2026-12-25 (job-24) |
| **ENTER with two vessels in one PDF** (MF of one vessel only) | an ENTER B/L 1–2 characters away from an MF B/L is NOT taken as a typo / OCR misread when its containers and consignee belong to another cargo (`_bl_other_cargo`); the row of a B/L not in MF gets the note 'other voyage' (`note_other_vessel`) | 2026-12-25 (job-25) |
| **One typed box over a B/L** with ≥ 4 labels (`QUANTITY: … / CONSIGNEE: … / MARKS: … / GROSS WEIGHT: …`) on a scanned page | `typed_sheet`: the typed values are what the customer ENTERs and replace the printed ones; the typed box is hidden before OCR (`ocr_source`, also used by the web page) and red strike-outs on that page are not red boxes (job-26) | 2026-12-25 (job-25) |
| Scanned page whose text is only the scanner's hidden OCR layer and has no valid B/L no. | SCAN → own OCR (`_scan_text_no_bl`), also ATTACHED RIDER pages | 2026-12-25 (job-25) |
| **GLOBAL BANGKOK TRANSPORT** / **CHIEF OVERSEA** letters (ORCA layout); STATUS is a loose `**CY/CY**` or `CY/CY` + Thai text | LETTER | 2026-12-25 (job-25) |
| **XCE LOGISTICS** landscape AMENDMENT table (`**STATUS : CY/CY …`; HS code alone on a line under the goods is DESC) | TABLE | 2026-12-25 (job-25) |
| Scanned B/L whose container no. has digits read as letters (`ABCU1te4567`) | `_ocr_cont_missing`: taken as the MF container only when every digit that was read is equal, at most 3 are unread and just one MF container fits; one different digit = still reported | 2026-12-25 (job-26) |
| **UNITHAI / United Thai Logistics** Thai letter (`CONSIGNEE จากเดิม: A … เปลี่ยนเป็น: B`, `MARKS:`, `PKGS: n CARTONS n KGS n CBM` on one line) | LETTER + `_letter_change`: consignee = the name after `เปลี่ยนเป็น`; Thai font may decode ่ as another letter | 2026-12-25 (job-27) |
| Typed `Description: …` (one or more lines) on an ARRIVAL NOTICE that also has red boxes | the typed description is what the customer ENTERs and replaces the text in the red box (`_apply_labelled_annots`); the printed text is still used for DG | 2026-12-25 (job-27) |
| Typed `CY  D/O-LCB`, `… สถานะ CY` | STATUS CY (`STATUS_KW`) | 2026-12-25 (job-27) |
| MF glues UN to the last word (`… ABCUN 1234 CLASS 9`) | removed by `_DG_TOK` before the red-box DESC comparison | 2026-12-25 (job-27) |
| Scanned B/L with the consignee highlighted / boxed (label not seen by OCR, printed name taken as handwriting) | label placed from the E.T.A row (`_fix_an_labels`), capital-letter lines under it are kept; package type and DG missing in the first OCR pass are taken from the 200 / 400 dpi passes | 2026-12-25 (job-27) |
| **SIMBA LOGISTICS** scanned letter (`CONSIGNEE :`, `GROSS WT. :`, `MEASUREMENT:`, `STATUS:` labels, then SHIPPING MARK / QUANTITY / DESCRIPTION table) | SCAN + `_ocr_letter_table` fills only the empty fields; a Thai STATUS that OCR cannot read is reported as a stamp to check by eye | 2026-12-27 (job-28) |
| Scanned B/L with the consignee struck out and a coloured box holding the new name next to it (flattened) | `_ocr_callout_cons` uses the name in the box | 2026-12-27 (job-28) |
| ATTACHED RIDER whose description column starts left of x=250 | the MARKS column ends where the description starts (`parse_rider`); red boxes on a scanned RIDER are read too (`_rider_boxed`) | 2026-12-27 (job-28) |
| STATUS pasted on a B/L COPY as a small **picture** of red text (`Status : CY-CY`, not text, not a Stamp) | `image_status`: OCR of ink-coloured pictures in the lower part of a BLFORM page, only when no other STATUS was read; accepts CY / CFS / FCL / LCL only | 2026-12-29 (job-29) |
| `== AS PER ATTACHED SHEET ==` page of one B/L (title + `B/L NO`, then only marks text; typed or scanned with `CNEE:` / `MARK` lines) | `_attached_sheet_text` / `_use_attached_sheet`: the text replaces `AS PER ATTACHED SHEET` in MARKS (or DESC); a scanned sheet is used only when its first 30 characters equal MF, otherwise the row stays orange | 2026-12-29 (job-30) |
| **HELLMANN** letter with bracketed heads (`[ MARKS ]` / `[ NO PACKAGES ]` / `[ DESCRIPTION OF GOODS ]`, row `GW. n KGS. MEAS n CBM`) | profile HELLMANN; brackets around a head are ignored. The WIDE LOGISTICS signature now needs a word boundary (it also hit "WorldWIDE Logistics") | 2026-12-30 (job-31) |
| **GEODIS** `Sea Freight Summary Manifest` (landscape: Ship No / Wgt-Vol-Pkg / Consignee / Origin / Dest / Goods Description / Marks & Numbers; STATUS line under the table) | profile GEODIS with fixed column edges, before STAR CONCORD (same title, other column order) | 2026-12-30 (job-31) |
| **NIMBLE** `CONFIRMATION D-O / AMENDMENT` (REF BL NO. / STATUS / CONSIGNEE labels, 5-column table, numbers without units) | profile NIMBLE LOGISTICS; `G.W. :` / `N.W. :` lines in the marks column stay in MARKS | 2026-12-30 (job-31) |
| **MN LOGISTICS SOLUTION** letter | same layout as T.V.L. GLOBAL LOGISTICS (shared profile) | 2026-12-30 (job-31) |
| Notes that are not STATUS / DESC: a typed `GRAND TOTAL …` box or a remark on a DSV page; deposit / D/O pick-up lines under a typed STATUS; `D/O No.: <B/L>` under a letter table | DSV: the form's own `STATUS:` line is used; the other lines are dropped from DESC | 2026-12-30 (job-31) |
| STATUS typed as `CY-BKK`; stamp picture `ENTER B/L (CY)` | = CY | 2026-12-30 (job-31) |
| Printed `N/M` struck out and new MARKS typed in red (no box) | the red text = the customer's MARKS | 2026-12-30 (job-31) |
| Attached sheet titled only `ATTACHED SHEET` + `B/L NO:` with `SHIPPING MARK:` lower on the page | `_attached_sheet_text` (heading up to 200 pt below the title) | 2026-12-30 (job-31) |
| Scan: label Consignee unread, `CO., LTD.` taken as the label; MEAS. `25 .eeøe` | name from the red box; e/ø after the point = 0 | 2026-12-30 (job-31) |
| Scanned multi-B/L sheet (KR "AS PER ATTACHED SHEET", CONSIGNEE / CONT.NO. / B/L NO. per block) where OCR reads the last letter of a sub-B/L as a digit (`…2727I` → `…27271`) | `_ocr_suffix_eq`: that reading equals the sub-B/L exactly (was distance 1 to every sub-B/L A–I and the master, so the page was taken as a copy of the master and …I had no ENTER) | 2026-12-17 (job-20) |
| **LX Pantos** "AMENDMENT OF MANIFEST OF": `3` and `CARTONS` are two texts with slightly different y (`CARTONS` first) | layout J joins every text of the NO PACKAGES column on that row, left to right (count was empty) | 2026-12-17 (job-20) |
| **ORCA FORWARD** (letter "ARRANGE TO AMEND MANIFEST AS WELL AS DELIVERY ORDER", one B/L per page: `STATUS : CY/CY` on the FROM line, `B/L NO.:` + `CONTR.` (2nd container printed under the 1st), table MARKS AND NOS. / NO.OF P'KGS / DESCRIPTION OF GOODS, `GROSS WT. =`, `CBM. =`, `CNEE :`) | LETTER label/value — read correctly with no code change (tests/job-03). ORCA sends **one PDF per B/L** (`sfimmblcover_attach01*.pdf`): merge them into one ENTER.pdf in the scratchpad and pass `--enter`. Web page: repo `Rattanao/Orca` (`docs/`), synced into the combined site `Rattanao/Check-MNF-Forwarder` as `tools/orca/` by `sync.sh` | 2026-11-11 |
| **STAR CONCORD** ("Sea Freight Summary Manifest": BILL NUMBER / WGT / VOL / PKG / CONSIGNEE / ORIGIN/DEST / MARK / GOODS DESCRIPTION, `STATUS :`, `Cargo movement = 7`) | LETTER + profile; `MOVEMENT` rx gives the customer's cargo-movement code | 2026-11-24 |
| **NEW HANYUAN LOGISTICS** (MARKS / NO. OF PKGS. / DESCRIPTION, `CNEE :`, `… KGS`, `… CBM`, `STATUS :`) | LETTER + profile | 2026-11-24 |
| **NIPPON EXPRESS** (SHIPPING MARKS / QUANTITY & DESCRIPTIONS / CONSIGNEE, `PKG :` `W/T :` `M/M :`, `SERVICE TYPE :`) — B/L suffix letter typed as a separate red FreeText after the B/L (`…0966` + `A`); page "ATTACHED SHEET (DESCRIPTION)" fills the description of the B/L already read | LETTER + profile (`skip` option) | 2026-11-24 |
| **SINTOP INTERNATIONAL** (header line `MARKS :` then columns by x: marks / pkgs / description / G.W.+M.) | LETTER + profile `bands` | 2026-11-24 |
| ARRIVAL NOTICE **scanned** (no text layer) | SCAN → OCR → same BLFORM reader on OCR lines (garbled labels fixed, `PACKAGESi SHIPPER'S LOAD` split); falls back to the old OCR reader when pkgs/G.W. are not found (tilted scans) | 2026-11-24 |
| ARRIVAL NOTICE with the **scanner's own OCR text layer** (B/L `HASLS0000■000000`, `SHIPPERIS LOAD`) | `■` resolved against MF B/Ls (one match only) → BLFORM; row orange like OCR | 2026-11-24 |
| ATTACHED RIDER `<< Description Information >>` | replaces `AS PER ATTACHED DESCRIPTIONS` of that B/L | 2026-11-24 |
| **MAXTOP LOGISTICS** ("AMENDMENT OF MANIFEST", MBL NO / HBL NO; table MARKS / NO OF P’ KGS. / DESCRIPTION OF GOODS; `CONSIGNEE NAME:`, `STATUS : CY/CY`, `CONTAINER NO :`, `GW : … KGS`, `CBM : … CBM`) | LETTER + profile | 2026-11-24 (job-05) |
| **SINO LOGISTICS** (same "ARRANGE TO AMEND MANIFEST AS WELL AS DELIVERY ORDER" letter as ORCA, `CNEE` + `: name` on the next pt) | LETTER label/value; a line starting `:` ends the goods table | 2026-11-24 (job-05) |
| ECONIC LOGISTICS letter, H & FRIENDS, "WE SHOULD VERY MUCH APPRECIATE … AMEND THE CONSIGNEE AND DESCRIPTION" letter | read with no change (job-05) | 2026-11-24 |
| ARRIVAL NOTICE / B/L COPY whose scanner text layer is unreadable (`HASLKO000LOO00L0`, no MF B/L exactly on the page, one MF B/L within 2 characters) | page re-read with Windows OCR (`_needs_ocr`) → BLFORM reader | 2026-11-24 (job-05 p10) |
| Letter fixes from the user's screenshots (2026-11-25, job-06): **CARGO NETWORK** `5,251` / `CARTONS` on two lines (header `MARKS & NOS. QUANTITY` is one text line) and **SVI/ISC** `19` / `Pallets` (header `NO.OF` / `PACKAGES` on two lines) → a bare number with a package word right below is the count; 2nd header row `WEIGHT(KGS.) MEAS.(CBM)` / `GOODS (KGS) (M3)` is not goods; **ABC/XYZ** `CONSIGNEE:` with a far-right `QUANTITY 38 CASES` → right-side value must be within 100pt, else the line below; `QUANTITY 38 CASES` / `Quantity : 1105 CARTONS` = package count; `MEAS. 29.6200 CBM.`; **WISMA** `11,080.000 KGM.` (KGM = KGS), `(TOTAL : NINETY …)` ends the table; **CARGO SERVE/ORCA-type** `GROSS WT. = 9,550.000 KGS.` printed under the table wins over `IN 900KG (NET)` in the description, `10 IBCS` (IBC; MF `WA (INTERMEDIATE BULK CONTAINER(s))` = IBC); **Masterwork** `AS THE SHIPMENT TERM…` ends the table | LETTER reader rules | 2026-11-25 |
| **KUEHNE + NAGEL** "CORRECTION MANIFEST" (monospace, columns separated by long spaces; page 1 `MBL NO. : HASL…`, `CONSIGNEE` + name below, `MOVEMENT : CY/CY`; page **ATTACHMENT**: one block per container `SKHU0000000  1 40' HC  CONTAINER SAID TO CONTAIN:  8214.350  66.514` / `SEAL NO.…  1730 CARTON(S)` / `ABC  ABC ARTICLES` / `HS CODE`, `TOTAL: 13252 CARTONS`, total row `4 40' HC … 33223.217 264.396`). No web checker existed for it. | own reader `parse_kn_page` (MARKS = left column words, DESC = right column words, both de-duplicated; containers from every block; pkgs from `TOTAL:`; G.W./MEAS from the total row) | 2026-11-25 (job-06 HASLS00000000000) |
| **GENIUS INTERFREIGHT** (`CONSIGNEE NAME :` centred, name on the next line; MARKS / NO.OF PACKAGE / DESCRIPTION OF GOODS in 2 sub-columns / WEIGHT, `3,783.00` `KGS` / `27.600` `CBM` as separate pieces, Thai note `*** ชื่อผู้รับมัดจำตู้ …` inside the table) | LETTER + profile `bands` + `skip` | 2026-11-25 |
| **SHIP MASTER** AMENDMENT table (B/L NO / MARK & NO / QUANTITY / DESCRIPTION / CONSIGNEE / `G.W.` / HB/L NO, `***ลากตู้***` `1X20'DC` `CY/CY` at the end of DESCRIPTION, `CREATED BY :` footer) | TABLE (`G.W.` accepted as weight header; those 3 lines → STATUS, not DESC; `CREATED BY` ends the table) | 2026-11-25 |
| Letter page 2 with no B/L (`Page 2 of 2`, e.g. `CY-CY (ลากตต)`) | STATUS / containers go to the B/L of the page before | 2026-11-25 |
| **M INTER-CORP LOGISTICS** INBOUND CARGO MANIFEST (`** STATUS: CY/CY **` in DESC, extra containers on lines under `CNTR NO:`, MF `100%` cells) | SHARED_CMS → layout F of the re-synced build_edi.py — 9/9 B/Ls pass (1022076, A–H), same as the user's M-INTER web page | 2026-11-25 (job-06) |
| **LEO GLOBAL** (wide table D/O NO. / MARKS & NUMBERS / QUANTITY / DESCRIPTION / CONSIGNEE / WEIGHT/VOLUME / HB/L NO., many sub-B/Ls over 5 pages, B/L printed `HASLC000000000` + `29A` on the next line) | TABLE (WEIGHT/VOLUME accepted as G.W. header; description text that spills into QUANTITY moved back to DESC) | 2026-11-24 (job-06) |
| AMENDMENT table "B/L CHANGE NO. / … / HB/L NO" without CNTR/STATUS lines (SHENZHEN JW agent: `HASLC0000000` + `2029A`) and **BUGATTI** (`Page 1 of 1` above the table, `MARK & NUMBER`) | TABLE — B/L tail of up to 6 chars on the next line joined while the B/L is shorter than 16 | 2026-11-24 (job-06) |
| **FUKUYAMA GRAND / INTERCOSPED** ("WE SHALL BE OBLIGED IF YOU KINDLY AMEND THE FOLLOWING MANIFEST…", MARKS / NO.OF PACKAGES / DESCRIPTION OF GOODS / GROSS WEIGHT / MEASUERMENT, `CNEE :`, `STATUS * CY *`) | LETTER + profile | 2026-11-24 (job-06, also job-02 p5) |
| Letter with **two B/Ls** on one page (ABC CHEMICAL: `ENTER B/L …5764` … `____` … `ENTER B/L …5764A`, labels `NO OF P’KGS:`, `G.W.:`, `MEASUREMENT:`, `DESCRIPTION OF GOODS :` value on next line) | `_letter_blocks` splits by the first line of each B/L (needs ≥2 consignee labels) | 2026-11-24 (job-06) |
| Letter with the **B/L NO. left blank** (EXTRA MARITIME) | matched to an MF B/L without ENTER by G.W. + (pkgs or ≥2 consignee words), only when unique; row orange + note | 2026-11-24 (job-06) |
| Blank separator pages in scanned bundles | kind BLANK — skipped, listed, not "unreadable" | 2026-11-24 (job-06: 54 pages) |
| Scan pages that are copies of a B/L already read from text, or page `2/3` "MARKS (ต่อ)" after a letter | page added to that B/L, not "unreadable" | 2026-11-24 |
| Scanner text layer B/L with 0→8 errors (`HASLC00000000000`) | lookalike digits (0/8, 6/8, 1/7…) cost 0.5 in the B/L distance → re-read by OCR | 2026-11-24 |
| OCR B/L unreadable or ambiguous (`HASLce1261æe11e`, `HASLC0000000000THSC`) | containers on the page and the MF consignee name decide; lower-case `HASLc` accepted | 2026-11-24 |
| ARRIVAL NOTICE with count glued to the label (`8 TANK SHIPPER'S LOAD…`) | split before reading (used to crash) | 2026-11-24 |
| Scanned ATTACHED RIDER `<< Mark Information >>` | OCR → its marks replace `AS PER ATTACHED RIDER` of the same B/L (B/L on the rider may be read as `HASL1022611øe793` — letter after HASL lost) | 2026-11-24 (job-05 p18) |
| Scanned ATTACHED RIDER `<< Description Information >>` | OCR → `parse_rider` on the OCR lines; its description replaces `AS PER ATTACHED DESCRIPTIONS` | 2026-11-27 (job-07 p18) |
| **CK LINE (THAILAND)** AMENDMENT (one-row table B/L NO. / D/O NO. / CONSIGNEE / MARKS & NUMBER / QUANTITY / DESCRIPTION / `G.W` / `Measurment`; values left-aligned under centred titles; total row ~200pt lower) | LETTER + profile `CK LINE` with `'gap': 60` (new profile key: stop reading at a vertical gap) — before, CNEE was read as `MARKS & NUMBER` | 2026-11-27 (job-07 p12, also job-02 p3) |
| **EXTRA MARITIME** letter with a table (Marks & Number / Nbr of Pkgs / Description of Goods / `Gross Weigh Volume` = one title over `12,600.00` and `30.000 CBM`) | LETTER + profile — before, G.W. was read as 30 | 2026-11-27 (job-07 p14) |
| **RICH FREIGHT FORWARDER** `*** ATTACHED LIST ***` (Page 2/2: MARKS / NO.OF PACKAGES / DESCRIPTION OF GOODS / GROSS WEIGHT / MEASUERMENT, then `CNEE :`, `DO NO. : <B/L>A`, customer FreeText CTN/STATUS box over the CNEE line) | LETTER + profile; a form line that starts left of a FreeText box and is not its text is kept (`in_annot`) | 2026-11-27 (job-07 p19) |
| **UNICORN GLOBAL LOGISTICS** AMENDMENT with `B/L CHANGE NO.` (no HB/L NO) | no longer routed to SHARED_AGN (layout D misread it) — TABLE + the UNICORN profile; `***јѥдшѬҖ***` = ลากตู้ | 2026-11-27 (job-07 p26) |
| **Sahathai Terminal** (สหไทย) "pre-lading manifest" letter (Consignee Name / No of package / Description of goods / G.W. / Mark & No.; `Meas.` printed under G.W.; `(HEAD OFFICE)` on the line under the name) | LETTER + profile `SAHATHAI TERMINAL`; `(HEAD OFFICE)` / `(BRANCH …)` joined to the name | 2026-11-27 (job-07 p27) |
| MF that prints the **container count `X1` / `X2`** as the first line of the description column (SAWASDEE DENEB 2612S) | `X<n>` removed from MF DESC when n = the B/L's container count — **user confirmed: ignore X1/X2, not a mismatch** (later the MF may print the container size too, e.g. `20'X1`; wait for the user's instruction before changing) | 2026-11-27 (job-07) |
| ENTER package `FLEXIBAG` / `FLEXITANK` | kept apart: FLEXIBAG ≠ FLEXITANK (user, 2026-11-27) | 2026-11-27 (job-07 p10) |
| STATUS typed `ลากตุ้` (ุ instead of ู) | repaired to ลากตู้ = CY | 2026-11-27 (job-07 p32) |
| ENTER `CL9` / `CL 9` / `CL.9` vs MF `CLASS 9` (user: "CL ก็คือ CLASS ถูกต้อง") | `apply_bundle_rules` turns `CL n` into `CLASS n` in ENTER DESC/MARKS (also the red-box text) only when that B/L's MF has `CLASS n`; ENTER DG gets the CLASS from it. Regression: job-07 13 cells (1002364 DESC now matches, 3 DG B/Ls show CLASS 9), job-01…06 0 | 2026-11-27 (job-07 p6, p7, p16) |
| **KODAI** Thai letter `ขอแก้ไขรายละเอียดในB/L` (lines `MARKS.: … / NO. OF PACKAGES: … / DESCRIPTION: … / CONSIGNEE: … / WEIGHT: … / STATUS: …`) | LETTER + profile `KODAI` (rx only; `_apply_rx` now also takes MARKS / DESC / CONT) | 2026-11-30 (job-08 p1) |
| **HITACHI TRANSPORT SYSTEM VANTEC** letter (MARK& NOS. / PACKAGES / DESCRIPTION OF GOODS / G.W. / CONSIGNEE; MEAS. as `(18.08M3)` under G.W.) | LETTER + profile `HITACHI VANTEC` | 2026-11-30 (job-08 p2) |
| **DSV AMENDMENT OF MANIFEST, `WT & DIMS` layout** (Mark & Numbers / PKGS TYPE / DESCRIPTION OF GOODS / WT & DIMS; values left-aligned) | still SHARED_DSV; when the DSV reader gets no PKG and no G.W., profile `DSV WT&DIMS` (new key `xcuts` = fixed column edges) reads the page, DG from DESC; container `SKLU…(20GP)` in DESC moves to CNTR | 2026-11-30 (job-08 p4-5) |
| **MJ LOGISTICS** `Enter BL` (label, value on the next lines: Consignee Name / Shipping Mark / No. & Kind of Container / Packages / Description of Goods / Gross Weight / CBM / Status; right column Container No.) | LETTER + profile with new key `blocks` (`_apply_blocks`, `split`: right column x ≥ 380) | 2026-11-30 (job-08 p12) |
| **WIDE LOGISTICS** `FOR AMENDMENT OF BILL OF LADING` (MARKS / PACKAGES / DESCRIPTION / WEIGHT / CBM) — the customer **pasted a screenshot of the B/L over the table**; the text underneath is an old template (other values) | `page_lines`: a large image drawn **after** text, over cargo text (KGS/CBM/PALLETS…), whose OCR words mostly differ from the text under it, **hides** that text → those lines are dropped, the image is OCR'd (`img_ocr`), `page_kind` ignores OCR'd image text, rows orange; profile key `img_table` → `_apply_img_table` (G.W./CBM by unit, OCR 0→e/o, 5→s; PKG from `15 PALLETS … OF`; MARKS left ~25% up to `// CONTAINER NO //`; DESC middle) | 2026-11-30 (job-08 p13-16) |
| ATTACHED RIDER `<< Container Information >>` (container list) | containers on a rider page are added to the B/L | 2026-11-30 (job-08 p26) |
| Rider DESC `*TRANSIT CARGO …` / `** 09-…` / `*** EMAIL : …` | the rider description no longer stops at `*` lines (MF keeps them in DESC; ENTER may be longer than MF) | 2026-11-30 (job-08 p7) |
| Customer typed `Enter BL cargo movement 7 /cy` on the B/L (to Laos) | `CARGO MOVEMENT n` anywhere in ENTER text = ENTER movement → Laos rule compares it | 2026-11-30 (job-08 p10) |
| MF CONSIGNEE = name + address (`ABC CO.,LTD. (street, town, MYANMAR) …`), ENTER name only | ENTER name that starts the MF consignee = match (note shows the address) | 2026-11-30 (job-08 p6) |
| ENTER gives no MEAS. and MF MEAS. = 0.000 | match (nothing on either side) | 2026-11-30 (job-08 p1) |
| OCR `IJN: 3077` (UN read as IJN) | read as `UN: 3077`, so a scanned DG page is no longer warned as 'ENTER ไม่ระบุ UN' | 2026-12-03 (job-13 p1, also job-07) |
| **Scanned Quality/Able `= AS PER ATTACHED SHEET =` sheets** (several B/Ls per page: PKG / G.W. / CBM on top, MARKS left + DESC middle, then `CONSIGNEE :` / `CONT.NO. :` / `B/L NO. :`), scanned sideways | `_ocr_multi_layoutb` (OCR pre-pass, before single-B/L OCR): anchors = B/L numbers in the value column (the `B/L NO.` label may be lost); B/L picked by `_ocr_bl_pick` — OCR drops / misreads the sub-B/L letter (`…0000` `…00001` `…00000`), so near candidates are decided by the MF consignee words found in that block; G.W./CBM only from the right column (x>380; `457 200 KGS` → 457.200); OCR container with a bad check digit (`ALHU0000000`, `HLHU123ii67`) → the MF container of that B/L when ≤2 characters differ. The scanned cover letter (`B/L NO. HÄSLK…0000, A-O`) is attached to the master B/L (`_ocr_plain` strips accents) | 2026-12-04 (job-14 p4-9) |
| **GLOBELINK** `IMPORT MANIFEST` scan (Import N / Markings / Packages / Description / WT/M3; each B/L starts `DO No.: <B/L>`, consignee in large type at the bottom left of the block; cover `INWARD MANIFEST` = copy) | `_ocr_multi_globelink`; container from the header `Container No. ABCU 1234567/20DV` (space joined) | 2026-12-04 (job-14 p36-38) |
| **NEXUS EXPRESS** letter, scanned (CNEE : / MARKS&NO. / DESCRIPTION OF GOODS / GROSS WEIGHT / MEASUREMENT, `STATUS :LCL`) | a scanned non-B/L page now also runs the letter reader on its OCR lines; used when it gives consignee + G.W./PKG and the generic OCR reader found no consignee | 2026-12-04 (job-14 p39) |
| **ORIENT STAR** `AMENDMENT` (page `/Rotate 90` **and** text drawn sideways; columns CONSIGNEE / B/L NO. / MARK & NUMBERS / DESCRIPTION / QUANTITY / GROSS WEIGHT / MEASUREMENT; `ลากตู้` under MARK) | `_unrotate` uses the cropbox (unrotated) size — `pg.rect` is swapped on rotated pages and gave negative x; TABLE: a `B/L NO.` column right of CONSIGNEE is the B/L column; a Thai-only status word in any column = STATUS | 2026-12-04 (job-14 p15) |
| **LX Pantos** with DESCRIPTION OF GOODS at x≈312 (not 340) and `: *** ลากตู้ ***` printed ~6pt above `STATUS :` | layout J (this skill's `build_edi.py`): column edges from the header titles; a `: value` line just above a label is joined to that label's value | 2026-12-04 (job-14 p16) |
| **FUKUYAMA GRAND LOGISTICS** page 2/2 (MARKS / NO.OF PACKAGES / DESCRIPTION OF GOODS / GROSS WEIGHT / MEASUERMENT, `CNEE :`, `DO NO. :`, FreeText `CTN. NO.` + `STATUS :`; every text line drawn twice) | profile `FUKUYAMA` (MARKS keeps `REMARK`, as the MF does); identical lines at the same spot are kept once | 2026-12-04 (job-14 p47) |
| MF `*AS PER ATT ACHED SHEET*` (space inside the word) | the 30-character AS PER ATTACHED rule allows spaces anywhere in `ATTACHED` | 2026-12-04 (job-14 p10-14) |
| `HIGH TEMP. TYPE)(W85)` / `100KG/H … WATER BATH` in a description | not a reefer temperature: REEFER on either side needs a real value (`-18°C`, `+5 C`, `18 DEG C`) | 2026-12-04 (job-14 p16, p10-14) |
| DG written in a profile-read description (`(HZ-UN NO. 3082 / CLASS 9)` on the 3rd DESC line, MAXTOP) | `apply_profile` now finds DG in the MARKS/DESC it read (before: only in the letter reader's first line → false `ENTER ไม่ระบุ CLASS`); `find_dg` reads `UN NO. 3082` / `UN NO.: 2922` as the UN number (user confirmed 2026-12-04: `(HZ-UN NO. 3082 / CLASS 9)` is DG) — so ENTER `CLASS 9 UN 3082` vs MF `CLASS 9` now warns (MF lacks the UN): job-14 1 B/L, job-06 2 B/Ls | 2026-12-04 (job-14 p34) |
| MF .xls number cell with a zero-padded format (cell 123456, format `0000000`, shown `0123456` — a PO number continued on the next line) | `build_edi._xls_rows` writes the number as Excel shows it (`zfill` to the format length); before, the leading 0 was lost and MARKS showed a false mismatch (MF was correct) | 2026-12-04 (job-14 0222H) |
| `?` in MF CONSIGNEE / MARKS / DESC that ENTER does not have (MF `ABC?XYZ`, ENTER `ABC-XYZ` typed with a soft hyphen U+00AD that the MF system could not store) | user rule: a `?` in MF = broken character = **not matching**, red. The normal comparison drops punctuation, so it used to pass. `apply_bundle_rules` keeps the ENTER text in `e['qmark']` (before it is replaced by the MF text); `annotate_report` shows both cells red (ENTER name cut at the MF name length, U+00AD shown as `-`) and adds the field to the summary + console list | 2026-12-04 (job-14 0493) |
| Extra ARRIVAL NOTICE PDFs dropped into input/ next to the bundle (`<B/L>_AN (002).pdf`) | already joined into the bundle (pages 50-53) — job-14 keeps them | 2026-12-04 (job-14) |
| **Maxtop Logistics** `AMENDMENT OF MANIFEST` (MARKS / NO OF P’ KGS. / DESCRIPTION OF GOODS; under it `CONSIGNEE NAME:`, `STATUS :` `CY/CY`, `CONTANIER NO.:`, `GW :`, `CBM :`) | was taken as an ARRIVAL NOTICE because the description says `SHIPPER'S LOAD & COUNT` → an AMENDMENT OF MANIFEST page without ARRIVAL NOTICE / BILL OF LADING / PORT OF LOADING / PLACE OF RECEIPT is not BLFORM; profile `MAXTOP` | 2026-12-02 (job-12 p1-2) |
| **VELO GLOBAL** `AMEND MANIFEST` (B/L NO. / MARKS & NOS. / PACKAGES / CONTENTS / CONSIGNEE / WEIGHT / MEAS.; container + `CONTAINER NO : 1*40` in the CONSIGNEE column) | profile `VELO GLOBAL` | 2026-12-02 (job-12 p10) |
| **CRANE WORLDWIDE** `แจ้ง ENTER` (MARK / DESCRIPTION OF GOODS + NO.PACKAGES / GROSS WEIGHT/MEAS / CONSIGNEE; red FreeText containers) | profile `CRANE WORLDWIDE`; **white text on a white background is dropped** (hidden `LIMITED / BANGKOK / PM…` under MARK), unless it sits on a dark filled cell | 2026-12-02 (job-12 p14) |
| **LOGWIN** `Sea Import Cargo Manifest` (grey label bars, value under each label; CONTAINER row may be empty) | profile `LOGWIN`: `blocks` (split 300) + new **`bfirst`** (the first WEIGHT / VOLUME label wins; the CONTAINER row repeats them) | 2026-12-02 (job-12 p15, 17) |
| **QUANTERM** `AMENDMENT OF MANIFEST` (`CY/CY` alone top right; `CNEE : …` on the same line as `CBM. = 70.000`) | profile `QUANTERM` | 2026-12-02 (job-12 p18) |
| **Customer's own letter** `ENTER CONSIGNEE :` ( `CONSIGNEE :` / `MARK :` / `QUANTITY :` / `DESCRIPTION :` on several lines / `GROSS WEIGHT : …KGS / …CBM.` / `TERM : CY ลากตู้ …`) | profile `ENTER CONSIGNEE LETTER` (`blocks`); DESC temperature text `TEMPERATURE OF -18 DEGREES OF CELSIUS.` removed on both sides | 2026-12-02 (job-12 p22) |
| ARRIVAL NOTICE: red FreeText `Confirmed CY.` | STATUS CY | 2026-12-02 (job-12 p19) |
| OCR thousands split by a space (`17 760.eae KGS`) | read as 17,760.000 | 2026-12-02 (job-12 p6) |
| **H2O LOGISTICS** `AMENDMENT` (looks like AGN, so it is routed SHARED_AGN, but the B/L CHANGE NO. cell is empty — B/L + container + size are a red FreeText under the table; `G.W 15400 KGS.` / `24 M3.`; `***CY/CY ***`) | any SHARED record with no package count and no G.W. falls back to the page's profile (`H2O LOGISTICS`, `gap` 40 stops before the total row); a STATUS made only of B/L number + containers + size (`20ล`) is not a STATUS | 2026-12-01 (job-11 p31) |
| **ASAP LOGISTICS** (labels CONSIGNEE NAME / DESCRIPTION OF GOODS / SHIPPING MARK with values below; right side `NO. OF P'KGS: 2,520 CARTONS`, `G.W. :`, `MEAS :`, red `STATUS = CY`) | profile `ASAP LOGISTICS`: `blocks` (split 250) + new `bstop` (stop reading values at `WE HEREBY` / `FROM :`) + `rx` (blocks profiles now also run `rx`) | 2026-12-01 (job-11 p18) |
| **ITI LOGISTICS** (MARKS AND NUMBERS / No. of Pkg(s) / Description / Gross Weight / Volume; `CONSIGNEE : …` row under the header; `** STATUS : CY **`) | profile `ITI LOGISTICS` (the CONSIGNEE row is skipped from MARKS) | 2026-12-01 (job-11 p29) |
| ARRIVAL NOTICE: package count printed in two pieces (`39` + `2 PIECES`) ; lone `COC` after the container line | joined to `392 PIECES` ; `COC`/`SOC` is not MARKS | 2026-12-01 (job-11 p21) |
| ARRIVAL NOTICE: red FreeText over Consignee `ชื่อ-ที่อยู่ลูกค้าแก้ไขเป็น` + name on several lines | Thai label line skipped, name lines joined | 2026-12-01 (job-11 p16) |
| Boxed DESC vs MF with `SET AT TEMP:-25'C VENT:CLOSED` / `CARGO TRANSIT TO MYANMAR …` | `SET AT` removed with the temperature; `CARGO TRANSIT TO …` sentence counted as transit text (checked in TRANSIT) | 2026-12-01 (job-11 p4, p21) |
| OCR `40.0000 CB` (M lost) | accepted as MEAS. on scans | 2026-12-01 (job-11 p10) |
| **Konoike Asia** `ENTER MANIFEST DOCUMENT` (GROSS WEIGHT / MEASUREMENT / NO OF PACKAGES on label lines, then SHIPPING MARK + COMMODITY columns, red `STATUS : CY/CFS …`) | LETTER + profile `KONOIKE` (`min_hdr` 2) | 2026-11-30 (job-10 p9-11) |
| **db group** `ENTER` sheet (2-column table label / value, label centred in a tall cell) | LETTER + profile `DB GROUP`, new mode **`cells`**: value lines (x ≥ `vx`) between the same two table rules as the label; no rules → groups split by gaps > 15pt | 2026-11-30 (job-10 p14) |
| **Expeditors** `Please kindly amend manifest of mentioned B/L` (table CONSIGNEE NAME / SHIPPING MARK / NUMBER OF PACKAGES (S) / DESCRIPTION / TOTAL WEIGHT / TOTAL MEASURMENT + STATUS box) | profile `EXPEDITORS` (`cells`, vx 150). Red note `… REVISED EN` = customer will send a revised ENTER (PKG/DESC differ from MF) | 2026-11-30 (job-10 p23) |
| **SANKYU-THAI** `Amendment Letter` (Marks / No of PKG's / Description of Goods / G/W & M3 ; `Total : 8 PALLETS / … KGS / … M3`, `STATUS :` + FreeText `CY/CY`, `CONTAINER NO. :`) | profile `SANKYU-THAI`; a FreeText next to a bare `STATUS :` label is the STATUS (any profile with a STATUS rx) | 2026-11-30 (job-10 p30) |
| **Worldwide Logistics** `AMENDMENT OF MANIFEST` over several pages (`GROSS WT. =` / `CBM. =` only on the last goods page) | profile `WORLDWIDE LOGISTICS` + `rx_clear` (a page without the label clears the G.W. the letter reader guessed from `… ROLL/2,090.41 KGS`, so the next page fills it) | 2026-11-30 (job-10 p35-38) |
| **Consol Link / AGN** sheet with a red FreeText **list of containers** beside ATTN | that FreeText was read as STATUS → STATUS made only of container numbers goes to the containers; STATUS = value after the page's `STATUS :` label. Red `Temp -18C` in the DESCRIPTION column = REEFER, removed from DESC | 2026-11-30 (job-10 p3, p13) |
| DESC with a temperature instruction (`CONTAINER TO BE SET AT -18 DEGREES CELSIUS` in MF / `Temp -18C` in ENTER) | `_TEMP_TOK` removed from both sides; the rest equal = match (the temperature is checked in REEFER TEMP) | 2026-11-30 (job-10 p3) |
| **DSV** (`WT & DIMS`) with MARKS running below `SHIPMENT NO:` | profile skips `SHIPMENT NO` / `COST CENTER` instead of stopping there; `_fix_dsv` rereads the whole Mark & Numbers column | 2026-11-30 (job-10 p21) |
| ARRIVAL NOTICE: red box around the form's own `CY/CY` (Collect area) | the customer's STATUS (was ignored as template text) | 2026-11-30 (job-10 p6, 15-18, 39) |
| ARRIVAL NOTICE: box edge touching the next number (G.W. box ends where `140.0000 CBM` starts) | a box counts for a number only when it covers ≥ 30 % of that number's width | 2026-11-30 (job-10 p6) |
| ARRIVAL NOTICE: box around part of one word (`GOLD` of `BRAND/25KG/PR`) | word cut by character position, kept up to the separator (`/ - , ;`) | 2026-11-30 (job-10 p18) |
| **Scanned ARRIVAL NOTICE with pen boxes** (blue/red pen drawn before scanning) | `ink_rects`: coloured ink pixels grouped (gaps ≤ 3px, pieces ≤ 4pt apart merged) = customer boxes, same rules as PDF red boxes; OCR words made from OCR lines; `handwritten()` drops OCR lines written in pen (`ENTER ✓ ลาก`, `TO: K.…`); OCR `11,827.600 KG` (no S) accepted; `. HQX2` = container count; one OCR line `… KGS 58.0000 CBM` split by character position to see which number is boxed | 2026-11-30 (job-10 p7, 19, 22, 24) |
| Screenshot of a whole B/L cargo box pasted on a WIDE LOGISTICS letter | header crumbs (`Kind of packages…`, `ners or pkgs`, `& WEIGHT`, `Marks and numbers`, `01X20'DC`), container row and customer note `PICK UP D/O BKK` dropped; OCR `e` between digits = 0 | 2026-11-30 (job-10 p40) |
| **Several MF and ENTER files in one job** (MF-CFS_FORWARDER.xls + MF_CY.xls ; two ENTER PDFs) | every `.xls/.xlsx` in input/ is an MF (merged, file by file in name order, MF order kept; GRAND TOTALs added); every other PDF is ENTER, joined into one bundle (console shows which page range came from which file; report page numbers = joined bundle). `--manifest a|b` / `--enter x|y` also work. Web page: several files per kind (ENTERs joined to ENTER.pdf before OCR) | 2026-11-30 (job-09) |
| **AC Service & Transport** letter (Marks / Packages / Description / G.W. / Measurement) | LETTER + profile `AC SERVICE` | 2026-11-30 (job-09 p10) |
| **G3 Glogistics** `AMENDMENT OF MANIFEST OF` (MARK / NO PACKAGES / DESCRIPTION OF GOODS ; `( WEIGHT : … KGS. / MENS : … CBM. )`) | LETTER + profile `G3 GLOGISTICS` | 2026-11-30 (job-09 p13) |
| ATTACHED RIDER whose description says `SHIPPER'S LOAD, COUNT & SEAL` | still RIDER (was taken for a B/L form) when the page has `B/L NO :` and no ARRIVAL NOTICE / PORT OF LOADING | 2026-11-30 (job-09 p7) |
| **Scanned MARK&NO. sheet stamped `REVISED`** (Gateway; replaces a text page of the same layout) | `_revised_markno`: matched to the text MARK&NO. page whose G.W. lines sit at the same height with the same numbers; B/L numbers taken from that page by position (OCR garbles them); the revised MARKS / DESC / PKG / G.W. / MEAS. / CNTR replace the old values; rows orange + note `ใช้ค่าจากหน้า n (สแกน ประทับ REVISED …)` | 2026-11-30 (job-09 p27 → p32) |
| Scanned copies of multi-B/L attachment pages that were also sent as text (Quality A–K, sideways scans) / a scanned cover letter of a master B/L whose subs are in MF | counted as copies when the OCR text contains B/L numbers already read (or the master of read sub-B/Ls) — no longer "unreadable" | 2026-11-30 (job-09 p20-25) |
| ENTER MARKS/DESC only `-AS PER ATTACHED SHEET-` / `********* AS ATTN` and MF `… *AS PER ATTACHED SHEET*` | both point to an attachment that is not in the bundle → **orange** `ต้องตรวจสอบ: MARKS (ใบแนบ)` (was red "ไม่ตรง"); cells keep both texts | 2026-11-30 (job-09 Gateway / Shipco; job-01 Gateway sheets) |
| CONSIGNEE with letters spaced (`A B C TRADING CO LTD` = `ABC TRADING CO., LTD.`) | same letters/digits = match | 2026-11-30 (job-09 p8) |
| Thin red boxes (8–9 pt high) / long DESC lines past the G.W. column | box finder accepts height > 6 pt; boxed words are taken along the whole DESC line | 2026-11-30 (job-08 p8) |
| Scanned ARRIVAL NOTICE: weight row 4–5pt off the SHIPPER'S LOAD row, `24,016.000 KGS :` (column rule read as `:`), `55. eoeo` / `49, øee` (space inside a number), `CBM` unreadable, `& WEIGHT` split off | OCR row tolerance 6pt (OCR only), leading/trailing `:` dropped, number pieces joined, a bare decimal right of the weight = MEAS., `KGS 89.0000 CBM` in one piece → number after KGS | 2026-11-27 (job-07 p24, p16) |

### Forwarder forms that already have a dedicated reader (automatic, 2026-11-06)

`FORWARDER_PAGES` in bundle_edi.py holds one signature per forwarder (same tests as that forwarder's own web
page). A matching page goes, with the pages next to it of the same form, to the dedicated reader in this
skill's `build_edi.py` (`parse_shared`). `FORWARDER_MEMBER` pulls in continuation / cover pages that do not
repeat the signature (Able/Quality page 2…, Freight Links cover). B/Ls printed in two pieces (`…2381` + `3A`)
are kept when they are MF B/Ls or their base number is on the page. Signature-routed B/Ls are never marked
low-confidence. Pages the skill already reads with its own tested readers (ARRIVAL NOTICE, MARK&NO. =
Gateway, Cargoport / ASIA ATLANTIC / INITIAL tables, MAC-NELS, CMS family, DSV) are not rerouted.

To add another forwarder that has a dedicated reader: add its signature to `FORWARDER_PAGES` (and
`FORWARDER_MEMBER` if only page 1 carries it), add its sample job to `scripts/test_forwarders.py` `JOBS`, run it.

**Keep `build_edi.py` current:** it is the newest `manifest-enter-edi-check` checker (re-copied **2026-11-25**,
with M INTER-CORP in layout F, LEO GLOBAL layout N, and the MF `%` cell fix) plus this skill's own changes — every
one is marked `[bundle-enter-check]`: `_PDF_MAN_HDR`/`_PDF_MAN_RULE`, B/L prefix needs ≥5 digits, DSV `MB/L NUMBER`
fallback, `find_temp` C+VENT, `canon_pkg` PAIL/TRAY/TANK, rows `sorted(MAN)`; and the old job name in comments is
written "ENTER ชุดรวม". How to re-sync: `diff -u <upstream backup the copy was made from> <this copy>`, keep only the
hunks that contain `[bundle-enter-check]` (plus the `_PDF_MAN_*` / prefix hunks), `patch` them onto the new upstream
file, rename the old job name in comments, check `ast.parse`, then run the bundle on a job and `test_forwarders.py`.
Lesson 2026-11-25: the user checks some forwarders on that skill's web pages (e.g. https://rattanao.github.io/M-INTER/docs/);
if a B/L passes there but not here, the copy is out of date — re-sync first.

### Forwarder test (`scripts/test_forwarders.py`)

Merges the sample ENTERs of 10 forwarders (`Downloads/check edi-<name>/input`) into one 100-page bundle and
checks every B/L against that forwarder's dedicated reader. 2026-11-06: 138 / 138 B/Ls equal, 0 missing,
0 extra (Shipco STATUS excluded — the bundle also reads the customer's typed STATUS).

### Adding a form profile (`FORM_PROFILES` in bundle_edi.py)

```python
{'name': 'HIPPO LOGISTICS', 'sig': r'HIPPO\s+LOGISTICS',          # text only that form has
 'hdr': {'MARKS': 'MARKS', 'NO.OF PKGS.': 'PKG', 'DESCRIPTION OF GOODS': 'DESC', 'GROSS WEIGHT': 'GW'},
 'rx': {'STATUS': r'^STATUS\s*:\s*(.+)$', 'CONS': r'^CONSIGNEE\s*:\s*(.+)$'},   # 'label : value' outside the table
 'stop': r'^(YOURS|THANK)'},                                       # first line under the table that is not goods
```

- `hdr` = column titles exactly as printed → MARKS / PKG / DESC / GW / MEAS / CONS / BL / QTYDESC
  (quantity+description in one column) / REMARK. Two-row titles are fine. Lines go to the column whose
  **centre** is nearest the title centre.
- Any `n KGS` / `n CBM` cell counts as G.W. / MEAS. wherever it is; a marks line ending in `1,234 CARTONS`
  is split into marks + count; the B/L column's own number is removed, its leftover text goes to MARKS.
- `gap: 60` = stop reading the table at the first vertical gap larger than 60pt (a total row far below, CK LINE).
- `skip` = regex of cells to ignore (labels such as `Meas.` / `KGS.` printed inside the table).
- `mode: 'spaced'` for forms printed as one text line separated by long spaces (YOUR SHIPPING).
- `skip` = regex of table cells to ignore (NIPPON's `PKG :` pieces); `bands` = `{'hdr': <regex of the header
  line>, 'cols': [(right_x, field), …]}` when the column titles do not line up with the values (SINTOP);
  `rx` key `MOVEMENT` = customer's cargo-movement code.
- If the logo is an image, use a sentence of the letter as `sig`.
- Applies to LETTER pages and single-B/L TABLE pages. DESC `AS PER ATTACHED DESCRIPTIONS` is replaced by
  the RIDER page that follows (LOGISALL).

### One test folder for every form + regression after any change

All test jobs live in **one place**: `Downloads/8-Various forms/tests/<job>/input/` (MF + bundled ENTER).
`job-01` and `job-02` are the two real bundles this skill was built on (copied 2026-11-06), `job-03` = ORCA,
`job-04` = SAWASDEE VEGA 2614S (STAR CONCORD, NEW HANYUAN, NIPPON, SINTOP, DSV, scanned arrival notices),
`job-05` = DONGJIN CONFIDENT 0154S (MAXTOP, SINO, ECONIC, 5 scanned pages incl. rotated scans, highlighter, ticks),
`job-06` = SAWASDEE MIMOSA 2611S (292 pages, 266 MF B/Ls, ~40 scans + 54 blank pages, LEO GLOBAL, FUKUYAMA/INTERCOSPED,
BUGATTI, many letter forms; 6 MF B/Ls truly absent from that ENTER). `job-07` = SAWASDEE DENEB 2612S (33 pages,
32 B/Ls; CK LINE, EXTRA MARITIME table, RICH FREIGHT, UNICORN B/L CHANGE NO., Sahathai, 6 scans; MF with `X1`
container-count lines; MF SHEDs 2820 / 2826 / 0332 / 0110). `job-14` = KMTC BANGKOK 2614S (49 pages, 98 B/Ls; 14 scans incl. multi-B/L Quality and Globelink sheets, ORIENT STAR rotated table, FUKUYAMA, NEXUS scan). `job-15` = KMTC BANGKOK 2614S, 2 separate ENTER PDFs (T.V.L. INWARD FOREIGN MANIFEST, Hellmann letter with MARKS as pictures) + MF of those 2 B/Ls. `job-16` = HEUNG-A HOCHIMINH 2614S (20 pages, 18 B/Ls: LPK, DIMERCO, H&FRIENDS new layout, ORIENT STAR with red containers, ASIA FORWARDING + picture attached sheet, Type3-font ARRIVAL NOTICE, scanned ARRIVAL NOTICE). `job-17` = KMTC GWANGYANG 2613S (29 pages, 30 B/Ls: RENOWN TRANSPORT and All-Ways letters, STATUS stamp, AS PER ATTACHED CONTAINER, several red boxes, scanned ARRIVAL NOTICE; MF named `mf-*.xls`). `job-18` = HEUNG-A HOCHIMINH 2614S again with the full VN bundle (KR 20 pages = job-16 + VN 49 pages, 75 B/Ls: Intention Freight, UMAC, Scan Global, Vanguard, Uni-Global multi-B/L attached sheet, red boxes on ATTACHED RIDER, scans with invisible scanner text and tight pen boxes). `job-19` = DONGJIN CONFIDENT 0155S (30 pages, 24 B/Ls, 7 reefers: EXIM, THE M CORP AMENDMENT and Sky Inter Freight letters, red `Temp -18.0` notes, H&FRIENDS, Celestial table, Logwin, DSV, B/L copies with riders and red boxes). `job-20` = SAWASDEE VEGA 2615S (38 pages; MF only has the BUSAN B/Ls HASLK…, pages 21-38 are HO CHI MINH HASLS… which the user said not to check, and the HASLK00000000000 set (master + A–I, scanned Quality sheet) the user checks with edi-Quality → run with `--skip-bl HASLS,HASLK00000000000`; run_tests runs it without, so those 11 show as critical rows: 6 rotated scans of a KR multi-B/L sheet, MARK&NO., Penanshin/CMS, LX Pantos, WIDE LOGISTICS letters with red boxes inside a picture). `job-21` = SAWASDEE VEGA 2615S again with `MF-VN.xls` (BUSAN + HO CHI MINH, 51 B/Ls) and the Excel ENTER `AMENDMENT # HASLK00000000000.xlsx` for the scanned Quality set (DP WORLD, MTB, MACPRO, SAMSUNG SDS, Expeditors 2 pages, DSV PKGS TYPE, LX Pantos count, 2 pink-highlighted scans). OCR results are cached in
`%TEMP%\bundle_enter_ocr_cache` (by page image), so re-runs of big bundles take minutes, not tens of minutes. When the user
brings a bundle with a new form, copy its `input/` there as the next `job-NN` (customer files stay on this
PC only).

Before editing, copy the **whole** `scripts/` folder somewhere (the base needs `build_edi.py` and
`win_ocr.ps1` next to it, or OCR is silently skipped and the comparison is wrong), make the change, then:

```bash
python ~/.claude/skills/bundle-enter-check/scripts/run_tests.py --base <copy>/bundle_edi.py
```

It runs every test job with `--all-mf --shed 0141` on both versions and lists every cell (value and fill)
that changed; each difference must be explained by the change. Last run 2026-11-06: 0 differences on
job-01 and job-02 (after the WOODEN CASE rule, which alone changed 5 cells in job-01). 2026-11-27 (no SHED check,
MF order, yellow B/L cell): compared per B/L, every difference in job-01…07 is the SHED cell / SHED note / SHED
summary (so the summary now shows the `ต้องตรวจสอบ:` list it used to hide) or the no-ENTER row fills; MF order =
the old order in all 7 jobs; forwarder test 138/138. A position compare now needs both sides in the same mode. 2026-11-24 (OCR/DSV/TEMP
changes): 13 cells, all intended — DSV `SHIPMENT NO / COST CENTER` removed from DESC (job-01), MF `0'CVENT` read
as 0°C (job-02), pages read by OCR no longer listed as unreadable; job-03 0. Forwarder test still 138/138.
Later the same day (job-05 changes): job-02 page 8 scan now read by the BLFORM reader (consignee, MEAS, marks,
desc now match MF) and `TO THE ORDER OF XYZ BANK` → Notify; job-04 report identical; job-03 0; 138/138.
2026-11-27 (job-07 changes, base = the pushed GitHub copy): job-03/04 0; job-02 p3 CK LINE CNEE now correct;
job-01/05/06 only OCR rows improved (G.W. `76,324` / `41,000` / MEAS `25.000` now read, scanned DESCRIPTION rider
used, stray `:` gone). A first try of the `in_annot` change added `D/O : BKK` to a job-01 DESC → narrowed to
lines that start left of the FreeText box. Forwarder test: every forwarder 0 different/missing.

## Comparison rules of this skill

- Containers use ISO 6346 `[A-Z]{3}[UJZ]\d{7}` so SHIPMENT IDs and B/L tails are not taken.
- **CONTAINER = same set and same count** (2026-12-01, user: CHBA HASLC00000000000 — ENTER `40HCx1` /
  `HLHU0000000(40HC)`, MF 2 containers, was ✔). Before, one ENTER container that was one of the MF containers
  passed; now ENTER must list every MF container (`build_edi.py` CONTAINER block). Readers fixed so they really
  read every container: AGN layout D keeps every container printed under `Cont No :` (2nd one on the next line,
  job-06 p28); OCR container digits that can be two numbers (`S` = 5/6, `B` = 8/6, `g`, `G`, `Z`) are chosen by
  the ISO 6346 check digit (`ABCU00S000ø` = TRHU0000000, job-06 p179).
- Lines drawn by a FreeText annotation are recognised by its rectangle (a real marks line that repeats the
  annotation text is kept). Red text the customer typed on the PDF = the customer's real instruction
  (STATUS, DG, REEFER, consignee correction, containers).
- Customer STATUS = any typed / annotation line with STATUS / ลากตู้ / เปิดตู้ / ขนส่ง / CFS (only that line).
  A FreeText STATUS at the top of a shared sheet applies to all its B/Ls; a cover letter "CONSIGNEE AS PER
  ATTACHED SHEET" passes its STATUS to all sub-B/Ls.
- B/L consignee `TO ORDER OF …` → the Notify name is compared (noted).
- BLFORM only: when MF MARKS/DESC is part of the B/L text (in order), it is a match; the ENTER column keeps
  the full text and the note lists the extra. Amendment forms stay strict.
- `*AS PER ATTACHED SHEET*` in MF: compare only the **first 30 letters/digits** before it with the start of
  ENTER's text — equal = match, no warning (user rule 2026-11-25; before that the whole prefix was compared).
- MF DESC starting `LCL AGENT'S LABOUR …` (MF STATUS empty) = STATUS **LCL**; the phrase is removed from DESC
  (user rule 2026-11-25, HASLC00000000000).
- MF package code with a full name in brackets wins: `240 PL (PAIL(s))` = PAIL (not PALLET); PAIL / TRAY / TANK
  are known package words, plural ENTER `PAILS` / `TRAYS` match (user rule 2026-11-25, HASLC00000000000).
- Customer's **red box** (red Square annotation) around MARKS / DESC on an ARRIVAL NOTICE: only the boxed text
  is checked; it matches when MF contains it (note `ตรวจเฉพาะในกรอบแดงของลูกค้า: …`) (user rule 2026-11-25,
  HASLC00000000000). Only the box that holds the **first** marks/desc line counts — other red boxes in the
  cargo area are customer notes (`PAY DO BKK / PICK UP LCB`, job-02). Red boxes are common on these
  ARRIVAL NOTICEs (Heung-A staff marks); regression 2026-11-25 changed only notes, no results, in job-01–05.
- **Split B/Ls are listed together**: rows are sorted by B/L text, so `…0900664` is followed by `…0900664A`–`L`
  (this skill's build_edi copy; before, sub-B/Ls were grouped at the end of the report) (user rule 2026-11-25).
- ARRIVAL NOTICE G.W. = the number right before `KGS`; `720 PKGS` in the count column is not a weight
  (HASLC00000000000).
- ENTER B/L typo: an ENTER B/L not in MF one character away from exactly one MF B/L without ENTER is
  compared with it; summary cell red `⚠ เลข B/L ใน ENTER ผิด (…)`.
- Thai font repair: garbled STATUS words are matched to known phrases (`_TH_LITERAL`).
- `REEL` = ROLL; MF `TEMP : - 18'C` / `MINUS 18 DEGREES` = -18°C; `PLTS` = PALLET; WOODEN CASE ≠ CASE.
- OCR (SCAN pages and letters whose text is only outlines): 300 dpi, slashed zeros fixed inside numbers,
  B/L matched to an MF B/L without ENTER within 2 characters (never when ambiguous). OCR rows are always
  orange `⚠ อ่านด้วย OCR — ตรวจด้วยตา`; an unreadable value stays empty. Handwriting (e.g. "BASKETS",
  Thai notes on scans) is not read — check it by eye.
- OCR of a scanned ARRIVAL NOTICE goes through the BLFORM reader when the G.W. column is found (else the old
  OCR reader), and fields it leaves empty are filled from the old reader (e.g. printed CY/CY). OCR repairs
  (`_ocr_blform_lines`): slashed zero / `e` / `B`→8 inside numbers, containers (`JPHU25eø588`), pen circle or
  highlighter on the count (`1±350 CTNS`, `1:800 BAGS`, `ld PALLETS`=10), highlighter hiding `CBM`
  (`45,351.000 KGS : 72.0000`), size×count before SAID TO CONTAIN dropped, pieces of one name joined
  (`ABC FOODS CO.` + `LTD.`), the customer's tick after a name dropped (`ABC CO.,LTD. 7`), handwritten notes
  below a gap > 70pt not taken as marks. Garbled form labels (`Cons i onee`, `I gn•e`, `Corel!re`,
  `btlfy Party`) are recognised; `TO THE ORDER` is never a label.
- `TO ORDER` / `TO THE ORDER (OF …)` consignee → Notify name compared.
- Report cells that start with `=` (customer typed `STATUS ===> ลากตู้`) are forced to text before saving —
  otherwise openpyxl writes a formula and Excel opens the file with "Repairs … Removed Records: Formula"
  and blanks the cell (EDI-SWMM.xlsx, 2026-11-24). Leading `=>-` is also dropped from STATUS text.
- Form labels (Shipper / Consignee / Notify Party) are never treated as annotation text; `。` counts as a space.
- MF with no `1) SHED NO. / 2) country / 3) CARGO MOVEMENT` lines at all: those three columns are orange
  `ไม่มีใน MF ฉบับนี้ (ต้องเป็น …)` — check them in the system — instead of red mismatches.
- `ตู้ลาก` = ลากตู้ (= CY). `TEMP: 6 DEGREE C` = 6°C. DSV internal `SHIPMENT NO: … COST CENTER : …` is not
  part of the description.
- OCR rows keep their values (check by eye), **except** on a letter with a pasted picture (WIDE LOGISTICS): the
  CONSIGNEE / CONTAINER NO. read from the letter's real text (not the picture) show `-` when they match (user
  2026-12-17, SWVG: "ส่วนในที่คุณมองเห็นก็ควรใส่เครื่องหมาย -"). Fields from the picture keep their values.
- Note column starts with `[ENTER หน้า n]` for every B/L (the PDF page(s) the values came from).
- The bundle has no single grand total; the TOTAL row compares the reported B/Ls only.
- TOTAL row (user 2026-12-01): the CONTAINER cells show the count only (`46 ตู้`), with no container list. The note
  cell always holds the fixed warning `*หากคุณไม่ตรวจซ้ำ ความผิดพลาดเกิดจากตัวคุณ*` in large bold red
  (`TOTAL_NOTE` in build_edi.py). A total that does not match still shows in the red PKG / G.W. / MEAS. cells of that row.
  Same font as `✔ ผ่าน` (bold), size 10 (`✔ ผ่าน` is 9), yellow background (FFFF00); the TOTAL row height fits its text (was 99); the website shows it the same way (`td.note`). The PKG. (package type)
  cells of the TOTAL row are left empty; TOTAL PKG keeps the number.

## When a bundle has a form this does not read

Dump each page's lines with x/y and its annotations (`page.get_text('dict')`, `page.annots()`), see which
type `page_kind` gives it, ask the user which values are which (or use their screenshot with arrows),
add a `FORM_PROFILES` entry (or a reader), add the form to the **Form registry**, and run the regression.
