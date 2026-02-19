# Vocabulary Learning App - Complete Product Requirements

## 📋 Project Overview

Build a cross-platform vocabulary learning application that helps users learn English words while reading PDF books. The app focuses on contextual learning with spaced repetition, designed for users who have decent spoken English but struggle with written vocabulary in literature and technical texts.

---

## 🎯 Target Users

**Primary User Profile:**
- English speakers with good oral communication skills
- Need to expand written vocabulary for reading literature, technical books, or academic materials
- Want to learn words in context rather than isolated flashcards
- Need cross-device synchronization (phone, tablet, computer)

---

## ✨ Core Features

### 1. PDF Library Management

**Requirements:**
- Users can upload multiple PDF files (up to 50MB per file)
- Display books in a grid layout with:
  - Book name
  - Reading progress (0-100%)
  - Progress bar visualization
  - Upload date
- Support for various PDF types:
  - Novels and literature
  - Technical books
  - Academic papers
  - Business documents
- Automatic progress tracking (remember last read position)
- Display images and tables within PDFs

**Technical Notes:**
- Store PDFs in cloud storage (Supabase Storage or similar)
- Save reading position per book per user
- Support files up to 50MB

---

### 2. Interactive Reading Experience

**PDF Rendering:**
- Display actual PDF content (not just sample text)
- Support text selection
- Preserve original formatting
- Display embedded images and tables
- Smooth scrolling and navigation

**Word Selection & Translation:**
- Click or select any word or phrase to translate
- Support both single words and multi-word phrases (e.g., "take off", "machine learning")
- Translation uses **context-aware AI** (not dictionary lookup)
- Translation popup shows:
  - Selected word/phrase
  - Chinese translation based on context
  - Play button for American English pronunciation
  - "Add to Vocabulary" button

**Translation Requirements:**
- Use Claude API (or similar AI) for contextual translation
- Pass surrounding sentence/paragraph as context
- Translate idioms and phrases correctly based on usage
- Display simplified Chinese (not traditional)

**Pronunciation:**
- Use Text-to-Speech with American English accent
- Slow, clear pronunciation (0.8x speed)
- Play button visible in translation popup

---

### 3. Vocabulary Management

**Adding Words:**
- After translation, user can choose to add to vocabulary
- Show dialog to manually select/edit example sentence
- User can trim sentence to keep only relevant portion
- Support adding multiple example sentences for same word from different books

**Vocabulary Entry Structure:**
```
- Word/phrase (e.g., "artificial intelligence")
- Chinese translation (e.g., "人工智能")
- Example sentence(s) - can have multiple from different sources
- Source book name and ID
- Metadata:
  - Date added
  - Next review date (timestamp)
  - Review interval (milliseconds)
  - Review count
  - Easy count (for spaced repetition)
  - Last reviewed timestamp
```

**Duplicate Handling:**
- Same word cannot be added twice to vocabulary
- If word exists, allow adding additional example sentences
- Multiple sentences separated by " | " delimiter

**Vocabulary List View:**
- Display all words in learning state
- Show for each word:
  - Word/phrase
  - Translation
  - All example sentences
  - Source book(s)
  - Number of reviews
- Play pronunciation button for each word
- Delete button to remove word

---

### 4. Spaced Repetition System

**Review Algorithm:**

The app uses a modified Ebbinghaus spaced repetition algorithm:

```
User Feedback Options:
- 😢 Hard (Red)   → Review again in 10 minutes
- 😐 Okay (Yellow) → Review in 1 day (first time) OR interval × 1.5
- 😊 Easy (Green)  → Review in 4 days (first time) OR interval × 2.5

Mastery Rule:
- Mark "Easy" 3 times consecutively → Move to "Mastered" collection
- Any "Hard" or "Okay" → Reset easy count to 0
```

**Review Interface:**
- Full-screen flashcard mode
- Show word + example sentence
- Play pronunciation button
- "Show Answer" button reveals translation
- After showing answer, display three emoji buttons (Hard/Okay/Easy)
- Progress indicator: "3 / 15" showing current position
- Auto-advance to next word after feedback
- Exit button to return to vocabulary list

