# EXTRACTION LODE RUNNER
## Game Design Document v1.0

**Date:** 2026-03-02
**Author:** Roman Morozov + Kryuk AI Assistant
**Engine:** Unity 2022.3+ LTS + URP
**Platform:** Mobile (iOS/Android)
**Genre:** Extraction Shooter × Voxel Platformer

---

# 🎯 OVERVIEW

## Core Concept

**Extraction Lode Runner** — первый mobile extraction-shooter в 3D voxel с физикой разрушения.

**Формула:**
```
Escape from Tarkov (хардкор, лут, торгашы, убежище)
+ Lode Runner (платформинг, копание)
+ 3D Voxel Physics (разрушаемость, visual depth)
+ Mobile-first (touch controls, 5-15 min raids)
= 💥 ВЗРЫВ РЫНКА
```

## Target Audience

- Фанаты Tarkov (хотят mobile версию)
- Casual геймеры (короткие сессии)
- Voxel art lovers (Minecraft generation)
- Extraction genre fans
- Mobile platformer fans

## Unique Selling Points

1. **Первый mobile extraction-shooter** в 3D voxel
2. **Физика разрушения** — всё рушится, падает, реагирует
3. **Хардкор** — можно потерять лут, умереть, сломать ногу
4. **Прогрессия** — убежище, торговцы, крафт
5. **Короткие сессии** — 5-15 мин рейды
6. **Сюжет** — цель (эвакуация), концовка

---

# 🌍 WORLD & STORY

## Planet: ICARUS-7

**Classification:** Mining Colony World IC-7
**System:** Helios Binary System, Outer Rim
**Type:** Super-Earth (1.4G gravity, breathable atmosphere)

### History

**2217 — Discovery**
ICARUS-7 discovered by corporate survey vessel. Unprecedented deposits of:
- Cryolithium (FTL drive component)
- Tungsten-X (superconductor)
- Helium-3 (fusion fuel)

**2219-2234 — The Golden Rush**
- Population peaks at 12,000
- Colony divided into sectors: Alpha (admin), Beta (residential), Gamma (industrial), Delta (mining)
- Massive orbital elevator constructed: "The Tether"

**2231 — First Contact**
Survey team discovers indigenous life in deep cave systems. Classified.

**2234 — "The Blackout"**
All communication with ICARUS-7 ceases. No distress signal. No warning. Just... silence.

### The Truth

**What Really Happened:**
1. Project ALCHEMIST breached a sealed chamber 40km below surface
2. They found the Hearth — an ancient alien terraforming engine
3. The Hearth responded to human presence — interpreted them as threat
4. Activation triggered EM pulse, planetary defense systems, awakened fauna
5. Terra Prime secretly dispatched Task Force PROMETHEUS — elite special forces
6. Mission: Contain, control, weaponize the Hearth. Eliminate witnesses.

### Environment

- **Surface:** 68% arid wasteland, 20% toxic marshlands, 12% mountains
- **Atmosphere:** Breathable but thin (oxygen needed at altitude)
- **Weather:** Extreme temperature swings (-15°C night to 45°C day), acid rain
- **Day/Night:** 32-hour days, 428-day year
- **Moons:** Two — Phobus (small, close) and Demetra (larger, distant)

---

# ⚔️ FACTIONS

## 1. THE STRANDED (Player Faction)

Survivors of the Blackout — miners, engineers, scientists, civilians. Player emerges as leader.

### Composition

**Miners' Union (Blue Helmets)**
- ~2,000 survivors
- Leader: Viktor "Drill" Kozlov
- Attitude: "We dig. We survive. We go home."

**Corporate Security (The Badge)**
- ~300 survivors
- Leader: Lieutenant Sarah Chen
- Attitude: Conflicted — loyal to mission, but mission abandoned them

**Research Team Omega (The Labcoats)**
- ~50 survivors
- Leader: Dr. Yuki Tanaka
- Attitude: Secretive, desperate to fix what they broke

**Civilians (The Strays)**
- ~1,500 survivors
- Attitude: Fear, hope, anger

---

## 2. TASK FORCE PROMETHEUS (Enemy Faction)

Elite special forces deployed by Terra Prime Colonial Administration.

### Leadership

**Colonel Marcus Thorne**
- 25 years special operations
- Believes absolutely in mission
- Pragmatic monster — terrifyingly sane

### Force Composition

- **Prometheus Operators:** ~500 elite troops (powered armor, advanced weapons)
- **Support Units:** ~200 personnel
- **Mercenary Auxiliaries:** ~800 (hired muscle)
- **Assets:** Orbital drop capability, armored vehicles, attack drones, gunships

### Motivation

1. Survivors are witnesses to classified operation. "Loose ends."
2. Survivors control mining infrastructure needed to reach the Hearth
3. If evacuation succeeds, survivors will talk. Can't allow.

---

## 3. CHILDREN OF THE HEARTH (Fauna)

ICARUS-7's indigenous life — biological machines, planet's "immune system."

### Categories

