# Product Requirements Document (PRD)
# Caloric Countdown

## 1. Product Overview

### Product Name
Caloric Countdown

### Product Type
Cross-platform mobile application

### Product Summary
Caloric Countdown is a nutrition budgeting app that helps users avoid overeating later in the day by treating calories and macros like a daily budget. Users log foods as they eat and see how much of their daily calorie and macro budget remains.

### Core Product Thesis
This is not just a calorie tracker. The product centers on pacing, remaining budget visibility, and actionable feedback that helps users make better intake decisions before dinner.

---

## 2. Problem Statement

Many people overconsume calories because dinner becomes the largest meal of the day after too much of the daily budget has already been spent earlier.

Most nutrition apps emphasize logging after the fact. Caloric Countdown should emphasize:

- Remaining budget visibility
- Real-time pacing guidance
- Simple, understandable feedback during the day

---

## 3. Goals

### Primary Goals
- Help users track daily calorie intake
- Help users track daily macro intake
- Show remaining calorie and macro budget clearly
- Provide pacing feedback during the day
- Support basic dietary preferences and restrictions
- Keep food logging fast and low-friction

### Secondary Goals
- Personalize calorie and macro targets
- Provide a clean domain foundation for nutrition rules
- Support future food database integration
- Support future cloud sync and health platform integration

---

## 4. Non-Goals for V1

The following are explicitly out of scope for V1:

- Barcode scanning
- Image-based meal recognition
- Meal planning
- Grocery planning
- Social/community features
- Coaching features
- Medical-grade dietary guidance
- Advanced analytics dashboards
- Subscription billing
- Gamification systems
- AI-generated nutrition advice
- Push notifications
- Wearable integrations

---

## 5. Target Users

### Primary Users
- Adults who want to manage calorie intake more intentionally
- People trying to lose weight, maintain weight, or follow macro targets
- People who struggle with overeating later in the day
- People who want a simpler, cleaner alternative to heavy nutrition apps

### Secondary Users
- Users with dietary constraints such as gluten-free or lactose-free needs
- Users with condition-aware settings such as diabetic-friendly or low-sodium preferences
- Users following dietary patterns such as keto, low-carb, high-protein, or Mediterranean

---

## 6. Product Principles

- Fast logging matters more than exhaustive complexity
- Remaining budget must be visually prominent
- Feedback should be useful, not preachy
- V1 should be deterministic, simple, and explainable
- The app must be usable before backend completion
- Science should inform defaults, but users must be able to override targets

---

## 7. User Needs

Users need to be able to:

- Set or confirm a daily calorie target
- Set or confirm macro targets
- Override calculated targets
- Search for food quickly
- Log food quickly
- See calories remaining
- See protein, carbs, and fat remaining
- Receive pacing feedback during the day
- Record dietary preferences and constraints
- Use the app without excessive setup or cognitive load

---

## 8. Core User Stories

### Setup
- As a user, I want to enter my age, sex, height, weight, activity level, and goal so the app can estimate daily calorie and macro targets.
- As a user, I want to override calorie and macro targets if I already know what I want.

### Daily Tracking
- As a user, I want to search for food and log it quickly.
- As a user, I want to immediately see my remaining calories and macros after logging food.
- As a user, I want to see whether I am spending my daily budget too quickly.

### Dietary Support
- As a user, I want to store dietary constraints and preferences so the app can flag foods that may not fit.
- As a user, I want simple feedback language rather than complex medical terminology.

### Ongoing Profile Management
- As a user, I want to edit my profile, goals, preferences, and overrides later.
- As a user, I want my data to persist locally on my device.

---

## 9. V1 Scope

### Included in V1
- Onboarding and profile setup
- Personalized calorie target estimation
- Personalized macro target estimation
- Manual calorie override
- Manual macro override
- Food search using mocked data
- Food detail preview
- Add food to daily log
- Dashboard with remaining calorie and macro budget
- Daily log screen
- Dietary preference storage
- Simple pacing feedback
- Local persistence
- Clean provider abstraction for future food API integration

