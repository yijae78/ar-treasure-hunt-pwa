# Age-Group UX & Gamification Research Report

**Project**: AR Bible Treasure Hunt PWA
**Step**: 3 — Age-Group UX & Gamification Research
**Date**: 2026-03-26
**Author**: @ar-researcher (Claude Code Agent)

---

## Table of Contents

1. [Age-Group UI Guidelines](#1-age-group-ui-guidelines)
2. [Gamification Patterns](#2-gamification-patterns)
3. [Five Mission Types with Age Adaptations](#3-five-mission-types-with-age-adaptations)
4. [Hint System Design](#4-hint-system-design)
5. [Badge/Achievement System](#5-badgeachievement-system)
6. [Tutorial/Onboarding per Age Group](#6-tutorialonboarding-per-age-group)
7. [Competitor Analysis](#7-competitor-analysis)
8. [Bible Quiz Bank Structure](#8-bible-quiz-bank-structure)
9. [Seasonal/Event Template System](#9-seasonalevent-template-system)
10. [Sound Effect & Haptic Strategy](#10-sound-effect--haptic-strategy)
11. [Korean-Specific Considerations](#11-korean-specific-considerations)
12. [Sources](#sources)

---

## 1. Age-Group UI Guidelines

### 1.1 Overview

Korean churches traditionally organize members into five age-based departments (부서). Each department has distinct cognitive, motor, and social characteristics that demand tailored UI/UX approaches. The following specifications are grounded in WCAG 2.2 accessibility standards, Apple HIG, Google Material Design, and child development research.

### 1.2 Department-Specific UI Specifications

#### 1.2.1 유치부 (Preschool) — Ages 4-6

| Property | Specification | Rationale |
|----------|--------------|-----------|
| **Min Button Size** | 80 x 80 px (physical ~14mm) | Children ages 4-7 have developing fine motor skills; larger targets reduce frustration and mis-taps. Research shows children perform significantly better with oversized touch targets. |
| **Button Spacing** | 24px minimum gap | Prevents accidental adjacent taps common with small hands and imprecise motor control. |
| **Font Size** | 28pt+ (body), 36pt+ (headings) | Pre-readers need large, clear letterforms. 한글 requires extra size due to syllabic density. |
| **Font Family** | `'Jua'`, `'Gaegu'`, `'Apple SD Gothic Neo'` fallback | Rounded, friendly Korean fonts that feel warm and approachable. Jua and Gaegu are Google Fonts with full Korean support. |
| **Color Palette** | Bright primaries — Red (#FF4444), Yellow (#FFD700), Blue (#4488FF), Green (#44CC44) | Young children (2-6) are most attracted to bold, primary colors. Red improves creativity, yellow captures attention, green reduces stress, blue aids focus. |
| **Color Contrast** | WCAG AA minimum (4.5:1 for text) | Even with bright colors, text must remain readable. Use dark text (#222) on light backgrounds. |
| **Interaction Model** | Picture-based, minimal text | Pre-readers cannot process text instructions. All interactions via large icons, pictures, and audio cues. Single-tap only — no swipe, drag, or multi-touch. |
| **Reading Level** | None (pre-literate) | All instructions delivered via audio narration + visual cues (animated characters). |
| **Iconography** | 64px+ icons, filled style, cartoon aesthetic | Outline icons are too abstract for this age. Use concrete, representational images (e.g., a treasure chest icon, not an abstract diamond). |
| **Animation** | Gentle bouncing, sparkles, character reactions | Feedback must be immediate and celebratory. Avoid rapid flashing (seizure risk). Max 3 Hz for any flashing element per WCAG 2.3.1. |
| **Layout** | Single-column, 2-3 items max per screen | Cognitive load must be minimal. One primary action per screen. |
| **Audio** | Auto-play voice narration for all instructions | Primary information channel for pre-readers. Include toggle for parents. |

**Design Principles for 유치부**:
- **Recognition over recall**: Show what to do, never tell.
- **Error forgiveness**: No wrong answers, only encouragement. No penalty for mis-taps.
- **Parental gate**: Settings and exit require a simple math problem (e.g., "3 + 4 = ?") to prevent accidental exits.
- **Session length**: Maximum 15-20 minutes of active play before suggesting a break.

---

#### 1.2.2 아동부 (Children) — Ages 7-12

| Property | Specification | Rationale |
|----------|--------------|-----------|
| **Min Button Size** | 60 x 60 px (physical ~10mm) | School-age children have improved but still developing motor control. Slightly smaller than preschool but well above adult minimums. |
| **Button Spacing** | 16px minimum gap | Reduced spacing acceptable with improved motor precision. |
| **Font Size** | 22pt+ (body), 28pt+ (headings) | Early readers need clear type but can handle smaller sizes than preschoolers. |
| **Font Family** | `'Noto Sans KR'` (weight 400-700), `'Pretendard'` fallback | Clean, modern sans-serif with excellent 한글 readability at medium sizes. Widely available via Google Fonts. |
| **Color Palette** | Vibrant — Coral (#FF6B6B), Teal (#4ECDC4), Purple (#A855F7), Orange (#FF9F43), Lime (#A3E635) | Broader palette than preschool. Vibrant but not overwhelming. This age prefers more "sophisticated" colors than pure primaries. |
| **Color Contrast** | WCAG AA (4.5:1 normal text, 3:1 large text) | Standard accessibility requirement. |
| **Interaction Model** | Icons + simple text labels | Children 7-12 can read short labels but still prefer visual navigation. Tap + simple swipe gestures acceptable. |
| **Reading Level** | Grade 1-4 Korean (초등 1-4학년) | Short sentences, common vocabulary (기본 어휘). Bible terms should include simple definitions on first use. |
| **Iconography** | 48px+ icons, filled or light outline, semi-realistic | Can process slightly more abstract icons than preschoolers. Use tooltips on long-press. |
| **Animation** | Particle effects, character animations, progress celebrations | Richer animations acceptable. Star bursts on achievement, confetti on completion. |
| **Layout** | 1-2 column grid, 4-6 items per screen | Can handle more content density. Card-based layouts work well. |
| **Gamification Weight** | High | This age group is most responsive to points, badges, leaderboards, and collection mechanics. |

**Design Principles for 아동부**:
- **Progressive challenge**: Difficulty should scale. Easy start, gradual increase.
- **Social motivation**: Team features and friendly competition are powerful motivators.
- **Reward frequency**: Frequent small rewards (every 2-3 minutes of play) sustain engagement.
- **Safety**: No user-generated public content without moderation. No direct messaging between children.

---

#### 1.2.3 중고등부 (Youth) — Ages 13-18

| Property | Specification | Rationale |
|----------|--------------|-----------|
| **Min Button Size** | 44 x 44 px (WCAG 2.5.5 AAA) | Teenagers have adult-level motor control. Standard mobile guidelines apply. |
| **Button Spacing** | 8px minimum gap | Standard mobile spacing. |
| **Font Size** | 16pt (body), 20pt+ (headings) | Standard mobile body text. Teenagers read fluently. |
| **Font Family** | `'Pretendard'`, `'Inter'`, `'Noto Sans KR'` fallback | Modern, geometric sans-serif popular with Gen Z interfaces. Pretendard has excellent multi-weight Korean support. |
| **Color Palette** | Modern/cool — Dark backgrounds (#1A1A2E, #16213E), Accent neons (#00D2FF, #7B2FFE, #FF6B9D), Gradients | Gen Z favors dark mode, gradient accents, and "glassmorphism" aesthetics. Inspired by TikTok/Instagram visual language. |
| **Color Contrast** | WCAG AA (4.5:1 normal, 3:1 large) | Dark mode requires careful contrast checking. Light text on dark must meet standards. |
| **Interaction Model** | Standard mobile — tap, swipe, pull-to-refresh, gesture navigation | Full gesture vocabulary. Can handle bottom sheets, contextual menus, and floating action buttons. |
| **Reading Level** | Standard Korean (중학교 이상) | Full vocabulary. Can process complex game instructions and Bible commentary. |
| **Iconography** | 24-32px icons, line/outline style, minimal | Prefer clean, modern icon sets (Lucide, Phosphor). Avoid "childish" filled icons. |
| **Visual Style** | Glassmorphism, blur effects, gradient borders, micro-animations | Trending 2025-2026: transparent overlays, bento grid layouts, fluid transitions between screens. |
| **Layout** | Bento grid, card stacks, horizontal scroll carousels | Dense but organized. Can handle multi-column layouts and nested navigation. |
| **Dark Mode** | Default ON (toggleable) | 73% of Gen Z users prefer dark mode. Saves battery, reduces eye strain during evening youth group. |

**Design Principles for 중고등부**:
- **Cool factor**: If it looks like a "church app," they will not use it. Must feel like a real game.
- **Social integration**: Shareable achievements, team challenges, and real-time competition are essential.
- **Minimal onboarding**: Skip button mandatory. Discover features through use.
- **Speed**: Instant loading, smooth 60fps animations. Any lag = abandonment.
- **Autonomy**: Let them customize avatars, team names, and display preferences.

---

#### 1.2.4 청년부 (Young Adult) — Ages 19-30

| Property | Specification | Rationale |
|----------|--------------|-----------|
| **Min Button Size** | 44 x 44 px | Standard mobile guideline. |
| **Button Spacing** | 8px minimum gap | Standard spacing. |
| **Font Size** | 16pt (body), 18-24pt (headings) | Standard mobile typography. |
| **Font Family** | `'Pretendard Variable'`, `'Inter Variable'` fallback | Variable fonts for performance + design flexibility. Clean, professional aesthetic. |
| **Color Palette** | Minimalist — Primary (#3B82F6), Surface (#F8FAFC), Accent (#8B5CF6), Semantic (success/warning/error) | Clean, professional palette. Avoid over-decoration. Content-first design. |
| **Color Contrast** | WCAG AA minimum, AAA preferred | Tech-savvy users expect accessibility. |
| **Interaction Model** | Full-featured mobile — all standard gestures, keyboard shortcuts on tablets | Can handle complex UI patterns: bottom navigation, tab bars, search, filters, sorting. |
| **Reading Level** | Adult Korean | Full theological vocabulary. Can engage with deeper Bible study content alongside gameplay. |
| **Iconography** | 20-24px icons, line style, consistent stroke weight | Clean, professional icon set. Prefer monochrome with accent color highlights. |
| **Visual Style** | Minimalist, whitespace-heavy, intentional typography hierarchy | Inspired by fintech/productivity apps. Clean data visualization for scores and progress. |
| **Layout** | Responsive grid, data tables for leaderboards, expandable cards | Comfortable with information density. Efficient use of screen real estate. |
| **Unique Features** | Admin/leader capabilities (if serving as group leader), deep analytics view | Many 청년부 members may also serve as 교사 (teachers) for younger groups. Include helper/mentor mode. |

**Design Principles for 청년부**:
- **Meaningful engagement**: Gamification should feel purposeful, not patronizing.
- **Community**: Team formation, mentoring younger groups, and collaborative challenges.
- **Depth**: Option to explore Bible passages, commentary, and reflection questions after missions.
- **Efficiency**: Respect their time. Quick play sessions (5-10 min) for busy young adults.

---

#### 1.2.5 장년부 (Adult) — Ages 31+

| Property | Specification | Rationale |
|----------|--------------|-----------|
| **Min Button Size** | 52 x 52 px (physical ~9mm+) | Presbyopia (원시) onset typically begins at 40+. Larger targets accommodate declining fine motor control and vision. |
| **Button Spacing** | 16px minimum gap | Increased spacing reduces mis-tap frustration. |
| **Font Size** | 18pt (body), 24pt+ (headings), user-adjustable | 40% of users over 65 increase text size immediately when the option is available. Default to larger sizes. |
| **Font Family** | `'Noto Sans KR'` (weight 400-700), `'Malgun Gothic'` fallback | Highly legible Korean font with clear distinction between similar jamo. Avoid decorative fonts. |
| **Color Palette** | High contrast — Dark text (#111827) on white (#FFFFFF), Primary (#2563EB), Success (#16A34A), Warning (#DC2626) | High contrast is essential. Aim for WCAG AAA (7:1) contrast ratio. Avoid pastels and subtle color distinctions. |
| **Color Contrast** | WCAG AAA (7:1 for normal text, 4.5:1 for large text) | Age-related vision changes require higher contrast than standard AA. |
| **Interaction Model** | Large text, simple navigation, minimal gestures | Single-tap only. No swipe navigation (confusing). Explicit "다음" (Next) and "이전" (Previous) buttons. |
| **Reading Level** | Adult Korean, formal/polite register (존댓말) | Use 합니다/합쇼체 style. Familiar church Korean terminology. |
| **Iconography** | 48px+ icons with text labels always visible | Never rely on icon-only navigation. Every icon must have a visible text label. |
| **Visual Style** | Clean, high-contrast, no visual clutter | White backgrounds, clear section dividers, generous padding (24px+). No background images behind text. |
| **Layout** | Single column, linear flow, numbered steps | Maximum simplicity. One action per screen. Breadcrumb or step indicator always visible. |
| **Accessibility Features** | Font size slider, high contrast toggle, voice narration option, magnifier integration | Multiple accessibility layers. Support system font size (Dynamic Type / Android SP). |
| **Error Handling** | Clear, non-technical error messages with explicit recovery instructions | "다시 시도해 주세요" instead of "네트워크 오류 (ERR_CONNECTION_TIMEOUT)". Always show what to do next. |

**Design Principles for 장년부**:
- **Dignity**: Never condescend. Design for capability, not limitation.
- **Patience**: Allow unlimited time for missions. No pressure timers.
- **Confidence**: Clear confirmation at every step ("사진이 저장되었습니다" with checkmark).
- **Support**: In-app help accessible from every screen. "도움말" button always visible.
- **Fellowship**: Emphasize team/group play over individual competition. Pair with younger members as helpers.

---

### 1.3 Cross-Group Responsive Strategy

```
┌─────────────────────────────────────────────────────────────┐
│                    Age Group Detection Flow                  │
├─────────────────────────────────────────────────────────────┤
│  1. Admin assigns player to department during registration  │
│  2. App loads department-specific theme (CSS custom props)  │
│  3. Theme controls: font-size, button-size, color-scheme,  │
│     animation-level, interaction-complexity, layout-mode    │
│  4. User can override individual settings in preferences    │
└─────────────────────────────────────────────────────────────┘
```

**CSS Custom Property Strategy**:
```css
/* Example: 유치부 theme */
:root[data-age-group="preschool"] {
  --btn-min-size: 80px;
  --font-size-body: 28px;
  --font-size-heading: 36px;
  --font-family: 'Jua', 'Apple SD Gothic Neo', sans-serif;
  --color-primary: #FF4444;
  --color-secondary: #FFD700;
  --spacing-gap: 24px;
  --border-radius: 20px;
  --icon-size: 64px;
  --animation-duration: 0.5s;
}

/* Example: 장년부 theme */
:root[data-age-group="adult"] {
  --btn-min-size: 52px;
  --font-size-body: 18px;
  --font-size-heading: 24px;
  --font-family: 'Noto Sans KR', 'Malgun Gothic', sans-serif;
  --color-primary: #2563EB;
  --color-secondary: #16A34A;
  --spacing-gap: 16px;
  --border-radius: 8px;
  --icon-size: 48px;
  --animation-duration: 0.3s;
}
```

### 1.4 Summary Comparison Table

| Property | 유치부 (4-6) | 아동부 (7-12) | 중고등부 (13-18) | 청년부 (19-30) | 장년부 (31+) |
|----------|-------------|-------------|---------------|-------------|-------------|
| Button Size | 80px+ | 60px+ | 44px+ | 44px+ | 52px+ |
| Font Body | 28pt+ | 22pt+ | 16pt | 16pt | 18pt+ |
| Font Heading | 36pt+ | 28pt+ | 20pt+ | 24pt+ | 24pt+ |
| Color Style | Bright primary | Vibrant | Dark/neon | Minimalist | High contrast |
| Contrast Ratio | AA (4.5:1) | AA (4.5:1) | AA (4.5:1) | AA (4.5:1) | AAA (7:1) |
| Interaction | Picture only | Icon + text | Full gesture | Full-featured | Simple tap |
| Icons | 64px filled | 48px filled | 24px outline | 20px line | 48px + label |
| Layout | Single col | 1-2 col grid | Bento grid | Responsive | Single col |
| Dark Mode | No | Optional | Default | Optional | No (high contrast) |
| Timer | No | Optional (generous) | Yes | Yes | No |
| Audio Cues | Mandatory | Helpful | Optional | Minimal | Optional |

---

## 2. Gamification Patterns

### 2.1 Overview of Gamification Strategy

The gamification system follows the **Octalysis Framework** (Yu-kai Chou), focusing on 4 core drives appropriate for a church context:

1. **Epic Meaning & Calling** — "You are on a mission from God to find hidden treasures of wisdom"
2. **Development & Accomplishment** — Badges, levels, progress bars
3. **Empowerment of Creativity & Feedback** — Multiple solution paths, personalized strategies
4. **Social Influence & Relatedness** — Team play, mentoring, shared celebration

Deliberately **minimized** drives (inappropriate for church context):
- **Scarcity & Impatience** — No artificial pay-to-win or time-gating
- **Loss & Avoidance** — No punishment mechanics; grace-based design
- **Unpredictability** — Minimal randomness; clear expectations

### 2.2 Pattern 1: Badges & Achievements

#### System Architecture
```
┌──────────────────────────────────────────────────┐
│                 Badge System                      │
├──────────────────────────────────────────────────┤
│  badge_id: string                                │
│  name_ko: string        // Korean name           │
│  name_en: string        // English name           │
│  icon_url: string       // SVG or Lottie path    │
│  category: enum         // see categories below  │
│  tier: bronze|silver|gold|platinum               │
│  earn_condition: JSON   // criteria definition    │
│  points_value: number   // bonus points on earn  │
│  rarity: common|uncommon|rare|epic|legendary     │
│  description_ko: string                          │
│  unlocked_at: timestamp | null                   │
└──────────────────────────────────────────────────┘
```

#### Badge Categories
- **Exploration** (탐험): Discovery-based achievements
- **Scholar** (학자): Knowledge and Bible study achievements
- **Speed** (속도): Time-based achievements
- **Social** (교제): Team and community achievements
- **Seasonal** (절기): Church calendar achievements
- **Special** (특별): Rare, event-specific achievements

#### Visual Design
- **Style**: Flat design with subtle depth (soft shadow), consistent circular frame
- **States**: Locked (grayscale silhouette), Unlocked (full color with shine animation), New (pulsing glow)
- **Size**: 96x96px display, 48x48px list/grid, SVG for scalability
- **Animation**: Lottie animation on unlock (1.5s celebration), idle shimmer for rare badges
- **Age Adaptation**:
  - 유치부: Large (128px), cartoon style, star-shaped frame, confetti on earn
  - 아동부: Medium (96px), vibrant colors, shield-shaped frame, sparkle effect
  - 중고등부: Standard (80px), modern flat design, hexagonal frame, subtle glow
  - 청년부: Compact (64px), minimalist line art, circular frame, clean animation
  - 장년부: Large (96px), traditional design, scroll-shaped frame, gentle animation

### 2.3 Pattern 2: Collection Album (보물 도감)

#### Concept
A visual grid displaying all discovered treasures, functioning as a "Pokedex" for Bible treasures. Each treasure has a detail card with 3D model preview, discovery info, and related Bible passage.

#### UI Structure
```
┌─────────────────────────────────────────────┐
│  보물 도감  (Treasure Album)    [12/30] 40%  │
├─────────────────────────────────────────────┤
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐  │
│  │ ★✓  │ │ ★✓  │ │ ★?  │ │  ?  │ │  ?  │  │
│  │노아방│ │다윗별│ │ ??? │ │ ??? │ │ ??? │  │
│  │ 주   │ │     │ │     │ │     │ │     │  │
│  └─────┘ └─────┘ └─────┘ └─────┘ └─────┘  │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐  │
│  │ ★✓  │ │  ?  │ │  ?  │ │  ?  │ │  ?  │  │
│  │십자가│ │ ??? │ │ ??? │ │ ??? │ │ ??? │  │
│  └─────┘ └─────┘ └─────┘ └─────┘ └─────┘  │
│                                             │
│  ████████████░░░░░░░░  40% Complete         │
└─────────────────────────────────────────────┘
```

#### Detail Modal (on treasure tap)
```
┌─────────────────────────────────────────────┐
│                   ← 닫기                     │
│                                             │
│         ┌───────────────────┐               │
│         │                   │               │
│         │   [3D Model with  │               │
│         │    touch-rotate]  │               │
│         │                   │               │
│         └───────────────────┘               │
│      ↻ Drag to rotate  |  ⊕ Zoom           │
│                                             │
│  노아의 방주 (Noah's Ark)                     │
│  ─────────────────────────                   │
│  📖 창세기 6:14                               │
│  "너는 고페르 나무로 너를 위하여 방주를 만들고..."   │
│                                             │
│  🏆 발견일: 2026-03-26                        │
│  📍 본당 2층 교육관                            │
│  ⏱ 소요시간: 3분 24초                          │
│                                             │
│  [ 성경 본문 읽기 ]  [ 공유하기 ]               │
└─────────────────────────────────────────────┘
```

#### 3D Viewer Implementation
- **Library**: Three.js (lightweight) or `<model-viewer>` web component (Google)
- **Format**: glTF 2.0 (.glb) — compact, web-optimized, widely supported
- **Interaction**: Touch-drag to rotate, pinch to zoom, auto-rotate when idle
- **Performance**: Lazy-load 3D models only when detail modal opens; show 2D thumbnail in grid
- **Fallback**: Static image with rotation indicator for low-end devices
- **Age Adaptation**:
  - 유치부: Auto-rotate only, no manual control, larger model, sparkle particles
  - 아동부: Touch-rotate enabled, bounce animation on load
  - 중고등부/청년부: Full interaction (rotate, zoom, pan)
  - 장년부: Auto-rotate with simple rotate button, no pinch-zoom (confusing)

### 2.4 Pattern 3: Hint System

*Detailed in [Section 4](#4-hint-system-design).*

### 2.5 Pattern 4: Leaderboard (리더보드)

#### Types
1. **Individual Leaderboard** (개인 순위)
   - Ranked by total points
   - Top 10 displayed, own rank always visible
   - Real-time updates via Supabase Realtime subscriptions

2. **Team Leaderboard** (팀 순위)
   - Teams formed by department or custom grouping
   - Combined team score (sum of member points)
   - Team name + avatar customization
   - Emphasizes cooperation over individual glory

3. **Mission-Specific Leaderboard** (미션별 순위)
   - Fastest completion time per treasure/mission
   - "First to Find" recognition
   - Resets per event

#### TV Display Mode (대형 화면)
```
┌─────────────────────────────────────────────────────────┐
│           🏆 보물찾기 실시간 순위 🏆                       │
│                                                         │
│   팀 순위                    │  최근 발견                 │
│  ─────────                  │  ────────                 │
│  🥇 믿음팀    1,250 pts     │  민준이 → 노아의 방주 🎉    │
│  🥈 소망팀      980 pts     │  서연이 → 다윗의 별 ⭐      │
│  🥉 사랑팀      870 pts     │  지호 → 모세의 지팡이 🌟    │
│  4. 기쁨팀      650 pts     │                           │
│  5. 평화팀      420 pts     │  전체 진행률: 67%          │
│                             │  ██████████░░░░░          │
│  발견된 보물: 20/30         │  남은 시간: 45:32          │
└─────────────────────────────────────────────────────────┘
```

#### Implementation Notes
- **Realtime**: Supabase Realtime channels for instant score updates
- **Polling Fallback**: 10-second interval for devices that fail WebSocket connection
- **TV Display**: Dedicated `/tv` route, auto-fullscreen, 60fps animation for score changes
- **Privacy**: Display nickname only (never real name) on public screens. Age-group filter to prevent cross-group comparison.
- **Anti-Gaming**: Rate-limit score submissions; server-side validation of all point awards

### 2.6 Pattern 5: Sound Effects

*Detailed in [Section 10](#10-sound-effect--haptic-strategy).*

### 2.7 Pattern 6: Haptic Feedback

*Detailed in [Section 10](#10-sound-effect--haptic-strategy).*

### 2.8 Pattern 7: Streaks & Combos

#### Evaluation for Church Context

**Pros**:
- Encourages consistent participation across multiple sessions/Sundays
- Creates positive anticipation ("Come back next week to keep your streak!")
- Natural connection to regular church attendance

**Cons**:
- May create guilt/anxiety if streak is broken (incompatible with grace theology)
- Families who miss Sunday due to illness/travel should not feel penalized
- Competitive streak-chasing could distract from worship

#### Recommendation: **Modified Implementation — "Blessings" (축복) System**

Instead of traditional streaks with loss penalties, implement a **"Blessings" accumulation** model:

| Feature | Traditional Streak | Blessings System (Recommended) |
|---------|-------------------|-------------------------------|
| Consecutive participation | Streak count + multiplier | "축복 나무" (Blessing Tree) grows |
| Missed session | Streak resets to 0 | Tree stays, no growth (no loss) |
| Reward structure | Escalating multiplier | Bonus fruit appears on tree |
| Visual metaphor | Fire/flame (competitive) | Growing tree (nurturing) |
| Theology alignment | Performance-based | Grace-based |

#### Combo System for Within-Session Play
- **Consecutive correct answers**: 2x → 3x → 5x point multiplier
- **Rapid discoveries** (within 2 minutes): "Combo!" bonus
- **Team sync** (multiple team members find within 30 seconds): "Teamwork!" bonus
- Visual: Combo counter with escalating animation intensity
- Resets at end of each mission (not punitive between sessions)

### 2.9 Pattern 8: Progress Bar

#### Types of Progress

1. **Overall Event Progress**: `[████████░░░░░░] 53% — 16/30 treasures found`
2. **Current Mission Progress**: Step indicator for multi-part missions
3. **Team Progress**: Comparative bar showing all teams
4. **Personal Journey**: "Your treasure map is 73% complete"

#### Visual Design
- **Style**: Rounded bar with gradient fill (matches age-group color scheme)
- **Animation**: Smooth fill animation (CSS transition 0.5s ease)
- **Milestones**: Markers at 25%, 50%, 75%, 100% with celebration triggers
- **Age Adaptations**:
  - 유치부: Treasure map that "unrolls" as progress increases, with animated character walking the path
  - 아동부: Standard bar with emoji milestones (⭐🏆🎉👑)
  - 중고등부: Minimal numeric percentage + thin progress bar
  - 청년부: Clean pie chart or radial progress
  - 장년부: Large bar with clear percentage number and "N/M 완료" text

---

## 3. Five Mission Types with Age Adaptations

### 3.1 Mission Type A: Quiz (퀴즈)

#### Sub-Types

**A1: Multiple Choice (객관식)**
```
┌────────────────────────────────────────┐
│  Q. 노아의 방주에 동물은 몇 쌍씩         │
│     들어갔나요?                          │
│                                        │
│  ┌──────────────────────────────────┐  │
│  │  ① 1쌍씩                        │  │
│  └──────────────────────────────────┘  │
│  ┌──────────────────────────────────┐  │
│  │  ② 2쌍씩                   ✓    │  │
│  └──────────────────────────────────┘  │
│  ┌──────────────────────────────────┐  │
│  │  ③ 3쌍씩                        │  │
│  └──────────────────────────────────┘  │
│  ┌──────────────────────────────────┐  │
│  │  ④ 5쌍씩                        │  │
│  └──────────────────────────────────┘  │
│                                        │
│  ⏱ 00:23 / 00:30                      │
│  ████████████████████░░░░░░            │
└────────────────────────────────────────┘
```

- **Options**: 4 choices (3 for 유치부)
- **Timer**: Configurable per event (default: 30s for 중고등부/청년부, 60s for 아동부, none for 유치부/장년부)
- **Feedback**: Immediate — correct answer highlighted green with explanation, wrong answer in red with correct answer shown
- **Scoring**: Base 100 pts + time bonus (faster = more points, max +50 pts)
- **Bible Reference**: Always shown after answering (e.g., "창세기 7:2 참조")

**A2: OX / True-False (OX 퀴즈)**
```
┌────────────────────────────────────────┐
│                                        │
│  예수님은 베들레헴에서                    │
│  태어나셨다.                             │
│                                        │
│  ┌───────────┐    ┌───────────┐        │
│  │           │    │           │        │
│  │     ⭕    │    │     ❌    │        │
│  │           │    │           │        │
│  └───────────┘    └───────────┘        │
│                                        │
└────────────────────────────────────────┘
```

- **Buttons**: Extra large O/X buttons (유치부: 120px, others: 80px)
- **Statements**: Simple, declarative sentences
- **Age Adaptation**:
  - 유치부: Picture-based ("이 그림은 노아의 방주일까요? ⭕❌"), audio reads statement
  - 아동부: Short sentence with key word highlighted
  - 중고등부+: Can include nuanced theological statements

**A3: Short Answer (단답형)**
```
┌────────────────────────────────────────┐
│                                        │
│  Q. 예수님의 열두 제자 중               │
│     세리 출신인 제자의 이름은?           │
│                                        │
│  ┌──────────────────────────────────┐  │
│  │  마태                            │  │
│  └──────────────────────────────────┘  │
│                                        │
│  [ 확인 ]                              │
│                                        │
└────────────────────────────────────────┘
```

- **Input**: Text field with Korean keyboard (한글 자판)
- **Matching Algorithm**: Fuzzy matching with Korean jamo decomposition (see Section 3.1.1)
- **Tolerance**: Accept common variations (e.g., "마태" = "마태오" = "맛태")
- **Age Restriction**: Not used for 유치부 (cannot type). Optional for 아동부 with simplified answers (1-2 syllables).

#### 3.1.1 Korean Fuzzy Matching Algorithm

Korean text matching requires special handling due to Hangul's compositional nature (초성+중성+종성 = syllable block).

**Algorithm Steps**:
1. **Normalize**: Remove spaces, convert to lowercase (for mixed Korean/English)
2. **Jamo Decomposition**: Decompose each syllable into cho/jung/jong components
   - "마태" → [ㅁ,ㅏ,null,ㅌ,ㅐ,null]
   - Uses Unicode Hangul Syllables block algorithm: `code = (cho*21 + jung)*28 + jong + 0xAC00`
3. **Levenshtein Distance**: Calculate edit distance on decomposed jamo sequence
4. **Threshold**: Accept if edit distance ≤ 2 (configurable) at jamo level
5. **Common Aliases**: Pre-defined alias map for Bible names (e.g., 마태=마태오=마타이)

**JavaScript Library Recommendation**: `hangul-js` or custom implementation using Unicode Hangul Syllables algorithm:
```javascript
// Hangul syllable decomposition
function decompose(char) {
  const code = char.charCodeAt(0) - 0xAC00;
  if (code < 0 || code > 11171) return [char];
  const cho = Math.floor(code / 588);
  const jung = Math.floor((code % 588) / 28);
  const jong = code % 28;
  return [CHO[cho], JUNG[jung], jong ? JONG[jong] : null].filter(Boolean);
}
```

#### Age Adaptations for Quiz

| Aspect | 유치부 | 아동부 | 중고등부 | 청년부 | 장년부 |
|--------|--------|--------|---------|--------|--------|
| Question type | Picture OX only | OX + Easy MC | All 3 types | All 3 types | MC + OX |
| Options count | 2 (OX) | 3 (MC) | 4 (MC) | 4 (MC) | 3-4 (MC) |
| Timer | None | 60s (optional) | 30s | 30s | None |
| Text length | 1 line + picture | 2-3 lines | Full paragraph | Full paragraph | 2-3 lines, large font |
| Audio support | Auto-read | Read button | None | None | Read button |
| Point penalty | None | None | -10 per wrong | -10 per wrong | None |
| Hint available | Always (free) | Yes (-5 pts) | Yes (-10 pts) | Yes (-10 pts) | Always (free) |

---

### 3.2 Mission Type B: Photo Capture (사진 촬영)

#### Flow
```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  Mission  │───▶│  Camera  │───▶│  Preview  │───▶│  Submit  │
│  Brief    │    │  Capture │    │  Confirm  │    │  Upload  │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
     │                │               │               │
     ▼                ▼               ▼               ▼
  "Find the       Open device    Show captured    Upload to
   cross in       camera via     photo + "이 사진  Supabase
   the 교육관"    <input         을 제출할까요?"    Storage →
                  capture>       [재촬영] [제출]    record URL
```

#### Technical Implementation
- **Camera Access**: HTML5 `<input type="file" accept="image/*" capture="environment">` for maximum compatibility
- **Preview**: Canvas-based preview with option to retake
- **Upload**: Supabase Storage bucket `treasure-photos/{event_id}/{player_id}/{treasure_id}.webp`
- **Image Processing**: Client-side resize to max 1920px width, convert to WebP (80% quality) before upload to minimize bandwidth
- **EXIF Stripping**: Remove GPS and personal metadata before upload (개인정보보호법 compliance)
- **Storage Estimate**: ~200KB per photo × 30 treasures × 100 players = ~600MB per event

#### Prompt Types
1. **Location Photo**: "이 장소에서 사진을 찍으세요" (Take a photo at this location)
2. **Object Photo**: "십자가를 찾아 사진을 찍으세요" (Find the cross and photograph it)
3. **Selfie**: "이 장소에서 셀카를 찍으세요" (Take a selfie at this location)
4. **Creative**: "이 성경 이야기를 표현하는 포즈를 찍으세요" (Strike a pose representing this Bible story)

#### Age Adaptations

| Aspect | 유치부 | 아동부 | 중고등부 | 청년부 | 장년부 |
|--------|--------|--------|---------|--------|--------|
| Camera UI | One big button with camera icon | Standard camera | Standard + filters | Full featured | Simplified, large shutter button |
| Guidance | Animated character shows camera frame | Text prompt + example image | Text prompt | Text prompt | Step-by-step with screenshots |
| Review | Auto-cute frame overlay | Optional sticker overlay | Raw photo | Raw photo | Large preview + "확인" button |
| Privacy | Parent/leader must assist | Self | Self | Self | Self/with helper |
| Verification | None (fun only) | Optional manual review | Auto (AI image recognition, future) | Auto | None |

---

### 3.3 Mission Type C: Video Viewing (영상 시청)

#### Flow
```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  Video    │───▶│  Watch   │───▶│ Follow-up│───▶│ Complete │
│  Intro    │    │  Video   │    │ Question │    │  ✓       │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
```

#### Video Player Specifications
- **Source Options**:
  1. YouTube embed (`<iframe>` with youtube-nocookie.com for privacy)
  2. Direct video file (Supabase Storage, HLS streaming for large files)
- **Completion Tracking**:
  - YouTube: Use YouTube IFrame API `onStateChange` event to detect `YT.PlayerState.ENDED`
  - Direct: HTML5 video `ended` event + periodic progress tracking via `timeupdate`
  - Minimum watch requirement: Configurable (e.g., 80% of video length)
  - Anti-skip: Follow-up question is randomly selected from pool, requiring actual viewing
- **Controls**: Play/pause, seek bar (disable for anti-skip mode), volume, fullscreen
- **Duration**: Recommended max 3 min (유치부: 1 min, 아동부: 2 min, others: 3 min)

#### Age Adaptations

| Aspect | 유치부 | 아동부 | 중고등부 | 청년부 | 장년부 |
|--------|--------|--------|---------|--------|--------|
| Max duration | 60s | 120s | 180s | 180s | 180s |
| Auto-play | Yes | No (tap to play) | No | No | No |
| Skip allowed | Yes (no penalty) | After 50% | No | No | Yes |
| Follow-up | Picture-based OX | Simple MC | Standard MC | Standard MC + short answer | Simple MC |
| Subtitles | Large, auto-display | Available | Available | Available | Large, auto-display |
| Controls | Play/pause only | Standard | Standard | Standard | Play/pause + replay only |

---

### 3.4 Mission Type D: Bible Recitation (성경 암송)

#### Flow
```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  Display  │───▶│  Study   │───▶│  Recite  │───▶│  Score   │
│  Verse    │    │  Time    │    │  (input) │    │  Result  │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
```

#### Verse Display
```
┌────────────────────────────────────────┐
│  📖 요한복음 3:16                       │
│                                        │
│  "하나님이 세상을 이처럼 사랑하사         │
│   독생자를 주셨으니 이는 그를             │
│   믿는 자마다 멸망하지 않고               │
│   영생을 얻게 하려 하심이라"              │
│                                        │
│  ⏱ 암기 시간: 02:00                     │
│                                        │
│  [ 준비되었어요! ]                       │
└────────────────────────────────────────┘
```

#### Input Methods
1. **Text Input** (default): Type the verse from memory
   - Jamo-level fuzzy matching (see Section 3.1.1)
   - Scoring: percentage of correctly matched characters
   - Accept 90%+ match for full credit, 70-89% for partial

2. **Audio Recording** (optional, future feature):
   - Web Audio API + MediaRecorder for recording
   - Whisper API (OpenAI) or Google Cloud Speech-to-Text for Korean STT
   - Convert speech to text, then compare with fuzzy matching
   - Privacy: Audio processed client-side or deleted immediately after transcription

#### Scoring Algorithm
```
Base Score = (matched_jamo / total_jamo) * 100
Time Bonus = max(0, (time_limit - time_taken) / time_limit * 30)
Final Score = Base Score + Time Bonus

Grade:
  A+ (95-100): "완벽한 암송!" — Full points + bonus badge progress
  A  (90-94):  "훌륭해요!" — Full points
  B  (80-89):  "잘했어요!" — 80% points
  C  (70-79):  "괜찮아요, 다시 도전!" — 60% points
  F  (<70):    "다시 한번 읽어볼까요?" — Retry encouraged, 30% points
```

#### Age Adaptations

| Aspect | 유치부 | 아동부 | 중고등부 | 청년부 | 장년부 |
|--------|--------|--------|---------|--------|--------|
| Verse length | 1 short phrase (5-10 syllables) | 1 verse (15-30 syllables) | 1-2 verses | 2-3 verses | 1 verse |
| Study time | Unlimited | 3 min | 2 min | 1.5 min | 3 min |
| Input method | Touch words in order (word bank) | Text input (simple) | Text input | Text input or audio | Text input (large keyboard) |
| Passing grade | Correct word order | 70%+ | 85%+ | 90%+ | 70%+ |
| Hints during recitation | Show first letter of each word | Show first 2 jamo | None | None | Show first word of each line |
| Audio assistance | Full verse audio playback | Audio playback | None | None | Audio playback |

**유치부 Word-Bank Recitation UI**:
```
┌────────────────────────────────────────┐
│  Put the words in order:               │
│                                        │
│  "_____ 이 _____ 을 이처럼 _____ 하사" │
│                                        │
│  ┌───────┐ ┌───────┐ ┌───────┐        │
│  │ 사랑  │ │ 세상  │ │하나님 │        │
│  └───────┘ └───────┘ └───────┘        │
│                                        │
│  (Drag words to correct positions)     │
└────────────────────────────────────────┘
```

---

### 3.5 Mission Type E: Mini-Game (미니게임)

#### Game Types

**E1: Catch Falling Items (떨어지는 아이템 잡기)**
- Items fall from top of screen; player taps or drags basket to catch
- Bible-themed: Catch manna, fish, grapes; avoid bad items
- Scoring: +10 per good item, -5 per bad item, time bonus
- Technical: HTML5 Canvas, requestAnimationFrame, touch/mouse events
- Difficulty scaling: Speed increases, more bad items, narrower basket

**E2: Tap Sequence Memory (순서 기억하기)**
- Simon Says-style: Light up tiles in a pattern, player repeats
- Bible-themed: Tiles labeled with creation days, plagues, disciples
- Scoring: Points per correct sequence, escalating difficulty
- Technical: CSS animations for tile highlights, audio cues per tile

**E3: Drag-and-Drop Puzzle (퍼즐 맞추기)**
- Rearrange puzzle pieces to form a Bible scene image
- Variants: Jigsaw (4-16 pieces by age), timeline ordering, map matching
- Scoring: Base points + time bonus for completion
- Technical: Touch drag events, snap-to-grid, visual feedback on correct placement

**E4: Word Search / Crossword (단어 찾기)**
- Find hidden Bible words in a letter grid
- Korean adaptation: Use jamo or full syllable grid
- Scoring: Points per word found, bonus for finding all
- Only for 아동부 and above (requires reading)

#### Age Adaptations for Mini-Games

| Game | 유치부 | 아동부 | 중고등부 | 청년부 | 장년부 |
|------|--------|--------|---------|--------|--------|
| Catch Items | Slow speed, large items, no bad items | Medium speed, some bad items | Fast, many bad items | Fast, complex patterns | Medium speed, large items |
| Memory | 3-step max | 5-step max | 8-step max | 10-step max | 5-step max |
| Puzzle | 4 pieces, large | 9 pieces | 16 pieces | 16-25 pieces | 6-9 pieces, large |
| Word Search | Not available | 5x5 grid, 3 words | 8x8 grid, 6 words | 10x10 grid, 8 words | 6x6 grid, 4 words, large font |
| Timer | None | 60s | 45s | 30s | None |
| Lives/Retries | Unlimited | 3 lives | 2 lives | 1 life | Unlimited |

#### Technical Framework
- **Recommended**: Phaser.js (lightweight HTML5 game framework) for complex mini-games, or vanilla Canvas for simpler ones
- **Performance Target**: 60fps on mid-range Android devices (Samsung Galaxy A series)
- **Asset Loading**: Lazy-load game assets only when mini-game is selected
- **Scoring Server**: All scores validated server-side (Supabase Edge Function) to prevent cheating

---

## 4. Hint System Design

### 4.1 Three-Tier Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    HINT SYSTEM                           │
├─────────────┬──────────────┬───────────────────────────┤
│   Tier 1    │    Tier 2    │         Tier 3            │
│   (Free)    │  (-10 pts)   │       (-25 pts)           │
├─────────────┼──────────────┼───────────────────────────┤
│  Distance   │  Directional │     Text Clue             │
│  Bar        │  Arrow       │     (Admin-written)       │
│  "뜨거워요!" │  ← 방향 화살표│     "2층 복도 끝 창문 옆"  │
└─────────────┴──────────────┴───────────────────────────┘
```

### 4.2 Tier 1: Distance Bar (무료 — Free)

#### Concept
A "hot/cold" distance indicator that updates in real-time as the player moves.

#### UI Mockup
```
┌──────────────────────────────────────────┐
│                                          │
│    🧊 차가워요...  ←━━━━━━━►  뜨거워요! 🔥  │
│    ░░░░░░░░░░░░░████████████████████     │
│                                          │
│    현재 거리: 약 15m                      │
│                                          │
└──────────────────────────────────────────┘
```

#### Specifications
- **Visual**: Gradient bar from blue (#3B82F6, cold) to red (#EF4444, hot)
- **Text Labels**:
  - \> 50m: "아주 차가워요... 🧊❄️" (Very cold)
  - 30-50m: "차가워요... 🧊" (Cold)
  - 15-30m: "미지근해요 🌡️" (Lukewarm)
  - 5-15m: "따뜻해요! ☀️" (Warm)
  - 2-5m: "뜨거워요! 🔥" (Hot)
  - < 2m: "펄펄 끓어요!! 🔥🔥🔥" (Boiling!)
- **Update Frequency**: Every 2 seconds (GPS) or real-time (Bluetooth beacon)
- **Distance Calculation**: Haversine formula for GPS coordinates
- **Precision**: Show approximate distance ("약 15m"), not exact (prevents gaming)

#### Age-Group Adaptations
- **유치부**: Animated character (e.g., 천사 캐릭터) shivers when cold, sweats when hot. Voice narration: "가까워지고 있어요!" Entire screen tints blue→red.
- **아동부**: Standard bar with emoji reactions + haptic pulse that increases with proximity
- **중고등부**: Minimal bar, numeric distance range, subtle haptic
- **청년부**: Thin progress indicator, no emoji, clean numeric display
- **장년부**: Large bar with clear text labels and distance in meters, high contrast

### 4.3 Tier 2: Directional Arrow (-10 points)

#### Concept
A compass-style arrow pointing toward the treasure's location.

#### UI Mockup
```
┌──────────────────────────────────────────┐
│                                          │
│              ↗️                           │
│           ╱                              │
│         ╱    보물이 이 방향에 있어요!       │
│       ◉                                  │
│                                          │
│    약 12m 떨어져 있어요                    │
│                                          │
│    [ -10 포인트가 차감되었습니다 ]          │
└──────────────────────────────────────────┘
```

#### Technical Implementation
- **Compass Heading**: Device orientation API (`DeviceOrientationEvent`) for compass heading
- **Bearing Calculation**: `Math.atan2(sin(Δlong)*cos(lat2), cos(lat1)*sin(lat2) - sin(lat1)*cos(lat2)*cos(Δlong))`
- **Arrow Rotation**: CSS `transform: rotate(Xdeg)` updated at 10Hz
- **Fallback**: If device orientation unavailable, show static cardinal direction text ("북쪽 방향")

#### Age-Group Adaptations
- **유치부**: Large animated character pointing the way, voice says "이쪽이에요!"
- **아동부**: Colorful compass arrow with distance label
- **중고등부**: Clean vector arrow with bearing degrees
- **청년부**: Minimal directional indicator
- **장년부**: Large arrow with explicit text "오른쪽으로 가세요" and distance

### 4.4 Tier 3: Text Clue (-25 points)

#### Concept
A human-written text clue provided by the event administrator during treasure placement.

#### UI Mockup
```
┌──────────────────────────────────────────┐
│                                          │
│  💡 힌트                                  │
│  ─────                                   │
│                                          │
│  "본당 2층 교육관으로 올라가세요.           │
│   복도 끝 창문 옆 책장 위에               │
│   무언가가 숨겨져 있어요!"                 │
│                                          │
│  📸 참고 사진:                             │
│  ┌──────────────────────┐                │
│  │  [Location Photo]    │                │
│  └──────────────────────┘                │
│                                          │
│  [ -25 포인트가 차감되었습니다 ]           │
└──────────────────────────────────────────┘
```

#### Admin Interface for Clue Entry
```
{
  "clue_text_ko": "본당 2층 교육관 복도 끝 창문 옆 책장",
  "clue_image_url": "optional/path/to/hint-photo.webp",
  "difficulty_rating": 3,  // 1-5 scale
  "age_simplification": {
    "preschool": "2층에 올라가서 책장을 찾아보세요!",
    "children": "2층 교육관 복도 끝에 있는 창문 옆을 살펴보세요",
    "default": "본당 2층 교육관으로 올라가세요. 복도 끝 창문 옆 책장 위에 숨겨져 있습니다."
  }
}
```

#### Age-Group Adaptations
- **유치부**: Audio narration + simple illustration/photo. "위로 올라가서 책장을 찾아봐요!" Voice by animated character.
- **아동부**: Short text + photo. Key locations highlighted in color.
- **중고등부**: Text only, concise.
- **청년부**: Text only, may include cryptic/riddle element for extra challenge.
- **장년부**: Clear text, large font, optional photo reference.

### 4.5 Hint Usage Rules

| Rule | Value | Rationale |
|------|-------|-----------|
| Tier 1 availability | Always free, unlimited use | Keeps players engaged, prevents frustration |
| Tier 2 unlock | After 2 min at treasure location | Prevents immediate hint-seeking |
| Tier 3 unlock | After using Tier 2 or 5 min elapsed | Progressive revelation |
| Max hints per treasure | Unlimited (each tier once) | Never block progress |
| Point deduction display | Shown before confirming hint use | Informed consent on cost |
| Team hint sharing | One member's hint visible to all team | Encourages communication |
| 유치부/장년부 exception | All hints free | Remove any barrier to enjoyment |

---

## 5. Badge/Achievement System

### 5.1 Complete Badge Catalog (20 Badges)

#### Exploration Badges (탐험 배지)

| # | Badge Name (Ko) | Badge Name (En) | Icon | Earn Condition | Points | Rarity |
|---|----------------|-----------------|------|----------------|--------|--------|
| 1 | 첫 발견 | First Find | 🔍 | Find your first treasure | 50 | Common |
| 2 | 탐험가 | Explorer | 🗺️ | Find 5 treasures | 100 | Common |
| 3 | 모험가 | Adventurer | ⛺ | Find 10 treasures | 200 | Uncommon |
| 4 | 보물 사냥꾼 | Treasure Hunter | 💎 | Find 20 treasures | 500 | Rare |
| 5 | 보물왕 | Treasure King | 👑 | Find ALL treasures in one event | 1000 | Epic |

#### Mission Badges (미션 배지)

| # | Badge Name (Ko) | Badge Name (En) | Icon | Earn Condition | Points | Rarity |
|---|----------------|-----------------|------|----------------|--------|--------|
| 6 | 퀴즈 마스터 | Quiz Master | 🧠 | Answer 5 quizzes correctly | 150 | Uncommon |
| 7 | 퀴즈 천재 | Quiz Genius | 🎓 | Answer 10 quizzes correctly in a row | 300 | Rare |
| 8 | 사진작가 | Photographer | 📸 | Complete 5 photo missions | 150 | Uncommon |
| 9 | 성경 학자 | Bible Scholar | 📖 | Complete 3 Bible recitation missions | 200 | Uncommon |
| 10 | 성경 박사 | Bible Doctor | 📚 | Complete 10 Bible recitation missions with A+ grade | 500 | Rare |
| 11 | 게임 달인 | Game Master | 🎮 | Score top marks in 3 mini-games | 200 | Uncommon |

#### Speed Badges (속도 배지)

| # | Badge Name (Ko) | Badge Name (En) | Icon | Earn Condition | Points | Rarity |
|---|----------------|-----------------|------|----------------|--------|--------|
| 12 | 번개 | Lightning | ⚡ | Complete a mission in under 1 minute | 200 | Rare |
| 13 | 선두주자 | First to Find | 🏃 | Be the first player to find any treasure | 300 | Rare |

#### Social Badges (교제 배지)

| # | Badge Name (Ko) | Badge Name (En) | Icon | Earn Condition | Points | Rarity |
|---|----------------|-----------------|------|----------------|--------|--------|
| 14 | 팀 플레이어 | Team Player | 🤝 | Complete 5 missions as part of a team | 150 | Common |
| 15 | 도우미 | Helper | 💝 | Share a hint with another team member | 100 | Common |

#### Seasonal Badges (절기 배지)

| # | Badge Name (Ko) | Badge Name (En) | Icon | Earn Condition | Points | Rarity |
|---|----------------|-----------------|------|----------------|--------|--------|
| 16 | 부활절 헌터 | Easter Hunter | 🥚 | Complete Easter event | 300 | Rare |
| 17 | 성탄 탐험가 | Christmas Seeker | ⭐ | Complete Christmas event | 300 | Rare |
| 18 | VBS 챔피언 | VBS Champion | 🏆 | Complete all VBS missions | 500 | Epic |

#### Special Badges (특별 배지)

| # | Badge Name (Ko) | Badge Name (En) | Icon | Earn Condition | Points | Rarity |
|---|----------------|-----------------|------|----------------|--------|--------|
| 19 | 올빼미 | Night Owl | 🦉 | Participate in an evening event (after 6 PM) | 150 | Uncommon |
| 20 | 얼리버드 | Early Bird | 🐦 | First player to log in on event day | 200 | Rare |

### 5.2 Badge Tier System

Each exploration/mission badge has 4 tiers that progressively unlock:

| Tier | Frame | Effect | Requirements Multiplier |
|------|-------|--------|------------------------|
| Bronze (동) | Copper frame | Subtle shine | Base requirement |
| Silver (은) | Silver frame | Steady glow | 2x base |
| Gold (금) | Gold frame | Sparkle particles | 4x base |
| Platinum (백금) | Holographic frame | Rainbow shimmer + trail | 8x base |

Example: "탐험가" badge: Bronze (5 finds) → Silver (10) → Gold (20) → Platinum (40)

### 5.3 Collection Album UI

#### Grid View
```
┌──────────────────────────────────────────────────┐
│  🏆 나의 배지 컬렉션        15/20 배지 (75%)      │
│  ══════════════════════════════════════════       │
│                                                  │
│  [ 탐험 ]  [ 미션 ]  [ 속도 ]  [ 교제 ]  [ 전체 ] │
│                                                  │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐            │
│  │ 🔍✓  │ │ 🗺️✓  │ │ ⛺✓  │ │ 💎🔒 │            │
│  │첫 발견│ │탐험가 │ │모험가 │ │보물   │            │
│  │ ★★★  │ │ ★★☆  │ │ ★☆☆  │ │사냥꾼│            │
│  └──────┘ └──────┘ └──────┘ └──────┘            │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐            │
│  │ 🧠✓  │ │ 📸✓  │ │ 📖✓  │ │ ⚡✓  │            │
│  │퀴즈   │ │사진  │ │성경  │ │번개  │            │
│  │마스터 │ │작가  │ │학자  │ │      │            │
│  └──────┘ └──────┘ └──────┘ └──────┘            │
│                                                  │
│  ████████████████████████░░░░░░░  75%            │
│  다음 배지까지: 보물 3개 더 찾기                    │
└──────────────────────────────────────────────────┘
```

#### Badge Detail Modal
```
┌──────────────────────────────────────────┐
│                  ← 닫기                   │
│                                          │
│            ┌──────────────┐              │
│            │              │              │
│            │    🧠        │              │
│            │  [Gold Tier] │              │
│            │              │              │
│            └──────────────┘              │
│                                          │
│         퀴즈 마스터 (Quiz Master)          │
│         ─────────────────────            │
│         "성경 퀴즈의 달인!"                │
│                                          │
│  등급: ★★★ 금 (Gold)                     │
│  획득일: 2026-03-26                       │
│  희귀도: ★★☆ Uncommon                    │
│  보너스 포인트: +150                      │
│                                          │
│  진행 상황:                               │
│  Bronze ✓ → Silver ✓ → Gold ✓ → Platinum │
│  다음 등급: 퀴즈 20개 연속 정답 (12/20)    │
│  ████████████░░░░░░░░  60%               │
│                                          │
│  [ 공유하기 ]                             │
└──────────────────────────────────────────┘
```

### 5.4 Notification Design

When a badge is earned, display a full-screen celebration overlay:

```
┌──────────────────────────────────────────┐
│                                          │
│            ✨  ✨  ✨  ✨                  │
│          ✨              ✨                │
│        ✨    배지 획득!    ✨              │
│          ✨              ✨                │
│            ✨  ✨  ✨  ✨                  │
│                                          │
│              🧠                           │
│         퀴즈 마스터                        │
│         Gold Tier                         │
│                                          │
│     "성경 퀴즈 5개를 맞혔어요!"            │
│          +150 포인트!                     │
│                                          │
│         [ 확인 ]  [ 공유 ]                │
│                                          │
└──────────────────────────────────────────┘
```

- **Duration**: Auto-dismiss after 5 seconds or on tap
- **Sound**: Achievement unlock chime (see Section 10)
- **Haptic**: Pattern vibration [100, 50, 100, 50, 200]
- **Animation**: Lottie celebration (confetti + sparkle, 2 seconds)

---

## 6. Tutorial/Onboarding per Age Group

### 6.1 유치부 (Preschool, 4-6): Animated Character Guide

#### Concept: "천사 안내원" (Angel Guide)
A friendly animated angel character guides the child through the app with voice narration and gestures.

#### Screens (3-4 total)

**Screen 1: Welcome**
```
┌──────────────────────────────────────────┐
│                                          │
│         ┌──────────────────┐             │
│         │                  │             │
│         │  [Angel waving]  │             │
│         │                  │             │
│         └──────────────────┘             │
│                                          │
│     "안녕! 나는 천사 루미야!              │
│      같이 보물을 찾으러 가자!"            │
│                                          │
│     🔊 (auto-playing voice narration)    │
│                                          │
│         [ 다음 ▶ ]  (large, bouncing)    │
│                                          │
└──────────────────────────────────────────┘
```

**Screen 2: How to Find Treasures**
```
┌──────────────────────────────────────────┐
│                                          │
│  ┌──────────────────────────────────┐    │
│  │  [Angel pointing at treasure     │    │
│  │   with sparkles animation]       │    │
│  └──────────────────────────────────┘    │
│                                          │
│     "보물이 숨어 있어!                    │
│      가까이 가면 화면이 빨개져!           │
│      빨간색이 되면 보물이 가까운 거야!"   │
│                                          │
│     🔊 (voice narration)                 │
│                                          │
│    [ ◀ 이전 ]        [ 다음 ▶ ]          │
└──────────────────────────────────────────┘
```

**Screen 3: Missions**
```
┌──────────────────────────────────────────┐
│                                          │
│  ┌──────────────────────────────────┐    │
│  │  [Angel doing quiz, taking photo,│    │
│  │   quick animated montage]        │    │
│  └──────────────────────────────────┘    │
│                                          │
│     "보물을 찾으면 재미있는 놀이를         │
│      할 수 있어! OX 퀴즈도 하고            │
│      사진도 찍고!"                        │
│                                          │
│     🔊 (voice narration)                 │
│                                          │
│    [ ◀ 이전 ]     [ 시작하기! 🎉 ]       │
└──────────────────────────────────────────┘
```

#### Implementation Notes
- Total screens: 3 (minimal cognitive load)
- Animation: Lottie or CSS animation, not video (faster loading)
- Voice: Pre-recorded Korean child-friendly narration (friendly female voice)
- Navigation: Large "다음" button with bouncing animation to draw attention
- Auto-advance: After 10 seconds if no interaction (with option to go back)
- Skip: Hidden (long-press bottom corner) — only for parents/leaders

---

### 6.2 아동부 (Children, 7-12): Interactive Tutorial

#### Concept: "Try It Yourself" with Encouragement
Hands-on tutorial where the child actually performs each action with guided prompts.

#### Flow (5 steps)

**Step 1**: "지도를 확인해봐요!" — Tap on a practice treasure on the map
**Step 2**: "가까이 가면 색이 변해요!" — Watch the distance bar animate (simulated)
**Step 3**: "보물을 찾았어요! 미션을 해볼까요?" — Complete a practice OX quiz
**Step 4**: "대단해! 포인트를 얻었어요!" — See points animation
**Step 5**: "준비 완료! 보물을 찾으러 가요!" — Tutorial complete

#### Design Elements
- **Spotlight overlay**: Dim everything except the target element
- **Tooltip bubbles**: Pointing at the next action with text instruction
- **Progress dots**: 5 dots at bottom showing current step
- **Encouragement messages**: "잘했어!", "멋져!", "천재인데?" after each successful step
- **Haptic feedback**: Light buzz on correct interaction
- **Skip button**: "건너뛰기" visible but not prominent (top right, small text)

---

### 6.3 중고등부 (Youth, 13-18): Quick Tips Overlay

#### Concept: Minimal, Skip-Friendly
2-3 translucent overlay screens with concise tips. Assumes digital natives who learn by doing.

#### Screens (2-3 total)

**Screen 1**: Map + distance indicator explanation (annotated screenshot style)
**Screen 2**: Mission types overview (icon grid with one-line descriptions)
**Screen 3** (optional): Team/leaderboard features

#### Design Elements
- **Style**: Translucent dark overlay (#000000CC) with white text and neon accent highlights
- **Skip button**: Prominent "건너뛰기" or "알겠어요" button at top right
- **Animation**: Subtle fade-in, no bouncing or childish effects
- **Total time**: Under 15 seconds if auto-advancing
- **Re-access**: "?" icon in settings to replay tips

---

### 6.4 청년부 (Young Adult, 19-30): Minimal Onboarding

#### Concept: Feature Discovery Through Use
No tutorial screens. Instead, contextual tooltips appear on first use of each feature.

#### Implementation
- **First map view**: Subtle tooltip "보물 위치가 지도에 표시됩니다" (auto-dismiss 3s)
- **First treasure approach**: Distance bar appears with brief label "가까워지고 있어요!"
- **First mission**: Minimal instruction text above mission content
- **First badge earn**: Brief explanation "배지를 모아보세요!"

#### Design Elements
- **Tooltip style**: Small, bottom-anchored, single line, dismiss on tap
- **Frequency**: Maximum 1 tooltip per screen, never repeated after first view
- **Storage**: `localStorage` flag per tooltip shown
- **"What's this?" link**: Available in settings for delayed onboarding if needed

---

### 6.5 장년부 (Adult, 31+): Step-by-Step Text Guide

#### Concept: Numbered Steps with Large Font
Clear, numbered instructions like a user manual. Patient, respectful, detailed.

#### Screens (5-6 total)

**Screen 1: Welcome**
```
┌──────────────────────────────────────────┐
│                                          │
│  보물찾기 사용 안내                        │
│  ═══════════════                         │
│  (1/5 단계)                              │
│                                          │
│  환영합니다!                              │
│                                          │
│  이 앱은 교회 안에 숨겨진                  │
│  보물을 찾는 게임입니다.                    │
│                                          │
│  화면의 안내를 따라                        │
│  천천히 진행하시면 됩니다.                   │
│                                          │
│                                          │
│        ┌──────────────────┐              │
│        │     다음 ▶       │              │
│        └──────────────────┘              │
│                                          │
│  ● ○ ○ ○ ○                              │
└──────────────────────────────────────────┘
```

**Screen 2: Map**
```
┌──────────────────────────────────────────┐
│  지도 사용법 (2/5 단계)                    │
│  ═══════════════                         │
│                                          │
│  ① 화면에 지도가 보입니다.                  │
│                                          │
│  ┌──────────────────────────┐            │
│  │  [Screenshot of map      │            │
│  │   with arrow pointing    │            │
│  │   to treasure icon]      │            │
│  └──────────────────────────┘            │
│                                          │
│  ② 빨간 표시가 보물 위치입니다.             │
│                                          │
│  ③ 표시를 누르면                           │
│    보물 정보가 나옵니다.                    │
│                                          │
│  ┌──────────┐  ┌──────────┐              │
│  │  ◀ 이전  │  │  다음 ▶  │              │
│  └──────────┘  └──────────┘              │
│  ● ● ○ ○ ○                              │
└──────────────────────────────────────────┘
```

*(Screens 3-5 follow similar pattern for: Finding treasures, Completing missions, Getting help)*

#### Design Elements
- **Font**: 20px body minimum, 28px heading
- **Numbering**: Every instruction numbered (①, ②, ③)
- **Screenshots**: Actual app screenshots with red arrows/circles pointing to key elements
- **Navigation**: Large "이전"/"다음" buttons, always visible
- **Progress**: Both dots AND text "(2/5 단계)" for clarity
- **Speed**: No auto-advance. User controls pace entirely.
- **Re-access**: "사용 안내" button always visible in app main menu
- **Print option**: Generate printable PDF of the guide for those who prefer paper

---

## 7. Competitor Analysis

### 7.1 Pokemon GO

| Aspect | Pokemon GO Implementation | Relevance to Our Project | Adoption Priority |
|--------|--------------------------|-------------------------|-------------------|
| **AR Camera** | Real-time AR overlay of Pokemon on camera feed | Our project uses AR for treasure visualization. Core feature. | HIGH |
| **Map Interface** | Real-world map with POIs, real-time position tracking | Our treasure map uses GPS positioning similarly. | HIGH |
| **Collection Album** | Pokedex — grid of all Pokemon with discovery status | Direct inspiration for our 보물 도감 (Treasure Album). | HIGH |
| **Proximity Detection** | Pokemon appear when player is within range | Our distance bar ("뜨거워요/차가워요") is simplified version. | HIGH |
| **Badges/Medals** | 100+ achievement medals with Bronze/Silver/Gold tiers | Our badge system follows same tier pattern (4 tiers). | HIGH |
| **Egg Hatching** | Walk-based unlocking (2km/5km/10km) | Could inspire "walk to unlock" bonus treasures for VBS. | MEDIUM |
| **Raid Battles** | Collaborative group challenges at specific locations | Maps to our team-based treasure hunting concept. | MEDIUM |
| **Daily Tasks** | Research tasks with rewards for daily play | Could inspire daily/weekly church engagement missions. | LOW |
| **AR+ Mode** | Advanced AR with surface detection, walking closer | Beyond current scope. Basic AR overlay sufficient. | LOW |
| **PvP Battles** | Player vs player competition | Not appropriate for church context. | NONE |

**Key Takeaways from Pokemon GO**:
1. The "collect them all" drive is extraordinarily powerful — our collection album must feel rewarding
2. Physical movement + digital reward creates unique engagement (43+ min average daily use at launch)
3. Social features (teams, raids) increased retention 3x over solo play
4. Simple core loop (find → catch → collect) is easy to learn, hard to master

### 7.2 Geocaching

| Aspect | Geocaching Implementation | Relevance to Our Project | Adoption Priority |
|--------|--------------------------|-------------------------|-------------------|
| **GPS Navigation** | Compass + map navigation to within 9m of cache | Our hint system Tier 1 (distance bar) + Tier 2 (direction arrow) | HIGH |
| **Hot/Cold Proximity** | App gets you "within 30 feet" then requires observation | Exact match for our proximity detection UX | HIGH |
| **Cache Types** | Traditional, Multi-Cache, Mystery/Puzzle, EarthCache | Inspires our 5 mission types with varying difficulty | HIGH |
| **Difficulty Rating** | 1-5 star rating for each cache | Our age-group difficulty adaptation serves same purpose | MEDIUM |
| **Hint System** | Admin-written hints available per cache | Direct match for our Tier 3 text hints | HIGH |
| **Logging** | Sign physical logbook + digital log | Our photo capture mission serves similar verification purpose | MEDIUM |
| **Trackables** | Objects that travel from cache to cache | Could inspire "traveling Bible verse" collectible concept | LOW |
| **Community** | Forum, messaging, shared tips | Our team chat and hint sharing features | MEDIUM |
| **Favorite Points** | Users rate best caches | Could let players rate favorite treasures post-event | LOW |
| **Premium Features** | Offline maps, all cache types | Not applicable (our app is free for church use) | NONE |

**Key Takeaways from Geocaching**:
1. The two-phase discovery (GPS approach → visual search) creates satisfying tension — our Tier 1→2→3 hints mirror this
2. Admin-written clues (our Tier 3) are essential for quality control
3. Difficulty ratings help manage expectations — our age-group system achieves this
4. The "treasure is real and physical" element matters — our AR overlay of 3D models compensates for digital-only treasures

### 7.3 Church-Specific Apps: PlayTours & GooseChase

#### PlayTours

| Aspect | PlayTours Features | Relevance | Adoption Priority |
|--------|-------------------|-----------|-------------------|
| **Mission Types** | Text, photo, video, audio, QR code, GPS check-in | Covers most of our mission types. Strong validation of our approach. | HIGH (validation) |
| **Bible Templates** | Pre-built Bible scavenger hunt templates | We build custom missions. Template system inspired by this. | MEDIUM |
| **GPS Check-in** | Location-based task completion | Core feature match for our treasure location verification. | HIGH |
| **No App Install** | Browser-based (PWA-like) | Validates our PWA decision — reduces friction enormously. | HIGH (validation) |
| **Team Chat** | In-app messaging for teams | Should consider for team coordination during events. | MEDIUM |
| **Leaderboard** | Real-time scoring | Matches our leaderboard design. | HIGH |
| **Pricing** | Free tier limited; paid per event | Our app is free (church internal use). Advantage. | N/A |

#### GooseChase

| Aspect | GooseChase Features | Relevance | Adoption Priority |
|--------|-------------------|-----------|-------------------|
| **EDU Version** | Specifically designed for education/classroom | Validates gamified learning in structured groups (like church departments) | HIGH (validation) |
| **Mission Variety** | Photo, video, text, GPS, mixed | Similar to our mission types. Validates breadth of approach. | HIGH (validation) |
| **Team Mode** | Individual or team competition | Matches our team play design. | HIGH |
| **Live Feed** | Real-time activity stream of submissions | Inspiration for our TV display mode live feed. | MEDIUM |
| **Reporting** | Post-event analytics dashboard | Could inspire admin analytics for our app. | LOW |
| **Scalability** | Handles large groups (100+ players) | We need to scale to church-wide events (100-300 people). | HIGH |

### 7.4 Competitive Advantage Summary

| Feature | Pokemon GO | Geocaching | PlayTours | GooseChase | **Our App** |
|---------|-----------|------------|-----------|------------|-------------|
| AR Visualization | ✅ Advanced | ❌ | ❌ | ❌ | ✅ Basic AR + 3D |
| Age-Group Adaptation | ❌ | ❌ | ❌ | Partial (EDU) | ✅ **5 age groups** |
| Bible Integration | ❌ | ❌ | Template only | ❌ | ✅ **Deep** |
| Korean Church Context | ❌ | ❌ | ❌ | ❌ | ✅ **Native** |
| Team/Department Play | Basic | ❌ | ✅ | ✅ | ✅ **Church 부서** |
| Seasonal Events | ❌ | ❌ | Template | ❌ | ✅ **절기 system** |
| Offline Capable | Partial | Premium | ❌ | ❌ | ✅ **PWA** |
| Free for Churches | ❌ | Premium | Paid/event | Paid | ✅ **Free** |
| 3D Treasure Collection | ✅ (3D Pokemon) | ❌ | ❌ | ❌ | ✅ **3D models** |
| Multi-Mission Types | ❌ (catch only) | Partial | ✅ | ✅ | ✅ **5 types** |
| Hint System | ❌ | Basic text | ❌ | ❌ | ✅ **3-tier** |

**Our unique differentiators**:
1. **Korean church-native**: Built specifically for Korean church 부서 structure
2. **5 age-group adaptive UI**: No competitor offers this level of age personalization
3. **Bible-deep integration**: Not just a Bible overlay — missions are Bible learning experiences
4. **Seasonal template system**: Ready-made for 부활절, 성탄절, VBS
5. **Free for churches**: No per-event pricing

---

## 8. Bible Quiz Bank Structure

### 8.1 Database Schema

```typescript
interface BibleQuiz {
  id: string;                    // UUID
  question: string;              // Question text (Korean)
  type: 'choice' | 'ox' | 'short';  // Question type
  options?: string[];            // For 'choice' type: 4 options
  answer: string;                // Correct answer (option text or true/false or text)
  answer_index?: number;         // For 'choice': 0-3 index of correct option
  explanation: string;           // Explanation shown after answering
  bible_ref: string;             // Bible reference (e.g., "창 6:14")
  bible_text?: string;           // Relevant Bible verse text
  difficulty: 'easy' | 'medium' | 'hard';
  category: string;              // Category code (see below)
  age_groups: string[];          // ['preschool','children','youth','young_adult','adult']
  tags?: string[];               // Additional tags for filtering
  image_url?: string;            // Optional illustration
  audio_url?: string;            // Optional audio narration (for 유치부)
  created_by: string;            // Admin who created
  created_at: string;            // ISO timestamp
  usage_count: number;           // Times used in events
  correct_rate: number;          // Historical correct answer rate (0-1)
}
```

### 8.2 Category System

| Category Code | Korean Name | English Name | Subcategories |
|--------------|------------|-------------|---------------|
| `OT_GENESIS` | 창세기 | Genesis | 천지창조, 노아, 아브라함, 요셉 |
| `OT_EXODUS` | 출애굽기 | Exodus | 모세, 10가지 재앙, 홍해, 십계명 |
| `OT_HISTORY` | 역사서 | Historical Books | 여호수아, 사사기, 사무엘, 열왕기 |
| `OT_PSALMS` | 시편 | Psalms | 다윗의 시, 찬양시, 감사시 |
| `OT_PROVERBS` | 잠언 | Proverbs | 지혜, 가르침, 교훈 |
| `OT_PROPHETS` | 선지서 | Prophets | 이사야, 예레미야, 다니엘 |
| `NT_GOSPELS` | 복음서 | Gospels | 예수님의 생애, 기적, 비유 |
| `NT_ACTS` | 사도행전 | Acts | 초대교회, 바울, 선교여행 |
| `NT_EPISTLES` | 서신서 | Epistles | 바울서신, 일반서신, 교리 |
| `NT_REVELATION` | 요한계시록 | Revelation | 종말론, 상징, 새 하늘과 새 땅 |

### 8.3 Difficulty Levels & Age Mapping

| Difficulty | Target Age Groups | Question Characteristics | Example |
|-----------|------------------|------------------------|---------|
| **Easy** | 유치부, 아동부 | Picture-based, well-known stories, simple facts, OX preferred | "노아의 방주에 비가 40일 동안 왔다. ⭕ or ❌?" |
| **Medium** | 중고등부 | Multi-sentence, requires recall of details, multiple choice | "예수님이 처음 행한 기적은 무엇인가요? ① 물 위를 걸음 ② 물을 포도주로 ③ 오병이어 ④ 나사로 살림" |
| **Hard** | 청년부, 장년부 | Theological understanding, cross-references, short answer option | "히브리서에서 믿음을 '바라는 것들의 실상이요 보이지 않는 것들의 증거'라고 정의한 장과 절은?" |

### 8.4 Recommended Quiz Count

| Category | Easy | Medium | Hard | Total |
|----------|------|--------|------|-------|
| 창세기 (Genesis) | 15 | 15 | 10 | 40 |
| 출애굽기 (Exodus) | 15 | 15 | 10 | 40 |
| 역사서 (Historical) | 10 | 15 | 10 | 35 |
| 시편 (Psalms) | 10 | 10 | 10 | 30 |
| 잠언 (Proverbs) | 10 | 10 | 10 | 30 |
| 선지서 (Prophets) | 10 | 10 | 10 | 30 |
| 복음서 (Gospels) | 20 | 20 | 15 | 55 |
| 사도행전 (Acts) | 10 | 10 | 10 | 30 |
| 서신서 (Epistles) | 10 | 10 | 10 | 30 |
| 요한계시록 (Revelation) | 5 | 10 | 10 | 25 |
| **Total** | **115** | **125** | **105** | **345** |

**Minimum Viable Product (MVP)**: 10 questions per category-difficulty combination = 300 questions minimum. The full recommended set of 345 questions provides adequate variety to avoid repetition across multiple events.

### 8.5 Sample Quiz Entries

#### Easy — 유치부/아동부

```json
{
  "id": "quiz-easy-gen-001",
  "question": "하나님이 세상을 만드시는 데 며칠이 걸렸나요?",
  "type": "choice",
  "options": ["3일", "5일", "6일", "7일"],
  "answer": "6일",
  "answer_index": 2,
  "explanation": "하나님은 6일 동안 세상을 만드시고 7일째 쉬셨어요! (창세기 2:2)",
  "bible_ref": "창 2:2",
  "difficulty": "easy",
  "category": "OT_GENESIS",
  "age_groups": ["preschool", "children"],
  "tags": ["천지창조", "숫자"]
}
```

#### Medium — 중고등부

```json
{
  "id": "quiz-med-gospel-001",
  "question": "예수님께서 '산상수훈'을 가르치신 내용이 기록된 복음서와 장은?",
  "type": "choice",
  "options": ["마태복음 5-7장", "마가복음 3-5장", "누가복음 8-10장", "요한복음 14-16장"],
  "answer": "마태복음 5-7장",
  "answer_index": 0,
  "explanation": "산상수훈은 마태복음 5-7장에 기록되어 있으며, 팔복, 주기도문, 금식 등의 가르침이 포함되어 있습니다.",
  "bible_ref": "마 5:1-7:29",
  "difficulty": "medium",
  "category": "NT_GOSPELS",
  "age_groups": ["youth", "young_adult"],
  "tags": ["산상수훈", "마태복음", "예수님의 가르침"]
}
```

#### Hard — 청년부/장년부

```json
{
  "id": "quiz-hard-epistle-001",
  "question": "바울이 '내가 그리스도와 함께 십자가에 못 박혔나니'라고 고백한 서신과 장절을 쓰시오.",
  "type": "short",
  "answer": "갈라디아서 2:20",
  "explanation": "갈라디아서 2:20 — '내가 그리스도와 함께 십자가에 못 박혔나니 그런즉 이제는 내가 사는 것이 아니요 오직 내 안에 그리스도께서 사시는 것이라'",
  "bible_ref": "갈 2:20",
  "difficulty": "hard",
  "category": "NT_EPISTLES",
  "age_groups": ["young_adult", "adult"],
  "tags": ["바울", "갈라디아서", "십자가", "신앙고백"]
}
```

### 8.6 Admin Quiz Management

Admins should be able to:
1. **Create**: Add new questions via form with all fields
2. **Import**: Bulk import from CSV/JSON file
3. **Select**: Pick specific questions for each event/treasure
4. **Auto-Select**: System randomly selects based on category, difficulty, age group, and usage_count (prefer least-used)
5. **Review Stats**: View correct_rate per question, identify too-easy or too-hard questions
6. **Edit**: Modify question text, options, and explanations
7. **Tag**: Add/remove tags for better categorization
8. **Retire**: Mark questions as inactive without deleting

---

## 9. Seasonal/Event Template System

### 9.1 Template Architecture

```typescript
interface EventTemplate {
  id: string;
  name_ko: string;
  name_en: string;
  season: 'easter' | 'christmas' | 'vbs' | 'custom';
  description: string;
  theme: {
    primary_color: string;
    secondary_color: string;
    accent_color: string;
    background_pattern: string;     // CSS pattern or image URL
    treasure_shape: string;         // e.g., 'egg', 'star', 'chest'
    treasure_3d_model: string;      // glTF model URL
    icon_set: string;               // Icon theme pack ID
    music_theme: string;            // Background music ID
  };
  default_settings: {
    duration_minutes: number;        // Default event duration
    max_teams: number;
    treasures_count: number;
    points_per_treasure: number;
    hint_cost_tier2: number;
    hint_cost_tier3: number;
    timer_per_mission: number;       // seconds
  };
  mission_presets: MissionPreset[];  // Pre-configured missions
  quiz_filter: {                     // Auto-select quiz criteria
    categories: string[];
    tags: string[];
    difficulty_distribution: {       // e.g., 40% easy, 40% medium, 20% hard
      easy: number;
      medium: number;
      hard: number;
    };
  };
  badge_unlocks: string[];           // Seasonal badge IDs that activate
  bible_passages: string[];          // Recommended scripture references
}
```

### 9.2 Easter Template (부활절)

```
┌──────────────────────────────────────────────┐
│  🥚 부활절 보물찾기 — "부활의 기쁨"            │
├──────────────────────────────────────────────┤
│                                              │
│  Theme Colors:                               │
│  ┌────┐ ┌────┐ ┌────┐ ┌────┐                │
│  │Pastel│ │Gold │ │White│ │Sky  │             │
│  │Pink │ │    │ │    │ │Blue│              │
│  │#FFB7│ │#FFD7│ │#FFF │ │#87CE│             │
│  │B2   │ │00  │ │FFF │ │EB  │              │
│  └────┘ └────┘ └────┘ └────┘                │
│                                              │
│  Treasure Shape: 🥚 Easter Egg              │
│  3D Model: Decorated egg with cross pattern  │
│  Background: Soft floral/lily pattern        │
│  Music: Gentle, uplifting Easter hymn remix  │
│                                              │
│  Recommended Bible Passages:                 │
│  • 마태복음 28:1-10 (부활 아침)                │
│  • 요한복음 11:25-26 ("나는 부활이요 생명이니") │
│  • 고린도전서 15:3-8 (부활의 증거)             │
│  • 로마서 6:4-5 (부활의 의미)                  │
│                                              │
│  Mission Presets:                            │
│  1. Quiz: 부활절 관련 성경 퀴즈                │
│  2. Photo: "십자가/부활 상징 찾아 촬영"         │
│  3. Recitation: 요한복음 11:25-26 암송         │
│  4. Video: 부활절 단편 영상 시청                │
│  5. Mini-game: 부활절 달걀 맞추기 게임          │
│                                              │
│  Default Settings:                           │
│  Duration: 60 min | Teams: 5 | Treasures: 12 │
│  Points/treasure: 100 | Hint costs: 10/25    │
│                                              │
│  Unlocks: 🥚 부활절 헌터 badge                │
└──────────────────────────────────────────────┘
```

### 9.3 Christmas Template (성탄절)

```
Theme: "별을 따라서" (Following the Star)
Colors: #C41E3A (Christmas Red), #1A5C2A (Pine Green), #FFD700 (Star Gold), #FFFEF0 (Snow White)
Treasure Shape: ⭐ Star (representing Star of Bethlehem)
3D Model: Golden star with subtle glow animation
Background: Snowfall particle effect + warm lighting
Music: Gentle Christmas carol instrumental

Recommended Bible Passages:
• 누가복음 2:1-20 (예수님의 탄생)
• 마태복음 2:1-12 (동방박사의 경배)
• 이사야 9:6 ("한 아이가 우리에게 났고")
• 요한복음 1:14 ("말씀이 육신이 되어")

Mission Presets:
1. Quiz: 성탄절 관련 퀴즈 (탄생 이야기, 인물)
2. Photo: "성탄 장식/트리 찾아 촬영"
3. Recitation: 이사야 9:6 암송
4. Video: 성탄절 메시지 영상
5. Mini-game: 선물 상자 맞추기 (memory game)

Default Settings:
Duration: 45 min | Teams: 6 | Treasures: 10
Points/treasure: 100 | Hint costs: 10/25

Unlocks: ⭐ 성탄 탐험가 badge
Special: Advent calendar mode (1 treasure per day for 24 days leading to Christmas)
```

### 9.4 VBS Template (여름성경학교)

```
Theme: Customizable (VBS curriculum theme-dependent)
Colors: Bright, energetic (customizable per VBS theme)
Treasure Shape: 📦 Treasure Chest (generic, works with any theme)
3D Model: Animated treasure chest that opens on discovery
Background: Dynamic (set by admin per VBS theme)
Music: Upbeat, energetic background track

Unique VBS Features:
• Multi-day event support (3-5 days)
• Day-specific treasure sets (new treasures each day)
• Cumulative team scoring across days
• Department-based teams (유치부 vs 아동부 vs 중고등부)
• Daily champion + overall champion
• Collaborative team goal (e.g., "Find 100 treasures together as a church!")

Mission Presets (per day):
Day 1: Introduction missions (easy, tutorial-like)
Day 2: Quiz + Photo missions (medium difficulty)
Day 3: Bible recitation + Video missions
Day 4: Mini-games + Speed challenges
Day 5: Grand finale — all mission types, hidden bonus treasures

Default Settings:
Duration: 90 min/day | Teams: 8 | Treasures: 8/day (40 total)
Points/treasure: 100 | Hint costs: 5/15 (lower for VBS)

Unlocks: 🏆 VBS 챔피언 badge
Special: "매일의 말씀" (Daily Verse) — required Bible passage each morning
```

### 9.5 Custom Event Template

For non-seasonal events (수련회, 친교회, 전도 행사, etc.):

```typescript
interface CustomTemplate extends EventTemplate {
  season: 'custom';
  admin_configurable: {
    theme_name: string;           // Admin names the event
    color_picker: boolean;        // Choose custom colors
    upload_background: boolean;   // Upload custom background image
    upload_treasure_model: boolean; // Upload custom 3D model
    custom_badges: Badge[];       // Create event-specific badges
    custom_quiz_import: boolean;  // Import custom quiz set
  };
  sharing: {
    exportable: boolean;          // Can export template for other churches
    template_marketplace: boolean; // Future: share templates between churches
  };
}
```

### 9.6 Template Reuse Flow

```
Admin Dashboard
    │
    ├── [새 행사 만들기]
    │       │
    │       ├── "템플릿 선택"
    │       │     ├── 부활절 🥚
    │       │     ├── 성탄절 ⭐
    │       │     ├── VBS 🏆
    │       │     ├── 직접 만들기 ✏️
    │       │     └── 이전 행사에서 복사 📋
    │       │
    │       └── "설정 커스터마이즈"
    │             ├── 보물 위치 설정 (지도에 핀)
    │             ├── 미션 배정 (퀴즈/사진/영상/암송/게임)
    │             ├── 힌트 작성
    │             ├── 시간/포인트 조정
    │             └── 팀 구성
    │
    └── [행사 시작] → Live Event
```

---

## 10. Sound Effect & Haptic Strategy

### 10.1 Sound Effect Map

| # | Event | Sound Description | Duration | Volume | Priority |
|---|-------|-------------------|----------|--------|----------|
| 1 | **Treasure Nearby** | Soft crystalline ping, pitch increases as distance decreases | 0.3s (repeating) | 40% | Medium |
| 2 | **Treasure Found** | Triumphant fanfare + sparkle cascade (ascending notes C-E-G-C) | 2.0s | 80% | High |
| 3 | **Mission Start** | Adventure horn call (short, motivating) | 0.8s | 60% | Medium |
| 4 | **Mission Complete** | Success chime — bright ascending arpeggio | 1.5s | 70% | High |
| 5 | **Badge Earned** | Achievement unlock — mystical reveal + chime + sparkle | 2.5s | 80% | High |
| 6 | **Correct Answer** | Bright "ding" — single clear bell tone | 0.5s | 60% | Medium |
| 7 | **Wrong Answer** | Soft low "boop" — gentle, non-punishing | 0.4s | 40% | Low |
| 8 | **Timer Warning** | Tick-tock with increasing tempo at <10 seconds | 0.5s (repeating) | 50% | Medium |
| 9 | **Timer Expired** | Gentle buzzer — not harsh, more "time's up" chime | 1.0s | 60% | Medium |
| 10 | **Hint Used** | Soft whispery chime — mysterious, hinting | 0.8s | 40% | Low |
| 11 | **Photo Captured** | Camera shutter click | 0.3s | 50% | Low |
| 12 | **Combo Active** | Rising synthesizer "power up" tone | 0.6s | 50% | Medium |
| 13 | **Leaderboard Update** | Subtle notification ping | 0.3s | 30% | Low |
| 14 | **Event Complete** | Grand finale — orchestral celebration + crowd cheering | 4.0s | 90% | High |

### 10.2 Howler.js Audio Sprite Strategy

#### Sprite File Structure
Combine all short sound effects into a single audio sprite file to minimize HTTP requests:

```javascript
// sound-sprite.js
import { Howl } from 'howler';

const gameSprite = new Howl({
  src: ['/audio/game-sprite.webm', '/audio/game-sprite.mp3'],
  sprite: {
    treasure_nearby:    [0,     300],    // 0.0s - 0.3s
    treasure_found:     [400,   2000],   // 0.4s - 2.4s
    mission_start:      [2500,  800],    // 2.5s - 3.3s
    mission_complete:   [3400,  1500],   // 3.4s - 4.9s
    badge_earned:       [5000,  2500],   // 5.0s - 7.5s
    correct_answer:     [7600,  500],    // 7.6s - 8.1s
    wrong_answer:       [8200,  400],    // 8.2s - 8.6s
    timer_warning:      [8700,  500],    // 8.7s - 9.2s
    timer_expired:      [9300,  1000],   // 9.3s - 10.3s
    hint_used:          [10400, 800],    // 10.4s - 11.2s
    photo_captured:     [11300, 300],    // 11.3s - 11.6s
    combo_active:       [11700, 600],    // 11.7s - 12.3s
    leaderboard_update: [12400, 300],    // 12.4s - 12.7s
    event_complete:     [12800, 4000],   // 12.8s - 16.8s
  },
  volume: 0.7,
  preload: true
});

// Usage
export function playSound(name: string, volume?: number) {
  const id = gameSprite.play(name);
  if (volume !== undefined) {
    gameSprite.volume(volume, id);
  }
  return id;
}
```

#### Audio File Specifications
- **Primary Format**: WebM/Opus (best quality-to-size ratio, supported by Chrome/Firefox/Edge)
- **Fallback Format**: MP3 (Safari/iOS compatibility)
- **Sample Rate**: 44.1 kHz
- **Channels**: Mono (stereo unnecessary for UI sounds, halves file size)
- **Total Sprite Size**: Target under 200KB for both formats combined
- **Creation Tool**: `audiosprite` npm package or `ffmpeg` for manual sprite creation

#### Audio Context Management
```javascript
// Handle mobile autoplay restrictions
document.addEventListener('touchstart', () => {
  if (Howler.ctx && Howler.ctx.state === 'suspended') {
    Howler.ctx.resume();
  }
}, { once: true });
```

### 10.3 Haptic Feedback Map

| # | Event | Vibration Pattern (ms) | Intensity | iOS Support |
|---|-------|----------------------|-----------|-------------|
| 1 | **Treasure Nearby** | [50] (repeating, faster as closer) | Light | ❌ No* |
| 2 | **Treasure Found** | [100, 50, 100, 50, 200] | Strong | ❌ No* |
| 3 | **Mission Complete** | [100, 30, 100] | Medium | ❌ No* |
| 4 | **Badge Earned** | [50, 30, 50, 30, 50, 30, 150] | Pattern | ❌ No* |
| 5 | **Correct Answer** | [30] | Light | ❌ No* |
| 6 | **Wrong Answer** | [100] | Short | ❌ No* |
| 7 | **Timer Warning** | [50, 50] (repeating) | Pulse | ❌ No* |
| 8 | **Button Press** | [20] | Micro | ❌ No* |
| 9 | **Combo Active** | [30, 20, 30, 20, 60] | Pattern | ❌ No* |

*\*iOS Safari does not support the Web Vibration API. Haptic feedback is Android-only. For iOS users, rely on sound effects as the primary feedback channel.*

#### Implementation
```javascript
// haptic.js
export function vibrate(pattern: number | number[]) {
  if ('vibrate' in navigator) {
    navigator.vibrate(pattern);
  }
  // iOS: silently fails — no error
}

// Predefined patterns
export const HAPTIC = {
  TREASURE_FOUND:  [100, 50, 100, 50, 200],
  MISSION_COMPLETE: [100, 30, 100],
  BADGE_EARNED:    [50, 30, 50, 30, 50, 30, 150],
  CORRECT:         [30],
  WRONG:           [100],
  TIMER_TICK:      [50, 50],
  BUTTON:          [20],
  COMBO:           [30, 20, 30, 20, 60],
};

// Proximity-based vibration for treasure approach
export function proximityPulse(distanceMeters: number) {
  if (distanceMeters > 50) return;
  const interval = Math.max(200, distanceMeters * 40); // Faster as closer
  vibrate([50]);
  setTimeout(() => proximityPulse(distanceMeters), interval);
}
```

### 10.4 Sound/Haptic Settings

Users should be able to control audio and haptic independently:

```
┌──────────────────────────────────────┐
│  ⚙️ 설정 — 소리 & 진동                │
│  ══════════════════                  │
│                                      │
│  🔊 효과음            ━━━━━━━━━●━━  80% │
│  🎵 배경음악          ━━━━━━●━━━━  60% │
│  📳 진동              [  ON  ] OFF   │
│  🔇 무음모드          ON  [  OFF  ]  │
│                                      │
│  ───────────────────────────────     │
│  ※ iPhone에서는 진동이 지원되지        │
│    않습니다.                          │
└──────────────────────────────────────┘
```

### 10.5 Age-Group Sound Adaptations

| Aspect | 유치부 | 아동부 | 중고등부 | 청년부 | 장년부 |
|--------|--------|--------|---------|--------|--------|
| Sound Style | Cartoon/playful | Adventure/fun | Modern/cool | Minimal/clean | Clear/gentle |
| Voice Narration | Yes (all instructions) | Some (encouraging) | None | None | Optional |
| Volume Default | 70% | 70% | 50% | 40% | 60% |
| Sound Frequency | High (every interaction) | Medium (key moments) | Low (achievements only) | Minimal | Medium |
| Haptic Frequency | N/A (parent device) | Medium | Low | Minimal | Low |
| Music | Playful background loop | Adventure theme | None by default | None by default | None by default |

---

## 11. Korean-Specific Considerations

### 11.1 한글 Font Rendering

#### Challenge
Korean (Hangul) characters are compositional syllable blocks with higher visual density than Latin characters. This affects readability at small sizes and requires special attention for web rendering.

#### Recommendations

1. **Font Selection**:
   - Primary: `Pretendard` (modern, variable font, excellent screen rendering)
   - Alternative: `Noto Sans KR` (Google, wide weight range, free)
   - Children: `Jua` or `Gaegu` (rounded, friendly)
   - Fallback stack: `'Pretendard', 'Noto Sans KR', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif`

2. **Font Loading Strategy**:
   ```css
   /* Use WOFF2 for performance — 30% smaller than WOFF */
   @font-face {
     font-family: 'Pretendard';
     src: url('/fonts/Pretendard-Regular.woff2') format('woff2');
     font-weight: 400;
     font-display: swap; /* Show fallback immediately, swap when loaded */
   }
   ```
   - Load only Regular (400) and Bold (700) weights to minimize payload
   - Korean font files are large (1-5MB) — use `font-display: swap` for fast first paint
   - Consider subset fonts (한글 빈도 상위 2,350자) for initial load, full set lazy-loaded

3. **Line Height**: `line-height: 1.6` to `1.8` for Korean text (characters are denser than Latin)

4. **Letter Spacing**: `letter-spacing: -0.02em` for headings (Korean looks better with slightly tighter spacing), `0` for body text

5. **Word Break**: `word-break: keep-all` — prevents mid-syllable breaks that make Korean unreadable
   ```css
   p, li, span {
     word-break: keep-all;
     overflow-wrap: break-word;
   }
   ```

### 11.2 개인정보보호법 (Personal Information Protection Act) Compliance

#### Critical Requirements for Children Under 14

| Requirement | Implementation | Legal Basis |
|------------|---------------|-------------|
| **Parental consent** | Must obtain verifiable parental consent before collecting personal information of children under 14 | 개인정보보호법 §28 |
| **Data minimization** | Collect only what is strictly necessary (nickname, age group, team) | 개인정보보호법 §3 |
| **Privacy defaults** | Default privacy settings set to "high level" | PIPC Guidelines 2022 |
| **Easy language** | Privacy notice must use easy-to-understand formats for children | PIPC Guidelines 2022 |
| **No incentivized collection** | Do not encourage children to provide personal information in exchange for rewards/items | PIPC Guidelines 2022 |
| **Age verification** | Implement age confirmation (date of birth entry or self-certification as 14+) | PIPC Guidelines 2022 |
| **Penalties** | Non-compliance: up to 5 years imprisonment, fines up to 50 million KRW, or 3% of revenue | 개인정보보호법 §75 |

#### Implementation Plan

1. **Registration Flow**:
   - Step 1: Select age group (부서 선택)
   - Step 2: If under 14 → display parental consent form before proceeding
   - Step 3: Collect minimum data: nickname (not real name), age group, team assignment
   - **No collection of**: real name, phone number, email, school, address

2. **Photo Data**:
   - Strip all EXIF metadata (GPS, camera info) before upload
   - Photos stored in private Supabase bucket (not publicly accessible)
   - Auto-delete photos 30 days after event ends (configurable by admin)
   - Clear notice: "촬영한 사진은 게임 진행을 위해서만 사용됩니다"

3. **Location Data**:
   - GPS coordinates used for real-time proximity only — never stored permanently
   - No location history tracking
   - Clear permission request: "보물 찾기를 위해 위치 정보가 필요합니다"

4. **Data Retention**:
   - Event data: Auto-purge 90 days after event (configurable)
   - Player profiles: Delete on request or after 1 year of inactivity
   - Quiz responses: Anonymized after event for analytics

5. **Privacy Notice (개인정보처리방침)**:
   - Must be accessible from app main menu at all times
   - Written in plain Korean (not legalese)
   - Separate child-friendly version for 아동부

### 11.3 Korean Church Culture Considerations

| Aspect | Consideration | Design Impact |
|--------|--------------|---------------|
| **부서 (Department) Structure** | Korean churches organize by age, not just classes | Age-group theming is core UX, not an add-on |
| **존댓말 (Honorific Speech)** | UI text must use appropriate honorific level per age group | 유치부: 해요체, 장년부: 합쇼체 |
| **교사 (Teacher) Role** | Adult volunteers lead each department | Include "교사 모드" (teacher mode) for managing group |
| **Team Naming** | Church teams often use faith-themed names | Suggest: 믿음팀, 소망팀, 사랑팀, 기쁨팀, 평화팀 |
| **Worship Integration** | Game should not distract from worship service | Time-lock feature: game disabled during 예배 (worship) hours |
| **Content Approval** | Senior pastor (담임목사님) may want to review content | Admin approval workflow for quiz questions |
| **Multi-generational** | Korean churches value multi-generational interaction | Cross-department team option (mix ages) |
| **Sunday School (주일학교)** | Primary use case for 유치부/아동부 | Quick-start mode for 30-min Sunday school window |

### 11.4 Korean Text Input Considerations

1. **IME (Input Method Editor)**: Korean input uses a composing state where jamo combine into syllables in real-time. Must handle `compositionstart`, `compositionupdate`, `compositionend` events properly.

2. **Search/Matching**: Korean search should support:
   - 초성 검색 (initial consonant search): typing "ㅎㄴ" matches "하나님"
   - Full syllable matching
   - Fuzzy matching with jamo decomposition (see Section 3.1.1)

3. **Keyboard Layout**: Standard 2벌식 (Dubeolsik) keyboard assumed. No need for 3벌식 support.

---

## Sources

### UX Design for Children
- [Designing for Kids: UX Design Tips for Children Apps — Ungrammary](https://www.ungrammary.com/post/designing-for-kids-ux-design-tips-for-children-apps)
- [Main Principles of UX Design for Children — Eleken](https://www.eleken.co/blog-posts/ux-design-for-children-how-to-create-a-product-children-will-love)
- [Design Considerations for Kids — Medium/Bootcamp](https://medium.com/design-bootcamp/design-considerations-for-kids-48ec9bf2b18)
- [UX Design for Kids — Ramotion](https://www.ramotion.com/blog/ux-design-for-kids/)
- [Design Guidelines for Children — Smart Interface Design Patterns](https://smart-interface-design-patterns.com/articles/design-guidelines-children/)
- [UX Design for Kids — Gapsy Studio](https://gapsystudio.com/blog/ux-design-for-kids/)
- [Effective Use of Color in Applications for Children — UXmatters](https://www.uxmatters.com/mt/archives/2011/10/effective-use-of-color-and-graphics-in-applications-for-children-part-i-toddlers-and-preschoolers.php)
- [Color Psychology in Children's App Design — Thought Media](https://www.thoughtmedia.com/role-color-psychology-childrens-app-design-engaging-young-minds/)

### Accessibility & WCAG
- [WCAG 2.5.8 Target Size Minimum — W3C](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)
- [WCAG 2.5.5 Target Size — W3C](https://www.w3.org/WAI/WCAG21/Understanding/target-size.html)
- [Touch Target Size and Spacing — Accessibility Checker](https://www.accessibilitychecker.org/wcag-guides/ensure-touch-targets-have-sufficient-size-and-space/)
- [All Accessible Touch Target Sizes — LogRocket](https://blog.logrocket.com/ux-design/all-accessible-touch-target-sizes/)
- [Font Size Guidelines for Responsive Websites — LearnUI](https://www.learnui.design/blog/mobile-desktop-website-font-size-guidelines.html)

### Senior/Elderly Design
- [Interface Design for Older Adults — Toptal](https://www.toptal.com/designers/ui/ui-design-for-older-adults)
- [Optimizing Mobile App Design for Older Adults — PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12350549/)
- [Healthcare App Design for Elderly — Orangesoft](https://orangesoft.co/blog/guide-to-designing-healthcare-apps-for-seniors)
- [Senior-Friendly Technology Onboarding — UserGuiding](https://userguiding.com/blog/senior-friendly-technology-onboarding)
- [Design Guidelines of Mobile Apps for Older Adults — JMIR](https://mhealth.jmir.org/2023/1/e43186)

### Gamification
- [12 Examples of Gamification — Helpshift](https://www.helpshift.com/blog/app-gamification-9-examples-of-mobile-apps-using-gamification/)
- [Ultimate Guide to Mobile App Gamification — Xperiencify](https://xperiencify.com/mobile-app-gamification/)
- [Gamification Strategies — Storyly](https://www.storyly.io/post/gamification-strategies-to-increase-app-engagement)
- [Top Gamification Trends 2025 — StudioKrew](https://studiokrew.com/blog/app-gamification-strategies-2025/)
- [27 Game Techniques in Pokemon Go — Yu-kai Chou](https://yukaichou.com/gamification-analysis/pokemon-go/)
- [Pokemon Go Gamification Case Study — Loquiz](https://loquiz.com/2023/02/27/pokemon-go-gamification-case-study/)

### Competitor Apps
- [Geocaching Official App](https://www.geocaching.com/play)
- [PlayTours — Bible Scavenger Hunt](https://www.playtours.app/post/educational-bible-scavenger-hunt-ideas-and-templates-for-churches)
- [GooseChase — Interactive Experiences](https://goosechase.com/)
- [Best Scavenger Hunt Apps 2026 — GooseChase Blog](https://blog.goosechase.com/best-scavenger-hunt-apps-your-complete-guide-to-scavenger-hunt-platforms-in-2026/)

### Gen Z / Youth Design
- [Gen Z is Redefining UI/UX — WildnetEdge](https://www.wildnetedge.com/blogs/how-gen-z-ui-ux-is-shaping-the-future-of-mobile-design)
- [Mobile App UI UX Design Trends 2026 — MindInventory](https://www.mindinventory.com/blog/mobile-app-ui-ux-design-trends/)
- [Mobile App Design Trends 2025 — Artisticore](https://www.artisticore.com/15-app-design-trends-2023/)

### Audio & Haptics
- [Howler.js — JavaScript Audio Library](https://howlerjs.com/)
- [Audio Sprites with Howler.js — Nomisoft](https://www.nomisoft.co.uk/articles/audio-sprites-with-howler-js)
- [How to Create AudioSprites for Howler.js — Medium](https://medium.com/game-development-stuff/how-to-create-audiosprites-to-use-with-howler-js-beed5d006ac1)
- [Vibration API — MDN](https://developer.mozilla.org/en-US/docs/Web/API/Vibration_API)
- [Haptic Feedback for Web Apps — OpenReplay](https://blog.openreplay.com/haptic-feedback-for-web-apps-with-the-vibration-api/)
- [WebHaptics Library — CSS Script](https://www.cssscript.com/haptic-feedback-web/)

### Korean-Specific
- [Google Fonts + Korean](https://googlefonts.github.io/korean/)
- [Korean Webfonts — GitHub](https://github.com/KoreanFonts/Korean-Webfonts)
- [Children & Adolescent Privacy Guidelines — Kim & Chang](https://www.kimchang.com/ko/insights/detail.kc?sch_section=4&idx=25475)
- [Personal Information Protection Act (PIPA) — KLRI](https://elaw.klri.re.kr/eng_service/lawView.do?hseq=62389&lang=ENG)
- [South Korea Data Protection — DLA Piper](https://www.dlapiperdataprotection.com/index.html?t=law&c=KR)

### Korean Text Processing
- [Hangul Jamo Decomposition — GitHub (hangul-jamo)](https://github.com/jonghwanhyeon/hangul-jamo)
- [Fuzzy Matching Algorithms — Medium](https://medium.com/@m.nath/fuzzy-matching-algorithms-81914b1bc498)
- [Fuzzy Search Algorithm — Baeldung](https://www.baeldung.com/cs/fuzzy-search-algorithm)

### Game Development
- [Phaser — HTML5 Game Framework](https://phaser.io/)
- [Mobile Touch Controls — MDN](https://developer.mozilla.org/en-US/docs/Games/Techniques/Control_mechanisms/Mobile_touch)
- [Supabase Storage](https://supabase.com/docs/guides/storage)

---

*End of Research Report — Step 3 Complete*