**MINIONS (Low Threat)**
- Shredders — Pack hunters, large dog-sized
- Burrowers — Tunnel underground, ambush from below
- Spitters — Ranged attacks, maintain distance

**GUARDIANS (Medium Threat)**
- Sentinels — Elephant-sized, heavily armored, patrol territories
- Silencers — Human-sized, infiltrate bases at night
- Architects — Modify terrain, build structures

**ORNITHOPTERS (Aerial Threat)**
- Skimmers — Large bird-sized, aerial reconnaissance
- Harpies — Small aircraft-sized, attack installations

**ABOMINATIONS (Boss Encounters)**
- The Colossus — Building-sized, guards approaches to The Deeps
- The Herald — Signals major fauna assaults
- The Seed — Infiltration, converts technology to organic mass

---

## 4. THE TRADERS (Neutral Faction)

Independent operators who arrived after the Blackout, seeking profit.

### The Caravan

- **Leader:** "Merchant" — real name unknown
- **Composition:** ~150 people
- **Assets:** Mobile base (converted mining crawler), light aircraft

### Services

- Trading (resources, equipment, information)
- Transport (personnel/cargo movement)
- Mercenary (security, escorts, raids)
- Neutral Ground (meeting place)

### Secret Agenda

- Hired by unknown third party to retrieve tech from The Deeps
- Support whoever's winning
- May betray player OR become crucial ally

---

# 🎮 CORE GAMEPLAY

## Core Loop

```
УБЕЖИЩЕ (снаряжение, крафт, торгашы)
    ↓
ВЫХОД В РЕЙД (выбор миссии, loadout)
    ↓
РЕЙД (копать → лутать → воевать → выжить)
    ↓
ЭКСТРАКШН (добраться до выхода)
    ↓
УСПЕХ = сохранил лут | СМЕРТЬ = потерял ВСЁ
    ↓
ПРОГРЕССИЯ (убежище, торговцы, крафт)
    ↓
ФИНАЛ: вызвать эвакуационный корабль
```

## Session Structure

- **5-15 minute raids** (mobile-friendly)
- **Extraction-based** — must reach exit point to keep loot
- **Death = lose everything** (hardcore)
- **Progression persists** between raids

---

# 🔫 WEAPONS & GADGETS

## Weapon Categories

### Melee Weapons

| Weapon | Damage | Speed | Special | Tier |
|--------|--------|-------|---------|------|
| Pickaxe | 35 | Slow | +50% vs terrain, can dig | Starter |
| Combat Knife | 25 | Fast | +30% backstab, silent | Common |
| Crowbar | 40 | Slow | +25% vs armored, pry doors | Uncommon |
| Energy Blade | 55 | Medium | Cuts through armor | Rare |
| Quantum Cleaver | 70 | Slow | Phase through walls | Legendary |

### Ranged Weapons

**Pistols (Sidearm Slot)**
- Slug Pistol (18 dmg, 8 mag) — Starter
- Magnum (35 dmg, 6 mag) — High damage, slow
- Plasma Pistol (22 dmg, 15 mag, burst) — Energy damage
- Nanite Injector (10 dmg, 30 mag, auto) — DoT poison

**Rifles (Primary Slot)**
- Carbine (22 dmg, 20 mag, auto) — Balanced starter
- Pulse Rifle (28 dmg, 30 mag, auto) — Energy, no bullet drop
- Shotgun (15x8 dmg, 5 mag, pump) — Devastating close
- DMR (65 dmg, 10 mag, semi) — 2x headshot multiplier
- Gatling Laser (12 dmg, 100 mag, auto-fast) — Spin-up minigun

### Throwables

- Frag Grenade (100 explosive dmg, 4m radius)
- Sticky Bomb (80 explosive dmg, attaches)
- EMP Blast (3s stun, 5m radius)
- Smoke Screen (vision block, 6m)
- Flashbang (2s blind, 4m)
- Proximity Mine (120 explosive dmg, placeable)
- Cryo Grenade (2s freeze, 3m)
- Gravity Well (pull + damage, 5m)

### Special Weapons (Endgame)

- Void Cannon — Black hole projectile
- Disintegrator — Continuous beam, turns loot to ash
- Temporal Stasis — Freezes time in 5m sphere
- Biomass Spitter — Acid pools, DoT
- Seeker Swarm — 5 micro-missiles, auto-track
- Singularity Launcher — Mini black hole

---

## Gadgets (Core from Roman)

### 🔫 Shot (Weapon-Integrated)
- Single shotgun blast attachment
- **Cooldown:** 15s
- **Damage:** 60 (close range)
- **Mobile:** Double-tap weapon icon

### 💣 Mine (Deployable Trap)
- Proximity explosive
- **Arming Time:** 2s
- **Trigger Radius:** 2.5m
- **Damage:** 120 (lethal)
- **Counter:** Crouch-walk to avoid

### 🪂 Parachute (Mobility)
- Slow fall, prevent fall damage
- **Activation:** Auto when falling >5s OR manual
- **Speed:** 50% horizontal control, 20% fall speed