### Deferred
- USDA FoodData Central live integration
- Authentication
- Cloud sync
- HealthKit integration
- Health Connect integration
- Barcode scanner
- Notifications
- Admin tools
- Analytics dashboards

---

## 10. Functional Requirements

### 10.1 Onboarding / Profile Setup
The app must allow the user to input:

- Age
- Sex
- Height
- Weight
- Activity level
- Goal: maintain, lose, gain
- Dietary constraints
- Dietary pattern preferences
- Condition-aware settings
- Optional calorie override
- Optional macro overrides

The app must calculate default daily calorie and macro targets using deterministic logic.

The app must allow the user to accept or override those values.

### 10.2 Dashboard
The dashboard must display:

- Daily calorie target
- Calories consumed
- Calories remaining
- Protein target, consumed, remaining
- Carbs target, consumed, remaining
- Fat target, consumed, remaining
- Feedback cards for pacing and dietary fit
- Quick access to food logging

### 10.3 Food Search
The app must support:

- Text-based search
- List of matching foods
- Food detail preview
- Selection of serving quantity
- Add-to-log flow

V1 must use mocked food data behind a provider interface.

### 10.4 Food Logging
Each food entry must capture:

- Food name
- Quantity
- Serving size
- Calories
- Protein
- Carbs
- Fat
- Optional fiber
- Optional sugar
- Optional sodium
- Meal type
- Timestamp

The app must update daily totals and remaining budget immediately after saving an entry.

### 10.5 Daily Log
The app must show a list of daily food entries.

The app should support:

- Chronological display
- Optional meal grouping if simple to implement
- Daily totals summary

### 10.6 Dietary Preferences
The app must distinguish between:

#### Medical / Intolerance Constraints
- Gluten-free
- Lactose-free
- Nut-free
- Similar hard exclusions

#### Condition-Aware Settings
- Diabetic-friendly
- Low-sodium
- Similar cautionary guidance

#### Dietary Pattern Preferences
- Keto
- Low-carb
- High-protein
- Mediterranean
- Similar pattern-oriented preferences

The app must store these distinctly in the data model.

### 10.7 Feedback Engine
The app must generate simple feedback messages such as:

- You have 1320 calories remaining today
- You have already used 68 percent of your calorie budget by 1:15 PM
- Your remaining dinner budget is 540 calories
- You are low on remaining protein relative to your target
- This item may not fit your gluten-free preference
- This item is high in sugar relative to your diabetic-friendly setting

Feedback must be deterministic and explainable in V1.

---

## 11. Data Model Requirements

The app must include domain support for the following entities:

- `UserProfile`
- `DailyBudget`
- `FoodEntry`
- `DietaryProfile`
- `FeedbackMessage`
- `FoodDataProvider`

Detailed definitions belong in the architecture and domain model documentation.

---

## 12. UX Requirements

### UX Principles
- Fast
- Clean
- Minimal
- Mobile-first
- Low clutter
- Remaining budget visually prominent
- Feedback readable at a glance

### V1 UX Expectations
- No dense charts
- No excessive analytics views
- Logging flow should require as few taps as practical
- Dashboard should prioritize current remaining budget over historical detail

---

## 13. Success Criteria for V1

V1 is successful if:

- A user can complete onboarding in a few minutes
- A user can log food quickly
- A user can clearly see remaining calorie and macro budget
- A user receives pacing feedback during the day
- The app runs fully with local persistence and mocked data
- The codebase is modular enough to support future backend and API integrations

---

## 14. Release Strategy

### Phase 1
Local-first runnable MVP:
- No login required
- Mocked food data
- Local persistence only
- Core budget and feedback workflow

### Phase 2
Optional cloud layer:
- Supabase authentication
- Supabase sync for profile and logs
- Same local-first experience with cloud backup

### Phase 3
Platform and data integrations:
- USDA FoodData Central
- Apple HealthKit
- Android Health Connect

---

## 15. Known Risks

- Food logging friction may reduce engagement if the flow is too slow
- Nutrition logic can become overly complex if V1 scope is not controlled
- Dietary guidance can become medically risky if language becomes too prescriptive
- External food data integration can introduce data normalization complexity