**Due Words Calculation:**
- Only show words where `next_review <= current_time`
- Display count of due words on "Review" button
- If no words due, disable review button

---

### 5. Statistics Dashboard

Display user progress metrics:

```
┌─────────────────────┬─────────────────────┬─────────────────────┐
│  Reviewed Today     │    Total Words      │     Mastered        │
│       12            │        156          │        43           │
└─────────────────────┴─────────────────────┴─────────────────────┘
```

**Calculations:**
- Reviewed Today: Words reviewed with timestamp matching today's date
- Total Words: Count of words in active learning state
- Mastered: Count of words in mastered collection

---

### 6. Mastered Words Collection

**Behavior:**
- Separate collection for mastered words
- Display below active vocabulary list
- Visual distinction (e.g., green background, lower opacity)
- Show word + translation only (no review metadata)
- "Restore" button to move back to active learning
- Never appear in review queue unless restored

---

### 7. Cloud Synchronization

**Requirements:**
- All data syncs across devices in real-time
- Use Supabase (or Firebase) for backend
- Anonymous authentication (auto-login on first use)
- User can optionally bind email later for cross-device access

**Data to Sync:**
- All uploaded PDFs
- PDF reading positions
- Vocabulary entries
- Review history and progress
- Mastered words collection

**Sync Behavior:**
- Auto-save on every change
- Show sync indicator (e.g., "Syncing..." / "Synced")
- Handle offline mode gracefully (queue changes)

---

## 🎨 UI/UX Design Guidelines

### Design Principles
- Clean, minimal interface
- Focus on reading experience
- No unnecessary animations
- Fast, responsive interactions
- Mobile-first design

### Color Scheme
```
Primary: Indigo (#4F46E5)
Secondary: Purple (#9333EA)
Success: Green (#10B981)
Warning: Yellow (#F59E0B)
Error: Red (#EF4444)
Neutral: Gray shades
```

### Typography
- Clear, readable fonts (system fonts)
- Large text size for reading (18px minimum)
- Proper line height for comfortable reading

### Layout
- Library: Grid layout (3 columns on desktop, 1 on mobile)
- Reader: Centered, max-width content area
- Vocabulary: Single column list
- Review: Full-screen cards

---

## 🔧 Technical Stack

### Frontend
- **Framework**: React or React Native
- **Styling**: Tailwind CSS
- **State Management**: React hooks (useState, useEffect)
- **PDF Rendering**: PDF.js or react-pdf

### Backend
- **Database**: Supabase (PostgreSQL)
- **Storage**: Supabase Storage
- **Authentication**: Supabase Auth (Anonymous + Email)
- **Real-time Sync**: Supabase real-time subscriptions

### APIs
- **Translation**: Claude API (Anthropic) with context
- **Text-to-Speech**: Web Speech API or Google Cloud TTS

### Database Schema

```sql
-- Users (managed by auth.users)

-- Books Table
CREATE TABLE books (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id),
  name TEXT,
  pdf_url TEXT,
  size BIGINT,
  progress INTEGER DEFAULT 0,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

-- Vocabulary Table
CREATE TABLE vocabulary (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id),
  book_id UUID REFERENCES books(id),
  book_name TEXT,
  word TEXT,
  translation TEXT,
  sentence TEXT,
  next_review BIGINT,
  interval BIGINT,
  review_count INTEGER,
  easy_count INTEGER,
  last_reviewed BIGINT,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

-- Mastered Words Table
CREATE TABLE mastered_words (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id),
  book_id UUID REFERENCES books(id),
  book_name TEXT,
  word TEXT,
  translation TEXT,
  sentence TEXT,
  review_count INTEGER,
  mastered_at TIMESTAMP,
  created_at TIMESTAMP
);
```

### Security
- Row Level Security (RLS) enabled
- Users can only access their own data
- PDF storage in user-specific folders
- API keys secured (environment variables)

---

## 📱 Platform Delivery

### Phase 1: Web App (MVP)
- Responsive web application
- Works on desktop and mobile browsers
- Progressive Web App (PWA) capabilities
- Can be "installed" on mobile home screen

