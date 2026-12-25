---
sidebar_position: 7
title: Iron and PM eddy losses (Next)
description: Configure, run and inspect saved-field iron and permanent-magnet eddy-current losses.
---

# Iron and permanent-magnet eddy-current losses

Right-click an analysis checkpoint and open **Loss postprocessing…**. Configure materials, save magnetic-field sources, calculate losses, and inspect results.

:::info Next scope
Supported analyses are Transient, Back EMF, dq analysis, torque vs current, and Efficiency Map. Standalone Static is excluded; initial Static solves may still run within a workflow.

This page describes eMotorSolution operation. Formulation and detailed accuracy studies belong in EMSolutionDocs or the technical website.
:::

## 1. Prepare materials

Check [Materials](../Materials/index.md): magnet conductivity; core density and loss coefficients; sheet thickness, conductivity and lamination direction for Post1D; and normal winding/circuit settings. Resolve missing-property errors before running losses.

Enable **No eddy current** for a conventional 2D source solve without magnet/core eddy currents. Stored material properties remain unchanged. Conductivity is zero in the magnetic input except for winding conductors, whose conductivity is retained for circuit coupling. PM postprocessing uses the actual Materials value.

:::warning Avoid duplicate losses
PM source magnets must have zero 2D conductivity. Do not adopt both 2D magnet eddy loss and dedicated PM loss for the same region. **FEM Joule** is saved-field Joule loss, not an additional copy of circuit copper or dedicated PM loss.
:::

## 2. Configure iron loss

On **Iron / FEM Joule**, enable **Calculate saved-field iron / FEM Joule loss** and select **Iron**.

| Setting | Action |
| --- | --- |
| Material IDs | Select stator/rotor core materials |
| Iron loss model | **waveform** for waveform-factor, **lamination_1d** for Post1D, **inherit_source** for saved settings |
| Iron-loss coordinates | Normally **Cylindrical motor coordinates (Br / Btheta / Bz)** |
| Coordinate origin / axis | Match the motor centre/shaft; XY example: **[0, 0, 0]**, **[0, 0, 1]** |
| Averaging | A complete steady period; start with automatic source following |

Coordinates apply to both waveform-factor and Post1D calculations. Align local z with the lamination direction for Post1D. Check references when using **Inherit saved source COORD_ID**; ID 0 is not automatically cylindrical.

Adding/selecting coordinates alone normally allows matching saved fields to be reused without a new 2D solve. Rerun loss jobs; old loss results are not automatically relabelled.

### Post1D threads

Choose source inheritance, sequential, automatic, or an explicit thread count. Larger source **PARALLEL_NO** values are inherited too. Inspect requested/used threads and fallback reasons. Manage concurrent operating-point jobs together with threads per job. More threads do not replace time-step or nonlinear-convergence checks.

## 3. Choose the PM model

Enable **Calculate PM loss** on **PM eddy loss**. Adopt one model per physical region.

| Model | Use |
| --- | --- |
| **1. 3D potential (no reaction field)** | No reaction field; a first source/workflow check |
| **2. Local 3D reaction field / external R = 0** | Local magnet reaction; zero external R is configured automatically |
| **3. Local 3D reaction field + identified / specified external R** | Identify R from Br± solves, or load/provide R |

Check conductivity, **One segment's FULL height**, segment count, insulating gaps, full/half axial domain and axial mesh. Follow GUI units.

The new **Central / end layer thickness ratio** default is **8.0**: thickest central layer divided by thinnest physical-end layer, not adjacent-layer grading. A value of 1 is uniform. Saved values are retained. Check mesh dependence after changing divisions or ratio.

Use **Inspect source / list MagnetIDs**. Material IDs, MagnetIDs and axial segment IDs are different.

### Identify R from Br± cases

1. Choose Model 3 and **External R source → Identify from Br+ / Br− 2D solves**.
2. Check **Br perturbation [%]** and target MagnetIDs. Enable **Check epsilon / 2 sensitivity** for first identification.
3. Apply settings, then **Run workflow — 2D / R / losses**.
4. Base, separate Br± sources, R identification and PM losses run in order. Base reuse requires matching input/source/SDK.

Perturb target magnets individually. M magnets require 2M additional Transient sources, or 4M with the half-perturbation check. Sources include isolated Static initialization when necessary.

