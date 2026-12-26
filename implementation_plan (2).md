# SM GYAN — Complete Class 10 Syllabus, Notes & Quiz Upgrade

Add a full **MP Board (NCERT-based) Class 10 Syllabus Tracker**, expand bilingual **Hindi & English chapter notes** to cover missing high-weightage chapters across all 6 core subjects, and add **subject-wise Class 10 quizzes** in both the **SM GYAN Android app** and the **GitHub-ready web app** (`web-export/`).

## User Review & Critical Decisions

> [!IMPORTANT]
> **Confirmed Choices from Clarification**
> - **Confirmed Decision 1 — Both Platforms:** Update both the **SM GYAN Android app** and the **GitHub-ready web package** together so their Class 10 syllabus, notes, and quizzes stay 100% in sync.
> - **Confirmed Decision 2 — Feature Scope:** Add an interactive **Class 10 Syllabus Tracker** (checklists, subject-wise completion percentages, and exam weightage), expand **chapter-wise bilingual notes**, and expand **subject-wise quizzes**.
> - **Confirmed Decision 3 — Board & Language:** **MP Board (NCERT-based)** curriculum with instant **Hindi & English (`EN | हिं`)** bilingual toggle throughout.

- **Key Technical Choice — Reuse Existing Progress Storage:** On Android, syllabus completion reuses the existing cloud-synced chapter progress store rather than introducing a new database schema or changing security rules. On the web app, progress stays saved locally in browser storage so it works smoothly even without sign-in.

## 1. Overview & Core Concept

- **What It Does:** Upgrades SM GYAN's Class 10 track into an end-to-end board preparation companion. Students can inspect the full MP Board Class 10 syllabus across all 6 subjects, tick off chapters as completed, jump directly from any syllabus row into full bilingual revision notes (summaries, key points, formulas/grammar rules, and exam tips), and immediately launch targeted MCQ quizzes per subject or across the full syllabus.
- **Target Audience / Persona:** MP Board Class 10 students (both Hindi-medium and English-medium) preparing for board exams on mobile devices or via the browser-hosted website.
- **Key Value:** Students can see *what is left to study*, *read concise exam-ready notes*, and *test mastery per subject* inside one unified blue-and-white workflow without switching apps.

## 2. User Experience & Visual Design

- **Key User Flows:**
  1. **Class 10 Syllabus Flow:** Student opens the Study Hub (Android) or the new **Syllabus** tab (Web) → selects **Class 10** → sees an overall completion ring/bar (e.g., *14 / 44 chapters completed*) and 6 expandable subject cards (**Mathematics, Science, Social Science, Hindi, English, Sanskrit**) showing marks weightage and progress bars → toggles any chapter done directly with one tap, opens its notes card, or launches that subject's quiz.
  2. **Expanded Notes Reader Flow:** From either the Syllabus view or the Notes tab, student filters by subject or keyword search → reads full bilingual summary, bulleted key points, highlighted formulas/grammar rules, and MP Board exam tips → bookmarks or marks the chapter completed (updating the Syllabus Tracker in real time).
  3. **Subject-wise Quiz Flow:** Student picks a single Class 10 subject (or **All Subjects Mixed**) → answers bilingual MCQs with instant green/red feedback and Hindi/English explanations → sees score percentage, updates best score/streak, and can retry immediately.
  4. **Student Progress Visibility:** On Android's Progress screen, a compact **Class 10 Syllabus Progress** card highlights subject-by-subject mastery alongside overall progress, quiz accuracy, and study streak.

- **Visual Identity & Theme:**
  - *Aesthetic Direction:* Clean, high-trust academic Material Design 3 — bright royal-blue accents on crisp white cards over a soft ice-blue canvas, keeping strong contrast and generous whitespace for stress-free study sessions.
  - *Color Palette & Mood:* Preserves SM GYAN's existing semantic palette tokens (`BrandBlue`, `BrandBlueDark`, `DeepNavy`, `IceBlueContainer`, `SoftBlueTint`, `PureWhite`, `EmeraldSuccess` for completed syllabus items, and `AmberStreak` for exam tips/streaks).
  - *Typography & Hierarchy:* Uses the existing bundled **Plus Jakarta Sans** (English/headings/numerals) paired with **Noto Sans Devanagari** (Hindi & Sanskrit script legibility), with clear `sp` scale differences between subject headers, chapter titles, and formula chips.
  - *Component Styling & Layout:*
    - Rounded M3 cards with tonal elevation and subtle hairline outlines, `8.dp` spacing grid, and `WindowInsets` edge-to-edge safe areas on Android.
    - Every interactive checkbox, subject chip, bookmark icon, and row button enforces a **minimum `48.dp × 48.dp` touch target** with clear ripples and descriptive accessibility labels.
    - Responsive mobile-first web layout keeping bottom navigation compact on phones and full top navigation on desktop.

- **Interactive Feedback & Motion:**
  - Smooth expand/collapse (`AnimatedVisibility` / CSS transitions) on subject syllabus accordions.
  - Animated progress bars filling smoothly when students check off chapters.
  - Clear empty states when a search filter finds no chapters, plus non-blocking confirmation badges when a chapter is marked completed or bookmarked.

## 3. Key Product Decisions & Trade-Offs