### 🦘 Jump Pack (Exoskeleton)
- Vertical boost, 3 charges
- **Height:** 8m (single), 15m (double)
- **Recharge:** 8s per charge

### ⬆️ Bounce Platform (Deployable)
- Launches anyone who steps on it
- **Height:** 10m
- **Duration:** 30s or 5 uses

### ➡️ Side Platform (Horizontal)
- Horizontal boost pad
- **Distance:** 12m horizontal
- **Duration:** 30s or 5 uses

## Additional Gadgets

**Movement:**
- Grapple Gun (pull to surface, 20m)
- Dash Boots (horizontal dash 5m, 3 charges)
- Sprint Stim (+50% speed for 5s)
- Teleport Beacon (place, teleport back within 30s)

**Defensive:**
- Portable Cover (energy shield, 15s or 200 HP)
- Decoy Hologram (moving fake player, 8s)
- Scrambler (disable enemy HUD, 10s)
- Shield Booster (+50 shield HP, 20s)
- Sound Dampener (silent movement, 10s)

**Information:**
- Motion Sensor (ping enemies, 15m radius, 30s)
- Thermal Goggles (see through smoke, 5s)
- Target Marker (see enemy through walls, 10s)
- Alarm Tripwire (audio alert, 10m length)

**Extraction-Specific:**
- Loot Extractor (send 1 item to stash remotely)
- Extract Accelerator (-3s extraction time)
- Bait Loot (explodes when picked up)

---

# 💊 DAMAGE & HEALTH SYSTEM

## Simplified Tarkov System

### Body Parts

```
TOTAL HEALTH: 440 HP

HEAD: 35 HP (insta-kill if 0)
├─ Headshot: 2.0x damage
└─ Helmet reduces to 1.5x

TORSO: 150 HP (death if 0)
└─ Armor vests absorb damage

ARMS: 60 HP each (120 total)
├─ 0 HP: cannot aim, swing speed -50%
└─ Debuff: "Broken Arm"

LEGS: 85 HP each (170 total)
├─ 0 HP: movement -50%, no sprint
└─ Debuff: "Broken Leg"
```

### Status Effects

| Effect | Cause | Symptom | Cure |
|--------|-------|---------|------|
| Bleeding | Bullets, blades | -3 HP/s | Bandage (3s) |
| Heavy Bleeding | Large caliber, explosions | -8 HP/s | Bandage + Medkit |
| Broken Arm | Arm HP to 0 | Aim sway, -50% melee speed | Splint (5s) |
| Broken Leg | Leg HP to 0 | -50% move, no jump/sprint | Splint (5s) |
| Poisoned | Alien weapons | -2 HP/s for 30s | Antidote |
| Frozen | Cryo weapons | Cannot move, 2s | Wait/teammate |
| Concussed | Explosions | Blurred vision, 3s | Wait |
| Burning | Fire damage | -5 HP/s, 4s | Roll (crouch 3x) |

### Healing Items

| Item | Effect | Use Time | Stack |
|------|--------|----------|-------|
| Bandage | Stops bleeding, +10 HP | 3s | 5 |
| Medkit (Small) | +50 HP, stops bleed | 5s | 2 |
| Medkit (Large) | +100 HP, stops bleed | 8s | 1 |
| Splint | Fixes broken limbs | 5s | 2 |
| Painkillers | Ignore limb penalties, 60s | 2s | 3 |
| Adrenaline Shot | +20 HP, ignore all penalties 10s | Instant | 1 |
| Regen Stim | +5 HP/s for 10s | Instant | 1 |

### Armor System

| Armor | Protection | Durability | Weight | Penalty |
|-------|------------|------------|--------|---------|
| None | 0% | - | 0 | 0% |
| Light Vest | 25% | 50 | 1.5kg | -5% speed |
| Medium Vest | 45% | 80 | 3kg | -10% speed |
| Heavy Vest | 65% | 120 | 5kg | -20% speed |
| Alien Carapace | 80% | 150 | 4kg | -15% speed |
| Energy Shield | 100% (temp) | 50 shield | 0.5kg | 0% |

---

# 👾 ENEMIES

## Special Forces Classes

### Scout Class ⭐⭐
- **Health:** 80 HP
- **Weapons:** SMG "Viper-7", Pulse Pistol, Flashbang x2
- **Abilities:** Parkour Dash, Motion Tracker (30m), Grappling Hook
- **AI:** Patrols perimeter, flanks, flees when damaged >50%
- **Loot:** Scout Armor, SMG Ammo, Motion Sensor Module, Grappling Hook (5%)

### Assault Class ⭐⭐⭐
- **Health:** 120 HP
- **Weapons:** AR "Hammer AR-15", Combat Shotgun, Frag Grenade
- **Abilities:** Suppressing Fire, Combat Stim (+30% dmg 8s), Tactical Slide
- **AI:** Standard patrol, advances under cover, uses grenades
- **Loot:** Assault Armor Plates, Rifle Ammo, Combat Stim, Frag Grenade

