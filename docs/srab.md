---

## **1\. SYSTEM OVERVIEW**

### **Purpose**

To build a **gamified, competitive, social learning platform** where users:

* Learn multiple courses

* Take adaptive quizzes

* Compete via ratings, tournaments, and ghost races

* Build identity via avatars, badges, and personalities

* Maintain streaks and habits

---

### **Target Platforms**

* Web (Desktop \+ Mobile web, app-like UI)

* Backend API (REST, future GraphQL possible)

---

## **2\. MONOREPO PROJECT STRUCTURE**

`learning-arena/`  
`│`  
`├── frontend/                 # Vite + React`  
`│   ├── public/`  
`│   ├── src/`  
`│   │   ├── app/              # App shell & routing`  
`│   │   ├── pages/            # Route-level pages`  
`│   │   ├── components/`  
`│   │   │   ├── ui/            # shadcn components`  
`│   │   │   ├── layout/        # Sidebar, right rail`  
`│   │   │   ├── quiz/`  
`│   │   │   ├── gamification/`  
`│   │   │   ├── social/`  
`│   │   │   ├── admin/`  
`│   │   │   └── media/         # sounds, animations`  
`│   │   ├── features/`  
`│   │   ├── hooks/`  
`│   │   ├── store/             # Zustand`  
`│   │   ├── lib/               # API client`  
`│   │   └── styles/`  
`│   │`  
`│   └── vite.config.ts`  
`│`  
`├── backend/                  # Express + Prisma`  
`│   ├── src/`  
`│   │   ├── app.ts`  
`│   │   ├── server.ts`  
`│   │   ├── routes/`  
`│   │   ├── controllers/`  
`│   │   ├── services/`  
`│   │   ├── middlewares/`  
`│   │   ├── prisma/`  
`│   │   └── utils/`  
`│   └── prisma/`  
`│`  
`├── shared/                   # Shared types & zod schemas`  
`│`  
`└── docs/                     # Diagrams + specs`

---

## **3\. FRONTEND — PAGE-BY-PAGE COMPONENT DESIGN**

---

## **3.1 PUBLIC PAGES**

### **Landing Page (`/`)**

**Purpose:** Conversion \+ explanation

**Components**

* `HeroSection`

* `AnimatedMascot`

* `CoursePreviewCards`

* `RatingLadderPreview`

* `TestimonialsScroller`

* `CTAButtons`

**Behavior**

* Heavy animation

* No auth required

* CTA → Signup page with signup tab active

---

### **Auth Page (`/auth`)**

**Components**

* `AuthSliderToggle`

* `SignupForm`

* `LoginForm`

* `PasswordStrengthMeter`

**Logic**

* URL param controls initial tab

* Smooth slider animation

* Validation via Zod

---

## **3.2 APP SHELL (AFTER LOGIN)**

### **Layout Components (Global)**

#### **Left Sidebar**

* `UserProfileCard`

* `CourseNavigation`

* `SkillTreeShortcut`

* `LearnLink`

* `CompeteLink`

* `StudyRoomLink`

* `ShopLink`

---

#### **Right Utility Rail**

* `RightHeader`

  * Course Switcher

  * Streak Badge

  * Hearts Counter

  * Gems Counter

  * XP Bar

* `QuestWidget`

* `AdsSlot`

* `FooterLinks`

---

#### **Center Content Area**

Dynamic per page.

---

## **3.3 CORE USER PAGES**

---

### **Dashboard (`/home`)**

**Components**

* `WelcomeBanner`

* `ActiveCourseProgress`

* `NextLessonCard`

* `DailyQuestSummary`

* `FriendActivityFeed`

---

### **Course Skill Tree (`/course/:id/tree`)**

**Components**

* `SkillTreeCanvas`

* `SkillNode`

* `LockedSkillOverlay`

* `SkillDetailsModal`

**Logic**

* Adaptive unlocks

* Difficulty indicators

* Personality hints

---

### **Learning Page (`/course/:id/learn/:skillId`)**