### Phase 2: Native Mobile App (Optional)
- React Native for iOS and Android
- Native features:
  - Home screen widget for daily review reminder
  - Offline mode
  - Native file picker
  - Better performance

---

## 🚫 Exclusions (What NOT to Include)

❌ Widget functionality (moved to future native app phase)
❌ Multiple language pairs (only English → Chinese)
❌ Social features (sharing, leaderboards, etc.)
❌ Gamification (points, badges, streaks)
❌ Manual vocabulary input (only from reading)
❌ Audio books or video content
❌ Grammar exercises or tests
❌ Dictionary features (only contextual translation)
❌ Word etymology or advanced linguistics
❌ OCR for scanned PDFs (only selectable text)

---

## ✅ Acceptance Criteria

The app is considered complete when:

### Reading Experience
- [ ] User can upload PDF up to 50MB
- [ ] PDF displays with original formatting
- [ ] Can select any word or phrase
- [ ] Translation appears within 2 seconds
- [ ] Pronunciation plays correctly with American accent
- [ ] Reading position is saved automatically

### Vocabulary Management
- [ ] Can add word with custom sentence to vocabulary
- [ ] Can add multiple sentences for same word
- [ ] Vocabulary list shows all added words
- [ ] Can delete words from vocabulary
- [ ] Statistics display correctly

### Review System
- [ ] Review interface shows due words only
- [ ] Three feedback buttons work correctly
- [ ] Words marked "Easy" 3x move to Mastered
- [ ] Review intervals calculated correctly per algorithm
- [ ] Progress indicator accurate

### Cloud Sync
- [ ] All data persists after browser refresh
- [ ] Same data visible on different devices
- [ ] Sync happens within 5 seconds of change
- [ ] Works offline and syncs when online

### Performance
- [ ] PDF loads within 5 seconds
- [ ] Translation API responds within 2 seconds
- [ ] UI interactions feel instant (<100ms)
- [ ] App works smoothly with 100+ words
- [ ] No memory leaks or crashes

---

## 📊 Success Metrics

**User Engagement:**
- Daily active review sessions
- Words learned per week
- Retention rate (7-day, 30-day)

**Learning Effectiveness:**
- Words successfully mastered
- Review accuracy rate
- Time to mastery per word

**Technical Performance:**
- App load time < 3 seconds
- Translation API success rate > 99%
- Sync success rate > 99.9%

---

## 🔮 Future Enhancements (Post-MVP)

### Phase 2 Features:
- Email/password authentication (in addition to anonymous)
- Export vocabulary as CSV/Anki deck
- Dark mode
- Multiple theme options
- Custom review intervals
- Import existing vocabulary lists

### Phase 3 Features:
- Native iOS/Android apps
- Home screen widget with daily words
- Offline PDF reading
- More language pairs (English → Spanish, etc.)
- Word pronunciation with different accents (British, Australian)
- Integration with other reading apps

### Phase 4 Features:
- AI-powered reading comprehension questions
- Personalized vocabulary recommendations
- Integration with digital libraries (Kindle, etc.)
- Collaborative learning (share vocabulary sets)

---

## 🐛 Known Limitations

**Current Prototype Limitations:**
- Translation uses mock data (needs Claude API integration)
- PDF displays sample text only (needs PDF.js integration)
- Browser localStorage has 5-10MB limit (using Supabase solves this)
- Text-to-Speech quality varies by browser

**Planned Improvements:**
- Replace mock translations with real Claude API
- Integrate PDF.js for actual PDF rendering
- Add more sophisticated error handling
- Implement offline mode with service workers
- Add loading states for better UX

---

## 💰 Cost Estimates

### Free Tier Limits:
- **Supabase Free**: 500MB database, 1GB storage, unlimited API requests
- **Claude API**: ~$0.01 per translation (est. 10,000 free translations/month)
- **Hosting**: Free (static HTML) or ~$5/month (Vercel/Netlify)

### Estimated Monthly Costs (100 active users):
```
Supabase: $0 (within free tier)
Claude API: ~$10-20 (2000 translations)
Hosting: $0-5
Total: $10-25/month
```