### Sniper Class ⭐⭐⭐⭐
- **Health:** 70 HP
- **Weapons:** Rail Rifle "Silencer", Silenced Pistol, Smoke Grenade x2
- **Abilities:** Thermal Vision, Laser Sight, Displacement Shot (teleport 5m after fire)
- **AI:** Finds elevated positions, withdraws when approached <15m
- **Loot:** Sniper Scope, Thermal Optics (rare), Rail Rifle Ammo, Silencer

### Heavy Class ⭐⭐⭐⭐⭐
- **Health:** 250 HP + armor plates
- **Weapons:** Minigun "Reaper", Heavy Revolver, Proximity Mines x2
- **Abilities:** Bulwark Shield (500 dmg block), Intimidating Roar (slow), Siege Mode (+50% dmg)
- **AI:** Slow advance, suppresses areas, guards key points
- **Loot:** Heavy Armor Plating, Minigun Ammo, Shield Generator Core (rare)

### Medic Class ⭐⭐
- **Health:** 100 HP
- **Weapons:** PDW "Guardian", Tranq Pistol (slow), Healing Grenade x2
- **Abilities:** Combat Medic (revive allies 5s), Nano-Heal (30 HP), Trauma Kit (remove debuffs)
- **AI:** Stays behind assault units, prioritizes healing
- **Loot:** Medical Supplies, Nano-Heal Injector, Healing Grenade, Revive Defibrillator

### Engineer Class ⭐⭐⭐
- **Health:** 110 HP
- **Weapons:** Shotgun "Breacher", EMP Pistol, Turret Deployable
- **Abilities:** Sentry Turret (50 HP, 12 DPS), Barrier Wall (10s), Drone Scan
- **AI:** Creates defensive positions, sets up turrets
- **Loot:** Turret Components, EMP Grenade (rare), Drone Parts, Portable Turret Blueprint

---

## Local Fauna

### Ground Creatures

**Crag Wolf** ⭐⭐
- Pack hunter (3-6), six-legged crystalline predator
- Pounce Attack (8m leap, knockdown), Howl (summons pack)
- 60 HP, 20% damage reduction (Crystalline Hide)
- Loot: Crystal Claws, Crag Hide, Alpha Fang (rare)

**Magma Turtle** ⭐⭐⭐
- Territorial herbivore, obsidian shell with molten core
- 180 HP (shell: 400 HP), Charge (destroys terrain)
- Magma Vent (30 fire dmg), Shell Explosion on death (40 dmg, 5m)
- Loot: Obsidian Shell Fragments, Magma Core (rare), Fire-Resistant Hide

**Burrow Worm** ⭐⭐⭐⭐
- 4m ambush predator, tunnels underground
- 120 HP, invisible when burrowed, regenerates 5 HP/sec
- Swallow (grab player, QTE escape), Acid Spit (20 dmg, armor melt)
- Loot: Worm Acid, Burrow Glands, Worm Scales, Regenerative Enzyme (rare)

### Flying Creatures

**Shard Hawk** ⭐⭐
- Bird-like, crystalline wings create blinding flashes
- 40 HP, Dive Bomb, Alert Call (marks player 100m)
- Flashbang Wings (2s stun), Mirror Reflection (30% reflect)
- Loot: Crystalline Feathers, Flash Gland, Hawk Eye (rare)

**Cave Wyvern** ⭐⭐⭐⭐
- Bat-winged reptile, bio-luminescent
- 200 HP, maintains height advantage
- Sonic Screech (disables audio), Venom Breath (DoT, armor pierce)
- Loot: Wyvern Venom, Bio-Luminescent Sacs, Wing Membrane, Wyvern Heart (rare)

### Hive Creatures

**Crystal Moth (Worker)** ⭐
- Swarm (20-30), bioluminescent insects
- 15 HP each, Swarm Attack, Self-Destruct (5 dmg on death)
- Blinding Dust, Pheromone Trail
- Loot: Glow Dust, Pheromone Gland, Crystal Silk (rare)

**Hive Guardian** ⭐⭐⭐⭐⭐
- 3m tall insectoid guardian
- 300 HP, Carapace Shield (frontal immunity)
- Impale (60 dmg, bleed), Acid Spray (40 dmg), Regeneration (10 HP/sec near hive)
- Loot: Guardian Carapace, Acid Glands, Hive Pheromone, Royal Jelly (legendary)

---

## Bosses

### Mid-Game: OPERATIVE SPECTER ⭐⭐⭐⭐⭐⭐
- **Location:** Zone 3 Extraction Point
- **Health:** 500 HP + 200 HP shield

**Unique Mechanics:**
- Phase Shift (teleport every 20s, leaves decoy)
- Thermal Vision (always detects player)
- Drone Swarm (5 drones, 20 HP each)
- Execute (downed players killed in 10s)
- Adaptive Armor (damage resistance increases with hits)

