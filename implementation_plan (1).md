# SM GYAN — Bilingual Educational Android App

SM GYAN is a modern blue-and-white Android learning companion designed for Indian school students, MP Board candidates, and government exam aspirants. It unifies structured bilingual study material (English and Hindi), live AI tutoring, multimodal photo doubt solving, daily quizzes, previous year papers, a study timetable, and cloud-synced progress tracking into one smooth mobile experience.

## User Review & Critical Decisions

> [!IMPORTANT]
> **Firebase Setup Required After Approval**: Because SM GYAN combines live AI tutoring (AI Teacher & Photo Question Solver) with cloud-synced progress tracking via Google Sign-In, execution will request one-time confirmation in the Firebase setup dialog to provision **Firestore**, **Google Sign-In**, and **Firebase AI Logic** (no manual API key required).

- **Confirmed — Bilingual Experience**: Instant Hindi (`हिं`) and English (`EN`) toggle available throughout the app, switching interface labels, sample educational content, quiz questions, and AI Teacher response language seamlessly.
- **Confirmed — Cloud Sync with Google Sign-In**: Student progress, chapter completions, bookmarked notes, quiz attempts/streaks, study timetable blocks, and solved photo doubts sync per account via Google Sign-In and Firestore.
- **Confirmed — Photo Question Solver Input**: Supports both live camera capture and the zero-permission Android gallery photo picker, paired with multimodal step-by-step AI explanations.
- **Confirmed — Post-Splash Experience**: Animated SM GYAN splash screen transitions smoothly into Google Sign-In (when signed out) and directly into a **Unified Dashboard** surfacing all three study tracks side by side.
- **Design Assumption**: Initial launch includes curated bilingual sample educational datasets for Classes 9–12, MP Board (10th & 12th), and all five Government Exam categories (SSC, Railway, Police, Patwari, Banking) so every section is immediately interactive on day one.

---

## 1. Overview & Core Concept

- **What It Does**: Brings three core exam ecosystems under one roof—**School Study (Classes 9–12)**, **MP Board Preparation**, and **Government Exam Preparation (SSC, Railway, Police, Patwari, Banking)**—enhanced by an always-ready **AI Teacher** and **Photo Question Solver**.
- **Target Audience / Persona**: High school and senior secondary students (Classes 9–12, especially Madhya Pradesh Board) and competitive exam aspirants who switch comfortably between Hindi and English and study primarily on Android phones.
- **Key Value**: Eliminates juggling separate PDFs, quiz apps, planners, and doubt-solving tools by linking notes, previous year papers, daily quizzes, AI tutoring, and progress analytics in one bilingual workflow.

---

## 2. User Experience & Visual Design

- **Key User Flows**:
  1. **Launch & Identity**: Animated SM GYAN splash screen featuring the custom logo emblem → smooth transition to Sign-In (with track highlights and a single-tap Google Sign-In button) → instant entry to the Unified Dashboard.
  2. **Unified Dashboard**: Personalized greeting, instant `EN | हिं` language toggle, daily streak pill, hero quick-action card for **Photo Solver & AI Teacher**, the three main track cards (**School Study 9–12**, **MP Board**, **Govt Exams**), Today's Study Timetable preview, and Daily Quiz launcher card.
  3. **School Study (Classes 9, 10, 11, 12)**: Class selector chips → Subject cards (Mathematics, Science/Physics, Chemistry, Biology, English, Hindi/Social Science) → Chapter-wise notes viewer with bilingual toggle, key formulas highlight box, bookmark action, "Mark Complete" toggle, and "Ask AI Teacher about this chapter."
  4. **MP Board Preparation**: Class 10 & 12 tabs showcasing exam blueprint highlights, high-weightage topics, model papers, and Previous Year Question Papers (sample years) with expandable marking-scheme answers.
  5. **Government Exam Preparation**: Dedicated cards for **SSC**, **Railway**, **Police**, **Patwari**, and **Banking** → exam syllabus overview, topic-wise bilingual notes, previous year paper sets, and track-specific quick quiz practice.
  6. **AI Teacher & Photo Question Solver**:
     - *AI Teacher*: Track/subject context chips, starter doubt prompts, streaming multi-turn chat bubbles, bilingual response mode, clear error/retry handling.
     - *Photo Solver*: Camera capture or gallery photo picker → image preview card → optional note input → step-by-step AI breakdown in Hindi or English → save to doubt history or continue in AI Teacher.
  7. **Daily Quiz**: Track filter (Mixed / School / MP Board / Govt Exams), clean single-question cards with progress bar and instant color-coded explanations, final score summary, streak update, and review mode.
  8. **Study Timetable & Progress Tracker**:
     - *Timetable*: Day-of-week selector, chronological study blocks with completion checkboxes, floating action button to add/edit study sessions, and delete confirmation.
     - *Progress*: Mastery ring and progress bars per track, weekly quiz accuracy chart, study streak counter, chapters completed, saved doubts count, and Google account/language settings.

