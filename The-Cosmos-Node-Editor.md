# The Cosmos Node Editor

The Cosmos Node Editor (often referred to as the Cosmos IDE) is the visual heart of the Cosmos Engine. 

If you have ever used the Shader Editor in Blender, Unity's Shader Graph, or Unreal Engine's Blueprints, this should be easy to grasp. The Editor allows you to visually program complex rendering logic from dynamic material shaders to mathematically driven geometric trails without writing a single line of code.

## Core Concepts

Before diving into the interface, it is important to understand the three core concepts that drive the Cosmos IDE:

### 1. Contexts

<p align="center">
  <img src="https://github.com/user-attachments/assets/01bcb51e-95a4-48f7-96f9-ef1f23b6f466" width="800" alt="Cosmos constexts">
  <br>
  <em><i> Cosmos Contexts</i></em>
</p>




You do not just open a generic file in Cosmos; you work within a specific **Context**. A Context defines what you are building and restricts the available tools to ensure your final export is valid.
*   **Material Context:** Used for building custom GLSL shaders and defining how light and textures interact with a surface.
*   **Beam Context:** Used for defining the geometry, radius, and mathematical offsets of a volumetric beam.
*   **Trail Context:** Used for defining the history segments, spline interpolation, and width curves of a moving ribbon trail.

### 2. Nodes and Data Flow

<p align="center">
  <img src="https://github.com/user-attachments/assets/c051054a-8ee7-4616-9704-318147ee51c1" width="800" alt="Cosmos data flow">
  <br>
  <em><i> Cosmos Data Flow</i></em>
</p>

Cosmos uses a left-to-right data flow. You generate data on the left (e.g., pulling the current `Time` or a `UV Coordinate`), modify it in the middle using Math or Logic nodes (e.g., `Sine`, `Multiply`), and plug it into a final output on the right.
*   **Ports:** Nodes have input ports (left side) and output ports (right side). 
*   **Types:** You can only connect compatible data types. For example, you cannot directly plug a single number (`float`) into a color port (`vec4`) without converting it first.

### 3. The Master Endpoint
Every Context requires a Master Endpoint node. This is the final destination for all your logic. For example, in a Beam Context, the `Beam System Output` node has inputs for `Base Radius` and `offset X/Y/Z`. Whatever logic you plug into these ports dictates how the beam behaves in-game.

---

## The Interface Breakdown

When you open a Context in the Cosmos IDE, the interface is split into several key areas:

### The Canvas
The infinite grid on the left side of the screen where you place and connect your nodes. 
*   **Pan:** Middle-click and drag.
*   **Zoom:** Scroll wheel.
*   **Delete Connections:** Click on a connection wire and press `Delete` or `Backspace`.

*Note: These and other shortcuts can be changed in the IDE config menu.*

### The Live Preview

<p align="center">
  <img src="https://github.com/user-attachments/assets/b6378832-315a-4169-853f-f8c940a175c0" width="800" alt="Cosmos live preview">
  <br>
  <em><i>Cosmos live preview</i></em>
</p>

Taking up the right side of the screen is the real-time preview viewport. As you connect nodes, adjust sliders, or change colors, this window instantly updates to show you exactly how your material, beam, or trail will look in-game. 

### The Node Palette

<p align="center">
  <img src="https://github.com/user-attachments/assets/7724b5cc-2fb6-43a7-b88d-16127b46b276" width="800" height="800" alt="Cosmos Node Palette">
  <br>
  <em><i>Cosmos Node Palette</i></em>
</p>

Accessed by clicking **Add Node** in the top navigation bar, the Palette contains every node available for your current Context. Selecting a node adds it directly to the canvas.

### Node Controls & Properties

<p align="center">
  <img src="https://github.com/user-attachments/assets/a322f891-dc13-47df-bde5-d0052b6b0d33" width="800" alt="Cosmos Node Control">
  <br>
  <em><i>Cosmos Node Control</i></em>
</p>

Unlike text programming, you can tweak values on the fly. Nodes feature inline sliders, color selectors, and text placeholders for you to change and play with directly on the canvas. 

### Context Settings & Config


<p align="center">
  <img src="https://github.com/user-attachments/assets/417ae0a1-9129-4a05-ad21-35a136c63739" width="200" alt="Cosmos Config">
  <br>
  <em><i>Cosmos Config</i></em>
</p>

Accessed via the top navigation bar, this menu allows you to define the metadata for your project.
*   **Namespace & Project Name:** This dictates the names of the files Cosmos will generate (e.g., `bloodyhell:fire_trail`).


<p align="center">
  <img src="https://github.com/user-attachments/assets/3b57121b-f389-41f8-b8e4-9cd485720e18" width="200" alt="Cosmos Exposed Parameter">
  <br>
  <em><i>Cosmos Exposed Parameter</i></em>
</p>

*   **Exposed Parameters (Uniforms):** If you want to change a value from Java later (like changing a trail's color based on team affiliation), you define an Exposed Parameter here. It will appear as an input node in your canvas.

---

## Compiling and Exporting


<p align="center">
  <img src="https://github.com/user-attachments/assets/a999213d-5ee8-4f53-b224-ab6de4abc9c9" width="800" alt="Cosmos Exposed Parameter">
  <br>
  <em><i>Cosmos Exposed Parameter</i></em>
</p>



Once your node graph is complete and securely attached to the Master Endpoint, you are ready to export. 

Click the green **Export to Minecraft** button at the top of the screen. The Cosmos IDE features a specialized compiler that translates your visual graph into an optimized, game-ready `.zip` archive. 

This archive automatically contains the exact folder structure Minecraft expects, including:
*   Your `.csm.json` metadata manifests.
*   Your dynamically generated `.vsh` (Vertex) and `.fsh` (Fragment) shader files.

Simply extract this archive into your mod's `src/main/resources/` directory, and the Cosmos API will handle the rest!