**Phases:**
- Phase 1 (>50%): Aggressive, SMG + Flashbangs, reinforcements every 30s
- Phase 2 (<50%): Defensive, Experimental Charge Rifle, deployable turrets

**Rewards:** Specter's Stealth Cloak (legendary, 5%), Experimental Tech Cache, Access Card (Zone 4)

### Late-Game: THE NEXUS HIVE ⭐⭐⭐⭐⭐⭐⭐
- **Location:** Zone 4 Deep Caverns
- **Health:** 800 HP (distributed across 3 nodes)

**Unique Mechanics:**
- Tri-Network (3 nodes must be damaged to <10% within 30s or regenerate)
- Spawn Waves (constant creature spawns)
- Pheromone Cloud (slow players, attract creatures)
- Ground Collapse (destroy terrain)
- Absorption (consumes nearby creatures to heal)

---

# 📈 PROGRESSION SYSTEM

## Base/Hideout Modules

### Categories

**Storage Modules:**
- Stash Expansion (10×8 → 12×10 → 14×12 → 16×14 → 20×16)
- Ammo Box (unlimited ammo storage)
- Weapon Rack (display + quick swap)
- Secure Safe (high-value items, insurance)

**Production Modules:**
- Workbench (craft weapons, mods)
- Medbay (craft meds, auto-heal)
- Hydroponics (grow food, ingredients)
- Refinery (process raw materials)
- Armory (craft ammo, grenades)

**Training Modules:**
- Firing Range (+weapon skill XP gain)
- Gym (passive stamina bonus)
- Dojo (melee damage bonus)
- Simulator (practice raids, no risk)

**Special Modules:**
- Radio Tower (trader communication, intel)
- Trading Post (better prices, rare stock)
- Garage (vehicle storage, maintenance)
- Evacuation Prep (endgame, unlocks finale)

### Upgrade Costs (Formula)

```
Tier 1 → Tier 2: 500 credits + 10 common materials
Tier 2 → Tier 3: 2,000 credits + 10 uncommon materials
Tier 3 → Tier 4: 8,000 credits + 10 rare materials
Tier 4 → Tier 5: 32,000 credits + 10 epic materials

Formula: Base × 4^(tier-1)
```

---

## Traders System (4 Traders)

### Viktor (Weapons) 🇵🇱
- **Personality:** Gruff Polish mechanic, ex-military
- **Specialty:** Weapons, ammo, mods
- **Loyalty Levels:**
  - Level 1: Basic weapons, standard ammo
  - Level 2: Weapon mods, uncommon weapons
  - Level 3: Rare weapons, custom modifications
  - Level 4: Epic weapons, exclusive mods
  - Level 5: Legendary items, "Viktor's Custom" signature weapons

**Signature Item:** "Viktor's Hammer" — custom assault rifle, +25% reliability, -10% recoil

### Dr. Voss (Medical) 🇩🇪
- **Personality:** Clinical German medic, cold but competent
- **Specialty:** Medical supplies, stimulants, augmentations
- **Loyalty Levels:**
  - Level 1: Bandages, basic medkits
  - Level 2: Advanced meds, stimulants
  - Level 3: Augmentation kits, rare meds
  - Level 4: Experimental treatments, genetic mods
  - Level 5: "Voss Formula" — permanent stat boosts

**Signature Item:** "Voss's Regen Cocktail" — +2 HP/sec permanent regen (1 use)

### Snake Chen (Intel) 🎭
- **Personality:** Paranoid information broker, always watching
- **Specialty:** Intel, keys, maps, rare loot locations
- **Loyalty Levels:**
  - Level 1: Basic maps, extraction points
  - Level 2: Enemy patrol routes, loot spawns
  - Level 3: Secret stashes, hidden extraction points
  - Level 4: Boss locations, rare spawn intel
  - Level 5: "Snake's Network" — real-time enemy tracking

**Signature Item:** "Snake's Key" — opens any locked door (1 use)

### Mama Duchamp (Supplies) 🍛
- **Personality:** Warm Creole barter queen, feeds everyone
- **Specialty:** Food, water, barter items, crafting materials
- **Loyalty Levels:**
  - Level 1: Basic food, water, common materials
  - Level 2: Quality food, uncommon materials
  - Level 3: Gourmet food (better buffs), rare materials
  - Level 4: Exotic ingredients, epic materials
  - Level 5: "Mama's Special" — permanent carry weight +5kg

**Signature Item:** "Mama's Gumbo" — +50% stamina regen for entire raid

---

## Crafting System

### Categories

**Consumables:**
- Bandages (cloth + antiseptic)
- Medkits (bandage + painkillers + alcohol)
- Stimulants (various ingredients)
- Food (raw ingredients → cooked meals)

**Ammo:**
- Standard ammo (metal + gunpowder)
- Specialty ammo (standard + rare materials)
- Energy cells (battery + rare crystals)

**Weapon Mods:**
- Scopes (glass + metal + electronics)
- Suppressors (metal + heat-resistant materials)
- Extended Mags (metal + springs)
- Laser Sights (battery + electronics)

