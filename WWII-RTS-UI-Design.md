# WWII RTS Mobile Game - UI/UX Design Specification

## Project Overview
- **Theme**: WWII-styled Warcraft-like RTS
- **Platform**: Mobile (Horizontal/Landscape)
- **Engine**: Unity
- **Resolution**: 16:9 (1920x1080 base)
- **Combat**: Real-time RTS with unit control

---

## 1. Screen Flow Architecture

```
                    +--------------+
                    |   Splash     |
                    +--------------+
                           |
                           v
                    +--------------+
                    | Login/Reg    |
                    +--------------+
                           |
                           v
                    +--------------+
                    | Game Loading |
                    +--------------+
                           |
                           v
+------------------+---------------+------------------+
|                  |               |                  |
v                  v               v                  v
+---------+  +-----------+  +-----------+  +------------------+
| Profile |  |   Lobby   |  | Settings  |  | Friends/Social   |
+---------+  +-----------+  +-----------+  +------------------+
                  |
     +------------+------------+------------+
     |            |            |            |
     v            v            v            v
+--------+  +----------+  +----------+  +--------+
| PvP    |  | Campaign |  | Spectate |  | Army   |
| Match  |  | Select   |  | List     |  | Manage |
+--------+  +----------+  +----------+  +--------+
     |            |            |
     v            v            v
+--------------+  +--------------+
| Battle Load  |  | Battle Load  |
+--------------+  +--------------+
     |                  |
     v                  v
+--------------+  +--------------+
| Battle UI    |  | Spectate UI  |
+--------------+  +--------------+
     |
     v
+--------------+
| Battle Result|
+--------------+
```

---

## 2. Screen Specifications

### 2.1 Splash Screen
**Purpose**: Brand display, initialization

| Element | Position | Description |
|---------|----------|-------------|
| Game Logo | Center | Animated logo reveal (military insignia style) |
| Loading Bar | Bottom Center | Thin progress bar, asset preload |
| Version Info | Bottom Right | Build version number |
| Copyright | Bottom Center | Legal text |

**Timing**: 2-4 seconds, auto-transition

---

### 2.2 Login/Registration Screen

**Visual Theme**: WWII command post backdrop, dim lighting, maps on desk

#### Layout Structure
```
+----------------------------------------------------------+
|  [X Close]                              [Language] [?Help]|
|                                                          |
|              +------------------------+                   |
|              |     GAME LOGO          |                   |
|              +------------------------+                   |
|                                                          |
|              +------------------------+                   |
|              | Username/Email         |                   |
|              +------------------------+                   |
|              +------------------------+                   |
|              | Password               |                   |
|              +------------------------+                   |
|              [Forgot Password?]                          |
|              +------------------------+                   |
|              |      LOGIN             |                   |
|              +------------------------+                   |
|                                                          |
|              -------- OR --------                        |
|                                                          |
|              [Guest]  [WeChat] [Google] [Apple]          |
|                                                          |
|              [Don't have account? Register]              |
+----------------------------------------------------------+
```

#### Components
| Element | Type | Function |
|---------|------|----------|
| Username Input | TextField | Email/username input |
| Password Input | SecureField | Password with show/hide toggle |
| Login Button | Primary Button | Metal/military style button |
| Guest Button | Secondary Button | Quick access, creates temp account |
| SSO Buttons | Icon Buttons | Third-party login (WeChat/Google/Apple) |
| Register Link | Text Link | Navigate to registration form |
| Forgot Password | Text Link | Password recovery flow |

#### Registration Panel (Modal Overlay)
```
+------------------------------------------+
|  [<Back]     REGISTER           [X Close]|
|                                          |
|  +------------------------------------+  |
|  | Email                              |  |
|  +------------------------------------+  |
|  +------------------------------------+  |
|  | Username (Callsign)                |  |
|  +------------------------------------+  |
|  +------------------------------------+  |
|  | Password                           |  |
|  +------------------------------------+  |
|  +------------------------------------+  |
|  | Confirm Password                   |  |
|  +------------------------------------+  |
|                                          |
|  [ ] I agree to Terms & Privacy Policy   |
|                                          |
|  +------------------------------------+  |
|  |          CREATE ACCOUNT            |  |
|  +------------------------------------+  |
+------------------------------------------+
```

