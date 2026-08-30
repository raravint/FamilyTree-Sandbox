# Version Updates

A running log of changes to the Family Tree application.

---

## Version 4.0 — August 2026

**New: Friendly Import & GEDCOM Import**

- **Friendly Import** — the everyday way to bring in family updates. Reads an 11-column, name-based CSV (Name, Tamil Name, Gender, Born, Died, Country, Father, Mother, Spouse, Spouse 2, Notes — matching the new [Google Sheet template](#)) with no person IDs required. Every import goes through a **Preview & Resolve** screen before anything is saved: unresolved names, same-name ambiguity, possible duplicates, missing or mismatched gender on a referenced parent, and circular ancestry are all flagged there for an administrator to resolve or skip, row by row. Nothing is ever committed blind.
- **GEDCOM Import** — reads a standard `.ged` 5.5.1 (UTF-8) file exported from another genealogy tool into the exact same Preview & Resolve screen, so it gets the same duplicate/ambiguity/gender checks as a Friendly Import.
- **Friendly Export** — a pre-filled copy of the whole tree in the same 11-column format (plus a hidden `id` column used only for re-import matching). Handing this to a family member to fill in and re-importing it later **updates existing people in place** instead of duplicating them; fields the friendly format doesn't carry (photo, DNA, place of birth, current location) are preserved on update, never wiped.
- **Full CSV** remains the complete technical/backup format — export it after changes and re-upload to publish. Full CSV *import* still replaces the entire dataset and is meant for restoring a backup, so it now asks for confirmation first.

**New: Living-People Privacy Mode**

- A config-driven toggle (on by default, recommended for any public/commercial deployment). When enabled, anyone not marked deceased is shown to non-admin visitors as **"Living"** — date of birth, current location, photo and notes stay hidden until an administrator logs in. Set it on the Admin tab, or directly in `config.json`.

**New: Configurable Countries & Flags**

- Country flags are now computed automatically from any 2-letter ISO country code, instead of a fixed hardcoded list — this also fixes Montenegro (**ME**) not showing a flag. Countries offered in the Add/Edit Person dropdown and legend are now configured in `config.json`, so a new country can be added without any code changes. The two non-ISO custom symbols (**XX**, **EE**) remain built in.

**Security & privacy hardening**

- Added a `noindex, nofollow` meta tag so search engines don't crawl or index published trees.
- CSV/formula-injection guard: any field starting with `= + - @` is now safely prefixed on import/export so spreadsheet software never treats family data as a formula.
- Added a honeypot field to the Contact Us form to quietly filter automated spam submissions.
- Removed the misleading "default password" hint from the admin login screen, and the Help tab now reminds administrators to set a unique password for every deployment.
- Imported/entered text fields are length-capped and control-character-stripped before saving.

**Fixes**

- **Family Tree tab now always renders correctly the first time it's switched to**, including when it starts hidden (e.g. `config.tabs.tree: false`, so public visitors land on Branch View by default) — previously the canvas could appear blank or mis-scrolled until a manual resize.
- Cleared the `branch_default` example value shipped in `config.json` so a fresh deployment no longer silently points at a person who doesn't exist in that tree's data. The Admin tab already reports when a configured default person can't be found.
- Import/export pipeline no longer treats a person being updated as "ambiguous" against their own existing record when other rows in the same import reference them by name (a Friendly Export re-import, or a batch where siblings/spouses update each other, previously flagged nearly every row for manual resolution even when nothing had actually changed).

**Notes for administrators**

- This release is host-agnostic — it runs the same on GitHub Pages as before. Gated/access-controlled hosting was considered for this release and deliberately deferred; nothing here depends on it.
- Gender remains **Male/Female (M/F) only** by design, matching the existing dataset and Tamil naming conventions used throughout this tree.
- `data.csv` (the 696-person dataset) was **not modified** by this release, as instructed. The import pipeline's new critical-issue checks did surface a small number of pre-existing data-quality inconsistencies already present in that file (a handful of people whose Gender field doesn't match how they're recorded as a Father or Mother elsewhere) — these were already reachable via the Validation tab and are unaffected by this release; they'll surface again if that file is ever re-imported through Friendly Import, for an administrator to resolve at that time.

---

## Version 3.7 — July 2026

**New**

- **Lineage: repeated people are now marked.** When relatives married within the family, the same ancestor can be reached through more than one line and so appears more than once in the Lineage view. Every occurrence is now flagged with a dashed border and an *"↩ also shown"* badge, so it is clear it is one person shown in multiple places rather than several different people. The view stays a clean tree; nothing is merged.

**Lineage improvements**

- **Connector lines** now join the generations, making the shape of the tree easier to follow.
- The ancestor view stays a **clean bloodline pyramid** — each ancestor's father and mother sit side by side, so spouses are not repeated going up. (An ancestor's own spouse or a parent's other marriage is still one click away in their details.) As a result, the *"↩ also shown"* badge now appears only for genuine shared ancestry, not on every couple.
- **Ancestors now line up by generation.** Each couple sits on the same level and every generation shares a row, so a parent no longer drifts far from their partner and child when one branch of the family reaches back further than another.
- **Clicking a sibling now adds them** beside the selected person (with their own descendants) instead of switching to them; click again to remove, and add as many as you like. A half-sibling is shown with a small two-parent cap — the shared parent plus their different parent — so the split in the line is clear. Clicking a person's box still just opens their details.

---

## Version 3.6 — July 2026

**New**

- **Lineage tab** — a new view (before Branch View) that shows a person's complete line at once: ancestors fanning **upward** and descendants fanning **downward**, meeting at the selected person in the middle.
  - The upward part is a true bloodline pyramid — each ancestor's father and mother sit side by side, and a parent's other marriages or step-relations are not mixed in.
  - **Siblings** appear as links; clicking one re-centres the view. Full siblings keep the same ancestors, while a half-sibling's line traces back through their own different parent.
  - **Directional collapse:** hide everyone above a chosen ancestor, or everyone below a chosen descendant.
  - Includes the legend and a **Print Lineage** option (A3 PDF) with the same credits footer as the other tabs.
- The Lineage tab is always visible, like Branch View.

---

## Version 3.5 — July 2026

**Fixes**

- **Branch View default** now accepts either the person's id (e.g. `p417`) or their exact name, and the Admin picker shows the current selection. If the configured person isn't found, the Admin tab now says so instead of silently ignoring it.
- **Import Config** now restores every setting — tabs, credits, presenter line, branch default, contact-form email and donation links — instead of only the email settings.
- **Download config.json** no longer forces the Branch View, Contact and Help tabs back on, and it keeps the explanatory notes inside the file.

**New**

- **Tab visibility** now includes Contact Us and Help, so these can be shown or hidden alongside the existing options. Branch View is always visible, as it is the main way visitors explore the tree.

---

## Version 3.4 — July 2026

**New features**

- **Minimisable legend** — the colour, flag and DNA legend now sits at the bottom-right as a small button you can expand or tuck away, so it no longer covers the tree. Works on both the Family Tree and Branch View tabs.
- **Branch View default person** — administrators can set a person that Branch View opens to by default (chosen via a generation filter and person selector), or leave it empty to open with the search box.
- **Multi-line "Presented By"** — the presenter line now supports line breaks, shown on both the welcome screen and printed PDFs.

**Changes**

- On mobile, the details panel now starts closed so the whole tree is visible; tap a person to open their details. On desktop the panel still opens by default.

---

## Version 3.3 — June 2026

**New features**

- **Recalculate Generations** (Admin) — recomputes every person's generation from the family links. Parents set the generation; people with no parents inherit it from their spouse. Use it after adding a new ancestor at the top of the tree. It updates the on-screen view for review only — Export CSV and re-publish to make it permanent.
- **Configurable "Presented By"** — the presenter line on the welcome screen (and printed PDFs) is now set in the Admin panel and stored in `config.json`, alongside the existing contributor credits.

**Notes**

- Adding a parent does **not** automatically renumber descendants. Run *Recalculate Generations* afterward, then export and publish.
- Genuine cross-generation marriages are surfaced in the Validation tab rather than being silently changed.

---

## Version 3.2 — June 2026

**New features**

- **Add Partner** — administrators can now add a spouse directly from a person's panel. The new partner is automatically linked as their spouse, placed in the same generation, and given the same country.
- **Generation numbers on nodes** — every person's generation (e.g. *Gen 7*) now appears on their box in both the Family Tree and Branch View.
- **Version Updates tab** — this page. It reads a `version.md` file and can be shown or hidden from the Admin panel.

**Changes**

- The **Export Branch (CSV)** button in Branch View is now visible only to a logged-in administrator.
- The welcome screen now reads *Presented by Yathavan Pathmanathan (Canada) & Raj Aravinthan (Australia)*.

---

## Version 3.1 — June 2026

**New features**

- **Add Child** now pre-fills the parent, their spouse, and the country automatically.
- **Type-to-search** for Father, Mother and Spouse fields when editing — no more scrolling long lists.
- **Generation override** — the generation can be set manually when editing a person.
- **Branch legend** — the colour, flag and DNA legend now appears on the Branch View too.

**Changes**

- Clicking a person in Branch View now opens their details in place, without jumping to the Family Tree tab.
- The main search box moved into the Family Tree tab.
- Larger fonts for the legend and credits on printed PDFs.

---

## Version 3.0 — June 2026

- Split into separate `index.html`, `data.csv` and `config.json` files for easier hosting and data updates.
- Branch View collapse and expand for children and siblings.
- Configurable tab visibility and welcome-screen credits via the Admin panel.
