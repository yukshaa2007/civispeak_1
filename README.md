# CiviSpeak

A modern **Expo React Native (JavaScript)** mobile application designed with a clean blue, white, and light-grey government-service theme. **CiviSpeak** connects citizens with municipal services, language practice opportunities, participation requests, notifications, and real-time participant messaging — powered by **Supabase**.

---

## Project Overview

CiviSpeak streamlines civic engagement and community learning in one mobile-friendly platform. Citizens can browse public service categories, report municipal issues, publish and explore language practice opportunities, submit join requests, receive real-time status updates, and chat with connected organizers.

---

## Objectives

- Provide an accessible, mobile-first citizen service portal with a consistent government-service design system.
- Enable secure user registration, login, password recovery, and profile management via **Supabase Auth**.
- Allow users to publish, search, and filter language practice and civic opportunities by title, language, location, and type.
- Track participation and service requests with color-coded statuses (**Pending**, **Accepted**, **Rejected**) and automatic updates.
- Enable real-time participant communication and notification alerts stored securely in **Supabase**.
- Deliver a production-ready **Android APK** built with **Expo EAS Build**.

---

## Features

- **Animated Splash & Welcome Flow**: Branded CiviSpeak splash screen transitioning to an illustrated Welcome screen with Log In, Sign Up, and Guest access.
- **Supabase Authentication**:
  - Registration (`SignUpScreen`) with full input validation and inline error feedback.
  - Login (`LoginScreen`) with show/hide password toggle and clear auth error handling.
  - Forgot Password (`ForgotPasswordScreen`) sending reset instructions via Supabase.
  - Persistent user sessions backed by `AsyncStorage`.
- **Home Dashboard**: Personalized welcome banner, quick navigation strip (`Report`, `Services`, `Requests`, `Messages`, `Profile`), KPI summary card, government service categories, recent opportunities, recent requests, public notices, and 24/7 helpline card.
- **Government Services Explorer**: Searchable, filterable directory of 6 municipal categories (`Roads & Traffic`, `Street Lighting`, `Water & Drainage`, `Waste & Sanitation`, `Parks & Spaces`, `Certificates`) with detailed service modals.
- **Opportunities Management**:
  - **Post Opportunity**: Form with title, description, language, opportunity type, location, requirements, and native date/time picker, saved to Supabase.
  - **Explore Opportunities**: Live search by title & language, collapsible filters for language, location, and type, plus clear-all controls.
  - **Opportunity Details & Join Requests**: Full organizer details, duplicate-request prevention, and confirmation banners saved to Supabase.
- **My Requests**: Dedicated tab displaying **Pending** (amber), **Accepted** (green), and **Rejected** (red) requests with pull-to-refresh and Supabase Realtime updates.
- **Notifications**: Displays request confirmations and status updates with timestamps, read/unread indicators, and clear controls, plus an unread bell badge on the Home screen.
- **Messaging & Chat**: Connected participant conversations list and real-time chat threads with sent/received message bubbles and timestamps stored in Supabase.
- **User Profile**: Displays citizen details, avatar photo upload (`expo-image-picker`), editable name/phone fields, Save Changes, and Log Out.

---

## Technologies

- **Frontend**: React Native (`0.88`), Expo (`SDK 58`), JavaScript
- **Navigation**: React Navigation (`@react-navigation/native`, `@react-navigation/native-stack`, `@react-navigation/bottom-tabs`)
- **UI & Icons**: `@expo/vector-icons` (`Ionicons`), `react-native-safe-area-context`, `react-native-screens`
- **Backend & Database**: Supabase (`@supabase/supabase-js`, Auth, PostgreSQL, Row Level Security, Realtime)
- **Storage & Device APIs**: `@react-native-async-storage/async-storage`, `expo-image-picker`, `@react-native-community/datetimepicker`, `react-native-url-polyfill`
- **Build & Distribution**: Expo EAS Build (`eas-cli`)