- **Visual Identity & Theme**:
  - *Aesthetic Direction*: Crisp, scholarly, modern **Royal Blue & Pure White**—authoritative and calm like a top-tier digital academy, with generous breathing room and zero visual clutter.
  - *Color Palette & Mood*:
    - Primary Brand Blue: `#1565C0` (buttons, active indicators, primary icons, hero headers)
    - Deep Navy Accent: `#0D2B52` (splash backdrop gradient, display headings, high-contrast cards)
    - Sky Highlight: `#2196F3` / `#E3F2FD` (soft tint containers, active pills, progress tracks)
    - Surface & Canvas: Pure White `#FFFFFF` cards floating on ultra-light Ice Blue-Gray `#F4F7FC` background
    - Semantic Accents: Emerald `#0F9D58` (completed/correct), Amber `#F59E0B` (streaks/bookmarks), Coral `#D93025` (errors/incorrect quiz options)
  - *Typography & Hierarchy*: Local bundled **Plus Jakarta Sans** for crisp geometric English headings and numerals paired with **Noto Sans Devanagari** for clean, balanced Hindi typography. Strict accessibility scaling (`sp`) and generous line height for Devanagari script legibility.
  - *Component Styling & Layout*: Material Design 3 with soft `16–20.dp` rounded cards, subtle hairline borders (`#DCE6F5`) instead of heavy shadows, crisp filled/outlined icons, full edge-to-edge layout with safe system bar insets, adaptive `NavigationBar` on phones and `NavigationRail` on tablets/foldables, and minimum `48.dp` touch targets on every control.
  - *Visual Assets*: Custom-generated SM GYAN adaptive launcher icon, high-craft emblem for the splash/sign-in hero, and cohesive blue-and-white educational banner artwork for the dashboard and exam tracks.

- **Interactive Feedback & Motion**:
  - Spring-animated splash emblem reveal and staggered dashboard card entrance (under 300ms).
  - Live typing/streaming indicator while AI Teacher and Photo Solver generate responses.
  - Tactile ripple feedback on every card/chip/button, animated quiz progress bars, and clear empty/loading/error states with actionable retry buttons.

---

## 3. Key Product Decisions & Trade-Offs

- **Decision 1: Bilingual Content Strategy**
  - *Chosen Approach*: Dual-language data model storing paired English and Hindi strings across UI copy, sample notes, quiz items, and paper Q&As, toggled instantly via a persistent state flag.
  - *Why*: Delivers zero-latency language switching without waiting on network translation and ensures mathematically/academically accurate Hindi terminology.
  - *Alternatives Considered*: Machine-translating English screens at runtime—rejected due to slower switching and weaker exam-specific Hindi phrasing.

- **Decision 2: Cloud Persistence & Auth Architecture**
  - *Chosen Approach*: Google Sign-In (Credential Manager) paired with user-scoped Firestore collections for progress, quiz results, bookmarks, timetable entries, saved photo doubts, and preferences.
  - *Why*: Protects student study effort across reinstalls and devices while keeping each student's data strictly isolated by user ID.
  - *Alternatives Considered*: Local-only storage—passed over in favor of confirmed cloud sync requirement.

- **Decision 3: AI Integration & Model Failover**
  - *Chosen Approach*: Firebase AI Logic with App Check attestation using `gemini-4-hydrogen` (`ThinkingLevel.LOW`) for streaming AI Teacher chat and multimodal Photo Question Solver, paired with automatic failover to `gemini-3.5-flash-lite` (`ThinkingLevel.MINIMAL`) on timeouts or transient overload.
  - *Why*: Requires zero client-side API keys, streams first words rapidly, handles handwritten/textbook photos accurately, and keeps errors transparent with retry options.

- **Decision 4: Camera & Photo Selection Compliance**
  - *Chosen Approach*: Combine runtime-permission camera capture (via temporary app-private `FileProvider` URI) with Android's zero-permission Photo Picker for gallery selection.
  - *Why*: Full user flexibility while avoiding broad media storage permissions and staying compliant with Google Play policies.

- **Decision 5: Bottom Navigation Structure**
  - *Chosen Approach*: 5 focused primary destinations — **Home**, **Study**, **AI Solver**, **Quiz**, **Progress** — with Study hosting unified tabs for School (9–12), MP Board, and Govt Exams, and Timetable/Papers accessible directly from Home and contextual links.
  - *Why*: Keeps every core section one or two taps away without crowding the bottom bar.

---

## 4. Technical Architecture & Data Strategy *(Technical Reference)*