---

### 2.3 Main Loading Screen

**Visual**: Animated WWII scene (planes flying, tanks moving, soldiers marching)

```
+----------------------------------------------------------+
|                                                          |
|                                                          |
|           [Animated WWII Background Scene]               |
|                                                          |
|                                                          |
|  +----------------------------------------------------+  |
|  |████████████████████░░░░░░░░░░░░░|  75%             |  |
|  +----------------------------------------------------+  |
|                                                          |
|  "Loading battlefield intelligence..."                   |
|                                                          |
|  TIP: Use cover to reduce incoming damage               |
+----------------------------------------------------------+
```

#### Elements
| Element | Description |
|---------|-------------|
| Background | Parallax animated WWII scene |
| Progress Bar | Military-style segmented bar |
| Percentage | Current load progress |
| Status Text | Current loading task description |
| Tips Carousel | Rotating gameplay tips |

---

### 2.4 Main Lobby (Hub) - Updated Design

**Visual**: Command bunker interior with strategic atmosphere. Player's commander portrait prominently displayed on the left, emphasizing their role as Supreme Commander/Marshal.

**Key Design Features**:
- Left: Full commander portrait with military uniform, medals, and rank insignia
- Center: Main action buttons (2x2 grid) + Live Battles showcase
- Right: Quick access sidebar with news/events

```
+----------------------------------------------------------+
| [Avatar][Name][Rank]  [Gold][Gems]        [Mail][Settings]|
+----------------------------------------------------------+
|                                                          |
| +----------+  +-------+ +-------+ +-------+ +-------+    |
| |          |  | PvP   | |Campaig| | Army  | | Shop  |    |
| | COMMANDER|  |BATTLE | |  n    | |Manage | |       |    |
| | PORTRAIT |  +-------+ +-------+ +-------+ +-------+    |
| |          |                                             |
| | [Medals] |  +--------------------------------------+   |
| | [Stats]  |  | LIVE NOW  Top Battles               |   |
| |          |  | +--------+ +--------+ +--------+    |   |
| | Supreme  |  | |Player1 | |Player3 | |Player5 |    |   |
| | Commander|  | |  VS    | |  VS    | |  VS    |    |   |
| |          |  | |Player2 | |Player4 | |Player6 |    |   |
| +----------+  | |[WATCH] | |[WATCH] | |[WATCH] |    |   |
|               | +--------+ +--------+ +--------+    |   |
|               +--------------------------------------+   |
+----------------------------------------------------------+
| [Lobby] [Battle] [Spectate] [Army] [Social]              |
+----------------------------------------------------------+
```

#### Layout Structure (Three Columns)

**Left Column - Commander Panel (380px)**
| Element | Description |
|---------|-------------|
| Commander Portrait | Full-body character in military uniform (Marshal/General) |
| Rank Insignia | Epaulettes with stars showing military rank |
| Medals Display | Achievement medals on uniform |
| Commander Info Box | Title, name, victories, win rate, global rank |

**Center Column - Main Content**
| Section | Description |
|---------|-------------|
| Main Actions (2x2) | PvP Battle (highlighted), Campaign, Army, Shop |
| Live Battles Panel | **EMPHASIZED** - Shows 3 top ongoing battles with live preview |

**Right Column - Quick Access (300px)**
| Element | Description |
|---------|-------------|
| Friends | Online count, quick access |
| Leaderboard | Season info |
| Titles | Unlocked count |
| Daily Tasks | Completion progress |
| News Banner | Current events/announcements |

#### Top Bar (Persistent)
| Element | Position | Function |
|---------|----------|----------|
| Profile Avatar | Top Left | Tap to open profile panel |
| Player Name | Next to Avatar | Display callsign |
| Rank Badge | Below Name | Military rank (Marshal, General, Colonel...) |
| Level | Next to Rank | Current level |
| Gold Currency | Top Center-Left | Soft currency with add button |
| Gem Currency | Top Center-Right | Premium currency with add button |
| Mail Icon | Top Right | Inbox with notification badge |
| Settings Gear | Top Right | Open settings panel |

