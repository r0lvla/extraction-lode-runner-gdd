# EXTRACTION LODE RUNNER — TECHNICAL RESEARCH
## Research Document v1.0

**Date:** 2026-03-02
**Purpose:** Technical decisions and research for game development
**Target:** Unity 2022.3+ LTS + URP on Mobile (iOS/Android)

---

# 🎯 ENGINE DECISION: UNITY

## Final Recommendation: **Unity (однозначно)**

### Why Unity, not Unreal:

| Критерий | Unity | Unreal |
|----------|-------|--------|
| **Voxel поддержка** | ✅ NativeVoxReader, Voxel Toolkit, готовые assets | ⚠️ Voxel Plugin Pro в limbo (v1.2 EOL, v2.0 в разработке) |
| **Mobile APK size** | ✅ 15-50 MB | ⚠️ 180-240 MB база |
| **Mobile performance** | ✅ Проверенный (Crossy Road, Minecraft PE) | ⚠️ Требует агрессивной оптимизации |
| **2.5D camera** | ✅ Lock X-axis, perspective | ✅ Тоже отлично |
| **Destruction physics** | ⚠️ Custom или assets | ✅ Chaos built-in |
| **Voxel → Mobile** | ✅ 500K-1M voxels стабильно | ⚠️ Не tested широко |
| **Стоимость** | ✅ Free до $200K revenue | ✅ Free до $1M revenue |

**Критический фактор:** Unreal Voxel Plugin в limbo — это блокер для production.

---

# 🛠️ UNITY WORKFLOW

## Complete Stack

```
1. MagicaVoxel (бесплатно) → создание voxel моделей
2. NativeVoxReader (GitHub, free) → импорт .vox в Unity
3. Unity 2022.3+ LTS + URP → рендеринг
4. GPU Instancing → 100x faster performance
5. Custom destruction system → bitwise neighbor tracking
```

## Import Pipeline

1. Create voxel models in MagicaVoxel
2. Export as .vox format
3. Import into Unity using NativeVoxReader
4. Apply GPU Instancing material
5. Setup destruction colliders

---

# 📷 2.5D CAMERA SYSTEM

## Camera Setup (From Fighting Game Research)

### Camera Type: **Perspective (NOT Orthographic)**

**Critical Insight from Crossy Road:**
- Initially used orthographic straight-on view
- Developer rotated camera to show voxels at angle: "looked 100 times better"
- Angled isometric-style view dramatically improves voxel visual appeal

### Recommended Settings

```csharp
// Camera position: angled isometric (как Crossy Road)
Camera.rotation = new Vector3(30°, 0, 0);  // angled down
Camera.orthographic = false;  // PERSPECTIVE, не orthographic!
Camera.fieldOfView = 35-45°;  // Slight depth without distortion

// Movement locked to X/Y plane
player.transform.position = new Vector3(
    input.x,
    input.y + jumpHeight,
    0  // Z always locked to 0
);

// Camera follows player with lerp smoothing
camera.position = Vector3.Lerp(
    camera.position,
    new Vector3(player.x, player.y + heightOffset, -distance),
    smoothingFactor
);
```

## Camera Techniques

### 1. Camera-Window Technique
- Character moves within invisible window
- Camera only moves when player hits window edge
- Provides stable view while allowing character movement freedom
- **Used in:** Super Mario World, Rayman, Sonic, modern indie games

### 2. Platform-Snapping
- Camera stays stable during jumps
- Snaps to player position only when landing on platform
- Eliminates vertical camera motion during jumps
- **Used in:** Super Mario World, Rayman, Awesomenauts

### 3. Lerp-Smoothing (Linear Interpolation)
- Most ubiquitous technique for smooth camera movement
- `position = lerp(currentPos, targetPos, t)`
- Reduces jarring speed changes during jumps/movement
- **Used in:** Donkey Kong Country, Super Meat Boy, most modern platformers

### 4. Dual-Forward-Focus
- Camera shows more space in direction player is facing
- When direction changes, camera smoothly switches to new forward view
- **Used in:** Street Fighter (bidirectional), Cave Story, Bonanza Bros.

## Complete Camera System

```
Camera Type: Perspective (NOT orthographic)
Position: Angled isometric-style (like Crossy Road)
Movement: Camera-window + lerp-smoothing
Vertical: Platform-snapping for jumps
Zoom: Static or subtle zoom-to-fit for boss fights
Rotation: LOCKED (no player camera control)
```

