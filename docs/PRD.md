# VocabApp - Product Requirements Document

## 1. Product Overview

**VocabApp** is a mobile-first web application that helps users learn English vocabulary while reading books and articles. It combines a PDF reader, a word lookup system, and a spaced repetition flashcard system into one seamless experience.

The app is designed to feel like a Kindle reader — users read English content, tap on unfamiliar words to get instant definitions and Chinese translations, save those words, and review them later using scientifically-backed flashcards.

---

## 2. Problem Statement

Language learners often encounter unfamiliar words while reading but lose momentum when switching between a book, a dictionary app, and a flashcard app. There is no single tool that lets them:

- Read English content naturally
- Look up words instantly without leaving the page
- Save words for later review
- Practice using a proven memorization technique

VocabApp solves this by integrating all four activities into one app.

---

## 3. Target Users

- **Primary**: Chinese-speaking English learners (intermediate to advanced level)
- **Secondary**: Anyone who reads English content and wants to build vocabulary
- **Device context**: Primarily mobile (iPhone, iPad), with full desktop support

---

## 4. Core Features

### 4.1 PDF Reader

| Requirement | Detail |
|---|---|
| Upload & store PDFs | Users upload PDF files from their device; files are stored securely in the cloud |
| Full-screen reading mode | Immersive sepia-toned reading experience with auto-hiding controls |
| Page navigation | Tap left/right edges to flip pages; jump-to-page dialog for quick navigation |
| Progress tracking | Current page is automatically saved and restored on next visit |
| Word selection | Long-press (mobile/tablet) or double-click (desktop) to select a word |
| Adjustable selection | Users can drag selection handles to adjust the highlighted word or phrase |
| Custom highlight | Selected text is visibly highlighted with a soft green overlay |
| Word lookup | "Look up" button appears above the selected word; tapping it opens the definition popup |

### 4.2 Article Reader

| Requirement | Detail |
|---|---|
| Paste-to-read | Users paste any English text into a text box and start reading |
| Tap-to-look-up | Each word is individually tappable; tapping opens the definition popup |
| No login required for pasting | Content is session-only (not saved to the cloud) |

### 4.3 Word Lookup & Translation

| Requirement | Detail |
|---|---|
| Chinese translation | Instant English-to-Chinese translation via a local dictionary (140K+ words) with cloud fallback |
| English definition | Sourced from a free dictionary API |
| Example sentence | Shown when available from the dictionary |
| Audio pronunciation | Play button with recorded audio or text-to-speech fallback |
| Save to vocabulary | One-tap save with duplicate detection |

### 4.4 Vocabulary List

| Requirement | Detail |
|---|---|
| View all saved words | Scrollable list with word, translation, definition, and example |
| Search | Filter words by text match |
| Category filter | Filter by learning status: All, Learning, Learned, Difficult |
| Category management | Update a word's category from the list view |
| Audio playback | Play pronunciation for any saved word |
| Delete | Remove words from the list |

### 4.5 Spaced Repetition Review

| Requirement | Detail |
|---|---|
| Due words | Only words scheduled for review today are shown |
| Flashcard format | Shows the English word first; tap to reveal the Chinese translation and definition |
| 3-level self-assessment | Hard (reset progress), Neutral (normal progression), Easy (accelerated progression) |
| SM-2 algorithm | Review intervals calculated using the SuperMemo SM-2 algorithm |
| Session summary | Shows how many words were reviewed when the session ends |

### 4.6 Bookshelf

| Requirement | Detail |
|---|---|
| Library view | Grid display of all uploaded PDFs |
| Resume reading | Tap a book to resume from the last-read page |
| Delete books | Remove a book and its associated PDF file |
| Upload indicator | Loading state shown during file upload |

### 4.7 Authentication

| Requirement | Detail |
|---|---|
| Email/password auth | Standard signup and login |
| Protected routes | Vocabulary, bookshelf, and reader pages require login |
| Session persistence | Users stay logged in across visits |
| Redirect after login | Users return to the page they were trying to access |

---

## 5. Non-Functional Requirements

| Area | Requirement |
|---|---|
| **Platform** | Progressive Web App — installable on iOS, Android, and desktop |
| **Responsiveness** | Fully functional on iPhone, iPad, and desktop browsers |
| **Performance** | PDF pages render within 2 seconds; word lookup completes within 1 second |
| **Security** | All data is user-scoped; row-level security enforced at the database level |
| **Offline** | Dictionary lookup works offline via local JSON file; full offline mode not yet supported |

---

## 6. User Flows

### Reading & Learning Flow
```
Open Bookshelf → Select book → Read PDF
  → Long-press a word → See highlight + "Look up" button
  → Tap "Look up" → See translation + definition popup
  → Tap "Save to Vocabulary" → Word saved
  → Close popup → Continue reading
```

### Review Flow
```
Open Review tab → See flashcard with English word
  → Tap to reveal translation + definition
  → Rate: Hard / Neutral / Easy
  → Next card → ... → Session complete
```

---

## 7. Success Metrics

| Metric | Target |
|---|---|
| Words saved per reading session | 5+ |
| Review session completion rate | 80%+ |
| Daily active users returning to review | 60%+ |
| Average reading session length | 10+ minutes |

---

## 8. Future Considerations

- Offline reading and review support (service worker caching)
- Sentence-level translation for phrases
- Reading statistics and progress charts
- Shared vocabulary lists between users
- Support for EPUB format
- Additional language pairs beyond English-Chinese