#### Live Battles Section (EMPHASIZED)
**Purpose**: Highlight active spectate content directly in lobby to drive engagement

| Element | Description |
|---------|-------------|
| Section Header | "LIVE" indicator (pulsing red dot) + "Top Battles Now" |
| Battle Cards (3) | Preview thumbnails of ongoing matches |
| Card Content | Both player avatars, names, VS badge, duration, viewer count |
| Watch Button | Direct entry to spectate the battle |
| View All Link | Navigate to full spectate screen |

**Visual Treatment**:
- Blue accent border to distinguish from other panels
- Animated shimmer effect on top border
- Pulsing "LIVE" indicator
- Higher visual prominence than other sections

#### Bottom Navigation Bar
| Button | Function |
|--------|----------|
| Lobby | Current screen (active) |
| Battle | Quick access to PvP |
| Spectate | Full spectate list |
| Army | Unit management |
| Social | Friends and leaderboard |

---

### 2.5 PvP Matchmaking Screen

**Visual**: Radio room with operators, world map with blinking lights

```
+----------------------------------------------------------+
| [< Back]            BATTLE                    [Settings] |
|                                                          |
|  +------------------------+  +------------------------+  |
|  |                        |  |                        |  |
|  |     QUICK MATCH        |  |    RANKED BATTLE       |  |
|  |                        |  |                        |  |
|  |   Find random enemy    |  |   Competitive mode     |  |
|  |   Casual, no rank      |  |   Season rewards       |  |
|  |                        |  |                        |  |
|  +------------------------+  +------------------------+  |
|                                                          |
|  +----------------------------------------------------+  |
|  |              CURRENT ARMY PREVIEW                  |  |
|  |  [Tank] [Infantry] [Artillery] [Air]    [Edit]    |  |
|  +----------------------------------------------------+  |
|                                                          |
|  +----------------------------------------------------+  |
|  |                  FIND BATTLE                        |  |
|  +----------------------------------------------------+  |
+----------------------------------------------------------+
```

#### Matchmaking Overlay (During Search)
```
+------------------------------------------+
|                                          |
|         SEARCHING FOR OPPONENT           |
|                                          |
|              [Radar Animation]           |
|                                          |
|         Estimated wait: 0:30             |
|         Players online: 12,345           |
|                                          |
|              [CANCEL]                    |
+------------------------------------------+
```

---

### 2.6 Campaign Selection Screen

**Visual**: Large war map with campaign zones

```
+----------------------------------------------------------+
| [< Back]           CAMPAIGN                   [Settings] |
|                                                          |
|  +----------------------------------------------------+  |
|  |                                                    |  |
|  |    [Ch1]----[Ch2]----[Ch3]----[Ch4]----[Ch5]      |  |
|  |     ★★★      ★★☆      ★☆☆      🔒       🔒        |  |
|  |                                                    |  |
|  |              [SCROLLABLE MAP]                      |  |
|  |                                                    |  |
|  +----------------------------------------------------+  |
|                                                          |
|  +----------------------------------------------------+  |
|  | Chapter 3: Battle of Normandy                      |  |
|  | Difficulty: ★★★☆☆     Rewards: [Gold][Card][XP]   |  |
|  |                                                    |  |
|  | Mission: Lead the D-Day assault on the beaches... |  |
|  |                                                    |  |
|  |  [DEPLOY]                                         |  |
|  +----------------------------------------------------+  |
+----------------------------------------------------------+
```

---

### 2.7 Spectate Screen

**Visual**: Observation post with multiple screens

