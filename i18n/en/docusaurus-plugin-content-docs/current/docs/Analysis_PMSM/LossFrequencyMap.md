---
sidebar_position: 8
title: Loss models and efficiency maps (Next)
description: Frequency loss cases, coefficients, independent validation, postprocessing and combined conductance.
---

# Frequency loss models and efficiency maps

Calculate losses at current/phase/frequency points, build a coefficient model, then select it for the performance calculation.

See [Iron and PM eddy losses](./LossPostprocessing.md) for materials, PM models, coordinates and result displays.

:::info Two different run operations
**Run selected cases — 2D / R / losses** calculates per-point FEM sources/losses.

**Calculate efficiency map** combines a flux/torque BM with the selected loss model. Loss-case calculation alone does not automatically connect its coefficients to efficiency calculations.
:::

## 1. Prepare flux and torque data

Set current/phase arrays, speed and Sliding mesh properties. Use normal Run and **Convert dq-axis and write em2bm.json** to prepare the BM. See the [standard Efficiency Map workflow](./Efficiency_Map.md).

BM creation is separate from frequency-loss sources. Selected loss cases do not require a prior normal parent Run.

## 2. Enter frequencies and validation points

Open **Loss postprocessing…** and check **Common iron / PM settings…**.

| Field | Small example | Purpose |
| --- | --- | --- |
| Coefficient-building frequencies [Hz] | 25, 50, 100 | Coefficient nodes |
| Independent validation frequencies [Hz] | 37.5, 75 | Excluded from coefficient construction |
| Independent samples per electrical period | 90 | Time resolution |
| Independent intermediate validation points | Add 50 Hz / 1 Arms / 10 deg | Intermediate current/phase direct calculation |

“Training” or coefficient-building means direct FEM samples used to assemble a coefficient table; this is not machine learning. Independent validation compares additional direct calculations with interpolated model values.

Both frequency lists use all parent current×phase combinations. Intermediate rows add only their specified points. Current is phase RMS, beta is advance angle, and frequency is electrical fundamental Hz.

For currents **[0, 2]** and phases **[0, 20]**, these frequencies plus one intermediate point give 4×(3+2)+1=21 cases. Model 3 adds Br± solves per case. Start small.

An empty coefficient-frequency field inherits Loss evaluation speed, or analysis speed. Single-frequency results do not validate a broad speed range.

## 3. Calculate selected cases

1. Check **Source / execution options** for periods, reuse and automatic execution; manual runs are available.
2. **Rebuild case list / preview**, review roles/counts/speeds, and select Use rows.
3. Apply settings and save the project.
4. **Run selected cases — 2D / R / losses**.
5. Check State, Iron [W], PM [W], Samples / guard, Elapsed and Error.
6. Select **Open selected case / plots…** for contours, PM waveforms and convergence.

Reuse requires matching input/source/SDK. Use **Resume batch…** after interruption and **Refresh latest summary** to reload results.

## 4. Build and validate coefficients

Click **Build / validate coefficient model from latest direct run** when direct cases are complete. This button is in the upper settings area; scroll that area if needed. It is separate from the bottom run controls.

Files are stored under the analysis:

~~~text
loss_postprocess/frequency_runs/
  latest_batch.json
  latest_frequency_run.json
  latest_loss_model.json
  batches/<runID>/
    loss_summary.json
    frequency_sample_summary.json
    frequency_loss_model.json
    validation_report.json
    batch_manifest.json
~~~

Inspect **validation_report.json** for intermediate current/phase as well as frequency errors. Model creation does not mean validation passed. Refine nodes, sampling, mesh or analysis conditions as needed. Do not extrapolate into unvalidated regions.

## 5. Select a model for efficiency

Configure **Efficiency Map → lossModel**. Matching ems_motor_nt and companion Python modules are required; postprocess/combined-G integration uses the v0.7.1-capable foundation.

1. Enable **enabled** and select **source=frequency_file**.
2. **Select frequency model JSON...** pins the chosen model SHA.
3. Select **components=["iron"]** or **["iron", "pm"]**. NT calculates copper loss.
4. Choose **purpose**; D1 review models require explicit **experimental**.
5. Select **application** below.
6. Check BM type, voltage/current limits and the model's frequency/current/phase axes, then save.
7. Run **Calculate efficiency map** and choose the Performance Map Quantity.

| application | Behaviour |
| --- | --- |
| **postprocess** | Applies loss after selecting points; no new current/voltage search |
| **combined_conductance** | Includes iron/PM loss currents in circuit/search; terminal current, copper loss, constraints and selected points may change |

Combined G supports averaged flux/torque tables AVERAGE (type=0) and FULL_AVERAGE (type=1). FULL, Ld/Lq, fixed Id/fixed Iq and other unsupported configurations are disabled or explicitly rejected, never silently replaced by another method.

Without a custom model, existing BM iron-loss settings remain. Returning iron loss replaces it rather than adding a duplicate. Postprocessing does not undo a search affected by old iron loss. For a pure postprocessing comparison, search with legacy BM **IronLoss=0**, then apply the chosen loss callback.

## 6. Inspect results and model status

Distinguish BM reference current from terminal current, and copper, iron and PM losses. Where available, inspect **converged, feasible, point_status** as well as **ok**. Do not infer statuses that a file API does not report.

Use result JSON/Performance Map for custom-loss results. Legacy postprocess CSV/LegacyLoss can retain earlier values. Keep application, model ID/SHA, BM SHA, SDK version and conditions.

The following illustrative maps share axes and the efficiency scale. Both include copper loss.

![Iron-only and iron-plus-PM maps](./img/loss_postprocessing/efficiency_maps_comparison.png)

D1 BM and the existing 25–100 Hz model; 750–3000 rpm, requested torque 0.1–3.5 N·m, 4 Arms, postprocessing/MIN_CURRENT and legacy IronLoss=0. [Comparison SVG](./img/loss_postprocessing/efficiency_maps_comparison.svg). Figure labels are Japanese.

![Efficiency decrease from adding PM loss](./img/loss_postprocessing/efficiency_decrease_due_to_PM.png)

The difference is in percentage points, not relative percent. [Difference SVG](./img/loss_postprocessing/efficiency_decrease_due_to_PM.svg).

:::warning Experimental D1 example
The model remains draft, failed independent validation and is not approved for production. Intermediate current/phase errors remain about 19.27% for total loss and 113.94% for PM loss; the 1% criterion is unmet. These figures illustrate functionality, not certified motor performance or effect accuracy.

Valid axes belong to the selected file. This example covers 25–100 Hz; the bundled D1 preset has one 50 Hz layer only. Do not extrapolate the preset. Retain experimental labels and production_use_allowed=False.
:::

Check model, application, settings, case results and plots after save/reload. Existing history/settings do not need to be deleted.