## Movement Constraints

```
Player Movement Code:
Movement Axes: X (horizontal), Y (vertical/jump)
Z-Axis: LOCKED (no depth movement)
Collision: 2D hitboxes on 3D models

Implementation:
1. Constrain Rigidbody/character controller to X/Y plane only
2. Snap character Z-position to fixed value every frame
3. Use 2D collision detection (box/circle colliders)
4. Visual 3D depth exists, gameplay is 2D
```

---

# 💥 VOXEL DESTRUCTION

## Optimization Techniques

### 1. Greedy Meshing

**Concept:** Combines adjacent voxels into larger quads instead of rendering each cube face separately.

**Performance:**
- **5.7x faster** than naive approach
- Sector's Edge benchmark: **0.48ms per chunk**
- Critical for mobile performance

**Implementation:**
1. Scan voxel grid for adjacent faces
2. Combine into largest possible quads
3. Generate mesh with reduced vertices
4. Render combined mesh

### 2. Bitmask Neighbor System

**Concept:** Each voxel stores a 6-bit mask indicating which neighbors exist.

```csharp
// Each voxel: 1 byte (6 bits for neighbors)
byte neighborMask;  // 0b00111111 = 6 neighbors

// Bit layout:
// Bit 0: +X neighbor exists
// Bit 1: -X neighbor exists
// Bit 2: +Y neighbor exists
// Bit 3: -Y neighbor exists
// Bit 4: +Z neighbor exists
// Bit 5: -Z neighbor exists

// On destruction:
UpdateNeighborBitmasks(destroyedVoxel);
CheckStructuralIntegrity();  // flood-fill to ground
EnablePhysicsForFloatingGroups();
```