```
+----------------------------------------------------------+
| [< Back]          SPECTATE                    [Settings] |
|                                                          |
| [Live Now] [Friends] [Top Players] [Replays]             |
|                                                          |
| +------------------------+ +------------------------+    |
| | [Live Preview Thumb]   | | [Live Preview Thumb]   |    |
| | Player1 vs Player2     | | Player3 vs Player4     |    |
| | Duration: 5:32         | | Duration: 2:15         |    |
| | Viewers: 234           | | Viewers: 89            |    |
| | [WATCH]                | | [WATCH]                |    |
| +------------------------+ +------------------------+    |
|                                                          |
| +------------------------+ +------------------------+    |
| | [Live Preview]         | | [Live Preview]         |    |
| +------------------------+ +------------------------+    |
+----------------------------------------------------------+
```

---

### 2.8 Battle Loading Screen

**Visual**: Split-screen showing both armies preparing

```
+----------------------------------------------------------+
|                                                          |
|  +------------------+    VS    +------------------+      |
|  |   YOUR ARMY      |          |  ENEMY ARMY      |      |
|  |                  |          |                  |      |
|  | [Commander]      |          | [Commander]      |      |
|  | Rank: Colonel    |          | Rank: Major      |      |
|  |                  |          |                  |      |
|  | Units:           |          | Units:           |      |
|  | Tank x5         |          | Tank x3          |      |
|  | Infantry x20    |          | Infantry x25     |      |
|  +------------------+          +------------------+      |
|                                                          |
|  +----------------------------------------------------+  |
|  |████████████████████████████████░░░░░|  85%         |  |
|  +----------------------------------------------------+  |
|                                                          |
|  Map: Normandy Beach          Mode: Ranked Battle        |
+----------------------------------------------------------+
```

---

### 2.9 Battle Main Interface (Core RTS UI)

**Visual**: WWII battlefield, tanks, infantry, buildings

```
+----------------------------------------------------------+
| [Pause] [00:00]Timer [Resources:🛢️150 🔩200]   [Settings]|
+----------------------------------------------------------+
|                                                          |
|                                                          |
|                                                          |
|                   BATTLEFIELD VIEW                       |
|              (Pannable, Zoomable Map)                    |
|                                                          |
|                                                          |
|                                                          |
+----------------------------------------------------------+
| [Minimap]  |  SELECTED: Tank Platoon (5 units)          |
|   +---+    |  HP: ████████░░  ATK: 150  DEF: 80         |
|   |   |    +------------------------------------------------+
|   +---+    | [Move] [Attack] [Hold] [Patrol] [Special]  |
+------------+-------------------------------------------------+
| [Unit 1][Unit 2][Unit 3][Unit 4][Unit 5][Unit 6]...      |
| [Build: Barracks] [Build: Factory] [Build: Airfield]     |
+----------------------------------------------------------+
```

#### Top HUD
| Element | Position | Function |
|---------|----------|----------|
| Pause/Menu | Top Left | Pause game, access menu |
| Timer | Top Center-Left | Match duration |
| Resources | Top Center | Oil, Metal, Supplies |
| Settings | Top Right | Quick settings |

#### Main View
- Pannable battlefield (drag to move camera)
- Pinch to zoom
- Tap to select units
- Double-tap to center on unit

#### Bottom Panel
| Element | Function |
|---------|----------|
| Minimap | Strategic overview, tap to move camera |
| Selection Info | Selected unit stats |
| Command Buttons | Move, Attack, Hold, Patrol, Special ability |
| Unit Bar | Quick select unit groups |
| Build Menu | Construct buildings |

#### Control Gestures
| Gesture | Action |
|---------|--------|
| Tap | Select unit |
| Double-tap | Center camera on unit |
| Drag | Pan camera |
| Pinch | Zoom in/out |
| Long-press | Open context menu |
| Two-finger tap | Deselect all |
| Swipe on minimap | Quick camera move |

---

### 2.10 Battle Result Screen

