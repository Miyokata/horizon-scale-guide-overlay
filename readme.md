# Horizon & Scale Guide Overlay (V1.0 Studio)

A single-file, zero-dependency client-side web studio built with HTML5 Canvas and Vanilla JavaScript to help digital artists, illustrators, and retouchers place characters onto AI-generated or painted backgrounds with **mathematically accurate perspective** and **physically grounded real-world height scaling**.

> **100% Local & Private:** All image processing, edge detection, perspective math, and 1:1 PNG rendering run entirely in your browser memory. Zero backend servers and zero external uploads.

---

## Key Features

### 1. Multi-Mode Perspective & Auto-Horizon Solver
- **1-VP, 2-VP & 3-VP Modes:** Switch seamlessly between frontal corridors (`1-VP`), corner interiors/streets (`2-VP`), and high/low-angle shots with vertical convergence (`3-VP`).
- **Client-Side Auto-Suggest Horizon:** Uses in-browser **Sobel Edge Gradients + Oriented Hough Line Voting** with pairwise vanishing point consensus to propose initial perspective calibration lines in one click.
- **4x Pixel Magnifier Loupe:** Automatic corner-flipping nearest-neighbor pixel loupe (`1px` grid + live slope tangent guide) appears whenever dragging line or ruler handles.
- **Overscan Studio Pasteboard:** Zoom from `10%` overscan (to inspect distant off-canvas vanishing points) up to `800%` crisp pixel view, with `Space + Drag` or `Middle-Click` panning.
- **Horizon Controls:** Supports tilted camera horizons, one-click `Tilt-Lock Horizontal Horizon`, direct canvas drag Y-override, and adjustable radial perspective fan rays.

### 2. Physically Grounded Character Scale Math
Computes exact character pixel height at any foot coordinate `(x, y_foot)` using projective similar triangles and per-character **Ground Elevation Offset (`H_elev`)** for stairs, seats, platforms, or upper balconies:

Reference Height Ruler: Drag Base & Top calipers onto any known scene object (Door 200 cm, Counter 90 cm, Table 75 cm, Chair 45 cm, or custom height) to reverse-solve the scene's true Camera Eye Height (H_cam) automatically.

Reverse Head-Handle Solver: Drag the yellow diamond handle above a selected character's head to interactively solve H_cam across the entire scene.

Plane Safety Guards: Automatically flags invalid ground placements (feet above horizon when H_elev < H_cam) and singular eye-level planes (H_elev == H_cam).

### 3. Multi-Character 3D Mannequins & PNG Cutout Preview
Unlimited Character Guides: Custom labels, colors, real-world heights (H_char in cm), independent elevation offsets (H_elev), and visibility toggles.

Anatomical Proportion Rig: Displays 100% Top, 93% Eye, 82% Shoulder, 48% Hip, 26% Knee, and 0% Foot landmarks plus a dynamic ground contact ellipse that flattens naturally near the horizon.

3D Perspective Bounding Box: Aligns shoulder width and body depth toward VP1, VP2, and VP3 (VP1/VP2 Box, Swap Depth, or Frontal modes) with a ground direction arrow to guide shoulder/foot angles.

PNG Cutout Attachment: Attach transparent character .PNG sprites directly inside any mannequin rig to preview real-time perspective scaling across the floor.

### 4. Native 1:1 Export Pipeline & Portable JSON
Export Overlay Only (Transparent PNG): Full-resolution 1:1 transparent guide layer ready to drop straight over your artwork.

Export Characters Only (Transparent PNG): Exports depth-sorted character sprites (All Visible Chars or Selected Char Only) on a 1:1 transparent canvas with optional Force 100% Sprite Opacity.

Export Composite Preview (PNG): Combined background, perspective guides, and character cutouts.

Project Calibration JSON: Save, copy, paste, or load calibration setups (with automatic coordinate scaling if applied to an upscaled version of the same scene).

Recommended Non-Destructive Compositing Workflow
To keep file sizes compact and preserve 100% of your original background quality (especially when working with high-resolution .JPG or .WebP backgrounds):
Load your background image into Horizon & Scale Guide Overlay (Load Image, Drag & Drop, or Ctrl+V).

Calibrate the horizon (Auto-Suggest Horizon + fine-tune handles with the 4x loupe) and verify H_cam with the Reference Height Ruler.

Add character mannequins, attach your transparent character .PNG cutouts, and drag them into position on the ground plane.

Go to Step 3 (Display & Export) and export:
Export Characters Only (Transparent PNG) (Selected Char Only for separate layers, or All Visible Chars).

Optionally Export Overlay Only (Transparent PNG) if you want perspective guide lines for painting shadows.

Open your original background file in Photoshop (File > Place Embedded... or hold Shift while dragging) or Clip Studio Paint (File > Import > Image...) and drop the exported 1:1 transparent PNG layers on top—everything aligns to the exact pixel automatically without bloating background file size.

Keyboard Shortcuts

 Shortcut	Action
Space + Drag / Middle-Click Drag	Pan viewport & overscan pasteboard
Mouse Wheel / + / -	Zoom 10% – 800% centered at cursor
R	Fit scene inside viewport
1 / 0	100% native 1:1 pixel zoom / 15% overscan view
H	Toggle master perspective & mannequin overlay
Delete / Backspace	Delete selected character mannequin
Ctrl+V / Cmd+V	Paste background image directly from clipboard

 Running Locally
No build step or installation required:
Download index.html.

Double-click index.html to open it in any modern desktop browser (Chrome, Edge, Firefox, Safari).

```text
pixel_height = (y_foot - y_horizon_at_x) * (H_char / (H_cam - H_elev))
