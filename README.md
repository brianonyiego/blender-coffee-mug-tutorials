# Blender Coffee Mug Modeling Tutorials

A comparison and workflow reference for two beginner-friendly Blender coffee mug modeling approaches, accompanied by Blender viewport captures showing both mugs (`Cylinder` and `Cylinder.001`) in Edit Mode with wireframe topology and in Object Mode with Solid shading.

## Overview

This repository documents two distinct techniques for modeling a 3D coffee mug from a primitive cylinder in Blender:

1. **First Cup (Quick / Bridge-Based Workflow):** Focuses on speed and minimal steps using **Grid Fill**, loop beveling (`Ctrl+B`), and **Bridge Edge Loops** to generate a smooth, curved handle.
2. **Second Cup (Detailed / Extrude-and-Connect Workflow):** Uses an **18-vertex cylinder** for clean axis alignment, builds a rounded lip and hollow interior via manual extrusions (`E`) and scaling (`S`), constructs the handle step-by-step (`E`, `R`, `G`), and refines edges with supporting loop cuts (`Ctrl+R`).

## Workflow Comparison

| Step / Feature | First Cup Tutorial | Second Cup Tutorial |
| :--- | :--- | :--- |
| **Base Primitive** | Default cylinder moved up (`G`, `Z`, `1`), origin set to 3D cursor | Cylinder configured to **18 vertices** for flat axis-aligned faces |
| **Rim & Interior** | Inset top face (`I`), delete face, **Grid Fill**, extrude downward; repeat on bottom | Loop cuts & scaling for a flared lip; inset (`I`), extrude down inside and round bottom |
| **Handle Construction** | Extrude small faces slightly (`E`) and connect via **Bridge Edge Loops** with added cuts | Bevel two loops (`Ctrl+B`), extrude/rotate/grab (`E`/`R`/`G`) around, delete inner faces (`X`), fill (`F`) |
| **Smoothing & Edge Control** | Subdivision Surface modifier (`Ctrl+3`, level 3) + supporting loop cut near the top rim | **Shade Smooth** + Subdivision Surface modifier (level 2) + supporting loop cuts and edge slides (`G`, `G`) |

## Key Blender Shortcuts Covered

* **Mode & Navigation:** `Tab` (Object/Edit Mode), `1` / `2` / `3` (Vertex/Edge/Face Select), `Numpad 1` / `7` (Front/Top View), `Z` (Shading pie menu)
* **Mesh Editing:** `E` (Extrude), `I` (Inset), `Ctrl+R` (Loop Cut), `Ctrl+B` (Bevel), `F` (Fill), `X` (Delete)
* **Transforms & Modifiers:** `G` (Grab), `R` (Rotate), `S` (Scale), `Ctrl+3` (Subdivision Surface Modifier)

## Viewport Reference

* **Edit Mode & Wireframe:** Shows `Cylinder` and `Cylinder.001` side-by-side in Edit Mode with wireframe mesh density and topology visible.
  <img width="1123" height="662" alt="image" src="https://github.com/user-attachments/assets/4b1d547b-cabe-4d55-889f-bff570f83ea6" />

* **Object Mode & Solid:** Shows the two mugs in Object Mode with Solid viewport shading so overall forms, rims, and handles can be inspected cleanly.
  <img width="1121" height="680" alt="image" src="https://github.com/user-attachments/assets/7fb2be17-618c-470c-91b0-587c9a9e9247" />
