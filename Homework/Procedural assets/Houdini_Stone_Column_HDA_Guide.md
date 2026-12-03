# Procedural Stone Column HDA — Houdini → Unreal 5.7

A step-by-step guide to building a procedural classical stone column (plinth, moulded base, fluted drum shaft with entasis, capital) as a Houdini Digital Asset, with game-ready output for Unreal Engine 5.7.

Node names target Houdini 20.5/21.

---

## Step 0 — Plan the tool before building

Break the column into parts, each with its own controls:

```
COLUMN
├── Plinth   (box)
├── Base     (revolved profile: torus / scotia / torus mouldings)
├── Shaft    (stacked drums: entasis + fluting)
├── Capital  (revolved echinus + box abacus)
└── Damage / UVs / Output
```

**Exposed parameters** (on the HDA top level):

| Folder | Parameter | Type | Example default |
|---|---|---|---|
| Dimensions | `total_height`, `radius` | float | 6.0, 0.4 |
| | `plinth_height`, `base_height`, `capital_height` | float | 0.25, 0.3, 0.5 |
| | `shaft_height` (hidden, expression) | float | `ch("total_height")-ch("plinth_height")-ch("base_height")-ch("capital_height")` |
| Shaft | `drum_count` | int | 5 |
| | `flute_count`, `flute_depth`, `flute_fillet` | int/float | 20, 0.06, 0.0 |
| | `top_taper`, `entasis_ramp` | float/ramp | 0.85, curve |
| Damage | `seed`, `edge_damage`, `chunk_count`, `chunk_size` | various | |
| Output | `enable_damage`, `preview_mode` | toggles | |

**Key principle:** every internal node reads from these parameters via `ch("../param")`. Never hard-code a value you might want to change.

---

## Step 1 — Set up the container

1. In `/obj`, create a **Geometry** node → `column_build`.
2. Inside, drop an empty **Subnetwork** → `stone_column`. Build everything inside it; it becomes the HDA later.
3. Gear icon → **Edit Parameter Interface** on the subnet. Add the parameters above in folders.

Internal nodes can now use `ch("../radius")` etc.

---

## Step 2 — The shaft (drums + entasis + fluting)

### 2a. Drum centre points
**Attribute Wrangle**, Run Over: **Detail (only once)**, no input:

```c
int   n = chi("../drum_count");
float H = chf("../shaft_height");
for (int i = 0; i < n; i++) {
    int pt = addpoint(0, set(0, (i + 0.5) * H / n, 0));
    setpointattrib(0, "drum_id", pt, i);
}
```

### 2b. One drum template
- **Tube SOP**: Primitive Type *Polygon*, Orientation *Y*, Radius *1*, End Caps *on*
  - Height: `ch("../shaft_height")/ch("../drum_count")`
  - Columns: `ch("../flute_count")*12` (must be a multiple of flute count so every flute gets equal points)
  - Rows: ~10
- **Group SOP** → keep primitives by normal (up/down) → group `caps`
- **Group Promote** → `caps` prims → edges, *Include Only Elements on the Boundary*
- **PolyBevel** on those edges (small offset, 2 divisions) — the soft chamfer real stone drums have.

### 2c. Copy to Points
**Copy to Points**: template drum in input 1, drum points in input 2. Each drum now sits at its world height and carries `drum_id`.

### 2d. Shape wrangle (Run Over: Points)

```c
float H      = chf("../shaft_height");
float R      = chf("../radius");
int   F      = chi("../flute_count");
float D      = chf("../flute_depth");
float fillet = chf("../flute_fillet");   // 0 = Doric sharp arris, ~0.15 = Ionic flat band
float taper  = chf("../top_taper");

float u   = clamp(@P.y / H, 0, 1);              // 0 bottom -> 1 top
float rel = length(set(@P.x, @P.z));            // preserves the bevel (tube radius was 1)

// Entasis: ramp stays flat for the lower third, then curves inward
float profile = lerp(1.0, taper, chramp("../entasis_ramp", u));

// Fluting: abs(sin) gives a sharp arris at 0, a rounded hollow at 1
float a = atan2(@P.z, @P.x);
float s = smoothstep(fillet, 1.0, abs(sin(a * F * 0.5)));
float fade = smoothstep(0.0, 0.02, u) * (1.0 - smoothstep(0.98, 1.0, u)); // flutes stop near the ends
float r = R * profile * (1.0 - D * pow(s, 0.6) * fade) * rel;

@P.x = cos(a) * r;
@P.z = sin(a) * r;
f@shaft_u = u;
s@name = sprintf("shaft_drum_%02d", i@drum_id);
```

**Why it works:**
- Because every drum uses **world** height, the entasis curve is continuous across drum seams.
- Multiplying by `rel` keeps the bevel instead of flattening it.

### 2e. Normals and placement
- **Normal SOP**, cusp angle ~40°, so arrises stay crisp and flutes shade smoothly.
- **Transform**: Translate Y = `ch("../plinth_height")+ch("../base_height")`.

---

## Step 3 — Base and capital (revolved profiles)

Mouldings are easiest as a 2D silhouette revolved around the axis.