```
+----------------------------------------------------------+
|                                                          |
|              ★ ★ ★ VICTORY ★ ★ ★                         |
|                 (or DEFEAT)                              |
|                                                          |
|  +----------------------------------------------------+  |
|  | Battle Statistics                                  |  |
|  |                                                    |  |
|  | Units Killed:     45        Units Lost:    12     |  |
|  | Buildings:        8         Resources:     2500   |  |
|  | Duration:         12:35     MVP Unit:      Tiger  |  |
|  +----------------------------------------------------+  |
|                                                          |
|  +----------------------------------------------------+  |
|  | Rewards Earned                                     |  |
|  | [+500 Gold] [+50 XP] [+10 Rank Points] [Card Drop]|  |
|  +----------------------------------------------------+  |
|                                                          |
|  [Share] [Watch Replay]    [BACK TO LOBBY]              |
+----------------------------------------------------------+
```

---

### 2.11 Settings Panel (Modal)

```
+------------------------------------------+
| [< Back]        SETTINGS                 |
|                                          |
|  AUDIO                                   |
|  Music Volume    [━━━━━━━●━━━] 70%       |
|  SFX Volume      [━━━━━━━━●━] 80%        |
|  Voice Volume    [━━━━━●━━━━] 50%        |
|                                          |
|  GRAPHICS                                |
|  Quality    [Low] [Medium] [●High]       |
|  FPS Limit  [30] [●60]                   |
|  Shadows    [ON●] [OFF]                  |
|                                          |
|  CONTROLS                                |
|  Camera Sensitivity [━━━━●━━━━]          |
|  Invert Y-Axis      [ON] [●OFF]          |
|                                          |
|  ACCOUNT                                 |
|  [Link Account] [Change Password]        |
|  [Privacy Settings] [Terms of Service]   |
|                                          |
|  [Log Out]                               |
+------------------------------------------+
```

---

### 2.12 Profile/Title Screen

```
+----------------------------------------------------------+
| [< Back]           PROFILE                               |
|                                                          |
|  +----------+  Commander: GeneralPatton                  |
|  | [Avatar] |  Rank: Colonel ★★★☆☆                      |
|  |          |  Level: 45    XP: 12,500/15,000           |
|  +----------+  Battles Won: 234   Win Rate: 67%          |
|                                                          |
|  TITLES & ACHIEVEMENTS                                   |
|  +----------------------------------------------------+  |
|  | [Tank Destroyer] [Beach Stormer] [Ace Commander]   |  |
|  | [Artillery Master] [🔒 Locked] [🔒 Locked]          |  |
|  +----------------------------------------------------+  |
|                                                          |
|  EQUIPPED TITLE: "Tank Destroyer"                        |
|                                                          |
|  STATISTICS                                              |
|  +----------------------------------------------------+  |
|  | Total Kills: 12,345  |  Highest Streak: 15         |  |
|  | Favorite Unit: Tiger |  Total Playtime: 120h       |  |
|  +----------------------------------------------------+  |
|                                                          |
|  [Edit Profile] [Change Avatar] [View Achievements]      |
+----------------------------------------------------------+
```

---

### 2.13 Friends/Social Panel

```
+------------------------------------------+
| [< Back]         FRIENDS                 |
|                                          |
| [Online] [All Friends] [Requests] [Find] |
|                                          |
| ONLINE NOW (5)                           |
| +--------------------------------------+ |
| | [Avatar] FriendName1    [In Battle]  | |
| |          Rank: Major    [Spectate]   | |
| +--------------------------------------+ |
| | [Avatar] FriendName2    [In Lobby]   | |
| |          Rank: Captain  [Invite]     | |
| +--------------------------------------+ |
|                                          |
| OFFLINE (12)                             |
| +--------------------------------------+ |
| | [Avatar] FriendName3    Last: 2h ago | |
| +--------------------------------------+ |
|                                          |
| [Add Friend by ID]                       |
+------------------------------------------+
```

---

## 3. Visual Design Guidelines

### 3.1 Color Palette
| Usage | Color | Hex |
|-------|-------|-----|
| Primary | Military Olive | #4A5D23 |
| Secondary | Army Brown | #5C4033 |
| Accent | Command Gold | #D4AF37 |
| Alert/Danger | Blood Red | #8B0000 |
| Info | Steel Blue | #4682B4 |
| Success | Victory Green | #228B22 |
| Background | Dark Slate | #1C1C1C |
| Text Primary | Parchment | #F5F5DC |
| Text Secondary | Gray | #A0A0A0 |