- **Architecture & Component Diagram**:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                          UI Layer (Jetpack Compose)                     │
│  Splash Screen ─► Google Sign-In Screen ─► Adaptive App Shell (M3)      │
│                                                                         │
│  ┌───────────┐  ┌───────────────┐  ┌─────────────┐  ┌────────────────┐  │
│  │   Home    │  │ Study & Exams │  │  AI & Photo │  │ Quiz & Planner │  │
│  │ Dashboard │  │ • Class 9–12  │  │ • AI Chat   │  │ • Daily Quiz   │  │
│  │ • Tracks  │  │ • MP Board    │  │ • Camera +  │  │ • PYQ Archive  │  │
│  │ • EN|हिं  │  │ • SSC/Rail/   │  │   Picker    │  │ • Timetable    │  │
│  │ • Quick   │  │   Pol/Pat/Bnk │  │ • History   │  │ • Progress Hub │  │
│  └─────┬─────┘  └───────┬───────┘  └──────┬──────┘  └───────┬────────┘  │
└────────┼────────────────┼─────────────────┼─────────────────┼───────────┘
         │                │                 │                 │
         ▼                ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    State Layer (MVVM ViewModels + StateFlow)            │
│  Auth & Prefs VM  │  Study Content VM  │  AI Teacher/Solver VM │ Quiz VM│
└────────┬────────────────┬─────────────────┬─────────────────┬───────────┘
         │                │                 │                 │
         ▼                ▼                 ▼                 ▼
┌──────────────────────────────────┐  ┌───────────────────────────────────┐
│        Data & Cloud Layer        │  │        AI & Media Services        │
│ • Bundled Bilingual Sample Bank  │  │ • Firebase AI Logic + App Check   │
│   (Notes, PYQs, Quizzes, Tracks) │  │   (gemini-4-hydrogen -> fallback  │
│ • Firestore (Named DB per UID)   │  │    gemini-3.5-flash-lite)         │
│ • Firebase Auth (Google ID)      │  │ • Camera Capture (FileProvider)   │
│                                  │  │ • Android Photo Picker            │
└──────────────────────────────────┘  └───────────────────────────────────┘
```

- **Data Model & State**:
  - **Bundled Educational Catalog** *(in-memory bilingual repository)*:
    - *StudyTracks*: School (Classes 9–12), MP Board (10 & 12), Govt Exams (SSC, Railway, Police, Patwari, Banking).
    - *Chapters & Notes*: Bilingual title, subject, summary, structured bullet takeaways, key formulas, practice tips.
    - *Previous Year Papers*: Exam category, year, duration, marks, bilingual sample questions with official-style marking schemes and step-by-step answers.
    - *Daily Quiz Bank*: Bilingual multiple-choice questions tagged by track, subject, difficulty, correct index, and explanation.
  - **Cloud User Records** *(Firestore, strictly isolated under `/users/{userId}` with validated security rules)*:
    - *Profile & Preferences*: Display name, selected language (`EN` / `HI`), preferred default track, daily streak count, last quiz date.
    - *Chapter Progress*: Completed flag, bookmarked flag, updated timestamp.
    - *Quiz Attempts*: Track, score, total questions, accuracy, language used, completed timestamp.
    - *Timetable Entries*: Title, subject, track, day of week, start time, end time, completion status.
    - *Solved Doubts History*: Track/subject label, prompt or image summary, AI step-by-step solution, timestamp.
    - *AI Teacher Messages*: Recent conversation turns scoped per user for continuity across sessions.

- **Interactive Component & State Mapping**:
  - *Language Toggle (`EN | हिं`)* → Updates active UI language state immediately and persists choice to the user's Firestore profile.
  - *Chapter Note Card Actions* → Toggle bookmark or mark chapter complete; optimistically updates UI and persists to Firestore with error rollback/snackbar.
  - *AI Teacher Input & Quick Chips* → Validates non-empty message, injects selected track/language system instruction, streams tokens progressively into chat bubble state, surfaces real errors with retry.
  - *Photo Solver Capture / Picker* → Requests `CAMERA` permission on demand for capture (graceful rationale/denied state) or launches zero-permission Photo Picker; compresses selected bitmap safely under payload limits before sending to multimodal Gemini.
  - *Daily Quiz Flow* → Tracks selected option, reveals explanation immediately, accumulates score, saves attempt & updates daily streak in Firestore upon completion.
  - *Study Timetable CRUD* → Modal bottom sheet validates title/day/time fields, writes create/update/toggle/delete mutations to Firestore with real-time snapshot listener sync.
  - *Progress Tracker* → Computes live mastery percentages, streak badges, and weekly quiz chart directly from observed Firestore collections.
  - *Auth & Sign-Out* → Uses Credential Manager with single-option requests (`GetSignInWithGoogleOption` interactive, `GetGoogleIdOption` silent auto sign-in), `key(uid)` scoping to prevent cross-account leaks, and `NonCancellable` sign-out.

- **Key Sequences & Security Rules Strategy**:
  - Security rules strictly allow authenticated users to read/write only their own `/users/{userId}` documents, validating required fields, data types, bounds, and server timestamps (`<= request.time`).
  - Rules are paired with local emulator unit tests (`firestore.test.js`) covering unauthenticated/cross-user denial and valid CRUD payloads prior to deployment.
  - App Check is initialized at activity startup before any Compose UI, ViewModel creation, or Firebase AI Logic call.