**Gadgets:**
- Grenades (explosive + casing)
- Mines (explosive + sensors)
- Utility items (various)

**Base Upgrades:**
- Module components (specific materials)
- Power generators (fuel + parts)
- Defense systems (weapons + electronics)

### Crafting Queue

- **Tier 1:** 1 craft slot
- **Tier 2:** 2 craft slots
- **Tier 3:** 3 craft slots
- **Time:** 2-20 minutes per item
- **Offline Progress:** Crafting continues while away

---

## Economy

### Currency

**Primary:** Credits (¢)
- Earned from: Selling loot, completing quests, trader missions
- Used for: Buying items, base upgrades, services

**Secondary:** Barter Items
- Trader-specific items (Viktor likes weapon parts, Dr. Voss likes medical samples)
- Higher trade value than credits
- Required for high-tier purchases

### Loot Tiers

1. **Trash** (gray) — Vendor fodder, 1-10¢
2. **Common** (white) — Basic items, 10-100¢
3. **Uncommon** (green) — Useful items, 100-500¢
4. **Rare** (blue) — Valuable items, 500-2,000¢
5. **Epic** (purple) — High-tier items, 2,000-10,000¢
6. **Legendary** (gold) — Best items, 10,000-50,000¢
7. **Mythic** (red) — Unique items, priceless

### Player Trading

- **At Launch:** No player trading (single-player focused)
- **Level 20 Unlock:** "Flea Market" — player-to-player trading
- **Limits:** Cannot trade quest items, legendary+ items bound

---

## Progression Loop

### Early Game (Levels 1-10, Hours 0-10)
- Tutorial missions
- First extractions
- Contact all traders
- Basic base setup
- Learn core mechanics

### Mid Game (Levels 11-20, Hours 10-30)
- Zone 2-3 access
- Trader loyalty grinding
- Hideout building
- Side quests
- First boss encounter

### Late Game (Levels 21-30, Hours 30-50)
- Zone 4 access
- Boss fights
- Max trader loyalty
- Complete base
- High-tier raids

### Endgame (Level 30+, Hours 50+)
- Evacuation mission
- Final boss
- Multiple endings
- Prestige/NG+ option

---

## Unlocks

### Weapon Categories
1. Pistols (Level 1)
2. SMGs (Level 3)
3. Shotguns (Level 5)
4. Assault Rifles (Level 8)
5. DMRs (Level 12)
6. Heavy Weapons (Level 18)
7. Special Weapons (Level 25)

### Gadgets
- Basic gadgets (Level 1-10)
- Advanced gadgets (Level 11-20)
- Special gadgets (Level 21-30)

### Zones
- Zone 1: Starting area (Level 1+)
- Zone 2: Medium difficulty (Level 8+)
- Zone 3: High difficulty (Level 15+)
- Zone 4: Extreme difficulty (Level 22+)
- Zone 5: Endgame (Level 28+)

### Skill Trees (Passive Bonuses)
- **Combat:** Damage, accuracy, reload speed
- **Survival:** Health, stamina, resistance
- **Technical:** Crafting speed, resource yield
- **Social:** Trader prices, quest rewards

---

# 📖 STORY ARC

## Act I: Awakening (Hours 0-10)

**Opening:** Player wakes from cryo-stasis 18 months after Blackout
**Situation:** Small outpost, 12 survivors, minimal resources
**Goal:** Survive, establish contact with other survivors

### Key Missions
1. Wake — Escape cryo, assess situation
2. First Steps — Gather resources, repair defenses
3. Blood and Bone — Survive first fauna attack
4. Echoes of the Past — Find survivor logs
5. The Signal — Repair radio, contact others
6. The Outpost — Survive/evacuate first special forces assault

**Act I Climax:** The Choice
- TF Prometheus assault incoming
- Evacuate (save people, lose resources) OR
- Ambush (high risk, possible victory) OR
- Negotiate (try to deal)

---

## Act II: Ascent (Hours 10-30)

**Goal:** Build strength to repair The Tether and call evacuation

### Storylines

**Unification:**
- Contact and unite survivor factions
- Resolve internal conflicts
- Council of Survivors meeting

**The Truth:**
- Discover Project ALCHEMIST facility
- Learn about the Hearth
- Decide what to do with knowledge

**Escalation:**
- TF Prometheus intensifies operations
- Full military assaults
- Total war

**The Traders:**
- Build relationship
- Discover secret employer
- Choose ally or enemy

**The Planet Wakes:**
- Fauna coordination increases
- The Calling (massive assaults)
- Path to The Deeps opens

**Act II Climax:** The Breach
- Three-front war: Special Forces vs Fauna vs Survivors
- Attempt Tether repair
- Victory → Tether operational, evacuation possible

---

## Act III: Extraction (Hours 30-50)

**Setup:** Tether partially operational, evacuation signal sent, 72-hour countdown

### Final Countdown

**Hours 0-24: Consolidation**
- Secure Tether approach
- Final resource gathering
- Desperate raids