### Base
1. **Curve SOP** in the XY plane, drawn in **normalised units** (x = 1 is the shaft radius, y from 0 to 1). Start on the axis at (0,0), draw out and up the profile (lower torus → scotia hollow → upper torus → fillet meeting the shaft at x ≈ 1.0), end on the axis at (0,1).
2. **Resample** for smooth curves.
3. **Revolve SOP** around Y, Divisions = `ch("../flute_count")*4`.
4. **Fuse** to weld the pole points.
5. **Transform**:
   - Scale X/Z = `ch("../radius")`
   - Scale Y = `ch("../base_height")/bbox(0, D_YSIZE)`
   - Translate Y = `ch("../plinth_height")`

Drawing the profile normalised means it stays in proportion at any radius or height.

### Plinth
**Box**: size X/Z = `ch("../radius")*2*1.5`, Y = `ch("../plinth_height")`, centre Y = half its height.

### Capital (Doric example)
- **Echinus**: same curve → revolve → transform method, profile flaring from x ≈ 0.85 to x ≈ 1.35.
- **Abacus**: square **Box** on top, ~40% of `capital_height`.
- Translate the capital up by plinth + base + shaft heights.

Give each part an `s@name` (`plinth`, `base`, `capital`) and **Merge** all parts.

> **Stretch goal:** add HDA inputs for custom profile curves so artists can draw their own mouldings without opening the asset.

---

## Step 4 — Weathering and damage

Damage **per piece**, so each stone block wears uniquely.

1. **For-Each Named Primitive** loop over `name`.
2. Inside: **Labs Edge Damage**, Seed = `ch("../seed") + detail("../foreach_begin1_metadata1","iteration",0)` (use the "Create Meta Import Node" button on the begin block).
3. **Missing chunks (optional):** **Scatter** a few points (`chunk_count`) → **Copy to Points** noisy spheres (Sphere + **Mountain** SOP) → **Boolean Subtract**.
4. **Surface pitting (optional, expensive):** **VDB from Polygons** → **Volume Wrangle** `@surface += noise(@P * 8) * 0.004;` → **Convert VDB**.
5. Put all post-clean-mesh work behind a **Switch** driven by `enable_damage`, so proportion tweaking stays fast.

**Wear mask for the material:** **Measure SOP** (Curvature) → remap into `Cd`. Use it in Unreal as a vertex-colour mask for edge wear or moss.

---

## Step 5 — UVs and game-ready output

- **UVs:** **Labs Auto UV** or **UV Flatten** on the damaged mesh. For large stone, a **world-aligned/triplanar material** in UE often looks better and hides seams; keep a clean UV set anyway for lightmaps and masks.
- **Material assignment:** primitive attribute `s@unreal_material = "/Game/Materials/M_Stone.M_Stone";` — Houdini Engine assigns it automatically.
- **Optimisation:**
  - **Nanite** (recommended for static stone in UE 5.x): keep it dense; **PolyReduce** to a sensible budget.
  - Non-Nanite: PolyReduce a low-poly version and bake normals from the high-poly.
- **Multiple outputs:** **Output SOPs** — index 0 = render mesh, index 1 = simple collision (cylinders/boxes; use the `UCX_` prefix if exporting via FBX).

---

## Step 6 — Turn it into an HDA

1. Right-click the subnet → **Create Digital Asset**.
   - Operator name: `yourname::stone_column::1.0` (namespace + version makes future updates safe).
   - Save to `$HIP/otls/` or a shared HDA library.
2. **Type Properties → Parameters:**
   - Set ranges (e.g. flute_count 0–32, locked minimum 0).
   - Add **Disable When** rules (e.g. damage params disabled when `enable_damage == 0`).
3. **Help tab:** short description of each parameter — expected in studio pipelines.
4. **Test extremes:** 1 drum, 0 flutes, very tall/thin, very short/wide. Check cook time with the **Performance Monitor**.
5. **Save → Match Current Definition** to lock it.

---

## Step 7 — Use it in Unreal 5.7

1. Enable the **Houdini Engine** plugin (requires a local Houdini install/licence).
2. Drag the `.hda` into the Content Browser, then into the level — parameters appear in the Details panel.
3. Adjust, then **Bake** to a Static Mesh and enable Nanite on it.
4. Without Houdini Engine: export via **ROP FBX/USD**. Houdini works in metres, UE in centimetres — the Engine plugin converts automatically; check scale on FBX export.

---

## Network overview

```
drum_points ─┐
tube → caps group → promote → bevel ─┴→ copy_to_points → shape_wrangle → normal → xform ─┐
plinth_box ──────────────────────────────────────────────────────────────────────────────┤
base_curve → resample → revolve → fuse → xform ──────────────────────────────────────────┤→ merge
capital_curve → revolve → xform + abacus_box ────────────────────────────────────────────┘
merge → foreach(name){ edge_damage } → switch(enable_damage) → measure curvature → UVs → polyreduce → OUT
```

**Suggested build order:** get the shaft wrangle working first (hardest part, and it teaches `ch()` linking), then add base and capital, and do damage last.
