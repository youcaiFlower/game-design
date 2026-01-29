# WWII RTS Mobile Game - Gameplay Design

## Design Goals

| Goal | Solution Approach |
|------|-------------------|
| Reduce complexity | Auto-battle units + strategic command system |
| Company of Heroes inspiration | Capture point victory condition |
| Short matches | 5-8 minute target duration |
| Fun & low frustration | Comeback mechanics + visual feedback |

---

## 1. Core Gameplay Loop

### Match Overview
```
[Deploy Phase] → [Battle Phase] → [Victory/Defeat]
    30 sec           5-7 min           Result
```

### Victory Conditions (Dual Path)

| Condition | Description |
|-----------|-------------|
| **Ticket Depletion** | Control more points = enemy bleeds tickets faster |
| **Total Annihilation** | Destroy all enemy units (rare) |
| **HQ Capture** | Capture enemy headquarters (decisive victory) |

**Ticket System** (Inspired by Company of Heroes):
- Both players start with **500 tickets**
- Controlling majority of capture points drains enemy tickets
- 3 points controlled = -3 tickets/sec for enemy
- First to 0 tickets loses

---

## 2. Simplified Control System

### The "Commander" Paradigm
Instead of micro-managing individual units, player acts as a **strategic commander** issuing high-level orders.

### Control Simplification

| Traditional RTS | This Game |
|-----------------|-----------|
| Select unit → Click destination | Drag unit group to target zone |
| Micro-manage each unit's attack | Units auto-engage enemies in range |
| Complex build orders | Pre-battle army composition |
| Resource gathering | Automatic resource from capture points |

### Three Core Commands Only

```
+------------------+------------------+------------------+
|                  |                  |                  |
|     ADVANCE      |      HOLD        |     RETREAT      |
|        ↑         |        ■         |        ↓         |
|                  |                  |                  |
|  Move to target  |  Defend current  |  Fall back to    |
|  capture point   |  position        |  safe zone       |
+------------------+------------------+------------------+
```

### Gesture Controls

| Gesture | Action |
|---------|--------|
| Tap unit group | Select |
| Drag to point | Move/Attack order |
| Double-tap point | All available units advance |
| Swipe down on unit | Retreat command |
| Long-press | Open ability menu |

---

## 3. Map Design - Capture Point System

### Standard Map Layout (3-Lane)

```
                    [ENEMY HQ]
                        |
            +-----------+-----------+
            |           |           |
          [C1]        [C2]        [C3]
         (Left)    (Center)     (Right)
            |           |           |
            +-----------+-----------+
                        |
                   [NEUTRAL]
                   [  HQ  ]
                        |
            +-----------+-----------+
            |           |           |
          [A1]        [A2]        [A3]
         (Left)    (Center)     (Right)
            |           |           |
            +-----------+-----------+
                        |
                    [YOUR HQ]

Legend:
[HQ] = Headquarters (capture = instant win)
[A1-A3] = Your starting control points
[C1-C3] = Enemy starting control points
[NEUTRAL] = Contested central point (high value)
```

### Capture Point Mechanics

| Point Type | Control Bonus | Strategic Value |
|------------|---------------|-----------------|
| Standard Point | +1 ticket drain/sec | Lane control |
| Central Point | +2 ticket drain/sec | Map control, flanking |
| Resource Point | +50 resources/10sec | Economy boost |
| HQ | Instant Victory | Final objective |

### Capture Rules
- Units in point radius begin capture (10 sec base)
- More units = faster capture (max 3x speed)
- Contested point = capture paused
- Captured points generate resources passively

---

## 4. Unit System - Squad-Based

### No Individual Units, Only Squads

| Squad Type | Units | Role | Special |
|------------|-------|------|---------|
| Infantry Squad | 8 soldiers | Capture, versatile | Fast capture speed |
| Tank Platoon | 3 tanks | Assault, anti-armor | High damage |
| Artillery Battery | 2 guns | Siege, area denial | Long range |
| Recon Team | 4 scouts | Vision, flanking | Reveals hidden enemies |
| Support Squad | 6 engineers | Repair, fortify | Can build defenses |

### Auto-Combat System
Units automatically:
- Engage enemies in range
- Take cover when available
- Focus fire on priority targets
- Retreat when critically damaged (if enabled)

### Player Decisions (Strategic Layer)
- Which point to attack/defend
- When to use squad abilities
- When to retreat vs. fight
- Reinforcement timing

---

## 5. Commander Abilities (Cooldown-Based)

Replace complex micro with powerful timed abilities.

### Ability Categories

| Category | Example Abilities | Cooldown |
|----------|-------------------|----------|
| **Offensive** | Artillery Strike, Air Raid | 60-90 sec |
| **Defensive** | Smoke Screen, Fortify | 45-60 sec |
| **Support** | Reinforce, Supply Drop | 30-45 sec |
| **Ultimate** | Carpet Bombing, Tank Rush | 120 sec (once per match) |

### Ability Examples

```
+----------------+  +----------------+  +----------------+
| ARTILLERY      |  | SMOKE SCREEN   |  | REINFORCE      |
| STRIKE         |  |                |  |                |
|     💥         |  |     🌫️        |  |     🔄         |
|                |  |                |  |                |
| Area damage    |  | Block vision   |  | Restore squad  |
| 60 sec CD      |  | 45 sec CD      |  | 30 sec CD      |
+----------------+  +----------------+  +----------------+
```

---

## 6. Match Pacing - 5-8 Minute Design

### Phase Timeline

