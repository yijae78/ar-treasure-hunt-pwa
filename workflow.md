# AR Treasure Hunt PWA

A Progressive Web App for church events — participants use their phone cameras to discover AR treasures (3D objects) at GPS locations and indoor QR-calibrated zones, complete Bible missions, and compete on a real-time leaderboard. Supports age-group adaptation (유치부, 아동부, 중고등부, 청년부, 장년부) with team or individual play modes.

## Overview

- **Input**: Admin-configured treasures (GPS/QR positions), missions (quiz, photo, video, recitation, mini-game), team/individual mode, age-group settings
- **Output**: Deployable PWA (Next.js + Supabase + Vercel) with Admin Dashboard, AR Player App, and TV Leaderboard Display
- **Frequency**: on-demand
- **Autopilot**: disabled
- **pACS**: enabled

---

## Inherited DNA (Parent Genome)

> This workflow inherits the complete genome of AgenticWorkflow.
> Purpose varies by domain; the genome is identical. See `soul.md §0`.

**Constitutional Principles** (adapted to this workflow's domain):

1. **Quality Absolutism** — Every AR interaction, GPS positioning, 3D rendering, indoor QR calibration, mission flow, and real-time sync must work flawlessly across iOS Safari and Android Chrome for users aged 4–65+ in a live church event. A single broken AR view or lost mission progress during the event is unacceptable. Quality = reliability under real-world conditions on real devices.
2. **Single-File SOT** — `.claude/state.yaml` holds all workflow state. Only the Orchestrator writes to it. Sub-agents produce output files and report back.
3. **Code Change Protocol** — All code changes follow Intent → Impact → Design. Coding Anchor Points (CAP-1: think before code, CAP-2: simplicity first, CAP-3: goal-driven execution, CAP-4: surgical changes) are internalized. AR code changes must consider impact on: Three.js render pipeline, GPS/QR positioning, Supabase schema, real-time subscriptions, PWA service worker, and offline queue.

**Inherited Patterns**:

| DNA Component | Inherited Form |
|--------------|---------------|
| 3-Phase Structure | Research → Planning → Implementation |
| SOT Pattern | `.claude/state.yaml` — single writer (Orchestrator) |
| 4-Layer QA | L0 Anti-Skip → L1 Verification → L1.5 pACS → L2 Adversarial Review |
| P1 Hallucination Prevention | Deterministic validation scripts (`validate_*.py`) |
| P2 Expert Delegation | Specialized sub-agents: @ar-researcher, @system-architect, @fullstack-dev, @qa-engineer |
| Safety Hooks | `block_destructive_commands.py` — dangerous command blocking |
| Adversarial Review | `@reviewer` — code/architecture review at critical gates |
| Decision Log | `autopilot-logs/` — transparent decision tracking |
| Context Preservation | Snapshot + Knowledge Archive + RLM restoration |

**Domain-Specific Gene Expression**:
- **CCP (Code Change Protocol)** — **Strongly expressed**. This is a full-stack AR project; every code change must consider impact on Three.js rendering, GPS/sensor pipeline, Supabase schema, API routes, real-time subscriptions, PWA service worker, offline queue, and cross-browser compatibility (iOS Safari + Android Chrome).
- **P2 (Expert Delegation)** — **Strongly expressed**. AR technology research, architecture, implementation, and QA require domain-specialized agents. AR rendering and GPS/positioning are distinct expertise areas.
- **P1 (Data Sanitization)** — **Strongly expressed**. GPS coordinates, QR marker data, 3D model assets, and mission content all require validation. Noisy GPS data must be filtered before AR placement. Mission content must be age-appropriate.
- **Safety Hooks** — **Strongly expressed**. Prevents accidental deletion of Supabase config, environment variables, 3D model assets, or critical AR/game logic during iterative development. Geofencing safety for child users.

---

## Research

### 1. Web AR Framework & iOS Compatibility Validation
- **Agent**: `@ar-researcher`
- **Verification**:
  - [ ] At least 4 web AR frameworks evaluated with iOS Safari + Android Chrome compatibility matrix: LocAR.js, 8th Wall, AR.js, Mind AR, Three.js + WebGL
  - [ ] iOS Safari WebXR limitation documented with specific workaround for each framework
  - [ ] LocAR.js (or chosen framework) tested with code snippet for location-based AR on iOS Safari 15+ and Android Chrome
  - [ ] 3D model format compatibility documented: glTF/GLB support on iOS Safari WebGL, model size limits, animation support
  - [ ] Device sensor access documented: GPS, accelerometer, magnetometer, camera — permission flow for iOS Safari PWA vs Android Chrome PWA
  - [ ] Performance benchmarks: target frame rate (30fps+), max polygon count for mobile, battery impact assessment
  - [ ] Minimum device requirements defined: iOS version, Android version, GPU capabilities
  - [ ] Output formatted as structured research report ready for Step 5 architecture design (source: this step feeds Step 5)
- **Task**: Validate web-based AR frameworks that work on BOTH iOS Safari AND Android Chrome for a location-based AR treasure hunt PWA. Focus on: (1) LocAR.js for GPS-based AR positioning, (2) Three.js for 3D object rendering with WebGL, (3) iOS Safari limitations and workarounds (no native WebXR support), (4) Camera + sensor permission flows on both platforms, (5) 3D model format support (glTF/GLB), (6) Performance on mid-range mobile devices. Research 8th Wall as a premium alternative. Document cost implications.
- **Output**: `research/ar-framework-validation.md`
- **Review**: `@fact-checker`
- **Translation**: none

### 2. Location Technology & Safety Systems Research
- **Agent**: `@ar-researcher`
- **Verification**:
  - [ ] GPS accuracy documented for outdoor (3-5m) and indoor (5-15m) scenarios with specific mitigation strategies
  - [ ] QR marker indoor calibration workflow documented: QR scan → position correction → AR overlay alignment
  - [ ] Geofencing implementation approach documented with Web Geolocation API watchPosition + polygon boundary detection
  - [ ] Safety warning system designed: movement detection → screen overlay → "watch your surroundings" alert
  - [ ] Korean privacy law (개인정보보호법) requirements for under-14 GPS tracking documented with parental consent flow
  - [ ] Supabase free tier constraints documented: concurrent connections, Realtime limits, storage for 3D models
  - [ ] Offline-first architecture pattern documented: Service Worker + IndexedDB queue + Background Sync for GPS/mission data
  - [ ] Output formatted for Step 5 architecture design (source: this step feeds Step 5)
- **Task**: Research location technologies for indoor+outdoor AR treasure hunt: (1) GPS accuracy and filtering techniques for outdoor positioning, (2) QR code marker-based indoor position calibration — how to correct GPS drift indoors using QR markers placed on walls, (3) Geofencing — defining safe play boundaries using polygon coordinates, (4) Safety warning system for AR users walking while looking at phone, (5) Korean 개인정보보호법 compliance for children's location data, (6) Supabase free tier limits for concurrent AR sessions, (7) Offline support when GPS/network is intermittent indoors.
- **Output**: `research/location-safety-research.md`
- **Review**: `@fact-checker`
- **Translation**: none

### 3. Age-Group UX & Gamification Research
- **Agent**: `@ar-researcher`
- **Verification**:
  - [ ] 5 age groups (유치부 4-6, 아동부 7-12, 중고등부 13-18, 청년부 19-30, 장년부 31+) each have specific UI guidelines: button size, font size, color contrast, interaction complexity
  - [ ] At least 5 gamification patterns evaluated for church context: badges, collections, streaks, hints, leaderboards
  - [ ] 5 mission types designed with age-appropriate variations: quiz (객관식/OX/단답), photo capture, video viewing, Bible recitation, mini-game
  - [ ] Hint system designed: distance-based ("뜨거워요/차가워요"), directional arrow, text clue — with age-appropriate presentation
  - [ ] Badge/achievement system designed with at least 10 badge types and collection album UI concept
  - [ ] Sound effect + haptic feedback strategy documented: which events trigger sounds/vibrations
  - [ ] Tutorial/onboarding flow designed for each age group: 유치부 (picture-based), 장년부 (step-by-step text)
  - [ ] At least 3 competitor apps analyzed: Pokemon Go (AR), Geocaching (GPS), church-specific apps
  - [ ] Bible quiz bank structure defined: categories (Old Testament, New Testament, Psalms, etc.), difficulty levels, question format
  - [ ] Seasonal/event template reuse pattern documented: Easter, Christmas, VBS templates
  - [ ] Output formatted for Step 6 PRD and Step 7 UI/UX design (source: this step feeds Steps 6, 7)
- **Task**: Research UX design and gamification for a church AR treasure hunt targeting 5 age groups. Cover: (1) Age-specific UI guidelines (button sizes, fonts, colors, interaction patterns), (2) Gamification mechanics — badges, collections, hints, leaderboards, sound/haptic feedback, (3) 5 mission types with age-appropriate difficulty: multiple-choice quiz, photo missions, video viewing missions, Bible recitation, mini-games, (4) Tutorial/onboarding for each age group, (5) Competitor analysis (Pokemon Go AR, Geocaching GPS, church apps), (6) Bible quiz bank structure with categories and difficulty levels, (7) Seasonal event templates for reuse (Easter, Christmas, VBS).
- **Output**: `research/ux-gamification-research.md`
- **Review**: `@fact-checker`
- **Translation**: none

### 4. (human) Review Research Findings
- **Action**: Review 3 research reports. Approve, request revisions, or provide additional requirements.
- **Command**: `/review-research`
- **Autopilot Default**: Auto-approve if all 3 reports pass @fact-checker review and contain no critical gaps.

---

## Planning

### 5. System Architecture Design
- **Pre-processing**: Extract key technical constraints from Steps 1-2 (iOS limitations, GPS accuracy ranges, QR calibration method, offline patterns, Supabase limits) into a constraints summary for the architect.
- **Agent**: `@system-architect`
- **Verification**:
  - [ ] Database schema includes all required tables: games, teams, players, treasures, missions, mission_types, badges, achievements, quiz_bank, game_sessions, treasure_finds, mission_completions, geofences — with complete column definitions and relationships
  - [ ] RLS (Row Level Security) policies defined for all tables: admin CRUD, player read + own-data write, public leaderboard read
  - [ ] Supabase Realtime subscription plan: which tables/channels, expected concurrent connections, fan-out strategy
  - [ ] AR rendering pipeline architecture: GPS → position filter → Three.js scene → 3D model loader → camera overlay — with iOS Safari compatibility notes (source: Step 1)
  - [ ] Indoor QR calibration flow: QR scan → decode position data → offset GPS → AR re-anchor — with state machine diagram (source: Step 2)
  - [ ] Geofencing system: admin boundary definition → player position monitoring → alert/restrict flow (source: Step 2)
  - [ ] Offline architecture: Service Worker strategy → IndexedDB schema → sync queue → conflict resolution (source: Step 2)
  - [ ] API route design: all endpoints with request/response schemas, auth requirements
  - [ ] 3D model asset pipeline: format (glTF/GLB), CDN hosting, lazy loading, LOD (Level of Detail) for performance
  - [ ] Age-group adaptation architecture: how UI/content/difficulty switches based on selected department (source: Step 3)
  - [ ] At least 2 Mermaid diagrams: system overview, data flow
  - [ ] Output formatted for Step 9 scaffolding (source: this step feeds Steps 9-14)
- **Task**: Design the complete system architecture for an AR treasure hunt PWA. The system has 3 main views: (1) Admin Dashboard — game management, map-based treasure placement, mission builder, analytics dashboard, (2) AR Player App — GPS navigation, camera AR view with 3D treasures, indoor QR calibration, missions, hints, badges, collection album, safety warnings, geofencing, (3) TV Leaderboard Display — full-screen real-time rankings. Tech stack: Next.js 14+ (App Router), Supabase (PostgreSQL + Auth + Realtime + Storage), Three.js (3D rendering), LocAR.js (location-based AR), Leaflet.js (admin map), Serwist (PWA). Design for: iOS Safari 15+ and Android Chrome, offline-first with sync, 5 age groups with adapted UI, team and individual play modes. Include: DB schema (SQL migration), API routes, AR rendering pipeline, indoor QR calibration flow, geofencing system, offline sync strategy, 3D asset pipeline. Reference research findings from Steps 1-3.
- **Output**: `planning/system-architecture.md`
- **Review**: `@reviewer`
- **Translation**: none

### 6. Product Requirements Document (PRD)
- **Agent**: `@system-architect`
- **Verification**:
  - [ ] All 17 confirmed requirements mapped to specific features with priority (Must-Have / Nice-to-Have)
  - [ ] Must-Have features: AR camera view, GPS navigation, 3D treasure rendering (with 2D fallback), indoor QR calibration, 5 mission types, 5 age groups, team/individual modes, admin dashboard, map-based treasure placement, real-time leaderboard, offline support, geofencing, safety warnings, parental consent, hint system, badge/collection system, seasonal templates
  - [ ] Each feature has: description, acceptance criteria, affected age groups, technical dependencies (source: Steps 1-3, 5)
  - [ ] Non-functional requirements: performance (30fps AR, <2s load), security (RLS, COPPA-like consent), accessibility (WCAG 2.1 AA for age-appropriate elements)
  - [ ] Data model summary consistent with Step 5 architecture (source: Step 5)
  - [ ] Output formatted for Step 9+ implementation (source: this step feeds Steps 9-15)
- **Task**: Write a comprehensive Product Requirements Document for the AR Treasure Hunt PWA. Map all 17 confirmed requirements to specific product features. Categorize as Must-Have vs Nice-to-Have. For each feature, define: description, user story, acceptance criteria, affected age groups, technical dependencies from architecture (Step 5). Include non-functional requirements: performance targets (30fps AR rendering, <2s initial load, <500ms mission response), security (Supabase RLS, parental consent for under-14), accessibility (age-appropriate WCAG compliance). Reference architecture from Step 5 and research from Steps 1-3.
- **Output**: `planning/prd.md`
- **Review**: `@reviewer`
- **Translation**: `@translator` → `planning/prd.ko.md`

### 7. UI/UX Design & Age-Group Adaptation
- **Agent**: `@system-architect`
- **Verification**:
  - [ ] Wireframes/screen descriptions for all 3 views: Admin (8+ screens), Player (10+ screens), TV Leaderboard (2+ screens)
  - [ ] AR camera view UI design: treasure indicator overlay, distance display, compass direction, safety warning overlay
  - [ ] 5 age-group UI adaptation specs: 유치부 (extra large buttons 80px+, picture-based, bright colors), 아동부 (large buttons 60px+, simple text + icons), 중고등부 (standard mobile UI), 청년부 (modern minimalist), 장년부 (large text 18px+, high contrast, simple navigation)
  - [ ] Admin map-based treasure placement UI: Leaflet map + pin drop + treasure config panel
  - [ ] Mission builder UI: drag-and-drop mission type selection, age-group difficulty presets
  - [ ] Tutorial/onboarding wireframes for each age group (source: Step 3)
  - [ ] Tailwind CSS design system: color palette (church-appropriate, age-adaptive), typography scale, component library
  - [ ] Responsive design specs for phones (primary), tablets, TV display
  - [ ] Output formatted for Steps 10-14 implementation (source: this step feeds Steps 10-14)
- **Task**: Design the complete UI/UX for the AR Treasure Hunt PWA with 5 age-group adaptations. Create detailed wireframes/screen descriptions for: (1) Admin Dashboard — login, game list, game creation wizard, map-based treasure placement (Leaflet), mission builder (5 types), team/player management, analytics dashboard, QR code generator for indoor markers, geofence boundary editor, (2) AR Player App — home/join game, age-group selection, AR camera view with 3D treasure overlay, indoor QR scan mode, mission screens (quiz, photo, video, recitation, mini-game), hint system (distance bar, direction arrow, text clue), badge collection album, player profile, safety warning overlay, tutorial/onboarding per age group, (3) TV Leaderboard — full-screen team rankings, individual rankings, game progress stats. Define Tailwind design system with age-adaptive themes. Reference gamification research from Step 3.
- **Output**: `planning/ui-ux-design.md`
- **Review**: `@reviewer`
- **Translation**: none

### 8. (human) Review Planning Documents
- **Action**: Review system architecture, PRD, and UI/UX design. Approve or request changes.
- **Command**: `/review-planning`
- **Autopilot Default**: Auto-approve if all 3 documents pass @reviewer and contain no architectural concerns.

---

## Implementation

### 9. Project Scaffolding & Database Setup
- **Agent**: `@fullstack-dev`
- **Verification**:
  - [ ] Next.js project created with App Router, TypeScript strict mode, Tailwind CSS, ESLint
  - [ ] All dependencies installed: three.js, @types/three, locar (or equivalent AR lib), leaflet, @supabase/supabase-js, serwist, howler, react-confetti, qr-scanner (for indoor QR reading)
  - [ ] Supabase client configured with SSR support (createBrowserClient, createServerClient)
  - [ ] SQL migration file contains ALL tables from Step 5 architecture with: columns, types, foreign keys, indexes, RLS policies, RPC functions
  - [ ] TypeScript types generated from DB schema (all tables + enums)
  - [ ] Environment variable template (.env.local.template) with all required Supabase keys
  - [ ] Project directory structure matches Step 5 architecture (source: Step 5)
  - [ ] Placeholder fallbacks for Supabase client (SSG build compatibility without .env.local)
  - [ ] `npx tsc --noEmit` passes with zero errors
  - [ ] Output: src/ directory with scaffolding ready for Steps 10-14 (source: this step feeds Steps 10-14)
- **Task**: Create the Next.js project scaffolding for the AR Treasure Hunt PWA. Set up: (1) Next.js 14+ with App Router, TypeScript strict, Tailwind CSS, ESLint, (2) Install all dependencies: three.js, locar.js (or AR.js location-based), leaflet, @supabase/supabase-js, serwist, howler.js, react-confetti, @nimiq/qr-web-component (for indoor QR scanning), (3) Supabase client setup with SSR support and placeholder fallbacks for SSG, (4) SQL migration file implementing the complete DB schema from Step 5 architecture — all tables, relationships, RLS policies, RPC functions, (5) TypeScript type definitions generated from schema, (6) Directory structure: src/app/(admin)/, src/app/(player)/, src/app/(leaderboard)/, src/components/, src/hooks/, src/lib/, src/types/, (7) .env.local.template with all required environment variables. Reference architecture from Step 5.
- **Output**: `src/` (Next.js project scaffolding + DB migration + types)
- **Review**: none
- **Translation**: none

### 10. Admin Dashboard
- **Agent**: `@fullstack-dev`
- **Verification**:
  - [ ] Admin login page with Supabase Auth (email/password)
  - [ ] Game CRUD: create game (name, description, mode team/individual, age groups, time limit, geofence), list, edit, delete, activate/deactivate
  - [ ] Map-based treasure placement: Leaflet map with click-to-place pins, drag to reposition, treasure config panel (name, description, 3D model selection, points, age-group visibility, indoor/outdoor flag)
  - [ ] Indoor QR marker management: generate QR codes with embedded position data, print-friendly QR sheet generator
  - [ ] Mission builder: create missions with 5 types (quiz, photo, video, recitation, mini-game), assign to treasures, set age-group difficulty presets, preview mission flow
  - [ ] Bible quiz bank management: CRUD quiz questions with categories (OT/NT/Psalms), difficulty levels, bulk import
  - [ ] Team/player management: create teams, assign players, view player profiles
  - [ ] Geofence boundary editor: draw polygon on Leaflet map, save boundary coordinates
  - [ ] Analytics dashboard: participation rate, completion rate, time-per-treasure, mission accuracy, active players count
  - [ ] Real-time game monitoring: live player positions on map, treasure discovery feed
  - [ ] All pages responsive and functional
  - [ ] `npx tsc --noEmit` passes with zero errors after this step
  - [ ] Output: src/app/(admin)/** complete (source: Step 5 architecture, Step 7 UI/UX)
- **Task**: Implement the complete Admin Dashboard for the AR Treasure Hunt PWA. Build all admin pages: (1) Login with Supabase Auth, (2) Game management CRUD — create/edit/delete games with settings: play mode (team/individual), target age groups, optional time limit, geofence boundary, (3) Map-based treasure placement — Leaflet map integration, click to place treasure pins, drag to reposition, treasure configuration panel (name, 3D model, points, missions, indoor/outdoor), (4) Indoor QR marker generator — create QR codes embedding position coordinates for indoor calibration, generate printable QR sheets, (5) Mission builder — create 5 mission types (multiple-choice quiz, photo capture, video viewing, Bible recitation, mini-game), assign to treasures, age-group difficulty presets, (6) Bible quiz bank CRUD — questions with OT/NT/Psalms categories and difficulty levels, (7) Team/player management, (8) Geofence editor — draw polygon boundaries on Leaflet map, (9) Analytics dashboard — participation, completion, accuracy stats, (10) Real-time monitoring — live player map + discovery feed. Reference: Step 5 architecture, Step 7 UI/UX design.
- **Output**: `src/app/(admin)/**`
- **Review**: `@reviewer`
- **Translation**: none

### 11. AR Core Engine
- **Agent**: `@fullstack-dev`
- **Verification**:
  - [ ] Three.js scene renders correctly on iOS Safari 15+ and Android Chrome with camera background
  - [ ] GPS position tracking with Geolocation API watchPosition: continuous updates, accuracy filtering (discard readings > 20m accuracy)
  - [ ] 3D model loading: glTF/GLB models load and display in AR view with correct GPS-to-screen positioning
  - [ ] 2D fallback: when WebGL performance is low (<20fps) or device GPU is unsupported, switch to 2D image overlay
  - [ ] Distance-based rendering: treasures appear when player is within detection radius (outdoor: 30m, indoor: 15m)
  - [ ] Indoor QR calibration: scan QR marker → decode position offset → apply correction to GPS coordinates → re-anchor AR scene
  - [ ] Compass/heading integration: AR objects maintain correct world-relative position as user rotates phone
  - [ ] Camera permission flow: request camera access with age-appropriate explanation, handle denial gracefully
  - [ ] Performance: maintains 30fps on mid-range devices (2020+), implements LOD for 3D models
  - [ ] AR view works in both portrait and landscape orientation
  - [ ] `npx tsc --noEmit` passes with zero errors after this step
  - [ ] Output: src/components/ar/**, src/hooks/useAR*, src/lib/ar/** (source: Step 1 AR research, Step 5 architecture)
- **Task**: Implement the AR Core Engine — the heart of the player experience. Build: (1) Three.js AR scene with camera background — render 3D objects overlaid on live camera feed using WebGL, (2) GPS position tracking — Geolocation API watchPosition with accuracy filtering (reject readings > 20m), smoothing algorithm for GPS jitter, (3) GPS-to-screen coordinate transformation — convert lat/lng + compass heading to Three.js world coordinates for correct AR object placement, (4) 3D model loader — load glTF/GLB models, apply animations, handle LOD (Level of Detail) for performance, (5) 2D fallback renderer — detect low WebGL performance and switch to CSS-based 2D image overlay, (6) Indoor QR calibration — use camera to scan QR markers, decode embedded position data, apply offset correction to GPS coordinates, re-anchor AR scene, (7) Compass/heading integration — DeviceOrientationEvent for iOS (with requestPermission), deviceorientationabsolute for Android, (8) Distance-based visibility — show treasures only within detection radius (configurable per indoor/outdoor), (9) Performance optimization — frustum culling, object pooling, texture compression. Must work on both iOS Safari 15+ and Android Chrome. Reference: Step 1 AR research, Step 5 architecture.
- **Output**: `src/components/ar/**`, `src/hooks/useAR*`, `src/lib/ar/**`
- **Review**: `@reviewer`
- **Translation**: none

### 12. Player App Features
- **Agent**: `@fullstack-dev`
- **Verification**:
  - [ ] Home screen: join game by code, select age group (유치부/아동부/중고등부/청년부/장년부), parental consent flow for under-14
  - [ ] AR navigation view: map overlay showing treasure directions, distance indicators, compass arrow
  - [ ] 5 mission types functional: (a) quiz — multiple choice, OX, short answer with timer, (b) photo — take photo at location with preview + submit, (c) video — watch assigned video then answer question, (d) recitation — display Bible verse, record/submit audio or text, (e) mini-game — simple touch/tap game (e.g., catch falling items)
  - [ ] Hint system: 3-tier hints (distance bar "hot/cold", directional arrow, text clue) — each with increasing point deduction
  - [ ] Badge/achievement system: earn badges for milestones, view in collection album with progress tracking
  - [ ] Collection album: grid of found treasures with 3D model viewer, treasure details, found timestamp
  - [ ] Geofencing: detect when player exits safe zone → warning overlay → block AR if outside boundary
  - [ ] Safety warnings: detect walking + AR active → periodic "watch your surroundings" overlay with haptic feedback
  - [ ] Sound effects: treasure discovery, mission complete, badge earned, hint used, countdown timer — using Howler.js
  - [ ] Tutorial/onboarding: first-time flow adapted per age group (유치부: animated picture guide, 장년부: text step-by-step)
  - [ ] Age-group UI adaptation: button sizes, font sizes, color themes, interaction complexity all adjust based on selected group
  - [ ] Team view: team members list, team score, team chat (optional)
  - [ ] All pages handle offline gracefully (show cached data, queue actions)
  - [ ] `npx tsc --noEmit` passes with zero errors after this step
  - [ ] Output: src/app/(player)/** complete (source: Steps 3, 5, 6, 7)
- **Task**: Implement all Player App features beyond the AR engine. Build: (1) Home/join game screen — enter game code, select age group, parental consent for under-14 (name + guardian approval checkbox), (2) AR navigation overlay — mini-map with treasure direction markers, distance display, compass arrow pointing to nearest treasure, (3) 5 mission types — quiz (multiple choice/OX/short answer with configurable timer), photo capture (camera switch from AR to photo mode, preview, submit to Supabase Storage), video viewing (embedded player + follow-up question), Bible recitation (display verse + text input or audio record), mini-game (simple tap/catch game with scoring), (4) Hint system — 3 tiers with escalating point cost: distance bar, directional arrow, text clue, (5) Badge/achievement system — 10+ badge types, collection album grid, progress tracking, confetti on earn, (6) Collection album — found treasures grid with 3D viewer (rotate model), treasure details, (7) Geofence monitoring — watchPosition + polygon point-in-polygon check, warning overlay + AR block if outside, (8) Safety warnings — walking detection (accelerometer) + AR active = periodic overlay + haptic, (9) Sound effects with Howler.js, (10) Age-adapted tutorial, (11) Age-group UI theming. Reference: Steps 3, 5, 6, 7.
- **Output**: `src/app/(player)/**`, `src/components/player/**`, `src/hooks/usePlayer*`
- **Review**: `@reviewer`
- **Translation**: none

### 13. Leaderboard & Real-time Sync
- **Agent**: `@fullstack-dev`
- **Verification**:
  - [ ] TV-optimized full-screen leaderboard page: team mode (team rankings with scores, progress bars, member count) and individual mode (player rankings with avatar, score, treasures found)
  - [ ] Real-time updates via Supabase Realtime subscriptions: score changes reflect within 2 seconds
  - [ ] Game progress display: total treasures found / total available, time remaining (if timed), active player count
  - [ ] Auto-refresh fallback: if Realtime connection drops, poll every 10 seconds
  - [ ] Celebratory animations: confetti when team/player reaches new rank milestone
  - [ ] Admin can project leaderboard URL on TV/projector without login (public read-only route)
  - [ ] Responsive: works on TV (1920x1080), tablet, phone
  - [ ] `npx tsc --noEmit` passes with zero errors after this step
  - [ ] Output: src/app/(leaderboard)/** complete (source: Steps 5, 7)
- **Task**: Implement the Leaderboard & Real-time Sync system. Build: (1) TV-optimized full-screen leaderboard page — team rankings (score, progress bar, member count, team color) and individual rankings (avatar, name, score, treasures found), (2) Supabase Realtime subscriptions — subscribe to score_changes channel, update UI within 2 seconds, (3) Game progress stats — total treasures found/available, time remaining, active players, (4) Auto-refresh fallback — detect Realtime disconnection, switch to 10-second polling, (5) Celebration animations — confetti/fireworks on rank changes using react-confetti, (6) Public access route — no login required for TV display, (7) Responsive layout for TV (1920x1080), tablet, phone. Reference: Steps 5, 7.
- **Output**: `src/app/(leaderboard)/**`
- **Review**: none
- **Translation**: none

### 14. PWA, Offline & Integration
- **Agent**: `@fullstack-dev`
- **Verification**:
  - [ ] Service Worker with Serwist: cache static assets, 3D models, mission content, map tiles
  - [ ] Offline queue: IndexedDB stores pending treasure finds, mission completions, score updates — auto-syncs when online
  - [ ] Conflict resolution: server timestamp wins for score conflicts, client queue replays in order
  - [ ] PWA manifest: app name, icons (192x192, 512x512), theme color, display: standalone, orientation: portrait
  - [ ] Install prompt: custom "Add to Home Screen" banner with age-appropriate messaging
  - [ ] Background sync: register sync event for queued actions
  - [ ] Network status indicator: online/offline badge in player UI
  - [ ] 3D model pre-caching: download game's 3D assets on game join, before AR session starts
  - [ ] Seasonal template system: admin can clone previous game as template, modify for new event
  - [ ] Integration testing: all features work together — AR + missions + hints + badges + leaderboard + offline
  - [ ] `npx tsc --noEmit` passes with zero errors after this step
  - [ ] `npm run build` succeeds with all routes (static + dynamic)
  - [ ] Output: Service Worker, PWA config, offline system, integration verified (source: Steps 2, 5)
- **Task**: Implement PWA features, offline support, and integration. Build: (1) Serwist Service Worker — cache strategies: CacheFirst for 3D models/images/sounds, NetworkFirst for API data, StaleWhileRevalidate for map tiles, (2) Offline queue system — IndexedDB store for pending actions (treasure finds, mission completions, scores), auto-sync on reconnection with retry logic, (3) Conflict resolution — server timestamp authority, client queue ordered replay, (4) PWA manifest — proper icons, theme color, standalone display mode, (5) Custom install prompt, (6) Background sync registration, (7) Network status indicator in UI, (8) 3D model pre-cache — on game join, download all game assets to cache before AR starts, (9) Seasonal template system — admin clone game as template feature, (10) Full integration verification — test all features working together. Reference: Steps 2, 5.
- **Output**: `src/app/sw.ts`, `src/lib/offline/**`, `src/app/manifest.ts`, PWA config files
- **Review**: `@reviewer`
- **Translation**: none

### 15. E2E Testing & QA
- **Agent**: `@qa-engineer`
- **Verification**:
  - [ ] TypeScript strict compilation: zero errors (`npx tsc --noEmit`)
  - [ ] Production build: `npm run build` succeeds with all routes
  - [ ] Admin Dashboard: all CRUD operations tested (game, treasure, mission, team, quiz bank)
  - [ ] Map-based treasure placement: pin drop, drag, delete tested on Leaflet
  - [ ] AR view: camera permission flow, 3D rendering, 2D fallback tested on simulated environment
  - [ ] GPS navigation: position tracking, distance calculation, compass heading tested
  - [ ] Indoor QR calibration: QR scan → position correction flow tested
  - [ ] All 5 mission types: complete flow tested (start → interact → submit → score)
  - [ ] Hint system: 3-tier hint flow tested with point deduction
  - [ ] Badge/collection: earn, display, album view tested
  - [ ] Geofencing: inside/outside boundary detection + warning tested
  - [ ] Safety warnings: walking detection + overlay tested
  - [ ] Leaderboard: real-time update, team/individual modes tested
  - [ ] Offline: queue actions while offline → reconnect → sync tested
  - [ ] Age-group adaptation: UI changes verified for all 5 groups
  - [ ] PWA: install prompt, service worker registration, cache behavior tested
  - [ ] Parental consent flow: under-14 consent gate tested
  - [ ] Cross-browser: iOS Safari 15+ and Android Chrome critical paths verified
  - [ ] Performance: AR rendering frame rate, page load times documented
  - [ ] Security: RLS policies verified, no unauthorized data access
  - [ ] All critical/high bugs fixed, remaining issues documented with severity
  - [ ] Output: testing/e2e-test-results.md with full test matrix (source: all implementation steps)
- **Task**: Conduct comprehensive E2E testing and QA for the AR Treasure Hunt PWA. Test every feature across all views (Admin, Player, Leaderboard). Focus on: (1) TypeScript compilation and production build, (2) Admin CRUD operations, (3) AR rendering and GPS tracking, (4) Indoor QR calibration flow, (5) All 5 mission types end-to-end, (6) Hint system, badge/collection system, (7) Geofencing and safety warnings, (8) Real-time leaderboard, (9) Offline queue and sync, (10) Age-group UI adaptation for all 5 groups, (11) PWA installation and caching, (12) Parental consent flow, (13) Cross-browser iOS Safari + Android Chrome, (14) Performance benchmarks, (15) Security/RLS verification. Document all test results with PASS/FAIL/SKIP status. Fix critical and high-severity bugs found.
- **Output**: `testing/e2e-test-results.md`
- **Review**: `@reviewer`
- **Translation**: none

### 16. (human) Final Review + Deploy
- **Action**: Review complete application. Deploy to Vercel with Supabase production environment.
- **Steps**:
  1. Create Supabase project (https://supabase.com/dashboard)
  2. Run SQL migration (`supabase/migrations/001_initial_schema.sql`)
  3. Set `.env.local` with production Supabase URL + anon key
  4. `npm run dev` — local test
  5. Push to GitHub repository
  6. Connect Vercel to GitHub repo, set environment variables
  7. Deploy and test on real devices (iOS Safari, Android Chrome)
  8. Generate indoor QR markers and place in church building
  9. Test full game flow with volunteers

---

## Claude Code Configuration

### Sub-agents

```yaml
# .claude/agents/ frontmatter specs

ar-researcher:
  name: ar-researcher
  description: "Research AR frameworks, location technologies, UX patterns, and gamification"
  model: opus
  tools: [Read, Write, Glob, Grep, WebSearch, WebFetch, Bash]
  permissionMode: default
  maxTurns: 50
  memory: project

system-architect:
  name: system-architect
  description: "Design system architecture, database schema, API routes, and UI/UX"
  model: opus
  tools: [Read, Write, Glob, Grep, WebSearch, WebFetch]
  permissionMode: default
  maxTurns: 60
  memory: project

fullstack-dev:
  name: fullstack-dev
  description: "Implement Next.js + Supabase + Three.js + AR features"
  model: opus
  tools: [Read, Write, Edit, Glob, Grep, Bash, WebSearch, WebFetch]
  permissionMode: dontAsk
  maxTurns: 100
  memory: project

qa-engineer:
  name: qa-engineer
  description: "E2E testing, cross-browser QA, performance benchmarking"
  model: opus
  tools: [Read, Write, Edit, Glob, Grep, Bash]
  permissionMode: default
  maxTurns: 80
  memory: project
```

> **Model Selection**: All agents use `opus` — AR development involves complex cross-browser issues, 3D rendering logic, and GPS/sensor integration that require highest reasoning capability (절대 기준 1).

### SOT (State Management)
- **SOT File**: `.claude/state.yaml`
- **Write Access**: Orchestrator only — single write point
- **Agent Access**: Read-only — agents produce output files, never modify SOT directly
- **Quality Adjustment**: Default pattern applied. No Team steps in this workflow (sequential implementation for coherent AR codebase).

### Hooks

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{
          "type": "command",
          "command": "python3 \"$CLAUDE_PROJECT_DIR\"/.claude/hooks/scripts/block_destructive_commands.py",
          "timeout": 10
        }]
      },
      {
        "matcher": "Edit|Write",
        "hooks": [{
          "type": "command",
          "command": "python3 \"$CLAUDE_PROJECT_DIR\"/.claude/hooks/scripts/predictive_debug_guard.py",
          "timeout": 10
        }]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Bash|Read",
        "hooks": [{
          "type": "command",
          "command": "python3 \"$CLAUDE_PROJECT_DIR\"/.claude/hooks/scripts/output_secret_filter.py",
          "timeout": 10
        }]
      },
      {
        "matcher": "Edit|Write",
        "hooks": [{
          "type": "command",
          "command": "python3 \"$CLAUDE_PROJECT_DIR\"/.claude/hooks/scripts/security_sensitive_file_guard.py",
          "timeout": 10
        }]
      }
    ],
    "Stop": [
      {
        "hooks": [{
          "type": "command",
          "command": "python3 \"$CLAUDE_PROJECT_DIR\"/.claude/hooks/scripts/generate_context_summary.py",
          "timeout": 30
        }]
      }
    ]
  }
}
```

### Slash Commands

```yaml
commands:
  /review-research:
    description: "Display research findings and wait for approval"

  /review-planning:
    description: "Display architecture, PRD, and UI/UX for review"
```

### Runtime Directories

```yaml
runtime_directories:
  verification-logs/:     # step-N-verify.md (L1 verification results)
  autopilot-logs/:        # step-N-decision.md (autopilot decisions)
  pacs-logs/:             # step-N-pacs.md (pACS self-assessment)
  review-logs/:           # step-N-review.md (adversarial review results)
  research/:              # Research outputs (Steps 1-3)
  planning/:              # Planning outputs (Steps 5-7)
  testing/:               # QA outputs (Step 15)
```

### Error Handling

```yaml
error_handling:
  on_agent_failure:
    action: retry_with_feedback
    max_attempts: 3
    escalation: human

  on_validation_failure:
    action: retry_or_rollback
    retry_with_feedback: true
    rollback_after: 3

  on_hook_failure:
    action: log_and_continue

  on_context_overflow:
    action: save_and_recover

  on_ar_compatibility_failure:
    action: document_and_fallback
    note: "If AR feature fails on iOS Safari, implement 2D fallback and document limitation"
```

### pACS Logs

```yaml
pacs_logging:
  log_directory: "pacs-logs/"
  log_format: "step-{N}-pacs.md"
  dimensions: [F, C, L]
  scoring: "min-score"
  triggers:
    GREEN: "≥ 70 → auto-proceed"
    YELLOW: "50-69 → proceed with flag"
    RED: "< 50 → rework or escalate"
  protocol: "AGENTS.md §5.4"
```