---

## Project Structure

```text
civispeak/
├── assets/                     # App icons, adaptive icon foreground, splash & favicon
├── src/
│   ├── components/             # Reusable UI (AppButton, ReportCard, ServiceCard, StatusBadge, SectionHeader, ScreenContainer)
│   ├── constants/              # Design tokens (COLORS, SPACING, FONT_SIZES, RADIUS, SHADOWS)
│   ├── context/                # AuthContext (Supabase Auth + profile sync)
│   ├── data/                   # Initial civic & opportunity sample data
│   ├── navigation/             # Nested Bottom Tab & Native Stack navigators
│   ├── screens/                # All 18 app screens
│   ├── services/               # Supabase client & DB helpers (users, opportunities, joinRequests, messages)
│   └── utils/                  # Shared helper functions
├── supabase/
│   ├── schema.sql              # Complete idempotent schema for all 4 tables + RLS + Realtime
│   ├── opportunities.sql
│   ├── join_requests.sql
│   └── messages.sql
├── App.js                      # Application entry point wrapped with SafeAreaProvider & AuthProvider
├── app.json                    # Expo production config (name, package, icon, splash, permissions)
├── eas.json                    # EAS Build profiles (development, preview, production, production-aab)
├── .env.example                # Environment variable template (never commit real .env)
└── package.json
```

---

## Installation Instructions

1. **Clone the repository and enter the app directory:**
   ```bash
   git clone <your-github-repo-url>
   cd civispeak
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   Copy `.env.example` to `.env` and add your real Supabase credentials (never commit `.env` to Git):
   ```env
   EXPO_PUBLIC_SUPABASE_URL=https://<your-project-ref>.supabase.co
   EXPO_PUBLIC_SUPABASE_ANON_KEY=<your-publishable-or-anon-key>
   ```

4. **Start the Expo development server:**
   ```bash
   npx expo start -c
   ```
   - Press `w` to open on **Web**.
   - Press `a` to open on an **Android** emulator or scan the QR code with **Expo Go**.

---

## Supabase Integration

1. Create a project at [supabase.com](https://supabase.com).
2. Open **Project Settings → API** and copy your **Project URL** and **Publishable / anon API key** into `.env`.
3. Open **SQL Editor** and run `supabase/schema.sql`. This creates:
   - `public.users` — Citizen profiles synced with `auth.users`
   - `public.opportunities` — Language practice and civic opportunities
   - `public.join_requests` — Participation requests with unique constraint to prevent duplicates
   - `public.messages` — Participant chat conversations with indexes and Realtime enabled
4. Row Level Security (RLS) policies are enabled on all tables.
5. *(Optional for quick testing)* In **Authentication → Providers → Email**, disable **Confirm email** to let new users log in immediately after registering.

---

## Android APK Build Steps (EAS Build)

1. **Install and sign in to EAS CLI:**
   ```bash
   npm install -g eas-cli
   eas login
   ```

2. **Add Supabase environment variables to EAS:**
   In your Expo dashboard (or via `eas env:create`), add `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_ANON_KEY` for the `production` environment.

3. **Build the release APK:**
   ```bash
   eas build --platform android --profile production
   ```

4. **Build profiles available in `eas.json`:**
   - `development` — Development client APK
   - `preview` — Internal distribution APK
   - `production` — Release APK (`com.civispeak.app`)
   - `production-aab` — Release Android App Bundle (`.aab`) for Google Play Store

5. **Install the generated APK on a device or emulator:**
   ```bash
   adb uninstall com.civispeak.app   # only if replacing a differently signed build
   adb install -r path/to/civispeak-release.apk
   adb shell monkey -p com.civispeak.app -c android.intent.category.LAUNCHER 1
   ```

---

## Security Note

- Never commit `.env`, API secrets, or keystore files. `.env` is excluded via `.gitignore`.
- Use only the public/publishable anon key in the mobile client — never the Supabase `service_role` key.
