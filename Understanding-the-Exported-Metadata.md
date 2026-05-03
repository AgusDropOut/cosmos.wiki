# Understanding Exported Metadata

When you click "Export to Minecraft" in the Cosmos Node Editor, you aren't generating Java code. Instead, Cosmos compiles your visual graphs into pure **Metadata** and **GLSL Shaders**. 

These files act as strict blueprints. Your Java code will use the Cosmos API to read these blueprints and spawn the visual effects in-game.

---

## 1. The Directory Structure

Cosmos automatically packages your export into a `.zip` file with the exact folder structure Minecraft expects. You simply need to extract these contents into your mod's or resource pack's `assets` folder.
```text
src/main/resources/
└── assets/
    └── <your_mod_id>/
        ├── cosmos_data/             <-- Your JSON Manifests go here
        │   ├── fire.trail.csm.json
        │   ├── fire_beam.beam.csm.json
        │   └── fire.mat.csm.json
        └── shaders/
            └── core/                <-- Your compiled GLSL goes here
                ├── fire.vsh
                └── fire.fsh
```

---

## 2. Visual Context Manifests (`.csm.json`)

The `.csm.json` files are the core configuration files. Every file shares a standard header that identifies it to the Cosmos Engine:
*   `namespace`: The mod ID or resource pack name owning the effect.
*   `id`: The unique name of the effect.
*   `type`: Identifies the schema (e.g., `cosmos:trail_system`, `cosmos:material`).
*   `config`: The unique properties for that specific type.

Below is the breakdown of the `config` block for each visual type.

### Trail Systems (`cosmos:trail_system`)
Trails are ribbon-like geometry generated behind a moving entity or point. 

**Example Export:**
```json
{ 
    "namespace": "cosmos", 
    "id": "fire", 
    "type": "cosmos:trail_system", 
    "config": { 
        "history_segments": 30, 
        "width_curve": "max(abs(sin((time * 5.0))), 0.2)", 
        "orbit_offset": "vec3((sin((time * 9.0)) * 1.5), (cos((time * 9.0)) * 1.5), (0.0 * 1.5))", 
        "material_id": "cosmos:fire" 
    } 
}
```

**Configuration Properties:**

| Property | Type | Description |
| :--- | :--- | :--- |
| `history_segments` | Integer | The number of positional points Cosmos remembers. Higher values create longer, smoother trails but require more memory. |
| `width_curve` | AST Math (String) | A mathematical expression evaluated on the GPU/CPU to determine the thickness of the trail. Supports dynamic variables like `time`. |
| `orbit_offset` | AST Math (String) | An offset vector expression that moves the trail away from the exact center of the entity. Useful for swirling or spiral effects. |
| `material_id` | String | The ID of the Cosmos Material used to render the trail geometry. |

### Beam Systems (`cosmos:beam_system`)
Beams are continuous, volumetric 3D cylinders projected from a source to a target.

**Example Export:**
```json
{ 
    "namespace": "cosmos", 
    "id": "fire_beam", 
    "type": "cosmos:beam_system", 
    "config": { 
        "radial_segments": 8, 
        "length_segments": 40, 
        "radius_curve": "sin((time * 10.0))", 
        "offset_x": "0.0", 
        "offset_y": "0.0", 
        "offset_z": "0.0", 
        "material_id": "cosmos:fire_beam" 
    } 
}
```

**Configuration Properties:**

| Property | Type | Description |
| :--- | :--- | :--- |
| `radial_segments` | Integer | The number of sides the beam cylinder has. `8` creates an octagon, `4` creates a square. Lower values improve performance. |
| `length_segments` | Integer | The number of subdivisions along the length of the beam. Required if the beam bends or pulses. |
| `radius_curve` | AST Math (String) | A mathematical expression determining the thickness of the beam at any given point. |
| `offset_x, y, z` | AST Math (String) | Mathematical offsets to push the beam off its direct source-to-target path. |
| `material_id` | String | The ID of the Cosmos Material used to render the beam geometry. |

### Materials (`cosmos:material`)
Materials define the OpenGL render state and link to the compiled shader files. 

**Example Export:**
```json
{
    "namespace": "cosmos",
    "id": "fire_trail",
    "type": "cosmos:material",
    "config": {
        "exposed_parameters": {},
        "render_state": {
            "blend_mode": "TRANSLUCENT",
            "cull_mode": "NONE",
            "depth_test": "ALWAYS",
            "depth_write": true,
            "alpha_cutoff": 0.15
        }
    }
}
```

**Configuration Properties:**

| Property | Type | Description |
| :--- | :--- | :--- |
| `exposed_parameters` | Object | A map of custom uniforms exposed in the Cosmos Node Editor (e.g., `{"my_color": "vec3"}`). Your Java code can dynamically update these per-instance. |
| `blend_mode` | String | Dictates how the material blends with the background. Options include `OPAQUE`, `TRANSLUCENT`, `ADDITIVE`, and `MULTIPLY`. |
| `cull_mode` | String | Determines which faces of the geometry are rendered. `BACK` is standard. `NONE` makes the geometry double-sided (essential for flat 2D trails or planes). |
| `depth_test` | String | OpenGL depth testing rule. `LEQUAL` (Less or Equal) ensures the material renders correctly behind closer objects. `ALWAYS` forces the material to render on top of everything, seeing through walls. |
| `depth_write` | Boolean | Determines if the material writes to the GPU's Z-Buffer. Typically set to `false` for glowing `ADDITIVE` or `TRANSLUCENT` effects to prevent invisible "forcefields" from causing depth-sorting glitches. |
| `alpha_cutoff` | Float | The threshold for Alpha Testing (discarding pixels). If set above `0.0`, any pixel with an alpha below this value is completely killed in the Fragment Shader. Perfect for rendering crisp, intersecting pixel-art geometry without depth issues. |

*(Note: If you exposed custom parameters in the IDE, they will appear here under an `exposed_parameters` block).*

---

## 3. The Shader Files (`.vsh` and `.fsh`)

Alongside your `.mat.csm.json` file, Cosmos generates standard GLSL shader files in the `shaders/core/` directory. 
*   **`.vsh` (Vertex Shader):** Handles the shape, displacement, and billboarding math.
*   **`.fsh` (Fragment Shader):** Handles the colors, noise generation, and pixel logic.

**Do I need to edit these?**
No. The Cosmos Node Editor compiles these automatically based on your visual graph. While advanced developers can open and manually tweak the GLSL code, it is recommended to make all changes directly inside the Cosmos Node Editor and re-export to prevent breaking the API's uniform bindings.