- **Decision 1 — Complete Syllabus Coverage Across All 6 Subjects (Existing IDs Preserved)**
  - *Chosen Approach:* Keep all 26 existing Class 10 chapter IDs untouched and add concise bilingual notes for remaining core MP Board/NCERT chapters so students can track the full core syllabus (~44 chapters across Mathematics, Science, Social Science, Hindi, English, and Sanskrit) without breaking any saved progress.
  - *Why:* Preserving existing IDs ensures zero data loss for students who already bookmarked or completed chapters, while giving every syllabus item real study notes instead of dead placeholder rows.
  - *Alternatives Considered:* Replacing the catalog with new IDs (rejected — would orphan saved progress) or adding empty checklist rows without notes (rejected — creates frustrating dead ends).

- **Decision 2 — Subject-wise Quiz Expansion (60 Total Class 10 MCQs)**
  - *Chosen Approach:* Double the Class 10 MCQ bank from 30 to **60 bilingual MCQs** (10 questions per subject across all 6 subjects), adding subject filtering inside the Android Quiz experience alongside the existing web subject filter.
  - *Why:* Students preparing chapter-by-chapter need a meaningful 10-question practice set for every individual subject, not just a mixed quiz.

- **Decision 3 — Shared Data Structure Between Android and Web Export**
  - *Chosen Approach:* Keep the same chapter IDs, subject keys, syllabus unit labels, marks weightage, and bilingual JSON structure across both the Android catalog and the web datasets, while retaining the root GitHub Pages/Vercel/Netlify deployment configuration so the `404` fix stays intact.
  - *Why:* One consistent mental model for updating content later and guaranteed parity whether a student studies in the Android app or the website.

- **Decision 4 — Zero Changes to Cloud Auth or Security Rules**
  - *Chosen Approach:* Reuse the existing cloud chapter-progress records (IDs matching alphanumeric/underscore/hyphen rules and short subject names) for syllabus checkboxes and notes completion.
  - *Why:* Eliminates migration risk and keeps Google Sign-In + Firestore protection completely intact without exposing new collections.

## 4. Technical Architecture & Data Strategy *(Technical Reference)*

- **Architecture & Component Diagram:**

```text
┌────────────────────────────────────────────────────────────────────┐
│                    Shared MP Board Class 10 Content                │
│  Syllabus Units • 6 Subjects • ~44 Bilingual Chapters • 60 MCQs   │
└──────────────────┬─────────────────────────────────┬───────────────┘
                   │                                 │
                   ▼                                 ▼
┌──────────────────────────────────┐  ┌──────────────────────────────┐
│     SM GYAN Android App (M3)     │  │  Web App (GitHub / Vercel)   │
│                                  │  │                              │
│  Class 10 Catalog & Syllabus     │  │  JSON Datasets (Notes,       │
│            │                     │  │   Syllabus, 60 Quizzes, PYQ) │
│            ▼                     │  │            │                 │
│   ViewModel StateFlow (EN/HI)    │  │            ▼                 │
│            │                     │  │  Safe DOM Renderer + Filter  │
│  ┌─────────┼──────────┐          │  │            │                 │
│  ▼         ▼          ▼          │  │  ┌─────────┼──────────┐      │
│ StudyHub  Quiz     Progress      │  │  ▼         ▼          ▼      │
│ (Syllabus (Subj.   (Class 10     │  │ Syllabus  Notes     Quiz /   │
│  + Notes) Filter)   Summary)     │  │ Tracker   Reader    PYQs     │
│            │                     │  │            │                 │
│            ▼                     │  │            ▼                 │
│   Existing Cloud Progress Store  │  │      Browser localStorage    │
│   (Google Sign-In + Firestore)   │  │  + Serverless /api/ai-tutor  │
└──────────────────────────────────┘  └──────────────────────────────┘
```

- **Data Model & State:**
  - **Syllabus Overview:** Each Class 10 subject carries a bilingual display name, board marks target, exam pattern summary, and ordered unit/chapter entries linked directly to full chapter-note IDs.
  - **Expanded Chapter Notes:** Every syllabus chapter includes a unique safe ID, subject, chapter number, bilingual title, concise summary, key points, formulas or grammar rules, exam tip, and estimated study minutes.
  - **Expanded Quiz Bank:** 60 bilingual MCQs (10 per subject) tagged with subject identifier, bilingual prompt, 4 options, correct index, and bilingual explanation.
  - **Progress Persistence:** Toggle completion writes directly to the existing completion boolean keyed by chapter ID (cloud-synced on Android; local browser storage on web), ensuring instant visual sync across Syllabus, Notes, and Progress views.

- **Interactive Component & State Mapping:**
  - *Syllabus Toggle Switch / Checkbox* → Flips completion status for that chapter ID → updates subject progress bar, overall Class 10 completion counter, and Android Progress summary card immediately.
  - *Subject Filter Chips (Syllabus, Notes, Quiz)* → Narrows displayed items to the selected subject (`ALL` or one of the 6 core subjects) with instant recomputation and clear empty-state fallback if search yields zero matches.
  - *Syllabus "Read Notes" Action* → Opens the corresponding bilingual chapter detail view with bookmark and completion toggles.
  - *Syllabus "Practice Quiz" Action* → Launches a focused 10-question quiz pre-filtered to that subject.
  - *Language Toggle (`EN | हिं`)* → Switches all syllabus headers, chapter notes, quiz prompts, explanations, and navigation labels instantaneously without losing filter or progress state.

- **Verification Plan:**
  - Compile the Android app and verify zero Kotlin/Compose errors and intact accessibility touch targets.
  - Validate all updated web JSON datasets and JavaScript syntax (including the root Vercel/Netlify/GitHub Pages deployment configs added for the `404` fix).
  - Run a quick security scan confirming zero hardcoded keys or unintended authentication changes.
