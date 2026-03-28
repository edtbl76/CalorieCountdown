# Architecture Specification
# Caloric Countdown

## 1. Architecture Overview

### Technical Direction
Caloric Countdown will be built as a cross-platform mobile app using:

- Expo
- React Native
- TypeScript

The MVP will follow a local-first architecture with optional cloud sync introduced later.

### Core Architectural Goals
- Keep the first version runnable without backend completion
- Separate UI, domain logic, and data access cleanly
- Make nutrition calculations testable
- Keep food data integration swappable
- Keep future cloud sync additive rather than foundational

---

## 2. Locked Technical Decisions

### Mobile Stack
- Framework: Expo + React Native
- Language: TypeScript
- Navigation: React Navigation
- State Management: Zustand
- Forms: React Hook Form
- Validation: Zod
- Testing: Vitest or Jest for domain tests, React Native Testing Library for UI tests if needed later
- Formatting / Linting: ESLint + Prettier

### Persistence Strategy
V1 must support local persistence for:

- User profile
- Dietary preferences
- Daily food log
- Daily budget state
- Recent food selections if helpful

Recommended default:
- SQLite through an Expo-friendly library
- Repository abstraction so storage choice can evolve later

### Backend Strategy
Future backend default:
- Supabase

Supabase will be the preferred backend for future:
- Authentication
- User profile sync
- Food log sync
- Multi-device backup
- Future cloud persistence needs

Supabase must not be a runtime requirement for the first runnable build.

### Food Data Strategy
V1 food search must use:
- Mock data
- Provider abstraction

Future real provider target:
- USDA FoodData Central

---

## 3. Architecture Style

The application should use a feature-oriented architecture with clear separation between:

- Presentation layer
- Domain layer
- Application/services layer
- Data layer

### Desired Characteristics
- Modular
- Pragmatic
- Testable
- Easy to extend
- No premature abstraction explosion

---

## 4. High-Level System Design

```text
Mobile UI
  -> Feature Screens / Components
  -> App State / View Models
  -> Domain Services / Rules Engine
  -> Repository Interfaces
  -> Local Persistence Adapters
  -> Food Data Provider Adapters

Later:
  -> Cloud Sync Adapter (Supabase)
  -> External Food Provider Adapter (USDA)
  -> Health Platform Integrations
```

---

## 5. Layer Responsibilities

### 5.1 Presentation Layer
Contains:

- Screens
- Navigation
- UI components
- Form handling
- User interaction logic

Responsibilities:
- Render state
- Capture input
- Trigger application/domain actions
- Avoid direct knowledge of persistence or external APIs

The presentation layer must not implement nutrition math directly.

### 5.2 Domain Layer
Contains:

- Core domain types
- Nutrition calculations
- Macro calculations
- Budget calculations
- Pacing calculations
- Dietary rule checks
- Feedback generation

Responsibilities:
- Deterministic business logic
- Pure functions where possible
- Strong unit test coverage

The domain layer must not depend on UI or SDK-specific APIs.

### 5.3 Application / Service Layer
Contains orchestration logic such as:

- Load user profile
- Save food entry
- Compute current daily budget
- Request food search results
- Generate dashboard state

Responsibilities:
- Coordinate domain logic and repositories
- Keep screens thin
- Convert raw data into UI-friendly structures if helpful

### 5.4 Data Layer
Contains:

- Repository interfaces
- Local repository implementations
- Food provider interfaces
- Mock food provider implementation
- Future cloud sync adapters

Responsibilities:
- Data retrieval and persistence
- Isolation of third-party dependencies
- Provider swapping without UI rewrites

---

## 6. Domain Model

### 6.1 UserProfile

```ts
type Sex = 'male' | 'female' | 'other' | 'prefer_not_to_say';
type Goal = 'maintain' | 'lose' | 'gain';
type ActivityLevel = 'sedentary' | 'light' | 'moderate' | 'active' | 'very_active';

interface UserProfile {
  id: string;
  age: number;
  sex: Sex;
  heightCm: number;
  weightKg: number;
  activityLevel: ActivityLevel;
  goal: Goal;
  calorieOverride?: number;
  macroOverride?: MacroTargetOverride;
  dietaryProfile: DietaryProfile;
}
```

### 6.2 DietaryProfile

```ts
interface DietaryProfile {
  constraints: DietaryConstraint[];
  conditionFlags: ConditionFlag[];
  patterns: DietaryPattern[];
}

type DietaryConstraint =
  | 'gluten_free'
  | 'lactose_free'
  | 'nut_free';

type ConditionFlag =
  | 'diabetic_friendly'
  | 'low_sodium';

type DietaryPattern =
  | 'keto'
  | 'low_carb'
  | 'high_protein'
  | 'mediterranean';
```

