---
sidebar_position: 5
title: "Advance: Strand Mesh and Transient"
---

# Individual strands, transposition and transient analysis

:::info[For Advance users]
This is an **Advance** feature for resolving strand eddy currents, parallel-path current sharing and transposition effects. It is documented in Next and requires checking the conductor mesh and electrical circuit before interpreting losses.
:::

## Workflow

1. Set `Stator > Windings > Turns per Coil` and `Parallel Paths`.
2. Define conductor dimensions, registered materials and insulation under `Winding Conductor`; check Slot Packing.
3. Enable `Mesh Individual Strands` to include copper and insulation in the solver geometry.
4. Configure transposition if needed and generate the mesh.
5. Create a Transient analysis **with these model settings**, then set current, speed, time step and outputs.
6. Inspect heat density, winding heat and branch currents through Plot Field and Plot Output.

The meshing checkbox changes the geometry and solver representation; Slot Packing uses the same conductor arrangement in both states. Aggregate mode uses PHICOIL. Individual-strand Transient uses SUFCUR2. Regenerate the mesh after changing representation.

## Turns and inner strands

`Parallel Paths` is the number of parallel strands inside one turn. For round wire, `Conductor Diameter` is the bare inner-strand diameter; `Inner Strand Coating Thickness` is its coating on each side. `Turn Outer Diameter = 0` chooses the bundle diameter automatically. `Turn Insulation Thickness` is the outer turn coating.

For Form-Wound, Conductor Width/Height describe the complete turn core, including internal gaps and excluding outer turn insulation. Radial subdivisions × tangential subdivisions must equal Parallel Paths. Internal Insulation Thickness specifies the full gap between subdivisions; individual copper dimensions are derived. Round-wire individual meshing requires Strands in Hand = 1. Inner Insulation Material can inherit the turn insulation material.

## Copper, insulation and skin layers

| Mesh > Stator setting | Meaning |
| --- | --- |
| Strand Copper Size | Interior copper target size; zero uses one quarter of the smallest bare dimension |
| Skin Depth | Depth of equal-thickness layers below the copper surface, in mm; zero disables skin layers |
| Skin Layers | Number of equal subdivisions across Skin Depth |
| Windings | Target size in the surrounding winding region |

For example, Skin Depth 0.2 mm with 3 layers creates three layers of approximately 0.0667 mm. The center becomes coarser. Depth must be smaller than the bare radius or half the shorter rectangular copper dimension. The setting does not compute electromagnetic skin depth from frequency and material.

Copper and insulation boundaries share subdivisions; the surrounding winding region uses the insulation's outer boundary nodes. Rectangular insulation and skin layers use layered quadrilaterals. Very small requested turn gaps can be replaced by a small effective meshing clearance. Refine only as much as the required accuracy justifies.

Segmentation is supported. Distributed windings combine mirrored half-tooth core meshes with a separate full-slot conductor mesh before rotation. Concentrated windings use the half-slot plus half-tooth region.

## Transposition

For Parallel Paths at least 2, enable Strand Transposition and open Edit Strand Transposition. Assign each **Electrical path** to a **Physical position** on each coil side. Every position must occur once per side, and the mapping applies to every turn on that side. Position identifies copper in the cross-section; path identifies the electrical branch.

For a four-path, 8-pole/48-slot example:

| Slots | Physical positions traversed by paths 1,2,3,4 |
| --- | --- |
| 1–6 | 1,2,3,4 |
| 7–12 | 4,3,2,1 |

The relative position changes between coil sides of the same phase. Reversing every side identically only renames parallel branches; it does not introduce relative transposition.

Identity (all) resets all sides. Reverse selected coil side reverses the selected side. Slot Packing shows the position and `P`-prefixed path number. The displayed coil return slot comes from SWAT overhang data and is a reference, not a connection editor.

Transposition uses at least one pole pair. An 8P48S model therefore uses at least 2 poles/12 slots; a longer winding period can require more. Regenerate the mesh when the modeled sector changes. Mapping-only edits keep geometry and Physical IDs fixed and change the copper IDs referenced by SUFCUR2. NETWORK node and series IDs can remain unchanged.

This is discrete connection transposition between 2D sections. Continuous axial twist, extra transposition length/resistance and 3D end-winding eddy currents are outside this model.

## Retaining independent analysis cases

Each Analysis captures its model settings at creation, including transposition, materials, dimensions and mesh settings. Editing the project, Validate and Run do not regenerate existing case inputs from the live model. Create `transient`, edit the project table, and create `transient_1` to compare different settings in one project.

Choose **Update from Input Control** on a case's context menu to explicitly adopt the current project settings for **that case only**. Results remain until a new Run. The Input Control tab's **Save JSON** retains its separate role: reading directly edited input JSON back into analysis properties.

Captured analysis meshes are also retained and are not overwritten by later project meshes. A case without a captured mesh needs one compatible with its saved geometry. Removing a case mesh requires the same compatibility check before copying another mesh.

Use matching current, speed, step size, duration and Static restart settings when comparing. Keep transposition enabled with Identity for the baseline if both cases should use the same two-pole sector. Inputs already overwritten by older versions and unsaved historical model settings cannot be recovered.

## Static restart and initial transients

SUFCUR2 groups turns by phase, path and coil side. NETWORK connects sides in series within each path and paths in parallel. Restart from Static uses matching PHICOIL definitions, copper IDs, SERIES_ID and NETWORK. The static input and reports are retained as static_input.json, static_check, static_output and static_output.json.

The static initial current distribution reflects resistance. Transient induced voltage and inductance depend on strand position, so an initial change in branch currents can occur even with a valid restart. Check convergence over an adequate time interval before assessing circulating currents and losses.

## Heat output

- Heat Density Field controls `10_3_Post_Files.HEAT`; also enable Save fields. Plot Field > Heat generation density (W/m3) displays HEAT-elem-1.
- Heat Totals controls `11_Print_Output.HEAT` and property heat totals in output.json.
- The PMSM Transient output template groups Winding Heat by slot, half-slot region and parallel path. Total is the modeled-sector sum, not a full-machine value.

Both heat outputs default to enabled for individual strands and can be changed independently. Compare heat and currents over the same time interval; transposition does not guarantee a fixed loss reduction.

See the [individual-strand API](../../api/Stator/winding-strand-analysis).