**Benefits:**
- Fast visibility culling (don't render hidden faces)
- Fast structural integrity checks
- Minimal memory overhead (1 byte per voxel)

### 3. Object Pooling (CRITICAL for Mobile)

```csharp
// Pre-warm debris pool
DebrisPool pool = new DebrisPool(50);  // 50 pre-allocated

// Mobile limits:
MAX_PHYSICS_DEBRIS = 20;      // simultaneous rigid bodies
DEBRIS_LIFETIME = 10 sec;     // auto-cleanup
MAX_VOXELS_PER_FRAME = 100;   // destruction rate limit
```

**Why Critical:**
- Mobile CPUs struggle with many physics objects
- Object pooling eliminates garbage collection spikes
- Pre-allocated debris ready for instant use

### 4. GPU Instancing

**Performance:**
- **BEFORE instancing:** 16,900 voxels = 19,997 µs
- **WITH instancing:** 16,900 voxels = 199 µs
- **100x faster!**

**Implementation:**
1. Use same material for all voxels of same type
2. Enable GPU instancing in material settings
3. Batch render calls automatically
4. Critical for mobile where draw calls are expensive

---

# 📱 MOBILE PERFORMANCE

## Tested Limits (Low-end Android ZTE Blade A51)

| Voxel Count | Frame Time | GPU Time | Status |
|-------------|------------|----------|--------|
| 500K voxels | ~10 ms | ~7 ms | ✅ Target |
| 1M voxels | 16.5 ms | 11.8 ms | ⚠️ Acceptable |
| 1.2M voxels | 32.5 ms | 26.3 ms | ❌ Too slow |

**Recommendation:** Target **500K-1M voxels** for mid-range mobile

## Optimization Strategies

### 1. Inner Voxel Culling
- Remove voxels completely surrounded by others
- **42x reduction** in voxel count
- Only render visible surfaces

### 2. Face Culling
- Don't render cube faces that touch neighbors
- **6x less vertices**
- Combine with greedy meshing for maximum effect

### 3. Data Packing
- Pack voxel data into minimal bytes
- Original: 28 bytes per voxel
- Optimized: **8 bytes per voxel**
- **3.5x memory reduction**

### 4. Distance LOD
- No physics beyond 50m
- Simplified meshes at distance
- Reduce voxel count for far objects

## Mobile Limits

```
MAX_DEBRIS = 20              // simultaneous physics debris
DEBRIS_LIFETIME = 10 sec     // auto-cleanup
MAX_VOXELS_PER_FRAME = 100   // destruction rate limit
TARGET_FPS = 60              // mobile target
GPU_BUDGET = <16 ms          // per frame
VOXEL_TARGET = 500K-1M       // per scene
```

---

# 🎨 ART PIPELINE

## MagicaVoxel Workflow

1. **Create Models**
   - Use MagicaVoxel (free)
   - Build characters, props, terrain
   - Export as .vox format

2. **Import to Unity**
   - Use NativeVoxReader (GitHub, free)
   - Drag .vox files into Unity
   - Automatic mesh generation

3. **Setup Materials**
   - Apply URP material
   - Enable GPU instancing
   - Set up texture atlas

4. **Add Physics**
   - Mesh colliders for static terrain
   - Box colliders for dynamic voxels
   - Destruction zones marked

## Character Creation

### Standard Voxel Pipeline
- Create in MagicaVoxel
- Export as single mesh or separate parts
- Rig in Unity or external tool
- Animate using Unity's animation system

### Animation Techniques

**Key-Frame Animation:**
- Hand-animate every frame
- Best for stylized characters
- More control, more labor

**Limited Frame Animation (Arc System Style):**
- Deliberately hold frames longer
- Skip frames for "snappy" feel
- Mimics 2D sprite animation timing
- Critical for voxel aesthetic

---

# 🎮 FIGHTING GAME TECHNIQUES

## Camera & Presentation

### From Tekken 8 / Street Fighter 6

**Camera Technique:**
- **All modern fighting games use PERSPECTIVE cameras**, not orthographic
- Creates depth and visual interest while maintaining 2D gameplay
- Camera positioned at angle to show 3D depth

**Movement Constraints:**
- Characters constrained to X/Y axes only
- NO Z-depth movement (no moving toward/away from camera)
- Collision detection simplified to 2D hitboxes

### From Arc System Works (Guilty Gear)

**"Kill Everything 3D" Philosophy:**
- Goal: Make 3D models look like high-res 2D sprites
- Intentionally limited animation (not smooth, feels like sprite animation)
- Character-specific lighting (each character has custom light rig)
- Hand-keyed animation for cutscenes (no mocap for anime feel)

**Vertex Normal Editing:**
- Manually edit vertex normals to create clean shadow shapes
- Fixes skeletal mesh normal recalculation issues
- Critical for anime-style cel shading

**Cel Shading:**
- Custom shaders for anime look
- Limited color palette (3-5 tones per character)
- Sharp shadow boundaries (no smooth gradients)
- Hand-tweaked per-frame for consistency

## Visual Polish Techniques

**From Crossy Road:**
- Angled camera shows voxel depth
- Simple, clear hitboxes
- Bright, saturated colors

**From Fighting Games:**
- Particle effects on impact (dust, sparkles)
- Screen shake for big moments
- Hit pause (frame freeze) on impact
- Makes combat feel crunchy

---

# 🌍 ENVIRONMENT SYSTEM

## Parallax Scrolling

```
Layer 1 (Far): Sky/atmosphere (moves slowest)
Layer 2 (Mid): Distant environment (medium speed)
Layer 3 (Near): Immediate background (fastest parallax)
Layer 4 (Play): Character + platforms (camera-relative)
Layer 5 (Fore): Foreground elements (in front of player)
```

**Implementation:**
1. Create parallax script that moves layers at different speeds
2. Use depth-of-field to blur distant layers
3. Add fog/atmosphere to increase depth perception
4. Foreground elements for framing (bushes, particles)

---

# 🔧 TECHNICAL STACK SUMMARY

## Engine: Unity 2022.3+ LTS

**Why:**
- Mobile-proven (Crossy Road, Minecraft PE)
- Excellent C# scripting
- URP optimized for mobile
- Large community, many assets

## Render Pipeline: URP (Universal Render Pipeline)

**Why:**
- Mobile-optimized
- Good balance of quality/performance
- Supports GPU instancing
- Custom shader support

## Voxel Import: NativeVoxReader

**Why:**
- Free (GitHub)
- Direct .vox import
- Works with MagicaVoxel
- No runtime cost

## Rendering: GPU Instancing

**Why:**
- 100x performance boost
- Critical for mobile
- Reduces draw calls
- Simple to implement

## Destruction: Custom System

**Why:**
- Full control
- Mobile-optimized
- Bitmask neighbor tracking
- Object pooling integrated

---

# 📊 PERFORMANCE BUDGET

## Target Hardware

**Minimum:**
- 2GB RAM
- OpenGL ES 3.0
- Mid-range mobile GPU

**Recommended:**
- 4GB RAM
- Vulkan support
- High-end mobile GPU

## Frame Budget (60 FPS = 16.67ms)

```
Game Logic:        2-3 ms
Physics:           3-4 ms
Animation:         1-2 ms
Rendering:         8-10 ms
GPU Instancing:    <1 ms
Total:             ~14-16 ms (within budget)
```

## Memory Budget

```
Textures:          100-200 MB
Meshes:            50-100 MB
Audio:             20-50 MB
Scripts/Data:      10-20 MB
Voxel Data:        50-100 MB
Total:             ~250-500 MB (safe for mobile)
```

---

# 🚫 UNREAL ENGINE RESEARCH

## Why Unreal Was Rejected

### Voxel Plugin Status

**Voxel Plugin Pro (v1.2):**
- ❌ END-OF-LIFE
- ❌ Only bug fixes, no new features
- ❌ Doesn't work above UE 5.1.0
- ❌ NO Lumen support
- ❌ NOT production-ready for new projects

**Voxel Plugin 2.0:**
- ⚠️ In active development for UE 5.6/5.7
- ⚠️ Currently buggy, not production-ready
- ⚠️ No release date
- ❌ Risk for production timeline

### Mobile Concerns

**APK Size:**
- Base "Hello World": 180-240 MB unoptimized
- Can reduce to 30-50 MB with aggressive optimization
- Google Play limit: 100-150 MB base APK

**Performance:**
- Viable with optimization
- PUBG Mobile, Fortnite Mobile successful
- But requires significant optimization effort

## Unreal as Plan B

If Voxel Plugin 2.0 matures in 6-12 months → consider migration
For now: **Unity is the safe choice**

---

# 📋 IMPLEMENTATION CHECKLIST

## Phase 1: Prototype (2-4 weeks)

- [ ] Unity 2022.3+ LTS setup
- [ ] URP configuration
- [ ] NativeVoxReader import working
- [ ] Basic 2.5D camera (perspective, angled)
- [ ] X/Y movement, Z locked
- [ ] Simple destruction (remove voxels on click)
- [ ] Basic character controller
- [ ] Mobile touch controls (D-pad + buttons)

## Phase 2: Core Systems (4-6 weeks)

- [ ] Greedy meshing implementation
- [ ] Bitmask neighbor system
- [ ] Structural integrity physics
- [ ] Object pooling for debris
- [ ] GPU Instancing renderer
- [ ] Voxel terrain generation
- [ ] Save/Load system

## Phase 3: Game Loop (6-8 weeks)

- [ ] Extraction mechanics (enter → loot → exit)
- [ ] Inventory system (grid-based)
- [ ] Death penalty (lose items)
- [ ] Stash persistence
- [ ] Basic enemies (AI, pathfinding)
- [ ] Extraction zones
- [ ] Mission objectives

## Phase 4: Tarkov Mechanics (8-12 weeks)

- [ ] Weight/encumbrance system
- [ ] Body part damage
- [ ] Status effects (bleeding, broken leg)
- [ ] Traders with loyalty
- [ ] Stash upgrades
- [ ] Crafting system
- [ ] Full UI/UX implementation
- [ ] Sound design

---

# 🎯 SUCCESS CRITERIA

## Technical Goals

- [ ] 60 FPS on mid-range mobile
- [ ] <500 MB memory usage
- [ ] <50 MB APK size
- [ ] 5-15 minute raid sessions
- [ ] Stable extraction loop
- [ ] No crashes during gameplay

## Visual Goals

- [ ] 3D voxel aesthetic with depth
- [ ] Smooth 2.5D camera
- [ ] Satisfying destruction physics
- [ ] Clear UI on mobile screens
- [ ] Performance maintains with 20+ enemies

## Gameplay Goals

- [ ] Hardcore but fair
- [ ] Meaningful choices
- [ ] Clear progression
- [ ] Short session loops
- [ ] Addictive extraction cycle

---

**END OF TECHNICAL RESEARCH v1.0**

*Date: March 2, 2026*
*Purpose: Reference document for development*
*Status: Complete — Ready for Prototype Phase*