### Scale Costs (1000 users):
```
Supabase: $25/month (Pro tier)
Claude API: ~$100-200
Hosting: $5-10
Total: ~$130-235/month
```

---

## 📞 Support & Maintenance

**Required Maintenance:**
- Monitor API usage and costs
- Backup database weekly
- Update dependencies monthly
- Monitor error logs
- Respond to user feedback

**Support Channels:**
- In-app feedback button
- Email support
- GitHub issues (if open source)

---

## 🎓 User Onboarding

**First-Time User Flow:**
1. App opens → Auto-creates anonymous account
2. Welcome tooltip: "Upload your first PDF to start learning"
3. After first upload: Show how to select words
4. After adding first word: Show vocabulary and review sections
5. After first review: Explain spaced repetition system

**Help Documentation:**
- FAQ section in app
- Video tutorials (optional)
- Tooltips for key features

---

## ⚖️ Legal & Compliance

**Privacy:**
- No personal data collected (anonymous auth)
- User data encrypted at rest and in transit
- GDPR compliant (right to delete data)
- Privacy policy required

**Content:**
- Users responsible for uploaded PDF copyright
- Terms of service required
- App doesn't store or share PDF content beyond user's account

---

## 🏁 Delivery Checklist

**For Developer/Agency:**
- [ ] Complete source code with comments
- [ ] Database schema and migration scripts
- [ ] API documentation
- [ ] Deployment instructions
- [ ] Environment variables template
- [ ] Testing documentation
- [ ] User documentation
- [ ] Admin documentation

**For Handoff:**
- [ ] Supabase project ownership transfer
- [ ] API keys and credentials
- [ ] Domain and hosting access
- [ ] Analytics setup (if applicable)
- [ ] Monitoring setup (error tracking)

---

## 📝 Additional Notes

**Important Clarifications:**
- The app is for **personal learning**, not for publishing or sharing vocabulary publicly
- Focus is on **reading comprehension**, not writing or speaking skills
- **Context is key** - translations should reflect how the word is used in the sentence
- **Simplicity over features** - a working, polished core experience is better than many half-finished features

**Design Philosophy:**
- Respect user's time (fast, efficient)
- Minimize friction (auto-save, auto-sync)
- Focus on learning outcomes (effective spaced repetition)
- Mobile-friendly (thumb-reachable buttons)

---

## 🤝 Questions for Clarification

Before starting development, please clarify:

1. **PDF Rendering**: Use PDF.js (complex but full features) or simple iframe (easy but limited)?
2. **Translation API**: Claude API confirmed? Need API key budget?
3. **Authentication**: Start with anonymous only, or add email from day 1?
4. **Hosting**: Preference for Vercel, Netlify, or custom server?
5. **Timeline**: What is the target launch date?
6. **Budget**: What is the development budget and ongoing cost tolerance?

---

**Document Version:** 1.0  
**Last Updated:** January 2025  
**Contact:** [Your contact information]

---

## 📎 Appendices

### Appendix A: API Endpoints

```javascript
// Supabase API Usage Examples

// Upload PDF
const { data, error } = await supabase.storage
  .from('books')
  .upload(`${userId}/${bookId}.pdf`, file);

// Add vocabulary
const { data, error } = await supabase
  .from('vocabulary')
  .insert([{ user_id, word, translation, sentence, ... }]);

// Get due words
const { data, error } = await supabase
  .from('vocabulary')
  .select('*')
  .lte('next_review', Date.now());
```

### Appendix B: Translation Prompt Template

```
Context: "{surrounding_paragraph}"

Translate "{selected_word_or_phrase}" to Simplified Chinese based on how it's used in the context above.

Only provide the Chinese translation, no explanation.
```

### Appendix C: Example User Stories

**Story 1: First-Time User**
> As a new user, I want to upload my English novel and immediately start learning new words, so I can improve my reading vocabulary quickly.

**Story 2: Daily Reviewer**
> As a regular user, I want to review my due words each morning on my commute, so I can retain the words I've learned.

**Story 3: Multi-Device User**
> As a user who reads on multiple devices, I want my reading position and vocabulary to sync automatically, so I can switch devices seamlessly.

---

**End of Requirements Document**