**Hours 24-48: The Gauntlet**
- Special forces assault player base
- Traders commit to side
- Fauna assaults intensify

**Hours 48-72: The Climax**
- Evacuation ship arrives
- Three-way final battle
- Multiple objectives

---

## Multiple Endings

### Ending A: Liberation (Best)
- High survivor count, strong alliances
- Most survivors escape
- Player chooses: leave or stay
- Epilogue: Hope, justice, new beginning

### Ending B: Pyrrhic Victory
- Moderate survivor count
- Significant losses
- Questions remain unanswered
- Epilogue: Survival at cost

### Ending C: Sacrifice
- Low survivor count
- Player sacrifices self
- Others survive
- Epilogue: Heroism remembered

### Ending D: Defiance
- Choose not to evacuate
- Establish permanent colony
- Peace with planet
- Epilogue: New home

### Ending E: Assimilation (Secret)
- Excessive Hearth exposure
- Player merges with Hearth
- Becomes part of planet
- Epilogue: Transcendence or horror

### Ending F: Corporate Victory (Failure)
- Lose final battle
- TF Prometheus wins
- Survivors captured/killed
- Epilogue: Dystopian, sequel setup

### Hearth Resolution (Modifier)

**Destroy:** Cripple planet's "mind" → Fauna disorganized → Planet dies
**Control:** Attempt to control → High risk → New God or Tyrant
**Communicate:** Talk to Hearth → Hardest path → Diplomat or Fool
**Ignore:** Leave alone → Planet remains active → Pragmatist or Coward

---

# 🎨 ART & VISUALS

## Visual Style

**3D Voxel with Side Camera (2.5D)**
- Perspective camera (NOT orthographic)
- Angled 30-45° from straight-on (like Crossy Road)
- Full 3D depth, but gameplay on 2D plane
- Camera locked to side, no player rotation

## Color Palette

- **Base:** Desaturated earth tones, rust, gray
- **Accent:** Alien greens, bio-luminescent blues
- **Warning:** Orange-red (danger, special forces)
- **Hope:** Clean whites, bright blues (technology, sky)

## Lighting

- Harsh sunlight (day)
- Deep shadows, bio-luminescence (night)
- Flickering industrial (interiors)
- Eerie alien glow (The Deeps)

## Voxel Aesthetic

- Blocky, pixel-art inspired icons with voxel depth
- Dark, industrial palette with high-contrast accents
- Subtle glow effects for interactive elements
- Scan-line/noise textures for atmosphere

---

# 📱 UI/UX DESIGN

## Main Menu — The Hideout

```
┌─────────────────────────────────┐
│  [PLAYER INFO BAR - Always]     │ ← Level, Currency, Status
├─────────────────────────────────┤
│    [3D HIDEOUT SCENE]           │ ← Isometric voxel base
│    Rotatable, interactive       │   Tap hotspots to access
├─────────────────────────────────┤
│  [BOTTOM NAV - 6 tabs]          │ ← Primary navigation
│  RAID │ STASH │ TRADERS │ etc.  │
└─────────────────────────────────┘
```

### Bottom Navigation

| Tab | Description |
|-----|-------------|
| RAID | Start raid, select mission |
| STASH | Personal inventory |
| TRADERS | Buy/sell, quests |
| CRAFT | Crafting system |
| BASE | Hideout upgrades |
| SETTINGS | Options, account |

---

## Inventory System

### Hybrid: Grid-based + Weight Limits

**Stash:** 10×8 (80 cells) — expandable via base upgrades
**Backpack:** Varies by item (6×4 to 10×6)

### Equipment Slots

- Head (helmet, hats)
- Face (gas mask, NVG, glasses)
- Ears (headset, comms)
- Vest (armor, tactical vest)
- Weapon 1 (primary)
- Weapon 2 (secondary/sidearm)
- Backpack (storage expansion)
- Belt (utility belt, pouches)

### Item Sizes

```
Ammo: 1×1      | Mag: 1×2
Medkit: 2×1    | Bandage: 1×1
Rifle: 5×2     | Pistol: 2×1
Grenade: 1×1   | Key: 1×1
```

### Weight System

```
0-70%:   Normal (green)
70-85%:  Slight penalty (yellow)
85-100%: Heavy penalty (orange)
100%+:   Over-encumbered (red) - no sprint
```

### Touch Interactions

- **Tap:** Select item
- **Long-press:** Context menu
- **Drag:** Move/equip
- **Double-tap:** Quick-use
- **Pinch:** Zoom grid

---

## Raid Preparation

