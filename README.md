# Mesharah — Phase 3: Information Architecture & Page Redesign

**Branch:** `phase-3` (branched from `phase-2` at `0c63305`)  
**Modified File:** [`index.html`](./index.html)

Phase 3 declutters the homepage, replaces the flat Skill Gap lists with a 3-phase roadmap, adds shared mentor search and filtering, splits the Student dashboard into focused tabs, and unlocks full Mentor profile editing.

> **Base Branches:** Builds on [`phase-2`](../../tree/phase-2) (honest readiness scoring, deliverable validation & pending review workflow, client-side CV keyword parsing, and multi-mentor access with course-open tracking) and [`phase-1`](../../tree/phase-1) (auth validation, role routing & guards, role-aware nav, and mentor scoping).

---

## Summary of Changes

| Part | Commit | Focus | Key Changes |
| :--- | :--- | :--- | :--- |
| **Part 3.1** | `6272c6f` | Streamlined Homepage | Removed `.debugbar`, `#toggle-view`, `#view-wire`, and locked `#home-courses-tips-panel`; added 5-step `.how-it-works` strip |
| **Part 3.2** | `5a803db` | 3-Phase Career Roadmap (`#gap`) | Replaced flat `What you have` / `What you are missing` columns with Foundations, Step-by-Step Milestones, and Target Roles |
| **Part 3.3** | `ff38d25` | Mentor Search & Filtering | Extracted shared `renderMentorDirectory()` filtering by keyword, major, skill, location, and max review price |
| **Part 3.4** | `02c73fe` | Tabbed Student Dashboard (`#student`) | Split `#student-dashboard` into `Learning Workspace`, `My Profile & Portfolio`, and `Browse Mentors` tabs |
| **Part 3.5** | `a4eff88` | Full Mentor Profile Editor (`#mentor`) | Added `#signup-price` on mentor signup and full `#mt-edit-profile-box` editing (name, price, title, location, skills, avatar, bio) |

---

## Detailed Breakdown

### Part 3.1 — Clean Homepage & Guided Onboarding Loop (`6272c6f`)
* **Removed Demo Clutter (`#screen-home`, `renderHome()`):**
  * Removed `.debugbar` (`LIVE DEMO`), `#toggle-view`, `#view-wire`, `setHeroView()`, and `#home-courses-tips-panel` from the landing screen.
* **Added 5-Step Flow (`.how-it-works`, `.strip`):**
  * Displays the full platform loop (`1. Onboarding` $\rightarrow$ `2. Skill Gap` $\rightarrow$ `3. Mentor & Courses` $\rightarrow$ `4. Mini-Tasks` $\rightarrow$ `5. Verified Profile`) with role-aware hero and onboarding CTAs.

### Part 3.2 — Structured Career Roadmap on `#gap` (`5a803db`)
* **3-Phase Roadmap (`#screen-gap`, `renderGap()`):**
  * **Phase 1 — Foundations You Already Have:** Lists covered skills with `Baseline`, `CV Matched`, or `Mentor Verified` tags.
  * **Phase 2 — Step-by-Step Skill Gap Roadmap (`#gap-roadmap-steps`):** Renders ordered milestone cards (`Step 1`, `Step 2`, ...) pairing each missing skill with its matching mentor, recommended course, mini-task brief, and direct `Mentor & Course` / `Start Mini-Task` CTAs.
  * **Phase 3 — Target Jordan & GCC Roles (`#gap-target-roles`):** Shows matching regional roles and verification progress linking to `#reward`.

### Part 3.3 — Shared Mentor Search & Filtering (`ff38d25`)
* **Reusable Filter Component (`renderMentorDirectory()`, `filterMentorsList()`, `getMajorSkillsSet()`, `parseMentorPrice()`):**
  * Mounted above both `#home-mentors-grid` (`#home-mentor-filters`) and `#st-mentors-grid` (`#st-mentor-filters`).
  * Filters mentors live by keyword, Major, Skill, Location, and Max Review Price (`12` / `15` / `18` / `25 JOD`), with a `Clear` button and live match count.

### Part 3.4 — Split `#student` into Workspace vs. Profile (`02c73fe`)
* **Accessible Tabbed Layout (`#student-dashboard`, `setStudentTab()`, `renderStudentPage()`):**
  * **Learning Workspace (`#st-pane-workspace`):** Missing skills, task submissions & mentor feedback, enrolled courses, and mentor tips.
  * **My Profile & Portfolio (`#st-pane-profile`):** Stat summary grid, earned verified badges (`#st-profile-badges`), covered skills (`#st-profile-skills`), and applied jobs (`#st-profile-jobs`).
  * **Browse Mentors (`#st-pane-mentors`):** Filterable mentor directory.

### Part 3.5 — Full Mentor Profile Editor (`a4eff88`)
* **Signup Pricing (`#signup-price`):**
  * Added required `15-Min Review Price` input to `#signup-mentor-fields`.
* **Profile Editor (`#mt-edit-profile-btn`, `#mt-edit-profile-box`, `AVATAR_PRESETS`):**
  * Replaced the bio-only editor with a full profile form updating `name`, `price`, `title`, `location`, `skills`, `description`, and `avatar` (preset styles or uploaded image via `FileReader.readAsDataURL`), syncing mentor name updates across `DB.courses` and `DB.tips`.

---

## Verification
* JavaScript syntax verified via `node --check` on the embedded `<script>` (`exit code 0`) after every part.
* Verified all newly added DOM element IDs across `#screen-home`, `#screen-gap`, `#screen-student`, `#screen-login`, and `#screen-mentor`.
