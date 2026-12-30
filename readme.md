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

```text
pixel_height = (y_foot - y_horizon_at_x) * (H_char / (H_cam - H_elev))