| Phase | Duration | Mechanics |
|-------|----------|-----------|
| **Deploy** | 0:00-0:30 | Place starting units on your side |
| **Early Game** | 0:30-2:00 | Rush for neutral points, probe enemy |
| **Mid Game** | 2:00-5:00 | Main battle, ability usage, pushes |
| **Late Game** | 5:00-8:00 | Decisive pushes, ticket race, HQ threats |
| **Sudden Death** | 8:00+ | Accelerated ticket drain (3x speed) |

### Accelerated Mechanics

| Mechanic | Purpose |
|----------|---------|
| Fast unit movement | Quick repositioning |
| Short capture times | Frequent point flips |
| Powerful abilities | Decisive moments |
| Sudden death timer | Prevent stalemates |
| No base building | Focus on combat |

---

## 7. Comeback Mechanics (Reduce Frustration)

### Rubber-Banding Systems

| Mechanic | Trigger | Effect |
|----------|---------|--------|
| **Desperate Defense** | <150 tickets | Your units gain +20% defense |
| **Last Stand** | <75 tickets | Ability cooldowns reduced 30% |
| **Rally Cry** | Lost 2+ points in 30 sec | Free reinforce on one squad |
| **Emergency Supply** | <100 resources | Bonus resource drop |

### Why This Works
- Losing player always has a chance
- Winning player can't coast to victory
- Creates exciting comeback moments
- Matches stay competitive until the end

### Anti-Snowball Design
- Points are easily contestable (no permanent advantage)
- Destroyed squads can be reinforced (not permanently lost)
- Abilities give tactical advantages (not insurmountable leads)

---

## 8. Pre-Battle Army Composition

### Deck Building System
Players build a "deck" of squads before matchmaking.

```
+--------------------------------------------------+
| YOUR ARMY DECK (Max 6 Squads)                    |
|                                                  |
| [Infantry] [Infantry] [Tank] [Tank] [Artillery] [Recon] |
|                                                  |
| Total Cost: 850/1000                             |
+--------------------------------------------------+
```

### Squad Costs

| Squad | Cost | Recommended |
|-------|------|-------------|
| Infantry | 100 | 2-3 per deck |
| Tank | 200 | 1-2 per deck |
| Artillery | 250 | 0-1 per deck |
| Recon | 100 | 0-1 per deck |
| Support | 150 | 0-1 per deck |

### Deployment Limit
- Start with 3 squads deployed
- Can deploy reinforcements using resources
- Max 6 squads on field simultaneously

---

## 9. Visual Feedback & Satisfaction

### Combat Feel

| Element | Implementation |
|---------|----------------|
| Impact | Screen shake on explosions |
| Audio | Distinct sounds for each weapon type |
| VFX | Tracer rounds, smoke, debris |
| Feedback | Damage numbers, health bars |
| Victory | Cinematic slow-mo on final kill |

### Clarity Indicators

| Indicator | Purpose |
|-----------|---------|
| Colored zones | Show capture point control |
| Unit portraits | Show squad health at glance |
| Minimap pings | Alert to enemy movements |
| Timer warnings | Signal phase changes |
| Ticket alerts | Warn when tickets are critical |

### Positive Reinforcement

| Action | Reward |
|--------|--------|
| Capture point | "+50 XP" popup, fanfare sound |
| Destroy enemy squad | Kill cam highlight |
| Win streak | Bonus reward multiplier |
| Comeback victory | Special achievement |

---

## 10. Matchmaking & Ranking

### Quick Match Flow
```
[Queue] → [Found] → [Load] → [Battle] → [Result]
  10s       3s       15s      5-8min     30s
```

Total session: ~10 minutes including queue

### Ranking System

| Rank | Tickets to Reach |
|------|------------------|
| Private | 0 |
| Corporal | 500 |
| Sergeant | 1,200 |
| Lieutenant | 2,500 |
| Captain | 5,000 |
| Major | 8,000 |
| Colonel | 12,000 |
| General | 18,000 |
| Marshal | 25,000+ |

### Loss Protection
- First 3 losses of day: No rank point loss
- Close games (within 50 tickets): Reduced loss
- Comeback victories: Bonus points

---

## 11. Quick Reference - Match Flow

```
┌─────────────────────────────────────────────────────────────┐
│                     MATCH TIMELINE                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  0:00 ──── DEPLOY PHASE ──── 0:30                           │
│            Place 3 starting squads                           │
│                                                              │
│  0:30 ──── BATTLE START ──── 2:00                           │
│            Rush neutral points, first contact                │
│                                                              │
│  2:00 ──── MID GAME ──── 5:00                               │
│            Main battle, use abilities, reinforce             │
│                                                              │
│  5:00 ──── LATE GAME ──── 8:00                              │
│            Decisive pushes, ticket race                      │
│                                                              │
│  8:00 ──── SUDDEN DEATH                                      │
│            3x ticket drain, forces conclusion                │
│                                                              │
└─────────────────────────────────────────────────────────────┘

VICTORY CONDITIONS:
✓ Enemy tickets reach 0
✓ Capture enemy HQ
✓ Destroy all enemy units
```

---

## 12. Summary - Design Pillars

| Pillar | Implementation |
|--------|----------------|
| **Simple Controls** | 3 commands + drag gesture |
| **Strategic Depth** | Capture points + army composition |
| **Fast Matches** | 5-8 min target, sudden death |
| **Low Frustration** | Comeback mechanics, loss protection |
| **Clear Feedback** | Visual/audio satisfaction |
| **Mobile-First** | One-hand playable, portrait optional |

### Comparison to Traditional RTS

| Aspect | Traditional | This Game |
|--------|-------------|-----------|
| APM Required | 100+ | 20-30 |
| Match Length | 20-45 min | 5-8 min |
| Learning Curve | Steep | Gentle |
| Micro Management | Essential | Minimal |
| Strategic Decisions | Many | Focused |
| Mobile Friendly | No | Yes |