### 6.3 DailyBudget

```ts
interface DailyBudget {
  date: string;
  calorieTarget: number;
  proteinTargetGrams: number;
  carbsTargetGrams: number;
  fatTargetGrams: number;
  caloriesConsumed: number;
  proteinConsumedGrams: number;
  carbsConsumedGrams: number;
  fatConsumedGrams: number;
  caloriesRemaining: number;
  proteinRemainingGrams: number;
  carbsRemainingGrams: number;
  fatRemainingGrams: number;
}
```

### 6.4 FoodEntry

```ts
type MealType = 'breakfast' | 'lunch' | 'dinner' | 'snack';

interface FoodEntry {
  id: string;
  foodId: string;
  foodName: string;
  quantity: number;
  servingSizeLabel: string;
  calories: number;
  proteinGrams: number;
  carbsGrams: number;
  fatGrams: number;
  fiberGrams?: number;
  sugarGrams?: number;
  sodiumMg?: number;
  mealType: MealType;
  timestamp: string;
}
```

### 6.5 FoodItem

```ts
interface FoodItem {
  id: string;
  name: string;
  servingSizeLabel: string;
  calories: number;
  proteinGrams: number;
  carbsGrams: number;
  fatGrams: number;
  fiberGrams?: number;
  sugarGrams?: number;
  sodiumMg?: number;
  tags?: string[];
}
```

### 6.6 FeedbackMessage

```ts
type FeedbackType =
  | 'budget_remaining'
  | 'pacing'
  | 'macro_balance'
  | 'dietary_warning';

type FeedbackSeverity = 'info' | 'warning';

interface FeedbackMessage {
  id: string;
  type: FeedbackType;
  severity: FeedbackSeverity;
  message: string;
  rationale?: string;
  triggeredBy?: string[];
}
```

---

## 7. Core Domain Services

### 7.1 Calorie Target Estimation
Responsibilities:
- Estimate baseline daily calorie target
- Adjust for user goal
- Apply calorie override if present

Possible API:

```ts
function calculateDailyCalories(profile: UserProfile): number;
```

### 7.2 Macro Target Calculation
Responsibilities:
- Calculate protein, carbs, and fat targets
- Respect calorie target
- Apply macro overrides if present

Possible API:

```ts
function calculateMacroTargets(
  profile: UserProfile,
  calories: number
): MacroTargets;
```

### 7.3 Daily Budget Calculation
Responsibilities:
- Sum consumed nutrients from entries
- Compute remaining calories and macros

Possible API:

```ts
function buildDailyBudget(
  profile: UserProfile,
  entries: FoodEntry[],
  date: string
): DailyBudget;
```

### 7.4 Feedback Engine
Responsibilities:
- Generate pacing feedback
- Generate macro balance feedback
- Generate dietary warnings

Possible API:

```ts
function generateFeedback(
  profile: UserProfile,
  budget: DailyBudget,
  entries: FoodEntry[],
  now: Date
): FeedbackMessage[];
```

---

## 8. Food Data Provider Abstraction

The UI must never call a specific external nutrition API directly.

Define a provider interface:

```ts
interface FoodDataProvider {
  searchFoods(query: string): Promise<FoodItem[]>;
  getFoodById(id: string): Promise<FoodItem | null>;
}
```

### V1 Implementation
- `MockFoodDataProvider`

### Future Implementation
- `UsdaFoodDataProvider`

This abstraction must allow provider replacement without changing screens.

---

## 9. Repository Abstractions

Recommended repository interfaces:

```ts
interface UserProfileRepository {
  getProfile(): Promise<UserProfile | null>;
  saveProfile(profile: UserProfile): Promise<void>;
}

interface FoodLogRepository {
  getEntriesByDate(date: string): Promise<FoodEntry[]>;
  saveEntry(entry: FoodEntry): Promise<void>;
  deleteEntry(entryId: string): Promise<void>;
}

interface AppSettingsRepository {
  getRecentFoods(): Promise<FoodItem[]>;
  saveRecentFood(food: FoodItem): Promise<void>;
}
```

### V1 Implementations
- Local repositories only

### Later Implementations
- Cloud sync adapters backed by Supabase

---

## 10. State Management

Use Zustand for app state.

Suggested stores:

- `profileStore`
- `foodLogStore`
- `dashboardStore` or derived selectors
- `appSettingsStore`

Guidelines:
- Keep persistence concerns outside the UI
- Keep stores thin where possible
- Prefer domain functions for calculations rather than store-embedded business logic

