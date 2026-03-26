# System Architecture: AR Bible Treasure Hunt PWA

**Author**: @system-architect (Step 5)
**Date**: 2026-03-26
**Status**: Complete
**Consumers**: Steps 6-8 (Implementation), Steps 9-11 (Testing & Deployment)

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Tech Stack](#2-tech-stack)
3. [Directory Structure](#3-directory-structure)
4. [Database Schema](#4-database-schema)
5. [AR Rendering Pipeline](#5-ar-rendering-pipeline)
6. [Indoor QR Calibration Architecture](#6-indoor-qr-calibration-architecture)
7. [Offline Architecture](#7-offline-architecture)
8. [Real-time Architecture](#8-real-time-architecture)
9. [API Routes](#9-api-routes)
10. [Age-Group Adaptation Architecture](#10-age-group-adaptation-architecture)
11. [Mermaid Diagrams](#11-mermaid-diagrams)
12. [Security & Privacy Architecture](#12-security--privacy-architecture)
13. [Performance Budget](#13-performance-budget)
14. [Deployment Architecture](#14-deployment-architecture)

---

## 1. Architecture Overview

The AR Bible Treasure Hunt PWA is a location-based augmented reality game for Korean churches. Players use their smartphones to discover virtual 3D treasures placed at real-world GPS coordinates around a church campus, complete Bible-themed missions, and compete on leaderboards. The system serves five distinct age groups (departments) with fully adaptive UI/UX.

### 1.1 Core Architectural Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Rendering | Three.js (WebGL2) via LocAR.js | iOS Safari has 0% WebXR support; LocAR.js bypasses WebXR entirely using Geolocation + DeviceOrientation + getUserMedia (source: Step 1) |
| Framework | Next.js 14+ App Router | Server components for admin pages, client components for AR/player, built-in API routes |
| Database | Supabase (PostgreSQL + Realtime) | Free tier supports 200 concurrent connections, sufficient for church events of 50-200 players (source: Step 2) |
| Auth | Supabase Auth | Email/password for admin; anonymous auth + join code for players |
| PWA Mode | `display: "browser"` | iOS Safari PWA standalone mode has persistent camera permission bug (WebKit Bug #215884); browser mode persists permissions (source: Step 1) |
| GPS Strategy | Client-side only | Raw GPS never leaves device; only event records (treasure_id, timestamp) sent to server. Reduces Korean privacy law (PIPA/LIA) compliance burden (source: Step 2) |
| 3D Model Hosting | Bundled via CDN / Service Worker cache | Supabase Storage 5 GB egress limit would be exceeded with 200 users downloading models; host on Vercel/CDN instead (source: Step 2) |
| Offline | IndexedDB queue + Service Worker | iOS Safari lacks Background Sync API; fallback uses `online` + `visibilitychange` events (source: Step 2) |

### 1.2 System Context

```
                          +--------------------+
                          |   Admin Dashboard  |
                          |   (Next.js SSR)    |
                          +--------+-----------+
                                   |
                          +--------v-----------+
                          |    Vercel Edge     |
                          |   (Next.js API)    |
                          +--------+-----------+
                                   |
               +-------------------+-------------------+
               |                   |                   |
    +----------v------+  +--------v--------+  +-------v--------+
    |   Supabase      |  |  Supabase       |  |  Supabase      |
    |   PostgreSQL    |  |  Realtime       |  |  Auth           |
    +-----------------+  +-----------------+  +----------------+
               |
    +----------v------+
    |   Supabase      |
    |   Storage       |
    |   (photos only) |
    +-----------------+

    +------------------+     +------------------+
    |  Player PWA      |     |  TV Leaderboard  |
    |  (AR + Game)     |     |  (Read-only)     |
    +------------------+     +------------------+
```

---

## 2. Tech Stack

### 2.1 Complete Dependency Map

| Layer | Technology | Version | Purpose | License |
|-------|-----------|---------|---------|---------|
| **Framework** | Next.js | 14.2+ | App Router, SSR, API routes | MIT |
| **Language** | TypeScript | 5.5+ | Strict mode, full type safety | Apache-2.0 |
| **Styling** | Tailwind CSS | 3.4+ | Utility-first CSS, age-group themes | MIT |
| **AR Engine** | LocAR.js | 0.1.8+ | GPS-to-3D coord mapping, camera, orientation | MIT |
| **3D Rendering** | Three.js | 0.175+ (r175) | WebGL2 scene graph, GLTFLoader, animations | MIT |
| **Maps (Admin)** | Leaflet.js | 1.9+ | Geofence drawing, treasure placement | BSD-2 |
| **Maps Draw** | Leaflet.draw | 1.0+ | Polygon/rectangle drawing tools | MIT |
| **PWA** | Serwist | 9.0+ | Service Worker, caching strategies, precaching | MIT |
| **Audio** | Howler.js | 2.2+ | Cross-browser audio sprites, volume control | MIT |
| **QR Scanning** | qr-scanner (Nimiq) | 1.4+ | WebWorker-based QR decode, BarcodeDetector fallback | MIT |
| **Database** | Supabase JS | 2.45+ | PostgreSQL client, Realtime, Auth, Storage | MIT |
| **Geospatial** | @turf/boolean-point-in-polygon | 7.1+ | Geofence point-in-polygon checks | MIT |
| **Geospatial** | @turf/helpers | 7.1+ | GeoJSON geometry helpers | MIT |
| **Geospatial** | @turf/buffer | 7.1+ | Warning zone buffer calculation | MIT |
| **GPS Filtering** | kalmanjs | 1.1+ | Kalman filter for GPS smoothing | MIT |
| **Korean Text** | hangul-js | 0.2+ | Jamo decomposition for fuzzy matching | MIT |
| **State** | Zustand | 5.0+ | Lightweight client state management | MIT |
| **Deployment** | Vercel | CLI latest | Edge deployment, preview URLs | Commercial |
| **Linting** | ESLint + Prettier | Latest | Code quality enforcement | MIT |

### 2.2 Browser Compatibility Matrix

| Feature | iOS Safari 15+ | Android Chrome 79+ | Source |
|---------|---------------|-------------------|--------|
| WebGL 2.0 | Yes (native since iOS 15) | Yes | Step 1 |
| Geolocation API | Yes (HTTPS required) | Yes | Step 1 |
| DeviceOrientationEvent | Yes (requestPermission on user gesture) | Yes (no permission needed) | Step 1 |
| getUserMedia (camera) | Yes (per-session in PWA standalone) | Yes (persisted) | Step 1 |
| Service Worker | Yes (limited: no Background Sync, 50 MB cache, 7-day expiry) | Yes (full support) | Step 2 |
| IndexedDB | Yes (7-day expiry if not opened) | Yes | Step 2 |
| Vibration API | Not reliably supported | Yes | Step 2 |
| BarcodeDetector | No | Yes (Chrome 83+) | Step 2 |

### 2.3 Minimum Device Requirements

| Requirement | iOS | Android |
|-------------|-----|---------|
| OS Version | iOS 15+ | Android 8.0+ (API 26) |
| Browser | Safari 15+ | Chrome 79+ |
| GPU | Apple A9+ (iPhone 6s+) | Adreno 330+ / Mali-T760+ |
| RAM | 2 GB+ | 3 GB+ |
| Sensors | GPS, accelerometer, gyroscope, magnetometer | Same |
| Camera | Rear-facing | Rear-facing |
| Connection | HTTPS | HTTPS |

(source: Step 1)

---

## 3. Directory Structure

```
src/
├── app/
│   ├── (admin)/                          — Admin dashboard (SSR, auth-protected)
│   │   ├── admin/
│   │   │   ├── layout.tsx                — Admin layout with sidebar nav
│   │   │   ├── page.tsx                  — Admin dashboard home
│   │   │   ├── games/
│   │   │   │   ├── page.tsx              — Game list
│   │   │   │   ├── new/page.tsx          — Create game
│   │   │   │   └── [gameId]/
│   │   │   │       ├── page.tsx          — Game detail/edit
│   │   │   │       ├── treasures/page.tsx — Manage treasures
│   │   │   │       ├── missions/page.tsx  — Manage missions
│   │   │   │       ├── teams/page.tsx     — Manage teams
│   │   │   │       ├── geofences/page.tsx — Draw geofences (Leaflet)
│   │   │   │       ├── qr-markers/page.tsx — QR marker management
│   │   │   │       └── monitor/page.tsx   — Live game monitor
│   │   │   ├── quiz-bank/
│   │   │   │   ├── page.tsx              — Quiz question list
│   │   │   │   └── new/page.tsx          — Create quiz
│   │   │   ├── badges/page.tsx           — Badge management
│   │   │   ├── templates/page.tsx        — Seasonal templates
│   │   │   └── settings/page.tsx         — App settings
│   │   └── login/page.tsx                — Admin login
│   │
│   ├── (player)/                         — Player app (client-heavy, PWA)
│   │   ├── play/
│   │   │   ├── layout.tsx                — Player layout with bottom nav
│   │   │   ├── page.tsx                  — Game lobby / join game
│   │   │   ├── [gameId]/
│   │   │   │   ├── page.tsx              — Game map view
│   │   │   │   ├── ar/page.tsx           — AR camera view
│   │   │   │   ├── treasure/[treasureId]/page.tsx — Treasure detail + mission
│   │   │   │   ├── missions/page.tsx     — Mission list
│   │   │   │   ├── leaderboard/page.tsx  — In-game leaderboard
│   │   │   │   └── collection/page.tsx   — Treasure album (보물 도감)
│   │   │   ├── profile/page.tsx          — Player profile + badges
│   │   │   └── tutorial/page.tsx         — Age-group tutorial
│   │   └── join/page.tsx                 — Join game via code
│   │
│   ├── (leaderboard)/                    — TV leaderboard display
│   │   └── tv/
│   │       └── [gameId]/page.tsx         — Full-screen TV leaderboard
│   │
│   ├── api/                              — API routes
│   │   ├── auth/
│   │   │   └── callback/route.ts         — Supabase auth callback
│   │   ├── games/
│   │   │   ├── route.ts                  — GET list / POST create
│   │   │   └── [gameId]/
│   │   │       ├── route.ts              — GET/PUT/DELETE game
│   │   │       ├── join/route.ts         — POST join game
│   │   │       ├── treasures/route.ts    — CRUD treasures
│   │   │       ├── missions/route.ts     — CRUD missions
│   │   │       ├── teams/route.ts        — CRUD teams
│   │   │       ├── geofences/route.ts    — CRUD geofences
│   │   │       ├── qr-markers/route.ts   — CRUD QR markers
│   │   │       └── stats/route.ts        — GET game statistics
│   │   ├── play/
│   │   │   ├── find-treasure/route.ts    — POST treasure discovery
│   │   │   ├── complete-mission/route.ts — POST mission completion
│   │   │   └── sync/route.ts            — POST offline batch sync
│   │   ├── leaderboard/
│   │   │   └── [gameId]/route.ts         — GET leaderboard data
│   │   ├── quiz-bank/
│   │   │   └── route.ts                  — CRUD quiz questions
│   │   └── upload/
│   │       └── photo/route.ts            — POST photo upload to Supabase Storage
│   │
│   ├── layout.tsx                        — Root layout (providers, metadata)
│   ├── page.tsx                          — Landing page
│   ├── manifest.ts                       — PWA manifest (dynamic)
│   └── sw.ts                             — Serwist service worker entry
│
├── components/
│   ├── admin/
│   │   ├── GameForm.tsx                  — Create/edit game form
│   │   ├── TreasurePlacer.tsx            — Map-based treasure placement
│   │   ├── GeofenceEditor.tsx            — Leaflet polygon drawing
│   │   ├── QRMarkerManager.tsx           — QR marker CRUD
│   │   ├── QuizEditor.tsx                — Quiz question form
│   │   ├── MissionBuilder.tsx            — Mission configuration
│   │   ├── GameMonitor.tsx               — Live game dashboard
│   │   └── TemplateSelector.tsx          — Seasonal template picker
│   ├── ar/
│   │   ├── ARScene.tsx                   — Main AR view (Three.js + LocAR.js)
│   │   ├── TreasureModel.tsx             — 3D treasure renderer
│   │   ├── AROverlay.tsx                 — HUD overlay (distance, compass)
│   │   ├── QRScanner.tsx                 — QR calibration scanner
│   │   ├── FallbackView.tsx              — 2D map fallback for non-AR devices
│   │   └── PermissionGate.tsx            — iOS/Android permission flow
│   ├── player/
│   │   ├── GameMap.tsx                   — Leaflet player map
│   │   ├── DistanceBar.tsx               — Hot/cold proximity indicator
│   │   ├── DirectionalArrow.tsx          — Compass arrow to treasure
│   │   ├── MissionRenderer.tsx           — Mission type dispatcher
│   │   ├── QuizMission.tsx               — Quiz (MC/OX/Short) component
│   │   ├── PhotoMission.tsx              — Photo capture component
│   │   ├── VideoMission.tsx              — Video viewing component
│   │   ├── RecitationMission.tsx         — Bible recitation component
│   │   ├── MiniGameMission.tsx           — Mini-game dispatcher
│   │   ├── HintPanel.tsx                 — 3-tier hint system
│   │   ├── TreasureAlbum.tsx             — Collection grid (보물 도감)
│   │   ├── TreasureDetail.tsx            — 3D model viewer + info
│   │   ├── BadgeGrid.tsx                 — Badge collection display
│   │   ├── BadgeUnlockModal.tsx          — Badge earn celebration
│   │   └── SafetyOverlay.tsx             — Walking/boundary warnings
│   ├── leaderboard/
│   │   ├── TVLeaderboard.tsx             — Full-screen TV display
│   │   ├── TeamRanking.tsx               — Team score ranking
│   │   ├── IndividualRanking.tsx         — Individual ranking
│   │   └── LiveFeed.tsx                  — Recent discoveries feed
│   └── ui/
│       ├── Button.tsx                    — Age-adaptive button
│       ├── Card.tsx                      — Age-adaptive card
│       ├── Modal.tsx                     — Age-adaptive modal
│       ├── Toast.tsx                     — Notification toast
│       ├── ProgressBar.tsx               — Animated progress bar
│       ├── Timer.tsx                     — Countdown timer
│       ├── LoadingSpinner.tsx            — Loading indicator
│       └── AgeGroupWrapper.tsx           — CSS custom property provider
│
├── hooks/
│   ├── useGPS.ts                         — GPS watch with filtering pipeline
│   ├── useDeviceOrientation.ts           — Compass heading with iOS permission
│   ├── useAR.ts                          — AR scene lifecycle
│   ├── useGeofence.ts                    — Point-in-polygon geofence check
│   ├── useQRCalibration.ts               — QR scan + calibration state machine
│   ├── useWalkingDetection.ts            — Accelerometer step detection
│   ├── useSafetyWarnings.ts              — Walking + boundary + danger zone
│   ├── useOfflineQueue.ts                — IndexedDB queue + sync
│   ├── useSupabaseRealtime.ts            — Realtime channel subscription
│   ├── useAgeGroup.ts                    — Department-based theme provider
│   ├── useAudio.ts                       — Howler.js audio sprites
│   ├── useHaptic.ts                      — Cross-platform haptic feedback
│   └── useGameSession.ts                 — Game state management
│
├── lib/
│   ├── ar/
│   │   ├── engine.ts                     — LocAR.js + Three.js initialization
│   │   ├── gps-to-world.ts              — GPS coord to Three.js world position
│   │   ├── model-loader.ts              — GLTFLoader with caching + LOD
│   │   ├── performance-monitor.ts       — FPS counter, auto-quality adjustment
│   │   └── fallback-detector.ts         — WebGL2/sensor capability detection
│   ├── gps/
│   │   ├── filter-pipeline.ts           — Accuracy threshold + speed rejection + EMA
│   │   ├── kalman-filter.ts             — Kalman filter wrapper
│   │   ├── haversine.ts                 — Distance + bearing calculation
│   │   └── battery-optimizer.ts         — GPS polling mode management
│   ├── qr/
│   │   ├── calibration.ts              — QR offset calculation + decay
│   │   ├── state-machine.ts            — Position mode state machine
│   │   └── scanner.ts                  — qr-scanner wrapper with camera sharing
│   ├── geofence/
│   │   ├── checker.ts                  — Point-in-polygon + warning buffer
│   │   └── danger-zones.ts             — Stairway/road proximity check
│   ├── supabase/
│   │   ├── client.ts                   — Browser Supabase client
│   │   ├── server.ts                   — Server-side Supabase client
│   │   ├── middleware.ts               — Auth middleware
│   │   └── realtime.ts                 — Channel factory + subscription manager
│   ├── offline/
│   │   ├── indexed-db.ts              — IndexedDB wrapper
│   │   ├── action-queue.ts            — Offline action queue
│   │   ├── sync-engine.ts            — Sync with conflict resolution
│   │   └── precache.ts               — Pre-download 3D models on game join
│   ├── missions/
│   │   ├── quiz-validator.ts          — Quiz answer validation + fuzzy match
│   │   ├── korean-fuzzy.ts            — Hangul jamo decomposition + Levenshtein
│   │   ├── photo-processor.ts         — Client-side resize, WebP, EXIF strip
│   │   └── score-calculator.ts        — Points + time bonus + combo
│   ├── safety/
│   │   ├── walking-detector.ts        — Accelerometer step detection
│   │   └── overlay-manager.ts         — Safety warning trigger logic
│   └── utils/
│       ├── constants.ts               — App-wide constants
│       ├── age-group-config.ts        — Department theme definitions
│       └── format.ts                  — Number/date/distance formatting
│
├── types/
│   ├── database.ts                    — Supabase generated types
│   ├── ar.ts                          — AR engine types
│   ├── game.ts                        — Game domain types
│   ├── mission.ts                     — Mission types
│   └── geofence.ts                    — Geofence types
│
├── stores/
│   ├── game-store.ts                  — Global game state (Zustand)
│   ├── ar-store.ts                    — AR scene state
│   ├── position-store.ts             — GPS + calibration state
│   └── ui-store.ts                   — UI state (modals, toasts, theme)
│
└── public/
    ├── models/                        — 3D model assets (glTF/GLB)
    │   ├── treasures/                 — Treasure models (2-5 MB each)
    │   └── effects/                   — Particle/animation assets
    ├── icons/                         — PWA icons (multiple sizes)
    ├── sounds/                        — Audio sprite sheets
    │   ├── sfx-sprite.webm            — Sound effects sprite
    │   └── bgm/                       — Background music per template
    ├── images/
    │   ├── badges/                    — Badge icon SVGs
    │   ├── tutorials/                 — Tutorial screenshots
    │   └── templates/                 — Seasonal theme assets
    └── fonts/                         — Korean web fonts (subset)
```

---

## 4. Database Schema

### 4.1 Complete SQL Migration

```sql
-- ============================================================
-- AR Bible Treasure Hunt PWA — Complete Database Schema
-- Target: Supabase PostgreSQL (with PostGIS extension optional)
-- ============================================================

-- Enable required extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- ============================================================
-- 1. PROFILES — User profiles linked to Supabase Auth
-- ============================================================
CREATE TABLE profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  email TEXT,
  display_name TEXT NOT NULL,
  role TEXT NOT NULL DEFAULT 'player' CHECK (role IN ('admin', 'player')),
  department TEXT CHECK (department IN ('유치부', '아동부', '중고등부', '청년부', '장년부')),
  avatar_url TEXT,
  parental_consent BOOLEAN DEFAULT false,
  parental_consent_at TIMESTAMPTZ,
  font_size_override REAL,                  -- User accessibility override
  created_at TIMESTAMPTZ DEFAULT now() NOT NULL,
  updated_at TIMESTAMPTZ DEFAULT now() NOT NULL
);

CREATE INDEX idx_profiles_role ON profiles(role);
CREATE INDEX idx_profiles_department ON profiles(department);

-- ============================================================
-- 2. GAMES — Game configuration
-- ============================================================
CREATE TABLE games (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  name TEXT NOT NULL,
  description TEXT,
  play_mode TEXT NOT NULL DEFAULT 'team' CHECK (play_mode IN ('team', 'individual')),
  target_departments TEXT[] DEFAULT '{}',   -- Empty = all departments
  time_limit_minutes INTEGER DEFAULT 60,
  is_active BOOLEAN DEFAULT false,
  join_code TEXT UNIQUE,                    -- 6-char alphanumeric join code
  template_id UUID,                         -- Optional seasonal template
  theme_json JSONB DEFAULT '{}',            -- Seasonal theme overrides
  settings_json JSONB DEFAULT '{}',         -- Game-specific settings
  created_by UUID REFERENCES profiles(id) NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now() NOT NULL,
  updated_at TIMESTAMPTZ DEFAULT now() NOT NULL,
  started_at TIMESTAMPTZ,                   -- When game was activated
  ended_at TIMESTAMPTZ                      -- When game was deactivated
);

CREATE INDEX idx_games_active ON games(is_active) WHERE is_active = true;
CREATE INDEX idx_games_join_code ON games(join_code) WHERE join_code IS NOT NULL;
CREATE INDEX idx_games_created_by ON games(created_by);

-- ============================================================
-- 3. GEOFENCES — Safe play boundaries (GeoJSON polygons)
-- ============================================================
CREATE TABLE geofences (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  game_id UUID REFERENCES games(id) ON DELETE CASCADE NOT NULL,
  name TEXT NOT NULL,
  boundary_polygon JSONB NOT NULL,          -- GeoJSON Polygon
  floor INTEGER,                            -- NULL = all floors
  zone_type TEXT DEFAULT 'safe' CHECK (zone_type IN ('safe', 'danger', 'bonus')),
  warning_buffer_m REAL DEFAULT 5.0,        -- Warning ring width in meters
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT now() NOT NULL,
  updated_at TIMESTAMPTZ DEFAULT now() NOT NULL
);

CREATE INDEX idx_geofences_game ON geofences(game_id);

-- ============================================================
-- 4. TEAMS — Team definitions
-- ============================================================
CREATE TABLE teams (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  game_id UUID REFERENCES games(id) ON DELETE CASCADE NOT NULL,
  name TEXT NOT NULL,
  color TEXT NOT NULL DEFAULT '#3B82F6',     -- Hex color code
  join_code TEXT NOT NULL,                   -- Team-specific join code
  max_members INTEGER DEFAULT 10,
  created_at TIMESTAMPTZ DEFAULT now() NOT NULL
);

CREATE UNIQUE INDEX idx_teams_game_name ON teams(game_id, name);
CREATE INDEX idx_teams_game ON teams(game_id);

-- ============================================================
-- 5. TEAM_MEMBERS — Player-team mapping
-- ============================================================
CREATE TABLE team_members (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  team_id UUID REFERENCES teams(id) ON DELETE CASCADE NOT NULL,
  profile_id UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL,
  joined_at TIMESTAMPTZ DEFAULT now() NOT NULL,
  UNIQUE(team_id, profile_id)
);

CREATE INDEX idx_team_members_team ON team_members(team_id);
CREATE INDEX idx_team_members_profile ON team_members(profile_id);

-- ============================================================
-- 6. TREASURES — Treasure definitions with GPS coordinates
-- ============================================================
CREATE TABLE treasures (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  game_id UUID REFERENCES games(id) ON DELETE CASCADE NOT NULL,
  name TEXT NOT NULL,
  description TEXT,
  latitude DOUBLE PRECISION NOT NULL,       -- WGS84
  longitude DOUBLE PRECISION NOT NULL,      -- WGS84
  floor INTEGER,                            -- NULL = outdoor
  is_indoor BOOLEAN DEFAULT false,
  qr_calibration_data JSONB,               -- Required QR marker ref for indoor treasures
  model_url TEXT NOT NULL,                  -- GLB model path (relative to public/models/)
  model_fallback_image_url TEXT,            -- 2D fallback image for non-AR devices
  points INTEGER NOT NULL DEFAULT 100,
  detection_radius_m REAL DEFAULT 15.0,     -- Capture radius in meters (source: Step 1 §4.2)
  target_departments TEXT[] DEFAULT '{}',   -- Empty = all departments
  sort_order INTEGER DEFAULT 0,
  is_active BOOLEAN DEFAULT true,
  hint_tier3_text TEXT,                     -- Admin-written text clue (source: Step 3 §4.4)
  hint_tier3_image_url TEXT,                -- Optional clue photo
  hint_tier3_by_department JSONB,           -- Age-simplified clue variants
  bible_ref TEXT,                           -- Primary Bible reference
  bible_text TEXT,                          -- Bible verse text
  created_at TIMESTAMPTZ DEFAULT now() NOT NULL,
  updated_at TIMESTAMPTZ DEFAULT now() NOT NULL
);

CREATE INDEX idx_treasures_game ON treasures(game_id);
CREATE INDEX idx_treasures_active ON treasures(game_id, is_active) WHERE is_active = true;

-- ============================================================
-- 7. MISSIONS — Missions assigned to treasures
-- ============================================================
CREATE TABLE missions (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  treasure_id UUID REFERENCES treasures(id) ON DELETE CASCADE NOT NULL,
  mission_type TEXT NOT NULL CHECK (mission_type IN ('quiz', 'photo', 'video', 'recitation', 'mini_game')),
  title TEXT NOT NULL,
  content_json JSONB NOT NULL,              -- Type-specific content (see §4.2)
  difficulty TEXT DEFAULT 'medium' CHECK (difficulty IN ('easy', 'medium', 'hard')),
  target_departments TEXT[] DEFAULT '{}',   -- Empty = all departments
  points INTEGER NOT NULL DEFAULT 100,
  time_limit_seconds INTEGER,               -- NULL = no time limit
  sort_order INTEGER DEFAULT 0,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT now() NOT NULL
);

CREATE INDEX idx_missions_treasure ON missions(treasure_id);

-- ============================================================
-- 8. QUIZ_BANK — Reusable quiz question pool
-- ============================================================
CREATE TABLE quiz_bank (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  question TEXT NOT NULL,
  type TEXT NOT NULL CHECK (type IN ('choice', 'ox', 'short')),
  options JSONB,                            -- For 'choice': ["opt1","opt2","opt3","opt4"]
  answer TEXT NOT NULL,                     -- Correct answer text
  answer_index INTEGER,                     -- For 'choice': 0-3 index
  explanation TEXT,
  bible_ref TEXT,
  bible_text TEXT,
  difficulty TEXT NOT NULL CHECK (difficulty IN ('easy', 'medium', 'hard')),
  category TEXT NOT NULL,                   -- e.g., 'OT_GENESIS', 'NT_GOSPELS'
  target_departments TEXT[] DEFAULT '{}',
  tags TEXT[] DEFAULT '{}',
  image_url TEXT,
  audio_url TEXT,                           -- For 유치부 voice narration
  usage_count INTEGER DEFAULT 0,
  correct_rate REAL DEFAULT 0.5,            -- Historical accuracy (0.0-1.0)
  is_active BOOLEAN DEFAULT true,
  created_by UUID REFERENCES profiles(id),
  created_at TIMESTAMPTZ DEFAULT now() NOT NULL,
  updated_at TIMESTAMPTZ DEFAULT now() NOT NULL
);

CREATE INDEX idx_quiz_bank_category ON quiz_bank(category, difficulty);
CREATE INDEX idx_quiz_bank_difficulty ON quiz_bank(difficulty);
CREATE INDEX idx_quiz_bank_active ON quiz_bank(is_active) WHERE is_active = true;

-- ============================================================
-- 9. BADGES — Badge definitions
-- ============================================================
CREATE TABLE badges (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  name TEXT NOT NULL,
  name_en TEXT,
  description TEXT NOT NULL,
  icon_url TEXT NOT NULL,                   -- SVG badge icon path
  category TEXT NOT NULL CHECK (category IN ('exploration', 'mission', 'speed', 'social', 'seasonal', 'special')),
  tier TEXT DEFAULT 'bronze' CHECK (tier IN ('bronze', 'silver', 'gold', 'platinum')),
  earn_condition_json JSONB NOT NULL,       -- {"type":"treasures_found","count":5}
  points INTEGER DEFAULT 0,                 -- Bonus points on earn
  rarity TEXT DEFAULT 'common' CHECK (rarity IN ('common', 'uncommon', 'rare', 'epic', 'legendary')),
  sort_order INTEGER DEFAULT 0,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT now() NOT NULL
);

CREATE INDEX idx_badges_category ON badges(category);

-- ============================================================
-- 10. GAME_SESSIONS — Active player sessions
-- ============================================================
CREATE TABLE game_sessions (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  game_id UUID REFERENCES games(id) ON DELETE CASCADE NOT NULL,
  profile_id UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL,
  team_id UUID REFERENCES teams(id) ON DELETE SET NULL,
  department TEXT,
  started_at TIMESTAMPTZ DEFAULT now() NOT NULL,
  ended_at TIMESTAMPTZ,
  total_score INTEGER DEFAULT 0,
  treasures_found INTEGER DEFAULT 0,
  missions_completed INTEGER DEFAULT 0,
  combo_current INTEGER DEFAULT 0,         -- Current combo streak
  combo_max INTEGER DEFAULT 0,             -- Best combo in session
  is_active BOOLEAN DEFAULT true,
  UNIQUE(game_id, profile_id)
);

CREATE INDEX idx_sessions_game ON game_sessions(game_id);
CREATE INDEX idx_sessions_profile ON game_sessions(profile_id);
CREATE INDEX idx_sessions_active ON game_sessions(game_id, is_active) WHERE is_active = true;
CREATE INDEX idx_sessions_score ON game_sessions(game_id, total_score DESC);

-- ============================================================
-- 11. TREASURE_FINDS — Individual treasure discovery log
-- ============================================================
CREATE TABLE treasure_finds (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  session_id UUID REFERENCES game_sessions(id) ON DELETE CASCADE NOT NULL,
  treasure_id UUID REFERENCES treasures(id) ON DELETE CASCADE NOT NULL,
  found_at TIMESTAMPTZ DEFAULT now() NOT NULL,
  points_earned INTEGER NOT NULL DEFAULT 0,
  hint_used_tier INTEGER DEFAULT 0,         -- 0=none, 1=distance, 2=arrow, 3=text
  location_accuracy_m REAL,                 -- GPS accuracy at time of find
  client_id TEXT,                           -- For offline deduplication
  UNIQUE(session_id, treasure_id)
);

CREATE INDEX idx_finds_session ON treasure_finds(session_id);
CREATE INDEX idx_finds_treasure ON treasure_finds(treasure_id);
CREATE INDEX idx_finds_client_id ON treasure_finds(client_id) WHERE client_id IS NOT NULL;

-- ============================================================
-- 12. MISSION_COMPLETIONS — Mission completion log
-- ============================================================
CREATE TABLE mission_completions (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  session_id UUID REFERENCES game_sessions(id) ON DELETE CASCADE NOT NULL,
  mission_id UUID REFERENCES missions(id) ON DELETE CASCADE NOT NULL,
  completed_at TIMESTAMPTZ DEFAULT now() NOT NULL,
  answer_data_json JSONB,                   -- Type-specific answer data
  is_correct BOOLEAN DEFAULT false,
  points_earned INTEGER DEFAULT 0,
  time_taken_seconds INTEGER,
  photo_url TEXT,                           -- For photo missions: Supabase Storage path
  client_id TEXT,                           -- For offline deduplication
  UNIQUE(session_id, mission_id)
);

CREATE INDEX idx_completions_session ON mission_completions(session_id);
CREATE INDEX idx_completions_mission ON mission_completions(mission_id);

-- ============================================================
-- 13. PLAYER_BADGES — Earned badges
-- ============================================================
CREATE TABLE player_badges (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  profile_id UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL,
  badge_id UUID REFERENCES badges(id) ON DELETE CASCADE NOT NULL,
  earned_at TIMESTAMPTZ DEFAULT now() NOT NULL,
  game_id UUID REFERENCES games(id) ON DELETE SET NULL,
  UNIQUE(profile_id, badge_id)
);

CREATE INDEX idx_player_badges_profile ON player_badges(profile_id);

-- ============================================================
-- 14. GAME_TEMPLATES — Seasonal event templates
-- ============================================================
CREATE TABLE game_templates (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  name TEXT NOT NULL,
  name_en TEXT,
  season TEXT NOT NULL CHECK (season IN ('easter', 'christmas', 'vbs', 'custom')),
  description TEXT,
  theme_json JSONB NOT NULL DEFAULT '{}',   -- Colors, patterns, music
  default_settings_json JSONB DEFAULT '{}', -- Default game settings
  default_missions_json JSONB DEFAULT '{}', -- Pre-configured mission types
  quiz_filter_json JSONB DEFAULT '{}',      -- Auto-select quiz criteria
  badge_unlocks TEXT[] DEFAULT '{}',        -- Seasonal badge IDs
  bible_passages TEXT[] DEFAULT '{}',       -- Recommended scriptures
  is_active BOOLEAN DEFAULT true,
  created_by UUID REFERENCES profiles(id),
  created_at TIMESTAMPTZ DEFAULT now() NOT NULL
);

-- ============================================================
-- 15. INDOOR_QR_MARKERS — QR marker positions for calibration
-- ============================================================
CREATE TABLE indoor_qr_markers (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  game_id UUID REFERENCES games(id) ON DELETE CASCADE NOT NULL,
  marker_id TEXT NOT NULL,                  -- Human-readable ID (e.g., "qr-3f-hallway-01")
  floor INTEGER NOT NULL,
  latitude DOUBLE PRECISION NOT NULL,       -- WGS84 lat of marker position
  longitude DOUBLE PRECISION NOT NULL,      -- WGS84 lng of marker position
  altitude REAL,                            -- Meters above ground
  local_x REAL,                             -- Local X in meters from building ref
  local_y REAL,                             -- Local Y in meters from building ref
  label TEXT,                               -- Human-readable location description
  qr_data_json JSONB NOT NULL,             -- Full QR code content (JSON payload)
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT now() NOT NULL,
  UNIQUE(game_id, marker_id)
);

CREATE INDEX idx_qr_markers_game ON indoor_qr_markers(game_id);
CREATE INDEX idx_qr_markers_floor ON indoor_qr_markers(game_id, floor);

-- ============================================================
-- 16. GAME_EVENTS — Audit log for offline sync deduplication
-- ============================================================
CREATE TABLE game_events (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  client_id TEXT NOT NULL UNIQUE,           -- Client-generated UUID for dedup
  event_type TEXT NOT NULL,                 -- 'TREASURE_FOUND', 'MISSION_COMPLETE', etc.
  payload JSONB NOT NULL,
  client_timestamp TIMESTAMPTZ NOT NULL,
  server_timestamp TIMESTAMPTZ DEFAULT now() NOT NULL,
  session_id UUID REFERENCES game_sessions(id) ON DELETE CASCADE
);

CREATE INDEX idx_game_events_client_id ON game_events(client_id);
CREATE INDEX idx_game_events_session ON game_events(session_id);
```

### 4.2 Mission content_json Schemas

```typescript
// Quiz mission content
interface QuizMissionContent {
  quiz_id?: string;        // Reference to quiz_bank, OR inline:
  question: string;
  type: 'choice' | 'ox' | 'short';
  options?: string[];
  answer: string;
  answer_index?: number;
  explanation: string;
  bible_ref: string;
}

// Photo mission content
interface PhotoMissionContent {
  prompt: string;           // "이 장소에서 사진을 찍으세요"
  prompt_by_department?: Record<string, string>;
  example_image_url?: string;
  camera_facing: 'environment' | 'user';  // Rear or selfie
  require_review: boolean;  // Admin manual review
}

// Video mission content
interface VideoMissionContent {
  video_url: string;        // YouTube URL or Supabase Storage path
  video_type: 'youtube' | 'direct';
  min_watch_percent: number; // 0.0-1.0, default 0.8
  follow_up_quiz?: QuizMissionContent;
  max_duration_seconds_by_department?: Record<string, number>;
}

// Recitation mission content
interface RecitationMissionContent {
  bible_ref: string;
  verse_text: string;
  verse_text_by_department?: Record<string, string>;  // Shortened for 유치부
  study_time_seconds: number;
  passing_grade: number;    // 0.0-1.0, default 0.85
  input_mode: 'text' | 'word_bank';  // word_bank for 유치부
  word_bank_words?: string[];
  audio_url?: string;       // Audio playback of verse
}

// Mini-game mission content
interface MiniGameMissionContent {
  game_type: 'catch' | 'memory' | 'puzzle' | 'word_search';
  difficulty_by_department?: Record<string, object>;
  config_json: object;      // Game-type-specific configuration
  target_score: number;
}
```

### 4.3 RPC Functions

```sql
-- ============================================================
-- RPC: get_leaderboard — Returns team or individual rankings
-- ============================================================
CREATE OR REPLACE FUNCTION get_leaderboard(
  p_game_id UUID,
  p_mode TEXT DEFAULT 'team'  -- 'team' | 'individual'
)
RETURNS JSONB
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
DECLARE
  result JSONB;
BEGIN
  IF p_mode = 'team' THEN
    SELECT jsonb_agg(row_to_json(t) ORDER BY t.total_score DESC)
    INTO result
    FROM (
      SELECT
        teams.id AS team_id,
        teams.name AS team_name,
        teams.color,
        COALESCE(SUM(gs.total_score), 0)::INTEGER AS total_score,
        COALESCE(SUM(gs.treasures_found), 0)::INTEGER AS treasures_found,
        COALESCE(SUM(gs.missions_completed), 0)::INTEGER AS missions_completed,
        COUNT(DISTINCT gs.profile_id)::INTEGER AS member_count
      FROM teams
      LEFT JOIN game_sessions gs ON gs.team_id = teams.id AND gs.game_id = p_game_id
      WHERE teams.game_id = p_game_id
      GROUP BY teams.id, teams.name, teams.color
      ORDER BY total_score DESC
      LIMIT 50
    ) t;
  ELSE
    SELECT jsonb_agg(row_to_json(t) ORDER BY t.total_score DESC)
    INTO result
    FROM (
      SELECT
        gs.profile_id,
        p.display_name,
        p.department,
        p.avatar_url,
        gs.total_score,
        gs.treasures_found,
        gs.missions_completed,
        ROW_NUMBER() OVER (ORDER BY gs.total_score DESC)::INTEGER AS rank
      FROM game_sessions gs
      JOIN profiles p ON p.id = gs.profile_id
      WHERE gs.game_id = p_game_id
      ORDER BY gs.total_score DESC
      LIMIT 100
    ) t;
  END IF;

  RETURN COALESCE(result, '[]'::JSONB);
END;
$$;

-- ============================================================
-- RPC: get_game_stats — Returns game analytics
-- ============================================================
CREATE OR REPLACE FUNCTION get_game_stats(p_game_id UUID)
RETURNS JSONB
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
DECLARE
  result JSONB;
BEGIN
  SELECT jsonb_build_object(
    'total_players', (
      SELECT COUNT(*) FROM game_sessions WHERE game_id = p_game_id
    ),
    'active_players', (
      SELECT COUNT(*) FROM game_sessions WHERE game_id = p_game_id AND is_active = true
    ),
    'total_treasures', (
      SELECT COUNT(*) FROM treasures WHERE game_id = p_game_id AND is_active = true
    ),
    'treasures_found', (
      SELECT COUNT(DISTINCT tf.treasure_id)
      FROM treasure_finds tf
      JOIN game_sessions gs ON gs.id = tf.session_id
      WHERE gs.game_id = p_game_id
    ),
    'total_missions_completed', (
      SELECT COUNT(*)
      FROM mission_completions mc
      JOIN game_sessions gs ON gs.id = mc.session_id
      WHERE gs.game_id = p_game_id
    ),
    'avg_score', (
      SELECT COALESCE(AVG(total_score), 0)
      FROM game_sessions WHERE game_id = p_game_id
    ),
    'quiz_accuracy', (
      SELECT COALESCE(
        AVG(CASE WHEN mc.is_correct THEN 1.0 ELSE 0.0 END), 0
      )
      FROM mission_completions mc
      JOIN missions m ON m.id = mc.mission_id
      JOIN game_sessions gs ON gs.id = mc.session_id
      WHERE gs.game_id = p_game_id AND m.mission_type = 'quiz'
    ),
    'participation_by_department', (
      SELECT COALESCE(jsonb_object_agg(department, cnt), '{}'::JSONB)
      FROM (
        SELECT department, COUNT(*)::INTEGER AS cnt
        FROM game_sessions
        WHERE game_id = p_game_id AND department IS NOT NULL
        GROUP BY department
      ) dept
    ),
    'completion_rate', (
      SELECT CASE
        WHEN total_t = 0 THEN 0
        ELSE ROUND((found_t::NUMERIC / total_t) * 100, 1)
      END
      FROM (
        SELECT
          (SELECT COUNT(*) FROM treasures WHERE game_id = p_game_id AND is_active = true) AS total_t,
          (SELECT COUNT(DISTINCT tf.treasure_id)
           FROM treasure_finds tf
           JOIN game_sessions gs ON gs.id = tf.session_id
           WHERE gs.game_id = p_game_id) AS found_t
      ) stats
    )
  ) INTO result;

  RETURN result;
END;
$$;

-- ============================================================
-- RPC: find_treasure — Validates proximity and records find
-- ============================================================
CREATE OR REPLACE FUNCTION find_treasure(
  p_session_id UUID,
  p_treasure_id UUID,
  p_lat DOUBLE PRECISION,
  p_lng DOUBLE PRECISION,
  p_client_id TEXT DEFAULT NULL
)
RETURNS JSONB
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
DECLARE
  v_treasure RECORD;
  v_session RECORD;
  v_distance REAL;
  v_points INTEGER;
  v_already_found BOOLEAN;
BEGIN
  -- Check for duplicate (offline sync)
  IF p_client_id IS NOT NULL THEN
    SELECT EXISTS(
      SELECT 1 FROM treasure_finds WHERE client_id = p_client_id
    ) INTO v_already_found;
    IF v_already_found THEN
      RETURN jsonb_build_object('status', 'duplicate', 'message', 'Already synced');
    END IF;
  END IF;

  -- Get treasure info
  SELECT * INTO v_treasure FROM treasures WHERE id = p_treasure_id AND is_active = true;
  IF NOT FOUND THEN
    RETURN jsonb_build_object('status', 'error', 'message', 'Treasure not found');
  END IF;

  -- Get session info
  SELECT * INTO v_session FROM game_sessions WHERE id = p_session_id AND is_active = true;
  IF NOT FOUND THEN
    RETURN jsonb_build_object('status', 'error', 'message', 'Session not active');
  END IF;

  -- Check if already found in this session
  SELECT EXISTS(
    SELECT 1 FROM treasure_finds
    WHERE session_id = p_session_id AND treasure_id = p_treasure_id
  ) INTO v_already_found;
  IF v_already_found THEN
    RETURN jsonb_build_object('status', 'already_found', 'message', 'Treasure already found');
  END IF;

  -- Calculate distance using Haversine formula (in meters)
  -- Note: GPS coordinates processed client-side; this is a secondary validation
  v_distance := 6371000 * acos(
    LEAST(1.0,
      cos(radians(p_lat)) * cos(radians(v_treasure.latitude))
      * cos(radians(v_treasure.longitude) - radians(p_lng))
      + sin(radians(p_lat)) * sin(radians(v_treasure.latitude))
    )
  );

  -- Check proximity (with generous 2x buffer for GPS inaccuracy)
  IF v_distance > v_treasure.detection_radius_m * 2 THEN
    RETURN jsonb_build_object(
      'status', 'too_far',
      'message', 'Too far from treasure',
      'distance', v_distance
    );
  END IF;

  -- Calculate points
  v_points := v_treasure.points;

  -- Insert find record
  INSERT INTO treasure_finds (session_id, treasure_id, points_earned, location_accuracy_m, client_id)
  VALUES (p_session_id, p_treasure_id, v_points, v_distance, p_client_id);

  -- Update session totals
  UPDATE game_sessions
  SET total_score = total_score + v_points,
      treasures_found = treasures_found + 1,
      updated_at = now()
  WHERE id = p_session_id;

  RETURN jsonb_build_object(
    'status', 'success',
    'points_earned', v_points,
    'distance', v_distance,
    'treasure_name', v_treasure.name
  );
END;
$$;

-- ============================================================
-- RPC: complete_mission — Validates answer and records completion
-- ============================================================
CREATE OR REPLACE FUNCTION complete_mission(
  p_session_id UUID,
  p_mission_id UUID,
  p_answer_data JSONB,
  p_time_taken_seconds INTEGER DEFAULT NULL,
  p_client_id TEXT DEFAULT NULL
)
RETURNS JSONB
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
DECLARE
  v_mission RECORD;
  v_session RECORD;
  v_is_correct BOOLEAN := false;
  v_points INTEGER := 0;
  v_already_completed BOOLEAN;
  v_base_points INTEGER;
  v_time_bonus INTEGER := 0;
BEGIN
  -- Deduplicate
  IF p_client_id IS NOT NULL THEN
    SELECT EXISTS(
      SELECT 1 FROM mission_completions WHERE client_id = p_client_id
    ) INTO v_already_completed;
    IF v_already_completed THEN
      RETURN jsonb_build_object('status', 'duplicate');
    END IF;
  END IF;

  -- Get mission info
  SELECT * INTO v_mission FROM missions WHERE id = p_mission_id AND is_active = true;
  IF NOT FOUND THEN
    RETURN jsonb_build_object('status', 'error', 'message', 'Mission not found');
  END IF;

  -- Get session
  SELECT * INTO v_session FROM game_sessions WHERE id = p_session_id AND is_active = true;
  IF NOT FOUND THEN
    RETURN jsonb_build_object('status', 'error', 'message', 'Session not active');
  END IF;

  -- Check already completed
  SELECT EXISTS(
    SELECT 1 FROM mission_completions
    WHERE session_id = p_session_id AND mission_id = p_mission_id
  ) INTO v_already_completed;
  IF v_already_completed THEN
    RETURN jsonb_build_object('status', 'already_completed');
  END IF;

  v_base_points := v_mission.points;

  -- Validate based on mission type
  CASE v_mission.mission_type
    WHEN 'quiz' THEN
      -- Server-side answer validation
      v_is_correct := (
        LOWER(TRIM(p_answer_data->>'answer')) =
        LOWER(TRIM(v_mission.content_json->>'answer'))
      );
      IF v_is_correct THEN
        v_points := v_base_points;
        -- Time bonus: up to 50% extra for fast answers
        IF p_time_taken_seconds IS NOT NULL AND v_mission.time_limit_seconds IS NOT NULL THEN
          v_time_bonus := GREATEST(0,
            ((v_mission.time_limit_seconds - p_time_taken_seconds)::REAL
              / v_mission.time_limit_seconds * v_base_points * 0.5)::INTEGER
          );
          v_points := v_points + v_time_bonus;
        END IF;
      END IF;

    WHEN 'photo' THEN
      -- Photo missions: always award points (manual review optional)
      v_is_correct := true;
      v_points := v_base_points;

    WHEN 'video' THEN
      -- Video: check watch completion percentage
      v_is_correct := COALESCE((p_answer_data->>'watch_percent')::REAL, 0)
        >= COALESCE((v_mission.content_json->>'min_watch_percent')::REAL, 0.8);
      IF v_is_correct THEN v_points := v_base_points; END IF;

    WHEN 'recitation' THEN
      -- Recitation: score passed from client (fuzzy match done client-side)
      v_is_correct := COALESCE((p_answer_data->>'accuracy')::REAL, 0) >= 0.7;
      v_points := (v_base_points * LEAST(1.0, COALESCE((p_answer_data->>'accuracy')::REAL, 0)))::INTEGER;

    WHEN 'mini_game' THEN
      -- Mini-game: score validated client-side, trust with upper bound
      v_is_correct := COALESCE((p_answer_data->>'score')::INTEGER, 0) > 0;
      v_points := LEAST(v_base_points, COALESCE((p_answer_data->>'score')::INTEGER, 0));
  END CASE;

  -- Insert completion record
  INSERT INTO mission_completions (
    session_id, mission_id, is_correct, points_earned,
    answer_data_json, time_taken_seconds, photo_url, client_id
  ) VALUES (
    p_session_id, p_mission_id, v_is_correct, v_points,
    p_answer_data, p_time_taken_seconds,
    p_answer_data->>'photo_url', p_client_id
  );

  -- Update session totals
  IF v_points > 0 THEN
    UPDATE game_sessions
    SET total_score = total_score + v_points,
        missions_completed = missions_completed + 1,
        updated_at = now()
    WHERE id = p_session_id;
  END IF;

  RETURN jsonb_build_object(
    'status', 'success',
    'is_correct', v_is_correct,
    'points_earned', v_points,
    'time_bonus', v_time_bonus
  );
END;
$$;
```

### 4.4 Row-Level Security Policies

```sql
-- ============================================================
-- RLS POLICIES
-- ============================================================

-- Enable RLS on all tables
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE games ENABLE ROW LEVEL SECURITY;
ALTER TABLE geofences ENABLE ROW LEVEL SECURITY;
ALTER TABLE teams ENABLE ROW LEVEL SECURITY;
ALTER TABLE team_members ENABLE ROW LEVEL SECURITY;
ALTER TABLE treasures ENABLE ROW LEVEL SECURITY;
ALTER TABLE missions ENABLE ROW LEVEL SECURITY;
ALTER TABLE quiz_bank ENABLE ROW LEVEL SECURITY;
ALTER TABLE badges ENABLE ROW LEVEL SECURITY;
ALTER TABLE game_sessions ENABLE ROW LEVEL SECURITY;
ALTER TABLE treasure_finds ENABLE ROW LEVEL SECURITY;
ALTER TABLE mission_completions ENABLE ROW LEVEL SECURITY;
ALTER TABLE player_badges ENABLE ROW LEVEL SECURITY;
ALTER TABLE game_templates ENABLE ROW LEVEL SECURITY;
ALTER TABLE indoor_qr_markers ENABLE ROW LEVEL SECURITY;
ALTER TABLE game_events ENABLE ROW LEVEL SECURITY;

-- ---- PROFILES ----

-- Users can read any profile (needed for leaderboard display names)
CREATE POLICY "profiles_select_all" ON profiles
  FOR SELECT USING (true);

-- Users can update their own profile
CREATE POLICY "profiles_update_own" ON profiles
  FOR UPDATE USING (auth.uid() = id);

-- Users can insert their own profile (on signup)
CREATE POLICY "profiles_insert_own" ON profiles
  FOR INSERT WITH CHECK (auth.uid() = id);

-- ---- GAMES ----

-- Anyone authenticated can read active games
CREATE POLICY "games_select_active" ON games
  FOR SELECT USING (is_active = true OR created_by = auth.uid());

-- Admins can insert/update/delete their own games
CREATE POLICY "games_insert_admin" ON games
  FOR INSERT WITH CHECK (
    EXISTS (SELECT 1 FROM profiles WHERE id = auth.uid() AND role = 'admin')
  );

CREATE POLICY "games_update_admin" ON games
  FOR UPDATE USING (created_by = auth.uid());

CREATE POLICY "games_delete_admin" ON games
  FOR DELETE USING (created_by = auth.uid());

-- ---- GEOFENCES ----

-- Anyone in a game can read its geofences
CREATE POLICY "geofences_select" ON geofences
  FOR SELECT USING (
    EXISTS (
      SELECT 1 FROM games WHERE games.id = geofences.game_id
      AND (games.is_active = true OR games.created_by = auth.uid())
    )
  );

-- Admin CRUD on own game's geofences
CREATE POLICY "geofences_insert_admin" ON geofences
  FOR INSERT WITH CHECK (
    EXISTS (SELECT 1 FROM games WHERE games.id = game_id AND games.created_by = auth.uid())
  );

CREATE POLICY "geofences_update_admin" ON geofences
  FOR UPDATE USING (
    EXISTS (SELECT 1 FROM games WHERE games.id = game_id AND games.created_by = auth.uid())
  );

CREATE POLICY "geofences_delete_admin" ON geofences
  FOR DELETE USING (
    EXISTS (SELECT 1 FROM games WHERE games.id = game_id AND games.created_by = auth.uid())
  );

-- ---- TEAMS ----

CREATE POLICY "teams_select" ON teams
  FOR SELECT USING (
    EXISTS (SELECT 1 FROM games WHERE games.id = teams.game_id AND games.is_active = true)
    OR EXISTS (SELECT 1 FROM games WHERE games.id = teams.game_id AND games.created_by = auth.uid())
  );

CREATE POLICY "teams_admin_crud" ON teams
  FOR ALL USING (
    EXISTS (SELECT 1 FROM games WHERE games.id = teams.game_id AND games.created_by = auth.uid())
  );

-- ---- TEAM_MEMBERS ----

CREATE POLICY "team_members_select" ON team_members
  FOR SELECT USING (true);

CREATE POLICY "team_members_insert_self" ON team_members
  FOR INSERT WITH CHECK (profile_id = auth.uid());

CREATE POLICY "team_members_delete_self" ON team_members
  FOR DELETE USING (profile_id = auth.uid());

-- ---- TREASURES ----

-- Players can read active treasures for their active game
CREATE POLICY "treasures_select" ON treasures
  FOR SELECT USING (
    (is_active = true AND EXISTS (
      SELECT 1 FROM games WHERE games.id = treasures.game_id AND games.is_active = true
    ))
    OR EXISTS (
      SELECT 1 FROM games WHERE games.id = treasures.game_id AND games.created_by = auth.uid()
    )
  );

CREATE POLICY "treasures_admin_crud" ON treasures
  FOR ALL USING (
    EXISTS (SELECT 1 FROM games WHERE games.id = treasures.game_id AND games.created_by = auth.uid())
  );

-- ---- MISSIONS ----

CREATE POLICY "missions_select" ON missions
  FOR SELECT USING (
    EXISTS (
      SELECT 1 FROM treasures t
      JOIN games g ON g.id = t.game_id
      WHERE t.id = missions.treasure_id
      AND (g.is_active = true OR g.created_by = auth.uid())
    )
  );

CREATE POLICY "missions_admin_crud" ON missions
  FOR ALL USING (
    EXISTS (
      SELECT 1 FROM treasures t
      JOIN games g ON g.id = t.game_id
      WHERE t.id = missions.treasure_id AND g.created_by = auth.uid()
    )
  );

-- ---- QUIZ_BANK ----

CREATE POLICY "quiz_bank_select" ON quiz_bank
  FOR SELECT USING (true);

CREATE POLICY "quiz_bank_admin_crud" ON quiz_bank
  FOR ALL USING (
    EXISTS (SELECT 1 FROM profiles WHERE id = auth.uid() AND role = 'admin')
  );

-- ---- BADGES ----

CREATE POLICY "badges_select_all" ON badges
  FOR SELECT USING (true);

CREATE POLICY "badges_admin_crud" ON badges
  FOR ALL USING (
    EXISTS (SELECT 1 FROM profiles WHERE id = auth.uid() AND role = 'admin')
  );

-- ---- GAME_SESSIONS ----

-- Players can read sessions in their game (for leaderboard)
CREATE POLICY "sessions_select" ON game_sessions
  FOR SELECT USING (
    profile_id = auth.uid()
    OR EXISTS (
      SELECT 1 FROM games WHERE games.id = game_sessions.game_id
      AND (games.is_active = true OR games.created_by = auth.uid())
    )
  );

-- Players create their own session
CREATE POLICY "sessions_insert_self" ON game_sessions
  FOR INSERT WITH CHECK (profile_id = auth.uid());

-- Players can update their own session (score updates via RPC preferred)
CREATE POLICY "sessions_update_self" ON game_sessions
  FOR UPDATE USING (profile_id = auth.uid());

-- ---- TREASURE_FINDS ----

CREATE POLICY "finds_select" ON treasure_finds
  FOR SELECT USING (
    EXISTS (
      SELECT 1 FROM game_sessions gs
      WHERE gs.id = treasure_finds.session_id
      AND (gs.profile_id = auth.uid() OR EXISTS (
        SELECT 1 FROM games WHERE games.id = gs.game_id AND games.created_by = auth.uid()
      ))
    )
  );

CREATE POLICY "finds_insert_self" ON treasure_finds
  FOR INSERT WITH CHECK (
    EXISTS (
      SELECT 1 FROM game_sessions WHERE id = session_id AND profile_id = auth.uid()
    )
  );

-- ---- MISSION_COMPLETIONS ----

CREATE POLICY "completions_select" ON mission_completions
  FOR SELECT USING (
    EXISTS (
      SELECT 1 FROM game_sessions gs
      WHERE gs.id = mission_completions.session_id
      AND (gs.profile_id = auth.uid() OR EXISTS (
        SELECT 1 FROM games WHERE games.id = gs.game_id AND games.created_by = auth.uid()
      ))
    )
  );

CREATE POLICY "completions_insert_self" ON mission_completions
  FOR INSERT WITH CHECK (
    EXISTS (
      SELECT 1 FROM game_sessions WHERE id = session_id AND profile_id = auth.uid()
    )
  );

-- ---- PLAYER_BADGES ----

CREATE POLICY "player_badges_select" ON player_badges
  FOR SELECT USING (true);

-- Only server (RPC) should insert badges; allow self for simplicity
CREATE POLICY "player_badges_insert_self" ON player_badges
  FOR INSERT WITH CHECK (profile_id = auth.uid());

-- ---- GAME_TEMPLATES ----

CREATE POLICY "templates_select" ON game_templates
  FOR SELECT USING (true);

CREATE POLICY "templates_admin_crud" ON game_templates
  FOR ALL USING (
    EXISTS (SELECT 1 FROM profiles WHERE id = auth.uid() AND role = 'admin')
  );

-- ---- INDOOR_QR_MARKERS ----

CREATE POLICY "qr_markers_select" ON indoor_qr_markers
  FOR SELECT USING (
    EXISTS (
      SELECT 1 FROM games WHERE games.id = indoor_qr_markers.game_id
      AND (games.is_active = true OR games.created_by = auth.uid())
    )
  );

CREATE POLICY "qr_markers_admin_crud" ON indoor_qr_markers
  FOR ALL USING (
    EXISTS (SELECT 1 FROM games WHERE games.id = game_id AND games.created_by = auth.uid())
  );

-- ---- GAME_EVENTS ----

CREATE POLICY "events_insert_self" ON game_events
  FOR INSERT WITH CHECK (
    EXISTS (
      SELECT 1 FROM game_sessions WHERE id = session_id AND profile_id = auth.uid()
    )
  );

CREATE POLICY "events_select_admin" ON game_events
  FOR SELECT USING (
    EXISTS (
      SELECT 1 FROM game_sessions gs
      JOIN games g ON g.id = gs.game_id
      WHERE gs.id = game_events.session_id AND g.created_by = auth.uid()
    )
  );

-- ============================================================
-- PUBLIC LEADERBOARD ACCESS (for TV display without auth)
-- ============================================================

-- Create a public-accessible view for the TV leaderboard
CREATE OR REPLACE VIEW public_leaderboard AS
SELECT
  gs.game_id,
  p.display_name,
  p.department,
  gs.total_score,
  gs.treasures_found,
  gs.missions_completed,
  t.name AS team_name,
  t.color AS team_color
FROM game_sessions gs
JOIN profiles p ON p.id = gs.profile_id
LEFT JOIN team_members tm ON tm.profile_id = gs.profile_id
LEFT JOIN teams t ON t.id = tm.team_id AND t.game_id = gs.game_id
WHERE gs.is_active = true;

-- Grant anonymous select on the view for TV display
-- (Alternatively, use Supabase anon key with a dedicated API route)
```

---

## 5. AR Rendering Pipeline

### 5.1 Complete Pipeline

```
                    ┌──────────────────────────────────────────────────────────┐
                    │                 AR RENDERING PIPELINE                     │
                    └──────────────────────────────────────────────────────────┘

 ┌──────────┐    ┌───────────────┐    ┌──────────────┐    ┌──────────────────┐
 │  Camera   │───▶│  GPS Position │───▶│   Compass    │───▶│  Position Engine │
 │  Feed     │    │  (filtered)   │    │   Heading    │    │  (GPS + QR cal.) │
 │getUserMedia│   │  EMA + speed  │    │DeviceOrientation│ │  World coords   │
 └──────────┘    └───────────────┘    └──────────────┘    └────────┬─────────┘
                                                                    │
 ┌──────────────────────────────────────────────────────────────────┘
 │
 ▼
 ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐
 │  Three.js Scene   │───▶│  3D Model Loader │───▶│  Distance-based  │
 │  Camera aligned   │    │  GLTFLoader      │    │  Visibility      │
 │  to device orient.│    │  + Draco decode  │    │  <50m: load      │
 └──────────────────┘    └──────────────────┘    │  <200m: LOD low  │
                                                  │  >200m: hide     │
                                                  └────────┬─────────┘
                                                           │
 ┌─────────────────────────────────────────────────────────┘
 │
 ▼
 ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐
 │  LOD Management  │───▶│  Performance     │───▶│  Screen Render   │
 │  High: <15m      │    │  Monitor         │    │  30fps target    │
 │  Med:  15-50m    │    │  FPS counter     │    │  WebGL2 canvas   │
 │  Low:  50-200m   │    │  Auto-quality adj│    │  + camera bg     │
 └──────────────────┘    └──────────────────┘    └──────────────────┘
```

### 5.2 GPS-to-Three.js World Coordinate Transformation

LocAR.js uses Spherical Mercator projection to convert GPS lat/lon to Three.js 3D world coordinates. The player's current GPS position becomes the Three.js origin (0, 0, 0), and treasures are positioned relative to this origin (source: Step 1).

```typescript
// lib/ar/gps-to-world.ts

const EARTH_RADIUS = 6371000; // meters

/**
 * Converts GPS coordinates to Three.js world position
 * relative to the player's current position.
 *
 * Uses LocAR.js internal coordinate system:
 * - X axis: East-West (positive = East)
 * - Y axis: Up-Down (positive = Up)
 * - Z axis: North-South (positive = South, Three.js convention)
 */
export function gpsToWorld(
  treasureLat: number,
  treasureLng: number,
  playerLat: number,
  playerLng: number
): { x: number; y: number; z: number } {
  const latDiff = treasureLat - playerLat;
  const lngDiff = treasureLng - playerLng;

  // Convert to meters using Haversine-approximation
  const x = lngDiff * (Math.PI / 180) * EARTH_RADIUS * Math.cos(playerLat * Math.PI / 180);
  const z = -latDiff * (Math.PI / 180) * EARTH_RADIUS;  // Negative: North = -Z in Three.js
  const y = 0; // Ground level (AR models placed at eye height)

  return { x, y, z };
}

/**
 * Apply QR calibration offset to GPS coordinates before world transform.
 * When calibrated, the offset corrects for indoor GPS inaccuracy.
 */
export function applyCalibrationOffset(
  rawLat: number,
  rawLng: number,
  calibration: CalibrationData | null
): { lat: number; lng: number; confidence: number } {
  if (!calibration) {
    return { lat: rawLat, lng: rawLng, confidence: 0 };
  }

  const age = Date.now() - calibration.timestamp;
  const decayFactor = Math.max(0, 1 - (age / 300000)); // 5 min full decay

  return {
    lat: rawLat + (calibration.latOffset * decayFactor),
    lng: rawLng + (calibration.lngOffset * decayFactor),
    confidence: decayFactor
  };
}
```

### 5.3 2D Fallback Detection and Switching

```typescript
// lib/ar/fallback-detector.ts

export interface ARCapabilities {
  webgl2: boolean;
  camera: boolean;
  deviceOrientation: boolean;
  geolocation: boolean;
  arReady: boolean;         // All 4 above = true
  fallbackReason: string | null;
}

export async function detectARCapabilities(): Promise<ARCapabilities> {
  const capabilities: ARCapabilities = {
    webgl2: false,
    camera: false,
    deviceOrientation: false,
    geolocation: false,
    arReady: false,
    fallbackReason: null
  };

  // Check WebGL2
  try {
    const canvas = document.createElement('canvas');
    capabilities.webgl2 = !!canvas.getContext('webgl2');
  } catch { /* no WebGL2 */ }

  // Check Camera
  try {
    const devices = await navigator.mediaDevices.enumerateDevices();
    capabilities.camera = devices.some(d => d.kind === 'videoinput');
  } catch { /* no camera */ }

  // Check Device Orientation
  capabilities.deviceOrientation = 'DeviceOrientationEvent' in window;

  // Check Geolocation
  capabilities.geolocation = 'geolocation' in navigator;

  // Determine AR readiness
  capabilities.arReady =
    capabilities.webgl2 &&
    capabilities.camera &&
    capabilities.deviceOrientation &&
    capabilities.geolocation;

  if (!capabilities.arReady) {
    if (!capabilities.webgl2) capabilities.fallbackReason = 'WebGL2 not supported';
    else if (!capabilities.camera) capabilities.fallbackReason = 'Camera not available';
    else if (!capabilities.deviceOrientation) capabilities.fallbackReason = 'Orientation sensor missing';
    else capabilities.fallbackReason = 'GPS not available';
  }

  return capabilities;
}

/**
 * Fallback modes when AR is not available:
 * 1. MAP_ONLY: Leaflet map with treasure markers + proximity vibration
 * 2. SPRITE_2D: 2D treasure images overlaid on camera (no 3D)
 * 3. DESKTOP: Full map interface with no camera/AR
 */
export type FallbackMode = 'AR_FULL' | 'MAP_ONLY' | 'SPRITE_2D' | 'DESKTOP';

export function determineFallbackMode(caps: ARCapabilities): FallbackMode {
  if (caps.arReady) return 'AR_FULL';
  if (caps.geolocation && caps.camera) return 'SPRITE_2D';
  if (caps.geolocation) return 'MAP_ONLY';
  return 'DESKTOP';
}
```

### 5.4 Performance Monitoring

```typescript
// lib/ar/performance-monitor.ts

export interface QualityLevel {
  name: 'high' | 'medium' | 'low';
  pixelRatio: number;         // renderer.setPixelRatio()
  maxTriangles: number;       // LOD triangle budget
  cameraResolution: string;   // '1280x720' | '640x480'
  maxVisibleModels: number;
  shadowsEnabled: boolean;
}

const QUALITY_LEVELS: Record<string, QualityLevel> = {
  high: {
    name: 'high',
    pixelRatio: Math.min(window.devicePixelRatio, 2),
    maxTriangles: 100000,
    cameraResolution: '1280x720',
    maxVisibleModels: 5,
    shadowsEnabled: true
  },
  medium: {
    name: 'medium',
    pixelRatio: 1.5,
    maxTriangles: 50000,
    cameraResolution: '640x480',
    maxVisibleModels: 3,
    shadowsEnabled: false
  },
  low: {
    name: 'low',
    pixelRatio: 1,
    maxTriangles: 20000,
    cameraResolution: '640x480',
    maxVisibleModels: 2,
    shadowsEnabled: false
  }
};

export class PerformanceMonitor {
  private fps = 60;
  private frameCount = 0;
  private lastTime = performance.now();
  private currentQuality: QualityLevel = QUALITY_LEVELS.high;
  private readonly LOW_FPS_THRESHOLD = 24;  // Below 24fps = downgrade
  private readonly HIGH_FPS_THRESHOLD = 50; // Above 50fps = can upgrade
  private consecutiveLowFrames = 0;

  tick(): void {
    this.frameCount++;
    const now = performance.now();
    const elapsed = now - this.lastTime;

    if (elapsed >= 1000) {
      this.fps = Math.round((this.frameCount * 1000) / elapsed);
      this.frameCount = 0;
      this.lastTime = now;

      // Auto-quality adjustment
      if (this.fps < this.LOW_FPS_THRESHOLD) {
        this.consecutiveLowFrames++;
        if (this.consecutiveLowFrames >= 3) {
          this.downgrade();
          this.consecutiveLowFrames = 0;
        }
      } else if (this.fps > this.HIGH_FPS_THRESHOLD) {
        this.consecutiveLowFrames = 0;
        // Only upgrade after sustained high FPS (checked less frequently)
      } else {
        this.consecutiveLowFrames = 0;
      }
    }
  }

  private downgrade(): void {
    if (this.currentQuality.name === 'high') {
      this.currentQuality = QUALITY_LEVELS.medium;
    } else if (this.currentQuality.name === 'medium') {
      this.currentQuality = QUALITY_LEVELS.low;
    }
  }

  getFPS(): number { return this.fps; }
  getQuality(): QualityLevel { return this.currentQuality; }
}
```

---

## 6. Indoor QR Calibration Architecture

### 6.1 State Machine

```
     ┌───────────┐
     │  GPS_ONLY │ ◄──── App Start / Floor changed / User dismisses
     └─────┬─────┘
           │ QR Code Detected
           ▼
     ┌───────────┐
     │ QR_SCANNED│ ◄──── New QR scanned from RE_SCAN_NEEDED
     └─────┬─────┘
           │ Offset Calculated
           ▼
     ┌───────────────┐
     │  CALIBRATED   │ ◄──── Drift corrected (< 3m)
     └─────┬─────────┘
           │ drift > 5m OR age > 3min
           ▼
     ┌─────────────────────┐
     │ GPS_DRIFT_DETECTED  │
     └─────┬───────────────┘
           │ confidence < 0.3
           ▼
     ┌─────────────────┐
     │ RE_SCAN_NEEDED  │ ──── "Scan nearby QR code to recalibrate"
     └─────────────────┘
```

(source: Step 2 Section 2.5)

### 6.2 QR Data Format

Each QR code encodes a compact JSON payload identifying its physical position:

```json
{
  "v": 1,
  "id": "qr-3f-hallway-01",
  "f": 3,
  "x": 37.5665,
  "y": 126.9780,
  "alt": 12.5,
  "lx": 45.2,
  "ly": 30.8,
  "ts": "2026-03-01"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `v` | int | Schema version |
| `id` | string | Unique marker ID |
| `f` | int | Floor number (-1=B1, 1=1F, ..., 5=5F) |
| `x` | float | Latitude (WGS84) |
| `y` | float | Longitude (WGS84) |
| `alt` | float | Altitude in meters (optional) |
| `lx` | float | Local X in meters from building reference |
| `ly` | float | Local Y in meters from building reference |
| `ts` | string | Marker placement date |

Total payload: ~120-150 bytes, well within QR Version 6 capacity (source: Step 2).

### 6.3 Offset Calculation and Application

```typescript
// lib/qr/calibration.ts

interface CalibrationData {
  latOffset: number;
  lngOffset: number;
  floor: number;
  localX: number;
  localY: number;
  timestamp: number;
  confidence: number;       // 0.0 - 1.0
  markerId: string;
}

const DECAY_DURATION_MS = 300000;    // 5 minutes to full decay
const DRIFT_THRESHOLD_M = 5;         // Trigger re-scan at 5m drift
const CONFIDENCE_RESCAN = 0.3;       // Below 0.3 = RE_SCAN_NEEDED

export function calibrateFromQR(
  qrData: QRPayload,
  currentGPS: { lat: number; lng: number }
): CalibrationData {
  return {
    latOffset: qrData.x - currentGPS.lat,
    lngOffset: qrData.y - currentGPS.lng,
    floor: qrData.f,
    localX: qrData.lx,
    localY: qrData.ly,
    timestamp: Date.now(),
    confidence: 1.0,
    markerId: qrData.id
  };
}

export function applyCalibratedPosition(
  rawGPS: { lat: number; lng: number },
  calibration: CalibrationData | null
): CalibratedPosition {
  if (!calibration) {
    return { lat: rawGPS.lat, lng: rawGPS.lng, floor: null, confidence: 0, source: 'GPS_ONLY' };
  }

  const age = Date.now() - calibration.timestamp;
  const decayFactor = Math.max(0, 1 - (age / DECAY_DURATION_MS));

  const source =
    decayFactor > CONFIDENCE_RESCAN ? 'QR_CALIBRATED' :
    decayFactor > 0 ? 'GPS_DRIFTED' :
    'GPS_ONLY';

  return {
    lat: rawGPS.lat + (calibration.latOffset * decayFactor),
    lng: rawGPS.lng + (calibration.lngOffset * decayFactor),
    floor: calibration.floor,
    confidence: decayFactor,
    source
  };
}
```

### 6.4 Camera Sharing Strategy

The QR scanner and AR camera cannot both control the video stream simultaneously. Use a time-multiplexed approach (source: Step 2 Section 2.4):

1. **Default state**: AR scene controls camera
2. **User taps "Scan QR"**: AR rendering pauses; qr-scanner takes over the same `<video>` element
3. **QR detected**: Parse JSON, calculate offset, update calibration state
4. **Resume AR**: qr-scanner stops, AR rendering resumes

Alternative: periodic background frame scanning using `QrScanner.scanImage()` every 2 seconds, avoiding camera conflict entirely.

---

## 7. Offline Architecture

### 7.1 Service Worker Caching Strategy (Serwist)

| Resource Type | Strategy | Cache Name | TTL | Size Estimate |
|---------------|----------|------------|-----|---------------|
| App shell (HTML, CSS, JS) | CacheFirst | `app-shell-v1` | Until version bump | ~2 MB |
| 3D models (.glb) | CacheFirst | `3d-models-v1` | Event duration | ~30-50 MB |
| Images, icons, fonts | CacheFirst | `static-assets-v1` | Event duration | ~5 MB |
| Treasure/mission data | StaleWhileRevalidate | `game-data-v1` | 5 min | ~500 KB |
| Leaderboard | NetworkFirst (3s timeout) | `dynamic-v1` | 30 sec | ~10 KB |
| API POST requests | NetworkOnly + Queue | N/A | N/A | N/A |

(source: Step 2 Section 7.1)

**iOS Safari constraints** (source: Step 2 Section 7.6):
- ~50 MB cache quota (vs Chrome's hundreds of MB)
- 7-day storage expiry if PWA not opened
- No Background Sync API
- Service Workers killed when app not in foreground

**Mitigation**: Pre-cache only essential models (~30 MB); VBS events typically run 3-5 days, well within 7-day expiry.

### 7.2 IndexedDB Schema for Offline Queue

```typescript
// lib/offline/indexed-db.ts

const DB_NAME = 'ar-treasure-hunt';
const DB_VERSION = 1;

interface OfflineAction {
  id?: number;                    // Auto-increment
  type: 'TREASURE_FOUND' | 'MISSION_COMPLETE' | 'PHOTO_UPLOAD';
  payload: Record<string, unknown>;
  timestamp: number;
  status: 'pending' | 'syncing' | 'synced' | 'failed';
  retryCount: number;
  clientId: string;               // crypto.randomUUID() for dedup
}

// Object stores:
// 1. 'actionQueue'  — keyPath: 'id', autoIncrement: true
//    Indexes: 'status', 'timestamp'
// 2. 'gameCache'    — keyPath: 'key'
//    Stores: treasure list, mission data, team info for offline access
// 3. 'photoQueue'   — keyPath: 'id', autoIncrement: true
//    Stores: photo blobs pending upload
```

### 7.3 Sync Protocol with Conflict Resolution

```
 ┌──────────┐                    ┌──────────────┐
 │  Client   │                    │   Server     │
 │  (PWA)    │                    │  (Supabase)  │
 └─────┬────┘                    └──────┬───────┘
       │  POST /api/play/sync            │
       │  { clientId, type, payload,     │
       │    clientTimestamp }             │
       │ ───────────────────────────────▶│
       │                                 │ 1. Check clientId exists
       │                                 │    (deduplication)
       │                                 │ 2. If duplicate → 200 (idempotent)
       │                                 │ 3. If TREASURE_FOUND:
       │                                 │    Check if found by other player
       │                                 │    earlier → 409 (conflict)
       │                                 │ 4. Else: Insert + return success
       │  ◀───────────────────────────── │
       │  200 OK / 409 Conflict          │
       │                                 │
```

**Conflict rules** (source: Step 2 Section 7.4):

| Event Type | Conflict Scenario | Resolution |
|------------|------------------|------------|
| TREASURE_FOUND | Two players find same treasure offline | First server_timestamp wins |
| MISSION_COMPLETE | Same mission completed twice | Idempotent (dedup by clientId) |
| SCORE_UPDATE | Offline score differs | Server score authoritative |
| PHOTO_UPLOAD | Duplicate upload | Dedup by clientId, keep first |

### 7.4 Pre-cache on Game Join

When a player joins a game, immediately begin downloading all 3D models to Service Worker cache:

```typescript
// lib/offline/precache.ts

export async function precacheGameAssets(gameId: string): Promise<void> {
  const treasures = await supabase
    .from('treasures')
    .select('model_url, model_fallback_image_url')
    .eq('game_id', gameId)
    .eq('is_active', true);

  if (!treasures.data) return;

  const modelUrls = treasures.data
    .map(t => t.model_url)
    .filter(Boolean);

  // Use Cache API directly to pre-populate
  const cache = await caches.open('3d-models-v1');
  const promises = modelUrls.map(async (url) => {
    const cached = await cache.match(url);
    if (!cached) {
      const response = await fetch(url);
      await cache.put(url, response);
    }
  });

  await Promise.allSettled(promises);
}
```

---

## 8. Real-time Architecture

### 8.1 Supabase Realtime Channel Design

```
 Channel Name                 Purpose                    Subscribers
 ─────────────────────────────────────────────────────────────────
 game:{gameId}                Game-wide events            All players in game
                              - treasure_found events     + Admin monitor
                              - score_updates             + TV leaderboard
                              - game_control (start/stop)
                              - announcements

 team:{teamId}                Team-specific events        Team members only
                              - member_joined
                              - hint_shared
                              - team_score_update

 admin:{gameId}               Admin-only events           Admin dashboard
                              - player_positions          (NOT sent by players
                              - safety_alerts              — aggregated server-side)
                              - game_stats_refresh
```

**Free tier budget** (source: Step 2 Section 6.1):
- 200 concurrent connections
- 100 messages/sec
- 100 channel joins/sec

**Per-player connection count**: 2 channels (game + team) = 2 connections. With 100 players = 200 connections (exactly at limit).

**Mitigation for >100 players**: Upgrade to Pro ($25/month) for the event month, which provides 500 concurrent connections.

### 8.2 Event Flow: Treasure Find to Leaderboard

```
 Player finds treasure
       │
       ▼
 POST /api/play/find-treasure
       │
       ▼
 Server: RPC find_treasure() validates + records
       │
       ├──▶ UPDATE game_sessions SET total_score = ...
       │
       ▼
 Supabase Realtime: postgres_changes on game_sessions
       │
       ├──▶ Channel "game:{gameId}" broadcasts score_update
       │         │
       │         ├──▶ All player UIs: update leaderboard sidebar
       │         ├──▶ TV leaderboard: animate score change
       │         └──▶ Admin monitor: update dashboard
       │
       └──▶ Channel "team:{teamId}" broadcasts team_score_update
                  │
                  └──▶ Team members: update team score display
```

### 8.3 Realtime Message Types

```typescript
// Types for Realtime payloads

interface ScoreUpdateEvent {
  type: 'score_update';
  player_id: string;
  display_name: string;
  department: string;
  team_id: string | null;
  total_score: number;
  treasures_found: number;
  treasure_name: string;     // Most recently found
}

interface GameControlEvent {
  type: 'game_start' | 'game_pause' | 'game_end' | 'announcement';
  message?: string;
  timestamp: number;
}

interface HintSharedEvent {
  type: 'hint_shared';
  treasure_id: string;
  hint_tier: 1 | 2 | 3;
  shared_by: string;
}
```

---

## 9. API Routes

### 9.1 Complete API Route Inventory

#### Auth Routes

| Method | Path | Auth | Request | Response | Description |
|--------|------|------|---------|----------|-------------|
| GET | `/api/auth/callback` | None | OAuth callback params | Redirect | Supabase auth callback |

#### Game Management (Admin)

| Method | Path | Auth | Request | Response | Description |
|--------|------|------|---------|----------|-------------|
| GET | `/api/games` | Admin | `?status=active\|all` | `Game[]` | List games |
| POST | `/api/games` | Admin | `CreateGameBody` | `Game` | Create game |
| GET | `/api/games/[gameId]` | Admin | - | `Game` (full detail) | Get game |
| PUT | `/api/games/[gameId]` | Admin | `UpdateGameBody` | `Game` | Update game |
| DELETE | `/api/games/[gameId]` | Admin | - | `{ success: true }` | Delete game |
| POST | `/api/games/[gameId]/join` | Player | `{ join_code, display_name, department }` | `{ session_id, team }` | Join game |
| GET | `/api/games/[gameId]/treasures` | Auth | - | `Treasure[]` | List treasures |
| POST | `/api/games/[gameId]/treasures` | Admin | `CreateTreasureBody` | `Treasure` | Create treasure |
| PUT | `/api/games/[gameId]/treasures/[id]` | Admin | `UpdateTreasureBody` | `Treasure` | Update treasure |
| DELETE | `/api/games/[gameId]/treasures/[id]` | Admin | - | `{ success: true }` | Delete treasure |
| GET | `/api/games/[gameId]/missions` | Auth | `?treasure_id=` | `Mission[]` | List missions |
| POST | `/api/games/[gameId]/missions` | Admin | `CreateMissionBody` | `Mission` | Create mission |
| GET | `/api/games/[gameId]/teams` | Auth | - | `Team[]` | List teams |
| POST | `/api/games/[gameId]/teams` | Admin | `CreateTeamBody` | `Team` | Create team |
| GET | `/api/games/[gameId]/geofences` | Auth | - | `Geofence[]` | List geofences |
| POST | `/api/games/[gameId]/geofences` | Admin | `CreateGeofenceBody` | `Geofence` | Create geofence |
| GET | `/api/games/[gameId]/qr-markers` | Auth | - | `QRMarker[]` | List QR markers |
| POST | `/api/games/[gameId]/qr-markers` | Admin | `CreateQRMarkerBody` | `QRMarker` | Create QR marker |
| GET | `/api/games/[gameId]/stats` | Admin | - | `GameStats` | Get game analytics |

#### Player Gameplay

| Method | Path | Auth | Request | Response | Description |
|--------|------|------|---------|----------|-------------|
| POST | `/api/play/find-treasure` | Player | `{ session_id, treasure_id, lat, lng, client_id? }` | `FindResult` | Record treasure discovery |
| POST | `/api/play/complete-mission` | Player | `{ session_id, mission_id, answer_data, time_taken_s?, client_id? }` | `MissionResult` | Submit mission answer |
| POST | `/api/play/sync` | Player | `{ actions: OfflineAction[] }` | `SyncResult[]` | Batch sync offline actions |

#### Leaderboard

| Method | Path | Auth | Request | Response | Description |
|--------|------|------|---------|----------|-------------|
| GET | `/api/leaderboard/[gameId]` | None (public) | `?mode=team\|individual` | `LeaderboardEntry[]` | Get leaderboard (TV-safe) |

#### Quiz Bank

| Method | Path | Auth | Request | Response | Description |
|--------|------|------|---------|----------|-------------|
| GET | `/api/quiz-bank` | Admin | `?category=&difficulty=&department=` | `QuizQuestion[]` | Search questions |
| POST | `/api/quiz-bank` | Admin | `CreateQuizBody` | `QuizQuestion` | Create question |
| PUT | `/api/quiz-bank/[id]` | Admin | `UpdateQuizBody` | `QuizQuestion` | Update question |

#### Upload

| Method | Path | Auth | Request | Response | Description |
|--------|------|------|---------|----------|-------------|
| POST | `/api/upload/photo` | Player | `FormData { file, session_id, treasure_id }` | `{ url: string }` | Upload mission photo |

### 9.2 Request/Response Schema Examples

```typescript
// POST /api/play/find-treasure
interface FindTreasureRequest {
  session_id: string;
  treasure_id: string;
  lat: number;
  lng: number;
  client_id?: string;        // For offline dedup
}

interface FindTreasureResponse {
  status: 'success' | 'too_far' | 'already_found' | 'duplicate' | 'error';
  points_earned?: number;
  distance?: number;
  treasure_name?: string;
  message?: string;
}

// POST /api/play/complete-mission
interface CompleteMissionRequest {
  session_id: string;
  mission_id: string;
  answer_data: {
    answer?: string;           // Quiz answer
    photo_url?: string;        // Photo mission
    watch_percent?: number;    // Video mission
    accuracy?: number;         // Recitation score (0-1)
    score?: number;            // Mini-game score
  };
  time_taken_seconds?: number;
  client_id?: string;
}

interface CompleteMissionResponse {
  status: 'success' | 'already_completed' | 'duplicate' | 'error';
  is_correct?: boolean;
  points_earned?: number;
  time_bonus?: number;
  message?: string;
}

// POST /api/games/[gameId]/join
interface JoinGameRequest {
  join_code: string;
  display_name: string;
  department: '유치부' | '아동부' | '중고등부' | '청년부' | '장년부';
  team_code?: string;
}

interface JoinGameResponse {
  session_id: string;
  game: { id: string; name: string; play_mode: string };
  team?: { id: string; name: string; color: string };
  treasures: TreasureSummary[];
  geofences: Geofence[];
}
```

---

## 10. Age-Group Adaptation Architecture

### 10.1 CSS Custom Properties per Department

The adaptation system uses CSS custom properties on the root `<html>` element, toggled by the `data-department` attribute. This drives all visual changes without JavaScript re-renders (source: Step 3 Section 1.3).

```typescript
// lib/utils/age-group-config.ts

export const DEPARTMENT_THEMES = {
  '유치부': {
    key: 'preschool',
    '--btn-min-size': '80px',
    '--btn-spacing': '24px',
    '--font-size-body': '28px',
    '--font-size-heading': '36px',
    '--font-family': "'Jua', 'Apple SD Gothic Neo', sans-serif",
    '--color-primary': '#FF4444',
    '--color-secondary': '#FFD700',
    '--color-accent': '#4488FF',
    '--color-background': '#FFFDE7',
    '--spacing-gap': '24px',
    '--border-radius': '20px',
    '--icon-size': '64px',
    '--animation-duration': '0.5s',
    '--layout-columns': '1',
    '--contrast-mode': 'aa',
    darkMode: false,
    audioNarration: true,
    timerEnabled: false,
    maxItemsPerScreen: 3
  },
  '아동부': {
    key: 'children',
    '--btn-min-size': '60px',
    '--btn-spacing': '16px',
    '--font-size-body': '22px',
    '--font-size-heading': '28px',
    '--font-family': "'Noto Sans KR', 'Pretendard', sans-serif",
    '--color-primary': '#FF6B6B',
    '--color-secondary': '#4ECDC4',
    '--color-accent': '#A855F7',
    '--color-background': '#FFFFFF',
    '--spacing-gap': '16px',
    '--border-radius': '12px',
    '--icon-size': '48px',
    '--animation-duration': '0.4s',
    '--layout-columns': '2',
    '--contrast-mode': 'aa',
    darkMode: false,
    audioNarration: false,
    timerEnabled: true,
    maxItemsPerScreen: 6
  },
  '중고등부': {
    key: 'youth',
    '--btn-min-size': '44px',
    '--btn-spacing': '8px',
    '--font-size-body': '16px',
    '--font-size-heading': '20px',
    '--font-family': "'Pretendard', 'Inter', sans-serif",
    '--color-primary': '#00D2FF',
    '--color-secondary': '#7B2FFE',
    '--color-accent': '#FF6B9D',
    '--color-background': '#1A1A2E',
    '--spacing-gap': '8px',
    '--border-radius': '8px',
    '--icon-size': '24px',
    '--animation-duration': '0.2s',
    '--layout-columns': '3',
    '--contrast-mode': 'aa',
    darkMode: true,
    audioNarration: false,
    timerEnabled: true,
    maxItemsPerScreen: 12
  },
  '청년부': {
    key: 'young_adult',
    '--btn-min-size': '44px',
    '--btn-spacing': '8px',
    '--font-size-body': '16px',
    '--font-size-heading': '24px',
    '--font-family': "'Pretendard Variable', 'Inter Variable', sans-serif",
    '--color-primary': '#3B82F6',
    '--color-secondary': '#8B5CF6',
    '--color-accent': '#10B981',
    '--color-background': '#F8FAFC',
    '--spacing-gap': '8px',
    '--border-radius': '8px',
    '--icon-size': '20px',
    '--animation-duration': '0.3s',
    '--layout-columns': '3',
    '--contrast-mode': 'aa',
    darkMode: false,
    audioNarration: false,
    timerEnabled: true,
    maxItemsPerScreen: 12
  },
  '장년부': {
    key: 'adult',
    '--btn-min-size': '52px',
    '--btn-spacing': '16px',
    '--font-size-body': '18px',
    '--font-size-heading': '24px',
    '--font-family': "'Noto Sans KR', 'Malgun Gothic', sans-serif",
    '--color-primary': '#2563EB',
    '--color-secondary': '#16A34A',
    '--color-accent': '#DC2626',
    '--color-background': '#FFFFFF',
    '--spacing-gap': '16px',
    '--border-radius': '8px',
    '--icon-size': '48px',
    '--animation-duration': '0.3s',
    '--layout-columns': '1',
    '--contrast-mode': 'aaa',
    darkMode: false,
    audioNarration: false,
    timerEnabled: false,
    maxItemsPerScreen: 4
  }
} as const;
```

### 10.2 Content Filtering by target_departments[]

Every treasure, mission, and quiz has a `target_departments` array. An empty array means "all departments". The filtering logic:

```typescript
// lib/utils/department-filter.ts

export function filterByDepartment<T extends { target_departments: string[] }>(
  items: T[],
  playerDepartment: string
): T[] {
  return items.filter(item =>
    item.target_departments.length === 0 ||
    item.target_departments.includes(playerDepartment)
  );
}
```

### 10.3 Difficulty Selection for Missions

Missions are pre-tagged with difficulty. The system automatically selects age-appropriate difficulty:

| Department | Default Difficulty | Quiz Options | Timer |
|------------|-------------------|--------------|-------|
| 유치부 | easy | 2 (OX only) | None |
| 아동부 | easy-medium | 3 (MC) | 60s (optional) |
| 중고등부 | medium-hard | 4 (MC) | 30s |
| 청년부 | medium-hard | 4 (MC) | 30s |
| 장년부 | easy-medium | 3-4 (MC) | None |

(source: Step 3 Section 3.1)

### 10.4 Tutorial Flow Routing

Each department gets a completely different onboarding experience (source: Step 3 Section 6):

| Department | Tutorial Type | Screens | Skip | Duration |
|------------|--------------|---------|------|----------|
| 유치부 | Animated character guide ("천사 루미") | 3 | Hidden (long-press) | Auto-advance 10s |
| 아동부 | Interactive "Try It Yourself" | 5 | Small "건너뛰기" button | User-paced |
| 중고등부 | Quick translucent overlay tips | 2-3 | Prominent "알겠어요" | <15s |
| 청년부 | Contextual tooltips on first use | 0 (inline) | N/A | Invisible |
| 장년부 | Step-by-step numbered text guide | 5-6 | None | User-paced |

---

## 11. Mermaid Diagrams

### 11.1 System Overview — All Components and Connections

```mermaid
graph TB
    subgraph Client["Client Layer"]
        PWA["Player PWA<br/>(Next.js + React)"]
        ADMIN["Admin Dashboard<br/>(Next.js SSR)"]
        TV["TV Leaderboard<br/>(Read-only)"]
    end

    subgraph AR_Engine["AR Engine (Client-side)"]
        LOCAR["LocAR.js<br/>(GPS → 3D coords)"]
        THREEJS["Three.js<br/>(WebGL2 renderer)"]
        GLTF["GLTFLoader<br/>(3D model loading)"]
        CAMERA["getUserMedia<br/>(Camera feed)"]
        ORIENT["DeviceOrientation<br/>(Compass heading)"]
        GPS["Geolocation API<br/>(watchPosition)"]
    end

    subgraph GPS_Pipeline["GPS Pipeline (Client-side)"]
        RAW["Raw GPS"]
        ACC_FILTER["Accuracy Filter<br/>(&gt;20m discard)"]
        SPEED["Speed Outlier<br/>Rejection"]
        EMA["EMA Smoothing<br/>(k=0.3)"]
        QR_CAL["QR Calibration<br/>Offset"]
    end

    subgraph Offline["Offline Layer (Client-side)"]
        SW["Serwist<br/>Service Worker"]
        IDB["IndexedDB<br/>Action Queue"]
        CACHE["Cache Storage<br/>3D Models + App Shell"]
    end

    subgraph Server["Server Layer"]
        API["Next.js API Routes<br/>(Vercel Edge)"]
    end

    subgraph Supabase["Supabase"]
        PG["PostgreSQL<br/>(Game data)"]
        RT["Realtime<br/>(WebSocket)"]
        AUTH["Auth<br/>(Email + Anonymous)"]
        STORE["Storage<br/>(Photos only)"]
    end

    subgraph External["External Services"]
        CDN["Vercel CDN<br/>(3D Models, Static)"]
        LEAFLET["Leaflet.js<br/>(Admin maps)"]
    end

    %% Client connections
    PWA --> AR_Engine
    PWA --> GPS_Pipeline
    PWA --> Offline
    ADMIN --> LEAFLET
    ADMIN --> API
    TV --> RT

    %% AR Engine flow
    GPS --> RAW
    RAW --> ACC_FILTER --> SPEED --> EMA --> QR_CAL
    QR_CAL --> LOCAR
    CAMERA --> LOCAR
    ORIENT --> LOCAR
    LOCAR --> THREEJS
    GLTF --> THREEJS

    %% Offline flow
    PWA --> SW
    SW --> CACHE
    SW --> CDN
    PWA --> IDB

    %% Server connections
    PWA --> API
    API --> PG
    API --> AUTH
    API --> STORE
    RT --> PWA
    RT --> PG

    %% Styling
    style Client fill:#E3F2FD,stroke:#1976D2
    style AR_Engine fill:#FFF3E0,stroke:#F57C00
    style GPS_Pipeline fill:#E8F5E9,stroke:#388E3C
    style Offline fill:#F3E5F5,stroke:#7B1FA2
    style Server fill:#FBE9E7,stroke:#D84315
    style Supabase fill:#E0F7FA,stroke:#0097A7
    style External fill:#F5F5F5,stroke:#616161
```

### 11.2 AR Treasure Find Data Flow

```mermaid
sequenceDiagram
    participant P as Player
    participant AR as AR Scene
    participant GPS as GPS Pipeline
    participant QR as QR Calibrator
    participant GF as Geofence Checker
    participant API as API Server
    participant DB as Supabase DB
    participant RT as Realtime
    participant LB as Leaderboard

    P->>AR: Opens AR Camera View
    AR->>GPS: Start watchPosition()
    AR->>AR: Request DeviceOrientation permission (iOS)

    loop Every ~1 second
        GPS->>GPS: Raw GPS → Accuracy Filter → Speed Reject → EMA
        GPS->>QR: Apply calibration offset (if indoor)
        QR-->>GPS: Calibrated position
        GPS->>GF: Check geofence (point-in-polygon)
        GF-->>AR: SAFE / WARNING / OUTSIDE
        GPS->>AR: Update player world position
        AR->>AR: Calculate distance to each treasure
        AR->>AR: Show/hide 3D models by distance
    end

    P->>AR: Walks within detection radius (15m)
    AR->>P: Distance bar turns red "뜨거워요!"
    P->>AR: Taps "보물 발견!" button
    AR->>API: POST /api/play/find-treasure
    API->>DB: RPC find_treasure(session, treasure, lat, lng)
    DB-->>API: { status: success, points: 100 }
    API-->>AR: 200 OK { points_earned: 100 }
    AR->>P: "+100 포인트!" celebration animation
    DB->>RT: postgres_changes on game_sessions
    RT->>LB: Broadcast score_update event
    LB->>LB: Animate score change
    AR->>P: Show mission for this treasure
    P->>AR: Completes mission (e.g., quiz answer)
    AR->>API: POST /api/play/complete-mission
    API->>DB: RPC complete_mission(session, mission, answer)
    DB-->>API: { is_correct: true, points: 150 }
    API-->>AR: 200 OK { points_earned: 150, time_bonus: 25 }
    AR->>P: "정답! +150 포인트!" + badge check
```

### 11.3 Offline Sync Flow

```mermaid
flowchart TD
    A[Player Action<br/>e.g., Find Treasure] --> B{Online?}

    B -->|Yes| C[POST to API Server]
    C --> D{Server Response}
    D -->|200 OK| E["Update UI<br/>✓ Synced"]
    D -->|409 Conflict| F["Show conflict message<br/>Server data wins"]
    D -->|5xx Error| G[Queue to IndexedDB<br/>status: pending]

    B -->|No| G

    G --> H["Show UI with<br/>'syncing...' indicator"]

    H --> I{Connection Restored?}

    I -->|online event| J[Sync Engine Triggered]
    I -->|visibilitychange<br/>to visible| J
    I -->|User action<br/>while online| J

    J --> K[Read all pending<br/>actions from IndexedDB]
    K --> L[Process each action<br/>sequentially]

    L --> M{Server Response}
    M -->|200 OK| N[Mark action 'synced'<br/>in IndexedDB]
    M -->|409 Conflict| O[Apply server version<br/>Mark 'synced']
    M -->|Duplicate clientId| P[Already synced<br/>Mark 'synced']
    M -->|Network Error| Q[Increment retryCount<br/>Try next action]

    N --> R{More actions?}
    O --> R
    P --> R
    Q --> R

    R -->|Yes| L
    R -->|No| S["Notify UI<br/>postMessage SYNC_COMPLETE"]
    S --> T["Update 'syncing...'<br/>→ ✓ checkmark"]

    style G fill:#FFF3E0,stroke:#F57C00
    style J fill:#E8F5E9,stroke:#388E3C
    style O fill:#FFEBEE,stroke:#C62828
```

### 11.4 Indoor QR Calibration State Machine

```mermaid
stateDiagram-v2
    [*] --> GPS_ONLY: App Start

    GPS_ONLY --> QR_SCANNED: QR Code Detected
    QR_SCANNED --> CALIBRATED: Offset Calculated

    CALIBRATED --> GPS_DRIFT_DETECTED: drift > 5m OR age > 3min
    GPS_DRIFT_DETECTED --> CALIBRATED: drift corrected (< 3m)
    GPS_DRIFT_DETECTED --> RE_SCAN_NEEDED: confidence < 0.3

    RE_SCAN_NEEDED --> QR_SCANNED: New QR Scanned
    RE_SCAN_NEEDED --> GPS_ONLY: User dismisses / goes outdoor

    CALIBRATED --> GPS_ONLY: Floor changed (elevator/stairs)

    state GPS_ONLY {
        note right of GPS_ONLY
            Source: Raw GPS only
            Indoor accuracy: 15-50m+
            AR placement: approximate
        end note
    }

    state CALIBRATED {
        note right of CALIBRATED
            Source: GPS + QR offset
            Accuracy: 1-3m
            Confidence decays over 5min
        end note
    }
```

---

## 12. Security & Privacy Architecture

### 12.1 Korean Privacy Law Compliance

Per PIPA and LIA requirements (source: Step 2 Section 5):

| Requirement | Implementation |
|-------------|---------------|
| **Parental consent for under-14** | Admin registers players; physical consent form signed during VBS registration |
| **GPS data privacy** | Client-side only processing. Raw GPS never sent to server. Only `treasure_id + timestamp` recorded. |
| **Photo EXIF stripping** | Client-side EXIF removal before upload (removes GPS metadata from photos) |
| **Data retention** | Auto-purge player data 7 days after event end via scheduled Supabase Edge Function |
| **Consent records** | Stored in `profiles.parental_consent` + `parental_consent_at` |
| **Location tracking default** | GPS tracking starts only when player explicitly joins game and opens AR view |

### 12.2 Authentication Flow

```
 Admin Flow:
   Email/Password → Supabase Auth → JWT → role check in middleware

 Player Flow:
   1. Enter join_code + display_name + department
   2. Server creates anonymous auth user + profile
   3. Returns session token
   4. No email/password required for players (reduce friction for children)
```

### 12.3 Input Validation

All API routes validate:
- UUID format for IDs
- Enum values for department, play_mode, mission_type, etc.
- Numeric bounds for latitude (-90 to 90), longitude (-180 to 180)
- String length limits
- File size limits for photo upload (max 5 MB)
- Rate limiting: max 10 find-treasure calls per minute per session

---

## 13. Performance Budget

| Metric | Target | Minimum | Source |
|--------|--------|---------|--------|
| AR frame rate | 60 fps | 30 fps | Step 1 |
| Initial page load | < 3s | < 5s | Step 1 |
| Model load time | < 1s | < 2s | Step 1 (cached) |
| GPS update frequency | 1 Hz | 0.5 Hz | Step 2 |
| Battery drain | < 15%/hour | < 25%/hour | Step 1 |
| Memory usage | < 150 MB | < 256 MB | Step 1 |
| Total cached assets | < 40 MB | < 50 MB | iOS Safari limit |
| Lighthouse PWA score | > 90 | > 80 | Best practice |
| Single model file size | < 5 MB | < 8 MB | Step 1 |
| Total scene polygons | < 100,000 | < 150,000 | Step 1 |

### 13.1 Optimization Strategies

1. **Lazy-load 3D models**: Only load when user is within 50m of treasure (source: Step 1)
2. **LOD system**: High detail at <15m, medium at 15-50m, low at 50-200m
3. **Texture compression**: KTX2 format, max 1024x1024px
4. **Camera resolution**: 720p instead of 1080p to reduce GPU load
5. **Object pooling**: Reuse Three.js objects instead of create/destroy
6. **Frustum culling**: Three.js built-in, only render visible objects
7. **Pause when backgrounded**: Stop camera, GPS, and rendering via Page Visibility API
8. **Image optimization**: Next.js Image component for all non-AR images
9. **Code splitting**: Dynamic imports for admin dashboard, AR engine, mini-games
10. **Font subsetting**: Subset Korean fonts to game-used characters only

---

## 14. Deployment Architecture

### 14.1 Vercel Deployment

```
 Repository (GitHub)
       │
       ▼ Push to main
 Vercel CI/CD
       │
       ├── Build (Next.js)
       ├── Static export for /tv routes
       ├── Edge Functions for API routes
       └── Deploy to Vercel CDN
              │
              ├── ap-northeast-2 (Seoul region)
              └── Global CDN edge cache
```

### 14.2 Environment Variables

```
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...        # Server-side only
NEXT_PUBLIC_APP_URL=https://treasure-hunt.vercel.app
```

### 14.3 PWA Manifest

```typescript
// app/manifest.ts
import type { MetadataRoute } from 'next';

export default function manifest(): MetadataRoute.Manifest {
  return {
    name: 'AR Bible Treasure Hunt',
    short_name: '보물찾기',
    description: 'AR 성경 보물찾기 게임',
    start_url: '/play',
    display: 'browser',               // NOT standalone (iOS camera bug)
    orientation: 'portrait',
    theme_color: '#3B82F6',
    background_color: '#FFFFFF',
    icons: [
      { src: '/icons/icon-192.png', sizes: '192x192', type: 'image/png' },
      { src: '/icons/icon-512.png', sizes: '512x512', type: 'image/png' },
      { src: '/icons/icon-maskable-512.png', sizes: '512x512', type: 'image/png', purpose: 'maskable' }
    ]
  };
}
```

### 14.4 Supabase Keepalive (Free Tier)

To prevent 7-day inactivity pause (source: Step 2 Section 6.2):

```yaml
# .github/workflows/supabase-keepalive.yml
name: Supabase Keepalive
on:
  schedule:
    - cron: '0 0 */5 * *'  # Every 5 days
jobs:
  ping:
    runs-on: ubuntu-latest
    steps:
      - name: Ping Supabase
        run: |
          curl -s "${{ secrets.SUPABASE_URL }}/rest/v1/" \
            -H "apikey: ${{ secrets.SUPABASE_ANON_KEY }}" \
            -H "Authorization: Bearer ${{ secrets.SUPABASE_ANON_KEY }}"
```

---

## Appendix A: Supabase Free Tier Capacity Analysis

For a church event with 50-200 players (source: Step 2 Section 6.3):

| Resource | Estimated Usage | Free Tier Limit | Status |
|----------|----------------|-----------------|--------|
| Concurrent connections | 100-200 | 200 | Tight at 200 |
| Messages/sec | 2-5 avg, 30 peak | 100/sec | OK |
| Database size | ~50-80 MB | 500 MB | OK |
| File storage (photos) | ~200 MB | 1 GB | OK |
| Storage egress | N/A (models on CDN) | 5 GB/month | OK |
| Auth users | 200 | 50,000 | OK |
| Edge Functions | ~30K/event | 500K/month | OK |

**Recommendation**: Upgrade to Pro ($25/month) for the event month if expecting >150 concurrent players.

---

## Appendix B: QR Marker Placement Guide

For a church building with B1-5F (source: Step 2 Section 2.6):

| Floor | Markers | Placement Strategy |
|-------|---------|-------------------|
| B1 | 4-6 | Every stairwell exit, elevator lobby, fellowship hall entrance |
| 1F | 6-8 | Main entrance (x2), lobby corners, hallway intersections, education wing, chapel |
| 2F | 4-6 | Stairwell exits, classroom corridor junctions, multipurpose room |
| 3F | 4-6 | Same pattern as 2F |
| 4F | 3-4 | Stairwell exits, main corridor |
| 5F | 3-4 | Stairwell exits, rooftop access area |
| **Total** | **24-34** | ~5 markers per floor average |

QR code physical spec: 10cm x 10cm minimum, QR Version 6, laminated, mounted at 1.2-1.4m height (child eye level).