### 3.2 Typography
| Usage | Font Style | Size |
|-------|------------|------|
| Headers | Stencil Bold | 36-48px |
| Subheaders | Military Sans Bold | 24-32px |
| Body Text | Military Sans Regular | 18-20px |
| Button Text | Stencil Bold | 20-24px |
| Small/Caption | Military Sans Light | 14-16px |

### 3.3 UI Components Style
- **Buttons**: Metal plate texture, rivets on corners, embossed text
- **Panels**: Worn paper/canvas texture, torn edges, stamp marks
- **Icons**: Stencil-style military icons
- **Progress Bars**: Segmented, ammo-belt style
- **Borders**: Rope, barbed wire, or metal frame motifs

---

## 4. Animation Guidelines

| Element | Animation | Duration |
|---------|-----------|----------|
| Screen Transition | Fade with slide | 300ms |
| Button Press | Scale down + glow | 150ms |
| Panel Open | Slide from edge | 250ms |
| Loading | Pulsing + fill | Variable |
| Victory Banner | Unfurl animation | 500ms |
| Defeat Banner | Fade + drop | 400ms |
| Unit Selection | Highlight ring pulse | Loop |

---

## 5. Audio Design

| Event | Sound Type |
|-------|------------|
| Button Click | Mechanical click, typewriter |
| Screen Open | Paper unfold, radio static |
| Match Found | Radio beep + voice |
| Victory | Trumpet fanfare |
| Defeat | Somber drums |
| Combat | Explosions, gunfire, shouts |
| Menu BGM | WWII-era orchestral |
| Battle BGM | Intense military march |

---

## 6. Technical Implementation Notes (Unity)

### 6.1 Recommended Architecture
```
Assets/
├── Scenes/
│   ├── Splash.unity
│   ├── Login.unity
│   ├── Loading.unity
│   ├── Lobby.unity
│   ├── Battle.unity
│   └── BattleResult.unity
├── UI/
│   ├── Prefabs/
│   │   ├── Buttons/
│   │   ├── Panels/
│   │   ├── Popups/
│   │   └── HUD/
│   ├── Scripts/
│   │   ├── Managers/
│   │   │   ├── UIManager.cs
│   │   │   ├── SceneTransitionManager.cs
│   │   │   └── PopupManager.cs
│   │   ├── Screens/
│   │   │   ├── LoginScreen.cs
│   │   │   ├── LobbyScreen.cs
│   │   │   └── BattleHUD.cs
│   │   └── Components/
│   └── Animations/
├── Audio/
│   ├── BGM/
│   ├── SFX/
│   └── Voice/
└── Resources/
    ├── Sprites/
    ├── Fonts/
    └── Materials/
```

### 6.2 Key Systems
1. **UI Manager**: Singleton managing all UI screens and transitions
2. **Scene Loader**: Async scene loading with progress callbacks
3. **Popup System**: Modal stack management
4. **Audio Manager**: BGM/SFX control with ducking
5. **Localization**: TextMeshPro with localization tables

### 6.3 Recommended Unity Packages
- TextMeshPro (text rendering)
- DOTween (animations)
- Addressables (asset management)
- Unity UI / Canvas system

---

## 7. Verification Checklist

- [ ] All screens have defined navigation paths
- [ ] Touch targets meet 44x44pt minimum
- [ ] Loading states defined for all async operations
- [ ] Error states defined for network failures
- [ ] Back navigation consistent across all screens
- [ ] Portrait/landscape orientation locked
- [ ] Safe area handling for notched devices
- [ ] Accessibility considerations (text size, contrast)

---

## Deliverables

This document serves as the complete UI/UX specification. Implementation should follow:

1. **Phase 1**: Core flow (Splash -> Login -> Loading -> Lobby)
2. **Phase 2**: Battle UI system
3. **Phase 3**: Secondary screens (Settings, Profile, Friends)
4. **Phase 4**: Polish and animations
