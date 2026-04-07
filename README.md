# KetoKid Care — Pediatric Ketogenic Therapy Portal

A clinical web dashboard for doctors and medical staff managing children on ketogenic diets. Built to track patient compliance, meal plans, ketone levels, weight trends, and side effects, all in one secure, role-controlled portal.

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Technology Stack](#2-technology-stack)
3. [Project Structure](#3-project-structure)
4. [Features](#4-features)
5. [Pages & Navigation](#5-pages--navigation)
6. [Database Schema](#6-database-schema)
7. [API Reference](#7-api-reference)
8. [Role-Based Access Control](#8-role-based-access-control)
9. [Default Credentials](#9-default-credentials)
10. [Environment Variables](#10-environment-variables)
11. [Running the Project](#11-running-the-project)
12. [Seeding the Database](#12-seeding-the-database)

---

## 1. System Overview

**KetoKid Care** is a web-based clinical portal built for paediatric ketogenic diet therapy. It allows doctors and medical staff to:

- Register and manage child patients (kids) under their care
- Track daily meal compliance, calorie intake, and macronutrient ratios
- Monitor ketone readings and weight over time
- Assign reusable library meal plans to patients
- Record and manage keto-related side effects per patient
- View analytics dashboards across all patients
- Manage the food and recipe library used to build meal plans
- Generate printable patient reports
- Control staff access via two permission levels (Admin and Moderator)

The system is designed for clinical environments where data accuracy, access control, and patient tracking are critical.

---

## 2. Technology Stack

### Backend

| Layer | Technology |
|---|---|
| Runtime | Node.js 24 |
| Framework | Express 5 |
| Language | TypeScript 5.9 |
| ORM | Drizzle ORM 0.45 |
| Database | PostgreSQL |
| Validation | Zod 3.25 (v4 API) + drizzle-zod |
| Authentication | express-session (session cookies) |
| Password hashing | bcryptjs |
| Logging | pino + pino-http |
| Build | esbuild 0.27 |

### Frontend

| Layer | Technology |
|---|---|
| Framework | React 19 + Vite 7 |
| Language | TypeScript 5.9 |
| Routing | Wouter |
| Data fetching | TanStack Query (React Query v5) |
| Styling | Tailwind CSS 4 |
| UI primitives | Radix UI |
| Icons | Lucide React |
| Charts | Recharts |
| Animations | Framer Motion |
| Font | Inter (all weights) |

### Monorepo & Tooling

| Tool | Purpose |
|---|---|
| pnpm workspaces | Monorepo package manager |
| TypeScript project references | Cross-package type checking |
| Orval | Code generation from OpenAPI spec → React Query hooks + Zod schemas |
| OpenAPI 3.1 | API contract (source of truth in `lib/api-spec/openapi.yaml`) |
| esbuild-plugin-pino | Pino worker bundling for production |
| drizzle-kit | Schema push / migration tooling |

---

## 3. Project Structure

```
ketokid-care/
├── artifacts/
│   ├── api-server/             # Express 5 REST API
│   │   ├── src/
│   │   │   ├── index.ts        # Entry point, seeds side effects on startup
│   │   │   ├── routes/         # Route handlers (auth, kids, foods, meal-plans, analytics…)
│   │   │   ├── middleware/     # requireAuth, requireAdmin, restrictWriteForModerator
│   │   │   └── lib/            # Logger, seed helpers
│   │   └── build.mjs           # esbuild bundle script
│   └── doctor-dashboard/       # React + Vite frontend
│       └── src/
│           ├── pages/          # One file per page/route
│           ├── components/     # Shared UI components
│           ├── hooks/          # Custom React hooks (useRole, useAuth…)
│           └── lib/            # Utilities
├── lib/
│   ├── db/                     # Drizzle ORM schema + DB client
│   │   └── src/schema/         # Table definitions (one file per domain)
│   ├── api-spec/               # OpenAPI 3.1 spec + Orval codegen config
│   ├── api-zod/                # Generated Zod schemas (do not edit manually)
│   └── api-client-react/       # Generated React Query hooks (do not edit manually)
├── scripts/
│   └── src/
│       └── seed.ts             # Full database seed (doctors, kids, foods, meal plans…)
├── pnpm-workspace.yaml         # Workspace config + shared dependency catalog
├── tsconfig.base.json          # Shared TypeScript base config
└── tsconfig.json               # Root project references
```

---

## 4. Features

### Patient Management
- **Add patients** — Register child patients with name, date of birth, gender, PHN code (format `XXXX-XXXXXX-X`), parent name and contact, and diet type
- **Patient profiles** — Full profile with six tabbed sections: Overview, Medical Controls, Meal History, Ketones, Meal Plan, Private Notes
- **Search and filter** — Search patients by name or PHN; filter by diet type or phase
- **Printable reports** — Print the full patient list or individual profiles from the browser

### Medical & Dietary Tracking
- **Ketogenic diet types** — Classic, Modified Atkins Diet (MAD), MCT, Low GI
- **Diet ratios** — Configurable keto ratio (e.g. 2:1, 3:1, 4:1) per patient
- **Daily calorie and macro targets** — Calories, carbs, fat, and protein targets set per patient
- **Weight records** — Log weight measurements with dates and optional notes; view weight history chart
- **Ketone readings** — Log blood or urine ketone readings (mmol/L) with dates; view trend chart and status (Low / Optimal / High)
- **Meal history** — Daily meal logs with completion status, macros, optional image, and consumption percentage per meal

### Meal Plan Library
- **Library plans** — Doctors create reusable meal plans (Breakfast / Lunch / Dinner) with named food items, portions (grams), and macro breakdowns
- **Assign to patients** — Any library plan can be assigned to one or many patients from their profile
- **Assignment history** — Every assignment and unassignment is recorded with doctor name and timestamp
- **19 pre-seeded plans** — Including "Gentle Starter Plan", "Classic Keto 3:1", "High Ratio 4:1", and more

### Food & Recipe Library
- **62 pre-seeded foods** — Categorised into Carb, Fat, Protein, and Calories; labelled vegi / non-vegi / fruit
- **Custom foods** — Admins can add, edit, or deactivate any food item
- **Recipes** — Doctors create named recipes with multiple ingredient entries and macro totals
- **Food visibility** — Per-patient toggle to show all foods or only a curated subset

### Side Effects Tracking
- **21 pre-seeded side effects** — Including Constipation, Vomiting, Kidney Stones, Hypoglycemia, Carnitine Deficiency, and more
- **Per-patient tracking** — Record which side effects are present for each patient
- **Present / Absent display** — Patient lists and analytics show a clear "Present" (red) or "Absent" (green) badge for side effects

### Analytics Dashboard
- **KPI cards** — Total patients, average compliance, patients with side effects, average ketone level
- **Weekly compliance chart** — Area chart showing filled meal days per week across all patients
- **Classic ratio distribution** — Pie chart of how many patients are on each keto ratio
- **Ketone distribution** — Bar chart showing Low / Optimal / High split
- **Weight trend** — Line chart of average patient weight by month
- **Gender distribution** — Pie chart of male / female split
- **Patient compliance table** — All patients with compliance rate, risk level (High / Moderate / Good), and side effect status
- **Filters** — Filter table by diet type, side effect status, and date range
- **Patient detail modal** — Click any patient to open a full overview modal without leaving the analytics page

### Clinical Dashboard
- **4 KPI cards** — Active patients, meal compliance %, high-risk count, missing records count
- **Phase distribution** — Donut chart of patients per diet type
- **High-risk table** — Patients flagged as high-risk with severity badges (Critical / Moderate)
- **Missing Records panel** — Patients who have not logged meals recently
- **Quick Actions** — Shortcuts to add a kid, view analytics, manage meal plans
- **Recent Activity** — Timeline of recent meal logs and notes

### Per-Patient Analytics
- **Day analytics dialog** — Click any day in the meal history to see macro breakdown (pie chart), per-meal summary cards, and meal entry table for that day

### Staff Management (Admin only)
- **User list** — View all doctor accounts with role and creation date
- **Add staff** — Create new doctor or moderator accounts
- **Edit / delete staff** — Update details or remove accounts (cannot delete or demote the last admin)

### Parent Access Tokens
- **Token generation** — Admins can generate time-limited access tokens for parents to view their child's records
- **Token revocation** — Tokens can be revoked at any time
- **Token status** — Active / used / expired / revoked statuses tracked

### Settings
- **Profile editing** — Update name, email, username, and designation
- **Password change** — Change password with current-password verification

---

## 5. Pages & Navigation

| Route | Page | Access |
|---|---|---|
| `/login` | Staff login | Public |
| `/` | Clinical dashboard | All staff |
| `/kids` | Patient list (search, filter, print) | All staff |
| `/kids/new` | Add new patient | Admin only |
| `/kids/:id` | Patient profile (6 tabs) | All staff |
| `/kids/:id/analytics` | Per-patient day analytics | All staff |
| `/foods` | Food & recipe library | All staff (edit: Admin) |
| `/meal-plans` | Meal plan library | All staff (edit: Admin) |
| `/analytics` | Population analytics dashboard | All staff |
| `/users` | Staff account management | Admin only |
| `/tokens` | Parent access token manager | Admin only |
| `/settings` | Profile & password settings | All staff |
| `*` | 404 Not Found | — |

---

## 6. Database Schema

All tables use a PostgreSQL `serial` primary key (`id`). Timestamps default to `NOW()`.

### `doctors`
Stores staff accounts.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `username` | varchar(100) | Unique |
| `password` | text | bcrypt hash |
| `name` | varchar(200) | |
| `email` | varchar(255) | Unique |
| `designation` | varchar(200) | Nullable |
| `profile_photo` | text | URL, nullable |
| `mobile` | varchar(20) | Nullable |
| `role` | varchar(20) | `"admin"` or `"moderator"`, default `"admin"` |
| `must_change_password` | boolean | Default `false` |
| `created_at` | timestamp | |

---

### `kids`
Child patient records.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `name` | varchar(200) | |
| `kid_code` | varchar(50) | PHN, format `XXXX-XXXXXX-X`, unique |
| `date_of_birth` | date | |
| `gender` | varchar(10) | |
| `parent_name` | varchar(200) | |
| `parent_contact` | varchar(100) | |
| `diet_type` | varchar(30) | `classic`, `mad`, `mct`, `low_gi` |
| `diet_sub_category` | varchar(20) | Nullable |
| `doctor_id` | integer FK → doctors | Nullable |
| `current_meal_plan_id` | integer FK → library_meal_plans | Nullable, set null on delete |
| `created_at` | timestamp | |

---

### `medical_settings`
Per-patient medical configuration (one row per kid).

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `kid_id` | integer FK → kids | |
| `diet_type` | varchar(30) | |
| `diet_sub_category` | varchar(20) | Nullable |
| `keto_ratio` | real | Default 3.0 |
| `daily_calories` | real | Default 1200 |
| `daily_carbs` | real | Default 20g |
| `daily_fat` | real | Default 100g |
| `daily_protein` | real | Default 40g |
| `show_all_foods` | boolean | Default `true` |
| `show_all_recipes` | boolean | Default `true` |
| `updated_at` | timestamp | |

---

### `weight_records`
Weight measurements over time per patient.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `kid_id` | integer FK → kids | |
| `weight` | real | kg |
| `date` | date | |
| `note` | text | Nullable |
| `created_at` | timestamp | |

---

### `meal_days`
Daily meal completion summary per patient.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `kid_id` | integer FK → kids | |
| `date` | date | |
| `total_meals` | integer | Default 5 |
| `completed_meals` | integer | Default 0 |
| `missed_meals` | integer | Default 0 |
| `is_filled` | boolean | Default `false` |
| `total_calories` | real | |
| `total_carbs` | real | |
| `total_fat` | real | |
| `total_protein` | real | |
| `created_at` | timestamp | |

---

### `meal_logs`
Per-meal log entries per patient day.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `kid_id` | integer FK → kids | |
| `date` | date | |
| `meal_type` | varchar(50) | e.g. `"Breakfast"` |
| `is_completed` | boolean | |
| `calories` | real | |
| `carbs` | real | |
| `fat` | real | |
| `protein` | real | |
| `notes` | text | Nullable |
| `image_url` | text | Nullable |
| `consumption_percentage` | integer | Nullable |
| `created_at` | timestamp | |

---

### `meal_entries`
Individual food entries within a meal log.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `kid_id` | integer FK → kids | |
| `date` | date | |
| `meal_type` | varchar(50) | |
| `food_name` | varchar(200) | |
| `quantity` | real | Default 1 |
| `unit` | varchar(50) | Default `"g"` |
| `calories` | real | |
| `carbs` | real | |
| `fat` | real | |
| `protein` | real | |
| `created_at` | timestamp | |

---

### `ketone_readings`
Ketone measurement records per patient.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `kid_id` | integer FK → kids | |
| `value` | real | |
| `unit` | varchar(20) | Default `"mmol/L"` |
| `reading_type` | varchar(20) | `"blood"` or `"urine"`, default `"blood"` |
| `date` | date | |
| `notes` | text | Nullable |
| `created_at` | timestamp | |

---

### `notes`
Private clinical notes written by doctors per patient.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `kid_id` | integer FK → kids | |
| `doctor_id` | integer FK → doctors | Nullable |
| `doctor_name` | varchar(200) | |
| `content` | text | |
| `created_at` | timestamp | |

---

### `foods`
The global food library with macronutrient data.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `name` | varchar(200) | |
| `category` | varchar(100) | `Carb`, `Fat`, `Protein`, `Calories` |
| `carbs` | real | per 100g |
| `fat` | real | per 100g |
| `protein` | real | per 100g |
| `calories` | real | per 100g |
| `image_url` | text | |
| `description` | text | |
| `indicator` | varchar(50) | `"vegi"`, `"non-vegi"`, `"fruit"` |
| `is_active` | boolean | Soft delete flag |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |

---

### `recipes`
Doctor-created recipes.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `doctor_id` | integer FK → doctors | Cascade delete |
| `name` | varchar(200) | |
| `description` | text | |
| `category` | varchar(100) | Default `"General"` |
| `image_url` | text | |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |

---

### `recipe_ingredients`
Ingredient rows for each recipe.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `recipe_id` | integer FK → recipes | Cascade delete |
| `food_name` | varchar(200) | |
| `portion_grams` | real | |
| `unit` | varchar(50) | Default `"g"` |
| `carbs` | real | |
| `fat` | real | |
| `protein` | real | |
| `calories` | real | |

---

### `meal_types`
Named meal types used to classify meal slots (Breakfast, Lunch, Dinner).

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `name` | varchar(100) | Unique |
| `created_at` | timestamp | |

---

### `meal_type_recipes`
Junction table linking meal types to recipes.

| Column | Type | Notes |
|---|---|---|
| `meal_type_id` | integer FK → meal_types | Composite PK |
| `recipe_id` | integer FK → recipes | Composite PK |

---

### `library_meal_plans`
Doctor-scoped reusable meal plan library.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `doctor_id` | integer FK → doctors | Nullable |
| `name` | varchar(200) | |
| `description` | text | |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |

---

### `library_meal_plan_items`
Food items within a library meal plan.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `plan_id` | integer FK → library_meal_plans | |
| `meal_type` | varchar(50) | e.g. `"Breakfast"` |
| `food_name` | varchar(200) | |
| `portion_grams` | real | |
| `unit` | varchar(50) | Default `"g"` |
| `calories` | real | |
| `carbs` | real | |
| `fat` | real | |
| `protein` | real | |
| `notes` | text | |
| `created_at` | timestamp | |

---

### `meal_plans` *(legacy per-kid plans)*
Original per-patient meal plans, kept for backwards compatibility.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `kid_id` | integer FK → kids | |
| `name` | varchar(200) | |
| `description` | text | |
| `is_active` | boolean | |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |

---

### `meal_plan_items` *(legacy)*
Food items for legacy per-kid meal plans.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `plan_id` | integer FK → meal_plans | |
| `meal_type` | varchar(50) | |
| `food_id` | integer | |
| `food_name` | varchar(200) | |
| `portion_grams` | real | |
| `calories` | real | |
| `carbs` | real | |
| `fat` | real | |
| `protein` | real | |
| `notes` | text | |
| `created_at` | timestamp | |

---

### `meal_plan_assignment_history`
Audit log of every library plan assignment or unassignment.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `kid_id` | integer FK → kids | Cascade delete |
| `plan_id` | integer | Nullable (null if plan deleted) |
| `plan_name` | varchar(200) | Snapshot of plan name at time of action |
| `doctor_id` | integer FK → doctors | Nullable |
| `doctor_name` | varchar(200) | |
| `action` | varchar(20) | `"assign"` or `"unassign"` |
| `assigned_at` | timestamp | |
| `created_at` | timestamp | |

---

### `side_effects`
Predefined and custom keto-related side effects.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `name` | varchar(200) | Unique |
| `is_seeded` | boolean | `true` for system-defined entries |
| `created_at` | timestamp | |

**Pre-seeded side effects (21):**
Constipation, Vomiting, Diarrhea, Lethargy/Fatigue, Kidney Stones, High Cholesterol (Hyperlipidemia), Acidosis, Growth Slowing, Dehydration, Nausea, Abdominal Pain, Reflux (GERD), Hypoglycemia, Weight Loss (excessive), Irritability, Poor Appetite, Pancreatitis, Hepatic Steatosis (Fatty Liver), Carnitine Deficiency, Rash, See Clearly.

---

### `kid_side_effects`
Records which side effects are present for each patient.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `kid_id` | integer FK → kids | Cascade delete |
| `side_effect_id` | integer FK → side_effects | Cascade delete, nullable |
| `custom_name` | varchar(200) | Nullable — for non-library entries |
| `created_at` | timestamp | |

---

### `parent_tokens`
Time-limited access tokens for parent read-only views.

| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `kid_id` | integer FK → kids | Unique, cascade delete |
| `token` | varchar(64) | Unique |
| `status` | varchar(20) | `active`, `used`, `expired`, `revoked` |
| `expires_at` | timestamp | |
| `used_at` | timestamp | Nullable |
| `revoked_at` | timestamp | Nullable |
| `created_at` | timestamp | |

---

## 7. API Reference

All routes are prefixed with `/api`. Authentication uses HTTP-only session cookies.

### Authentication — `/api/auth`

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/auth/login` | Login with `username` + `password` |
| `POST` | `/api/auth/logout` | Destroy session |
| `GET` | `/api/auth/me` | Get current logged-in doctor |
| `PUT` | `/api/auth/profile` | Update name, email, username, designation |
| `PUT` | `/api/auth/password` | Change password (requires current password) |
| `PUT` | `/api/auth/force-password` | Admin-forced password reset for another user |

### Health

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/healthz` | Health check (returns 200 OK) |

### Dashboard — `/api/dashboard`

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/dashboard/stats` | KPI stats, high-risk patients, missing records, recent activity |

### Analytics — `/api/analytics`

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/analytics/population` | Full analytics dataset (compliance, ketones, weight trend, gender, risk) |
| `GET` | `/api/analytics/patient/:id` | Single-patient analytics overview |

### Patients (Kids) — `/api/kids`

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/kids` | List all patients (supports `search`, `phase` query params) |
| `POST` | `/api/kids` | Create a new patient |
| `GET` | `/api/kids/:id` | Get full patient profile |
| `PUT` | `/api/kids/:id` | Update patient info |
| `DELETE` | `/api/kids/:id` | Delete patient (admin only) |
| `GET` | `/api/kids/:id/weight` | Weight history |
| `POST` | `/api/kids/:id/weight` | Add weight record |
| `DELETE` | `/api/kids/:id/weight/:recordId` | Delete weight record |
| `GET` | `/api/kids/:id/medical` | Get medical settings |
| `PUT` | `/api/kids/:id/medical` | Update medical settings |
| `GET` | `/api/kids/:id/meal-history` | Meal days with completion data |
| `GET` | `/api/kids/:id/notes` | Private doctor notes |
| `POST` | `/api/kids/:id/notes` | Add a note |
| `DELETE` | `/api/kids/:id/notes/:noteId` | Delete a note |
| `PUT` | `/api/kids/:id/visibility` | Update food/recipe visibility settings |
| `GET` | `/api/kids/:id/ketones` | Ketone readings |
| `POST` | `/api/kids/:id/ketones` | Add ketone reading |
| `DELETE` | `/api/kids/:id/ketones/:readingId` | Delete ketone reading |
| `GET` | `/api/kids/:id/meal-logs` | Meal log entries |
| `POST` | `/api/kids/:id/meal-logs` | Add meal log entry |
| `DELETE` | `/api/kids/:id/meal-logs/:logId` | Delete meal log |
| `GET` | `/api/kids/:kidId/meal-plan` | Get currently assigned library plan (204 if none) |
| `PUT` | `/api/kids/:kidId/meal-plan` | Assign or unassign a library plan |
| `GET` | `/api/kids/:id/meal-plans` | Per-kid legacy meal plans |
| `POST` | `/api/kids/:id/meal-plans` | Create per-kid legacy plan |
| `PUT` | `/api/kids/:id/meal-plans/:planId` | Update legacy plan |
| `DELETE` | `/api/kids/:id/meal-plans/:planId` | Delete legacy plan |
| `GET` | `/api/kids/:id/meal-plans/:planId/items` | Items in a legacy plan |
| `POST` | `/api/kids/:id/meal-plans/:planId/items` | Add item to legacy plan |
| `DELETE` | `/api/kids/:id/meal-plans/:planId/items/:itemId` | Remove item from legacy plan |
| `GET` | `/api/kids/:id/side-effects` | Side effects for a patient |
| `POST` | `/api/kids/:id/side-effects` | Record a side effect |
| `DELETE` | `/api/kids/:id/side-effects/:seId` | Remove a side effect |

### Foods — `/api/foods`

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/foods` | List all active foods |
| `POST` | `/api/foods` | Create a food (admin only) |
| `PUT` | `/api/foods/:id` | Update a food (admin only) |
| `DELETE` | `/api/foods/:id` | Deactivate a food (admin only) |

### Recipes — `/api/recipes`

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/recipes` | List all recipes |
| `POST` | `/api/recipes` | Create a recipe |
| `GET` | `/api/recipes/:id` | Get recipe with ingredients |
| `PUT` | `/api/recipes/:id` | Update recipe |
| `DELETE` | `/api/recipes/:id` | Delete recipe (admin only) |
| `POST` | `/api/recipes/:id/ingredients` | Add ingredient to recipe |
| `DELETE` | `/api/recipes/:id/ingredients/:ingId` | Remove ingredient |

### Library Meal Plans — `/api/meal-plans`

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/meal-plans` | List library plans for the logged-in doctor |
| `POST` | `/api/meal-plans` | Create a new library plan |
| `GET` | `/api/meal-plans/:planId` | Get plan with all items |
| `PUT` | `/api/meal-plans/:planId` | Update plan name/description |
| `DELETE` | `/api/meal-plans/:planId` | Delete plan (admin only) |
| `POST` | `/api/meal-plans/:planId/items` | Add food item to plan |
| `DELETE` | `/api/meal-plans/:planId/items/:itemId` | Remove food item from plan |

### Side Effects — `/api/side-effects`

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/side-effects` | List all available side effects |

### Users (Staff) — `/api/users`

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/users` | List all doctor accounts (admin only) |
| `POST` | `/api/users` | Create a staff account (admin only) |
| `PUT` | `/api/users/:id` | Update a staff account (admin only) |
| `DELETE` | `/api/users/:id` | Delete a staff account (admin only) |

### Tokens — `/api/tokens`

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/tokens` | List parent tokens (admin only) |
| `POST` | `/api/tokens` | Generate a parent token (admin only) |
| `DELETE` | `/api/tokens/:id` | Revoke a parent token (admin only) |

---

## 8. Role-Based Access Control

Two roles are supported. The role is stored on the `doctors` table and in the session.

| Capability | Admin | Moderator |
|---|---|---|
| View all pages and data | ✅ | ✅ |
| Add / edit / delete patients | ✅ | ❌ |
| Manage foods and recipes | ✅ | ❌ |
| Create and edit meal plans | ✅ | ❌ |
| Manage staff accounts (`/users`) | ✅ | ❌ |
| Manage parent tokens (`/tokens`) | ✅ | ❌ |
| Change own profile and password | ✅ | ✅ |
| "Quick Add" button in header | ✅ | ❌ (hidden) |

**Implementation:**
- `restrictWriteForModerator` middleware globally blocks all non-GET requests for moderator accounts, returning `403 Forbidden`
- `requireAdmin` middleware applied to the `/api/users` and `/api/tokens` routers
- Frontend `useRole()`, `useIsAdmin()`, `useIsModerator()` hooks conditionally hide write controls
- `AdminRoute` component in `App.tsx` redirects non-admins away from admin-only pages

---

## 9. Default Credentials

> These are development defaults created by the seed script. Change them before any production deployment.

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `1234` |
| Moderator | `admin1` | `12345` |

---

## 10. Environment Variables

### Required in Production

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string. Provided automatically by Replit's managed database. |
| `SESSION_SECRET` | Strong random string for signing session cookies. Set as a Replit secret. |
| `CORS_ORIGINS` | Comma-separated list of allowed CORS origins (e.g. `https://myapp.replit.app`). If unset, all browser cross-origin requests are rejected in production. |
| `PORT` | Port the API server listens on. Set automatically by the Replit runtime. |
| `NODE_ENV` | Set to `production` for production deployments. |

### Development Defaults

| Variable | Notes |
|---|---|
| `DATABASE_URL` | Provided automatically by Replit's managed database. |
| `SESSION_SECRET` | Optional in dev — a dev-only fallback is used if unset. |
| `PORT` | Set per workflow: `8080` for API server, `5173` for dashboard. |
| `BASE_PATH` | Set to `/` for the dashboard Vite dev server. |

### CORS Behaviour

- **Development** (`NODE_ENV !== "production"`): All origins are allowed.
- **Production**: Only origins in `CORS_ORIGINS` are allowed. Requests with no `Origin` header (same-origin or server-to-server) are always allowed.

---

## 11. Running the Project

### Prerequisites
- Node.js 24+
- pnpm 10+
- A PostgreSQL database (automatically provisioned on Replit)

### Install dependencies

```bash
pnpm install
```

### Push the database schema

```bash
pnpm --filter @workspace/db exec drizzle-kit push
```

### Seed the database

```bash
pnpm --filter @workspace/scripts run seed
```

This creates the admin and moderator accounts, seeds 62 foods, 19 library meal plans, 52 sample patients, 51 recipes, and 21 side effects.

### Start the API server

```bash
PORT=8080 pnpm --filter @workspace/api-server run dev
```

The API server builds with esbuild, then starts on port 8080. Side effects are automatically re-seeded on every startup.

### Start the dashboard

```bash
PORT=5173 BASE_PATH=/ pnpm --filter @workspace/doctor-dashboard run dev
```

The Vite dev server starts on port 5173 with hot-module replacement.

### Typecheck the whole monorepo

```bash
pnpm run typecheck
```

### Regenerate API client code (after editing `lib/api-spec/openapi.yaml`)

```bash
pnpm --filter @workspace/api-spec run codegen
```

---

## 12. Seeding the Database

The seed script (`scripts/src/seed.ts`) is idempotent — safe to run multiple times.

It performs the following in order:

1. **Migrates legacy PHN codes** — converts old `KID-XXXXX` format codes to the new `XXXX-XXXXXX-X` format
2. **Migrates legacy username** — renames the old `"doctor"` account to `"admin"` if found
3. **Upserts admin account** — `admin` / `1234` (bcrypt hashed, 12 rounds)
4. **Upserts moderator account** — `admin1` / `12345` (bcrypt hashed, 12 rounds)
5. **Seeds 62 foods** — only if fewer than 62 foods exist; covers vegetables, meats, fish, nuts, oils, and grain alternatives
6. **Seeds meal types** — Breakfast, Lunch, Dinner (removes legacy Snack types if present)
7. **Seeds 19 library meal plans** with food items per meal slot
8. **Seeds 52 sample child patients** with realistic names, PHN codes, and diet types
9. **Seeds 51 recipes** with ingredient breakdowns
10. **Seeds 81 meal-type to recipe links**
11. **Seeds 21 side effects** (also auto-run on API server startup via `seedSideEffects()`)

```bash
pnpm --filter @workspace/scripts run seed
```