```
┌─────────────────────────────────────┐
│ [MAP NAME] - LOADOUT                │
├─────────────────────────────────────┤
│ [PAPER DOLL]  │  EQUIPPED GEAR      │
│               │  PRIMARY: AK-74     │
│               │  SECONDARY: PM      │
│               │  ARMOR: Lvl 3 Vest  │
├─────────────────────────────────────┤
│ WEIGHT ██████░ 18/35kg              │
│ ENCUMB: Normal                      │
├─────────────────────────────────────┤
│ [QUICK ACCESS BAR - Editable]       │
├─────────────────────────────────────┤
│ MISSION OBJECTIVES                  │
│ □ Extract with 3+ items             │
│ □ Kill 2 enemies                    │
│ ☑ Survive                           │
├─────────────────────────────────────┤
│ EXTRACTION POINTS [PREVIEW]         │
├─────────────────────────────────────┤
│    [CANCEL]    [DEPLOY RAID]        │
└─────────────────────────────────────┘
```

---

## In-Raid HUD

```
┌─────────────────────────────────────┐
│ 02:47 ⏱️  │  KILLS: 3  │  🚪 2/3   │
├─────────────────────────────────────┤
│                                     │
│          [GAME VIEW]                │
│      3D Voxel World                 │
│                                     │
├─────────────────────────────────────┤
│ ❤️ ████████░░ 85%  │  ⚡ ██████████ │
├─────────────────────────────────────┤
│   30/90  🔫           │  [MINIMAP]  │
├───────────────────────┴──────────────┤
│ [QUICK ACCESS BAR]                   │
│  [🔫] [🔫] [💊] [💉] [💣] [🍽️]      │
├─────────────────────────────────────┤
│ [D-PAD]              [ACTION BTN]   │
│    ▲                  ┌──┐          │
│  ◄   ►                │⚔️│ SHOOT   │
│    ▼                  └──┘          │
└─────────────────────────────────────┘
```

### Health Display

**Simplified Body Parts:**
- Health bar: 85/100
- Body diagram (head, torso, legs)
- Status effect icons

### Touch Controls

- **D-pad:** Movement (X/Y only, Z locked)
- **Action buttons:** Shoot, Reload, Crouch, Run
- **Quick access:** 6 slots
- **Gestures:** Swipe for special actions

---

# 🎵 AUDIO DESIGN

## Ambient Sounds

- Wind (constant, varying intensity)
- Distant creatures (unsettling, unknown)
- Machinery (groaning, failing)
- Silence (often more terrifying)

## Music

- Minimal
- Rising tension during threats
- Brief relief after victories
- Emotional character moments

## Sound Cues

- Fauna calls (identifiable, learnable)
- Special forces radio chatter
- Structural creaking (base damage)
- The Hearth's "song" (late game, unsettling)

---

# 🎯 DESIGN TARGETS

## Balance Targets

- **50-80 hours** to max level
- **80-120 hours** for complete evacuation
- **Mobile-friendly:** 10-15 min raids, offline progress, daily hooks
- **Difficulty:** Challenging but fair, learnable patterns

## Session Structure

- **Raid length:** 5-15 minutes
- **Extraction success rate:** 40-60% (varies by skill)
- **Death penalty:** Lose all brought + found items
- **Progression:** Persistent between raids

---

# 📊 MONETIZATION (TBD)

## Free-to-Play Friendly

- All gameplay content unlockable through play
- No pay-to-win mechanics
- Cosmetics only (skins, effects)

## Possible Monetization

- Battle Pass (seasonal cosmetics)
- Cosmetic store (skins, emotes)
- Convenience (stash expansion, XP boost)
- **NO:** Gameplay advantages, better weapons, easier extraction

---

# 🚀 DEVELOPMENT PHASES

## Phase 1: Prototype (2-4 weeks)
- Unity setup + URP
- NativeVoxReader import
- Basic 2.5D camera
- X/Y movement, Z locked
- Simple destruction

## Phase 2: Core Systems (4-6 weeks)
- Greedy meshing
- Bitmask neighbor system
- Structural integrity physics
- Object pooling
- GPU Instancing

## Phase 3: Game Loop (6-8 weeks)
- Extraction mechanics
- Inventory system
- Death penalty
- Stash persistence
- Basic enemies

## Phase 4: Tarkov Mechanics (8-12 weeks)
- Weight/encumbrance
- Body part damage
- Status effects
- Traders with loyalty
- Stash upgrades
- Crafting system

---

# 📝 APPENDIX

## Key Terms

- **The Blackout** — Day the colony went silent
- **The Tether** — Orbital elevator
- **The Hearth** — Alien terraforming engine
- **The Deeps** — Underground cave systems
- **The Calling** — Coordinated fauna assault
- **Project ALCHEMIST** — Secret research program
- **Task Force PROMETHEUS** — Special forces group
- **The Caravan** — Trader faction
- **Cryolithium** — Rare resource, FTL component

## Reference Games

- They Are Billions (survival, base defense)
- XCOM 2 (tactics, base building, story)
- Subnautica (survival, mystery, alien world)
- Dead Space (horror, mystery, corporate evil)
- Frostpunk (survival, leadership, hard choices)
- Escape from Tarkov (extraction, loot, traders, hideout)

---

**END OF GDD v1.0**

*Date: March 2, 2026*
*Author: Roman Morozov + Kryuk AI*
*Status: Complete — Ready for Prototype Development*
