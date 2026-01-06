# **🔹 PHASE 1 — FOUNDATION (Day 1–14)**

### **🎯 Phase-1 Goal**

A user can **sign up → enroll in a course → learn → take quizzes → earn XP & rating → come back tomorrow**.

---

## **🧱 WEEK 1 — CORE INFRASTRUCTURE**

---

### **Day 1 – Repo & Environment Setup**

**Goals**

* Zero ambiguity from day one

**Tasks**

* Create monorepo structure

* Initialize:

  * `frontend/` (Vite \+ React \+ TS)

  * `backend/` (Express \+ TS)

* Setup env files

* Neon DB created

* Prisma init

**Deliverables**

* App runs locally (FE \+ BE)

* DB connects successfully

---

### **Day 2 – Prisma & Database**

**Goals**

* Lock the data model early

**Tasks**

* Implement final Prisma schema

* Run migrations

* Seed:

  * Admin user

  * Math course

  * Sample topics \+ skills

**Deliverables**

* DB stable

* Seed data verified

---

### **Day 3 – Backend Auth System**

**Goals**

* Secure identity layer

**Tasks**

* Signup endpoint

* Login endpoint

* JWT auth middleware

* Password hashing

* Role injection

**Deliverables**

* Auth works via Postman

---

### **Day 4 – Frontend Auth Pages**

**Goals**

* First visible UI win

**Tasks**

* Landing page stub

* Auth page slider (signup/login)

* API wiring

* Token storage

**Deliverables**

* User can signup & login

---

### **Day 5 – Course & Enrollment Backend**

**Goals**

* Enable course access

**Tasks**

* Course CRUD (admin-only)

* Enrollment endpoints

* Active course logic

**Deliverables**

* Enroll/unenroll works

---

### **Day 6 – Core Layout (App Shell)**

**Goals**

* Visual foundation

**Tasks**

* Left sidebar

* Center content area

* Right utility rail

* Responsive behavior

**Deliverables**

* App feels like a real product

---

### **Day 7 – Course Dashboard**

**Goals**

* Give users direction

**Tasks**

* Course dashboard page

* Show:

  * XP

  * Rating

  * Progress

* Zustand store for course state

**Deliverables**

* Users see progress after login

---

## **🧠 WEEK 2 — LEARNING & QUIZZES**

---

### **Day 8 – Learning Content (Backend \+ Frontend)**

**Goals**

* Learning before competition

**Tasks**

* Lesson fetch endpoints

* Static lesson viewer

* Topic → Skill navigation

**Deliverables**

* Users can read lessons

---

### **Day 9 – Quiz Engine (Backend)**

**Goals**

* Core product loop

**Tasks**

* Quiz generation logic

* Question randomization

* Answer evaluation

* Store attempt results

**Deliverables**

* Quiz works via API

---

### **Day 10 – Quiz UI (Frontend)**

**Goals**

* Make quizzes feel fun

**Tasks**

* Question renderer

* Timer

* Answer feedback

* Hearts system

**Deliverables**

* Quiz usable end-to-end

---

### **Day 11 – XP, Levels, Rating**

**Goals**

* Progression dopamine

**Tasks**

* XP calculation

* Level progression

* Simple Elo update per quiz

* Frontend animations

**Deliverables**

* Users feel rewarded

---

### **Day 12 – Bug Fixing & UX Polish**

**Goals**

* Stabilize Phase-1

**Tasks**

* Edge cases

* Empty states

* Loading skeletons

* Error handling

**Deliverables**

* No major blockers

---

### **Day 13 – Streak System (Core)**

**Goals**

* Habit loop starts

**Tasks**

* Track daily activity

* Increment streaks

* Streak badge in UI

**Deliverables**

* “Come back tomorrow” effect

---

### **Day 14 – Phase-1 Freeze & Review**

**Goals**

* Protect velocity

**Tasks**

* Code freeze

* Manual QA

* Internal testing

* Decide Phase-2 scope

**Deliverables**

* Phase-1 is SHIPPABLE

---

# **🔥 PHASE 2 — ENGAGEMENT (Day 15–28)**

### **🎯 Phase-2 Goal**

Users **stay**, compete, personalize identity, and feel social pressure.

---

## **⚡ WEEK 3 — COMPETITION & PERSONALITY**

---

### **Day 15 – Leaderboards**

* Global leaderboard

* Course leaderboard

* Rank highlighting

---

### **Day 16 – Personality Tracking**

* Log learning signals

* Store metrics

* No UI yet

---

### **Day 17 – Personality Selection UI**

* Personality picker

* Store initial choice

* Badge display

---

### **Day 18 – Ghost Mode (Backend)**

* Record best quiz runs

* Fetch ghost data

* Compare performance

---

### **Day 19 – Ghost Mode UI**

* Ghost progress bar

* Time delta animation

---

### **Day 20 – Notifications (In-App)**

* Notification table

* Triggers:

  * Streak risk

  * Quest completion

  * Ghost defeat

---

### **Day 21 – Practice Mode**

* Unlimited hearts

* Lower XP

* No rating loss

---

## **🚀 WEEK 4 — RETENTION & IDENTITY**

---

### **Day 22 – Quests System**

* Daily quests

* Weekly quests

* Rewards

---

### **Day 23 – Achievements & Badges**

* Badge definitions

* Unlock logic

* Profile display

---

### **Day 24 – Avatars & Customization**

* Avatar base

* Outfit logic

* Gem spend UI

---

### **Day 25 – Sound Effects**

* Audio hooks

* Toggle option

* Event-based sounds

---

### **Day 26 – Stories (Lite)**

* Interactive stories

* Embedded quizzes

* XP reward

---

### **Day 27 – Final QA & Analytics**

* Drop-off checks

* Difficulty sanity

* Rating stability

---

### **Day 28 – Phase-2 Freeze & Launch**

* Deployment

* Early user testing

* Feedback collection

---

# **🧠 PRODUCT MANAGEMENT RULES (VERY IMPORTANT)**

* **No new features mid-phase**

* Bugs \> Features

* Quiz fun \> Everything else

* Retention \> Marketing