---

## 11. Navigation Structure

Recommended navigation:

```text
Root Navigator
  Onboarding Stack
    - Welcome / Setup
    - Preferences
    - Overrides

  Main Tabs
    - Dashboard
    - Food Search
    - Daily Log
    - Settings

  Modal / Stack
    - Add Food
    - Food Detail
```

---

## 12. Screen Responsibilities

### 12.1 Onboarding
Captures:
- Basic profile
- Activity level
- Goal
- Dietary preferences
- Optional calorie and macro overrides

### 12.2 Dashboard
Displays:
- Remaining calorie budget
- Remaining macro budget
- Feedback cards
- CTA to add food

### 12.3 Food Search
Supports:
- Search input
- Search results
- Food detail preview
- Launch add-food flow

### 12.4 Add Food
Captures:
- Serving quantity
- Meal type
- Final save action

### 12.5 Daily Log
Displays:
- Food entries for the selected day
- Totals
- Optional meal grouping if simple

### 12.6 Settings
Supports:
- Edit profile
- Edit dietary preferences
- Edit overrides

---

## 13. Local Persistence Strategy

V1 must persist locally:

- Profile
- Preferences
- Food entries
- Recent selections if implemented

Requirements:
- App should reopen with prior data intact
- Budget should be recomputed from stored entries
- Storage details should be hidden behind repositories

---

## 14. Cloud Strategy

Cloud support is deferred but must be anticipated.

### Future Cloud Provider
- Supabase

### Future Cloud Scope
- User authentication
- Profile sync
- Food log sync
- Cross-device restore

### Important Constraint
The first runnable build must not require:
- Login
- Network access
- Supabase configuration

---

## 15. External Integration Strategy

### Food Data
#### Phase 1
- Mock provider only

#### Phase 2
- USDA FoodData Central provider

### Health Platforms
#### Phase 3
- Apple HealthKit
- Android Health Connect

These integrations must be isolated in adapter modules and must not contaminate domain logic.

---

## 16. Suggested Folder Structure

```text
src/
  app/
    navigation/
    providers/
    theme/

  features/
    onboarding/
      screens/
      components/
      hooks/
    dashboard/
      screens/
      components/
      hooks/
    food-search/
      screens/
      components/
      hooks/
    food-log/
      screens/
      components/
      hooks/
    settings/
      screens/
      components/
      hooks/

  domain/
    models/
    nutrition/
    feedback/
    dietary/
    utils/

  application/
    services/
    selectors/
    use-cases/

  data/
    providers/
      food/
        FoodDataProvider.ts
        MockFoodDataProvider.ts
        UsdaFoodDataProvider.ts
    repositories/
      UserProfileRepository.ts
      FoodLogRepository.ts
      AppSettingsRepository.ts
    persistence/
      local/
      sync/

  state/
    stores/

  components/
    common/

  test/
```

---

## 17. Documentation Deliverables

Claude Code should create:

- `README.md`
- `docs/product.md`
- `docs/architecture.md`
- `docs/domain-model.md`
- `docs/mvp-scope.md`

Optional:
- `docs/roadmap.md`
- `docs/decisions.md`

---

## 18. Testing Strategy

V1 testing priority:
- Domain logic
- Nutrition calculations
- Macro calculations
- Budget calculations
- Feedback generation

Recommended:
- Strong unit tests for pure functions
- Avoid heavy UI test investment early unless needed

Minimum expected coverage areas:
- Calorie calculation logic
- Macro calculation logic
- Remaining budget logic
- Feedback rule generation

---

## 19. Implementation Phases

### Phase 1
Scaffold app and documentation:
- Create project structure
- Configure navigation
- Configure linting, formatting, testing
- Add placeholder screens
- Add docs

### Phase 2
Implement core domain:
- UserProfile model
- DietaryProfile model
- FoodEntry model
- DailyBudget model
- Nutrition math utilities
- Feedback engine

### Phase 3
Implement local persistence:
- Profile repository
- Food log repository
- Store integration
- Dashboard derivation

### Phase 4
Implement mocked food search:
- Provider abstraction
- Mock provider
- Search flow
- Add-food flow

### Phase 5
Polish MVP:
- Better dashboard
- Better UX around quick logging
- Recent foods
- Simple validation and error handling

---

## 20. Architecture Constraints

- Do not couple screens directly to Supabase
- Do not couple screens directly to USDA APIs
- Do not place nutrition math inside UI components
- Do not require login for MVP
- Do not overbuild a medical rules engine
- Do not introduce unnecessary abstraction layers early
- Do keep provider and repository seams clean for future growth