**Components**

* `LessonViewer`

* `StoryViewer` (for story lessons)

* `InlineQuiz`

* `ProgressIndicator`

---

### **Quiz Page (`/quiz/start`)**

**Components**

* `QuizHeader`

* `QuestionRenderer`

* `TimerBar`

* `AnswerOptions`

* `FeedbackAnimation`

* `NextButton`

**Modes**

* Rated Mode

* Practice Mode

---

### **Results Page (`/quiz/result`)**

**Components**

* `ScoreSummary`

* `XPAnimation`

* `RatingDelta`

* `GhostRaceResult`

* `RetryButtons`

---

## **3.4 SOCIAL & COMPETITION**

---

### **Leaderboards (`/leaderboards`)**

**Components**

* `LeaderboardTabs`

* `LeaderboardTable`

* `UserRankHighlight`

Filters:

* Global

* Course

* Friends

* Personality

---

### **Ghost Mode (`/ghosts`)**

**Components**

* `GhostSelectModal`

* `GhostRaceVisualizer`

* `SplitTimerBars`

---

### **Tournaments (`/tournaments`)**

**Components**

* `TournamentCard`

* `BracketView`

* `CountdownTimer`

* `PrizeBanner`

---

### **Friends (`/friends`)**

**Components**

* `UserSearch`

* `FriendCard`

* `FriendStreakBadge`

* `ChallengeButton`

---

## **3.5 PROFILE & IDENTITY**

---

### **Profile Page (`/profile/:username`)**

**Components**

* `AvatarDisplay`

* `PersonalityBadge`

* `BadgesGrid`

* `CourseStats`

* `AchievementsTimeline`

---

### **Shop (`/shop`)**

**Components**

* `ShopTabs`

* `AvatarPreview`

* `OutfitCard`

* `ConfirmPurchaseModal`

---

## **3.6 NOTIFICATIONS & SETTINGS**

---

### **Notifications**

* `NotificationBell`

* `NotificationList`

* `PreferenceToggles`

Triggers:

* Streak risk

* Quest completion

* Ghost defeat

* Tournament ending

---

### **Settings**

* Sound toggles

* Notification preferences

* Privacy settings

---

## **4\. BACKEND — SYSTEM DESIGN**

---

## **4.1 BACKEND LAYERING**

`Request`  
 `→ Auth Middleware`  
 `→ RBAC Guard`  
 `→ Controller`  
 `→ Service (Business Logic)`  
 `→ Prisma (DB)`

---

## **4.2 CORE BACKEND MODULES**

---

### **Auth Service**

* Signup / Login

* JWT Access \+ Refresh

* Password hashing

* Role injection

---

### **Course Service**

* CRUD courses (admin)

* Enroll/unenroll

* Switch active course

---

### **Learning Service**

* Serve lessons

* Track progress

* Unlock skills

* Story progression

---

### **Quiz Service**

* Quiz generation

* Adaptive difficulty

* Rating \+ XP calc

* Ghost recording

---

### **Rating & Personality Service**

* Elo updates

* Personality signal tracking

* Recommendation logic

---

### **Social Service**

* Follow/unfollow

* Friend streaks

* Ghost access control

---

### **Gamification Service**

* XP

* Levels

* Hearts regen

* Gems economy

* Achievements

---

### **Tournament Service**

* Weekly creation

* Rankings

* Rewards distribution

---

### **Notification Service**

* In-app notifications

* Email hooks

* Preference filtering

---

## **5\. NON-FUNCTIONAL REQUIREMENTS (SRS)**

---

### **Performance**

* \<300ms API response for quizzes

* Cached leaderboards

* Stateless backend

---

### **Security**

* RBAC enforced at route & service level

* Rate limiting

* Input validation everywhere

---

### **Scalability**

* Async competitions (ghost mode)

* Horizontal scaling supported

* No real-time dependency in MVP

---

### **Accessibility**

* Keyboard navigation

* Reduced motion mode

* Sound toggle