Additional cases are under the analysis's **loss_postprocess/workflows/**. Original materials/Base inputs are not directly edited. Load a matching identified workflow for reuse; do not assume R transfers unchanged to other operating conditions.

## 4. Run Transient / Back EMF losses

For Models 1/2:

1. On **Execution / source export**, enable **Use pyemsol loss processing when running this Transient**, or the Back EMF equivalent.
2. Configure iron/PM losses. Enabling PM loss enables required PM source export.
3. Enable **Automatically follow recommended cycle / saved steps (iron and PM)**; check period/range. Old projects may retain manual ranges such as 30 samples.
4. **Apply settings → save project → close dialog → Run the analysis**.
5. Reopen the dialog after completion and click **Run loss jobs**.

**Apply settings starts no solve. Run loss jobs uses completed sources and does not rerun the normal Transient.** Follow rerun instructions for missing/incomplete sources. Model 3 identification uses the workflow button.

Enable **Run selected loss jobs after the Transient solve** for automatic losses, or its Back EMF equivalent. Automatic loss jobs default to OFF.

### Steps and periods

**Number of time steps** specifies N output steps. Central differences also need a future point.

| One-period example | Calculated points | Saved steps | Loss average |
| --- | --- | --- | --- |
| Normal Transient/Back EMF, GUI N=90 | 91 | 1–90 | 1–90 |
| Batch: 90 independent samples plus real endpoint verification | 92 | 1–91 | 1–90 |

The number 90 alone does not define a period. Check time step, speed and poles. Four poles at 1500 rpm give 50 electrical Hz and a 0.02 s period. Use a longer actual repeat period if PM fields do not repeat every electrical cycle.

### Reaction convergence

New recommended defaults are minimum 2 cycles, periodic relative tolerance 1e-3, PM linear relative tolerance 1e-6, and no TP-EEC. Saved custom settings remain unchanged.

TP-EEC is available only for supported model/R conditions. It accelerates the PM reaction solver, separately from the normal 2D Transient. Inspect cycle/history/time, distinguish absolute criteria from periodic relative criteria, and compare losses/distributions after changes.

## 5. dq analysis / torque vs current batches

1. Set current/phase arrays and speed; dq uses −90/0/90°.
2. Open **Loss postprocessing… → Common iron / PM settings…**.
3. Check **Independent samples per source period**, period and endpoint verification.
4. Use **Rebuild case list / preview** and select Use rows.
5. Click **Run selected cases — 2D / R / losses**. It runs periodic sources, any R identification, and losses; normal parent Run is not required first.
6. Select a row and **Open selected case / plots…**.

Normal dq/torque/BM results remain. Loss sources run separately. **Prepare 2D sources** prepares only sources; **Run losses from saved sources** uses matching completed sources and creates no missing ones.

## 6. Inspect results and heat output

Select a job row in **Jobs / results** before using its display buttons.

| Display | Meaning |
| --- | --- |
| Full motor [W] | Total with applicable circumferential/axial expansion |
| Calculated domain [W] | Actual calculated region |
| View average element losses | Available time-average density contour |
| Plot PM loss versus time | PM time history |
| View reaction convergence | Reaction history, including failed/cancelled jobs |
| Elapsed | Execution time |

Contours support parallel projection, XY views, pan/zoom and Mesh edge controls. Iron contours require heat-density/QVOL output. Disabled buttons may indicate no selection or no corresponding output.

Single-case reruns update the current result set. Batches retain separate histories; latest summaries never silently substitute old successful rows for new failures. Check failed/cancelled rows.

Batch **loss_summary.json** records per-case iron/PM losses, status and conditions. Density is W/m³, power is W. Do not multiply density by full-motor expansion factors again.

For eMachineSim, enable heat-density/QVOL output and transfer the selected completed job with its conditions, coordinates, volumes and domain scope. Thermal mapping/coupled-analysis acceptance is separate work.

## Next steps

- [Frequency loss models and efficiency maps](./LossFrequencyMap.md)
- [Transient](./Transient.md) / [Back EMF](./BackEMF.md)
- [DQ Analysis](./dqAnalysis.md) / [Torque vs Current](./TorqueVsCurrent.md)

