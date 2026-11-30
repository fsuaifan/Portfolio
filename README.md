# Mesharah — Phase 4: Visual System & Bilingual (EN/AR + RTL) Support

**Branch:** `phase-4` (branched from `phase-3` at `4324b61`)  
**Modified File:** [`index.html`](./index.html)

Phase 4 refines visual hierarchy by reserving red for alerts and prerequisites, converts directional CSS rules to logical properties for right-to-left rendering, and adds a live English / Arabic (`EN` / `العربية`) language and RTL toggle.

> **Base Branches:** Builds on [`phase-3`](../../tree/phase-3) (streamlined homepage, 3-phase Skill Gap roadmap, shared mentor filters, tabbed Student dashboard, and full Mentor profile editor), [`phase-2`](../../tree/phase-2), and [`phase-1`](../../tree/phase-1).

---

## Summary of Changes

| Part | Commit | Focus | Key Changes |
| :--- | :--- | :--- | :--- |
| **Part 4.1** | `a19a1ce` | Color Hierarchy & Semantic Tokens | Primary `.btn` shifted to `--royal`/`--navy`, added `--surface` and `--warn`/`--warn-bg`, `.bar span` gradient to `--royal → --ok`, reserved red for errors/locks |
| **Part 4.2** | `d9ec991` | CSS Logical Properties | Replaced `border-left`, `border-right`, `text-align:left`, and `right:` with `border-inline-*`, `text-align:start`, and `inset-inline-end` |
| **Part 4.3** | `e0802e8` | EN/AR Toggle & RTL Support | Added `#lang-toggle`, `I18N` (`en`/`ar`) + `AR_TERMS` dictionaries, `applyLang()`, and dynamic `dir="rtl"` / `lang="ar"` switching |

---

## Detailed Breakdown

### Part 4.1 — Color Hierarchy & Semantic Token Cleanup (`a19a1ce`)
* **Updated Design Tokens (`:root`):**
  * Added soft `--surface` (`#F7F9FC`) page background and semantic warning tokens (`--warn:#B45309`, `--warn-bg:#FEF3C7`, `.tag.warn`, `.stat-box.warn`).
  * Changed primary `.btn` to `--royal` (hover `--navy`), `.btn.secondary` to `--navy`, and introduced `.btn.danger` for destructive/red actions.
  * Changed `.bar span` progress gradient from blue-to-red to calm `--royal` $\rightarrow$ `--ok`, and `.card.tall` border accent to `--royal`.
* **Semantic State Separation:**
  * Moved neutral review price tags (`Review: 15 JOD`) and mentor tip categories to neutral `.tag` styling.
  * Moved `Pending Review` / `Missing Skill` states and pending submission alert boxes to `.tag.warn` / `#FFFBEB`.
  * Reserved `.panel.accent-red` and `.tag.red` strictly for guards, validation errors, and locked course prerequisites.

### Part 4.2 — CSS Logical Properties for RTL Readiness (`d9ec991`)
* Converted all directional rules across `<style>` and inline JS card styles to CSS logical equivalents:
  * `border-left` / `border-left-color` $\rightarrow$ `border-inline-start` / `border-inline-start-color`
  * `border-right` $\rightarrow$ `border-inline-end`
  * `text-align:left` $\rightarrow$ `text-align:start` (`.notif-pop`, `table.data-tbl`)
  * `right:0` / `right:20px` $\rightarrow$ `inset-inline-end:0` / `inset-inline-end:20px` (`.notif-pop`, `.toast`)
  * Added Arabic-friendly fallback fonts (`"Noto Sans Arabic", Tahoma`) to `--font`.

### Part 4.3 — EN/AR Language Toggle & Translation Dictionary (`e0802e8`)
* **Header Language Switcher (`#lang-toggle`):**
  * Added an `العربية` / `English` toggle button in `#topbar-auth` persisting `DB.lang` (`"en"` / `"ar"`).
* **Translation Layer (`I18N`, `AR_TERMS`, `t()`, `trTerm()`, `applyLang()`):**
  * Annotated static HTML labels and placeholders with `data-i18n` and `data-i18n-placeholder` (144 keys verified in both `en` and `ar`).
  * Translated major, job title, and skill display labels via `trTerm()` while keeping canonical English identifiers in `DB` so switching languages never mutates stored data.
  * `applyLang()` updates `<html lang>` and `<html dir="rtl" | "ltr">`, document title, static markup, and triggers live re-rendering across active views and filter bars.

---

## Verification
* JavaScript syntax verified via `node --check` on the embedded `<script>` (`exit code 0`) after every part.
* Verified zero remaining directional CSS properties (`border-left`, `border-right`, `text-align:left`, `right:`) after Part 4.2.
* Verified all 144 `data-i18n` / `data-i18n-placeholder` keys exist in both `I18N.en` and `I18N.ar` after Part 4.3.
