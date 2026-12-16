---
sidebar_position: 4
title: "Advance: Individual-Strand Analysis"
---

# Individual-strand geometry, circuits and saved cases

:::info[Advance feature — Next]
This API supports detailed strand eddy-current and transposition analysis for **Advance** users. It is documented only in Next. Read the [GUI workflow](../../docs/Stator/WindingStrandAnalysis) before running a solver.
:::

## Model settings

`project.stator.conductor.winding_detail` owns these settings:

| Field | Meaning |
| --- | --- |
| `connection_mode` | `legacy_aggregate` or `resolved_strands` |
| `round_inner_insulation_thickness_m` | Coating thickness per round inner strand, in m |
| `turn_outer_diameter_m` | Round bundle diameter; zero selects an automatic value |
| `inner_insulation_material` | Registered material name; `None` inherits turn insulation |
| `transposition_enabled` | Enable position/path mapping and at least a two-pole sector |
| `transposition_period_poles` | Even pole period, default 2; must divide the machine pole count |
| `transposition_mappings` | Per-coil-side path-to-position permutations |

In resolved mode, Parallel Paths is the inner strand count. Round wire requires Strands in Hand = 1. For Form-Wound, radial count × tangential count must equal Parallel Paths. These expressions are validated before input and geometry generation.

Individual-strand settings were introduced with project input format 0.6; transposition with 0.7. Older input files migrate to the aggregate representation unless individual-strand mode was explicitly selected.

## Manifest, geometry and source IDs

```python
from eMotorSolution.CheckPoints.Stator.winding_detail.resolved import (
    build_resolved_manifest,
    geometry_manifest_signature,
)
from eMotorSolution.CheckPoints.Stator.winding_detail.resolved_circuit import (
    build_resolved_sources,
    build_resolved_network,
)

manifest = build_resolved_manifest(project)
transient_sources = build_resolved_sources(project, "SUFCUR2", manifest)
static_sources = build_resolved_sources(project, "PHICOIL", manifest)
network = build_resolved_network(project, manifest)
```

`manifest.strands` separates `position_id` from electrical `path_id`. Physical copper is keyed by slot, region, coil side, turn and position. `manifest.copper_id(strand)` returns its stable physical tag. Mapping-only edits keep geometry and tags unchanged; SUFCUR2/PHICOIL `data[].MAT_IDS` and `SMAT_ID` select which copper belongs to each path.

Each source groups all turn sections for one phase/path/coil side. NETWORK connects those sources in series along the path and connects paths in parallel. Its SERIES_ID and nodes therefore need not change when copper positions are reassigned. End-winding resistance is an external series resistance; Total heat in the plot template covers the modeled sector.

## Defining a permutation

```python
from eMotorSolution.CheckPoints.Stator.winding_detail.transposition import modeled_coil_sides

detail = project.stator.conductor.winding_detail
detail.connection_mode = "resolved_strands"
detail.transposition_enabled = True
detail.transposition_period_poles = 2

# Example for a four-path model with a phase-1 coil side in slot 7.
side = next(s for s in modeled_coil_sides(project)
            if s.phase_id == 1 and s.slot_id == 7)
detail.transposition_mappings = [{
    "phase_id": side.phase_id,
    "slot_id": side.slot_id,
    "coil_side_id": side.coil_side_id,
    "position_by_path": [4, 3, 2, 1],
}]
```

Obtain coil_side_id from the current winding, rather than copying another model's identifier. Unlisted sides use identity. A mapping is a permutation of 1 through Parallel Paths and applies to every turn on that side. Uniformly reversing every side only renames branches; use different mappings between sides to represent transposition.

Enabling transposition can enlarge the mesh sector. Regenerate the mesh for that sector before solving. A mapping-only edit leaves the geometry signature unchanged.

## Saved Analysis model settings

```python
from eMotorSolution.CheckPoints.Analysis.PMSM.Transient.PMSM_Transient import PMSM_Transient

case_a = PMSM_Transient()
case_a.name = "transient"
case_a.project_data = project
case_a.update()                 # Capture current model and generate input.
case_a.init_time_functions()
project.analyses.collection[case_a.name] = case_a

# Edit the live model here, then create a different case.
case_b = PMSM_Transient()
case_b.name = "transient_1"
case_b.project_data = project
case_b.update()
case_b.init_time_functions()
project.analyses.collection[case_b.name] = case_b

# Only when intentionally adopting the latest model for case_a:
# case_a.update()
```

`analysis.project_data` returns the captured model after update. The live project remains the source for a later explicit `update()`. Snapshot settings are serialized in `analyses.<name>.project_settings`, with an empty nested analyses collection. Save the project through its normal save operation to retain them. `has_project_snapshot` reports whether a case has captured settings.

Validate and Run do not adopt the latest live model. Captured meshes in the analysis directory are retained. A case with no captured mesh checks compatibility against its saved geometry before copying a project mesh. Explicit update affects only that case; previous solver results remain until rerun.

The GUI context-menu action **Update from Input Control** performs this explicit model update. **Save JSON** on the Input Control tab continues to read directly edited JSON back into the case properties. Existing legacy case inputs are loaded without regeneration; overwritten historical inputs cannot be reconstructed.

## Time controls and restart

Headless setters hold analysis expressions. After `update()` and `init_time_functions()`, also write the solver time controls and motion function, as the GUI does:

```python
case_a.set_rotor_speed(2000, "rpm")
case_a.set_delta_time(6.25e-5, "s")
case_a.set_num_time_steps(41)
motion = case_a.get_time_function(9999)
motion["C0"] = case_a.rotor_position
motion["C1"] = case_a.rotor_speed
case_a.input_control["8_Calculation_Step"].update({
    "NO_STEPS": [case_a.num_time_steps],
    "DELTA_TIME": [case_a.delta_time],
    "INITIAL_TIME": -case_a.delta_time,
})
case_a.input_control["9_Output_Step"]["OUTPUT_STEP_SET"] = [[1, case_a.num_time_steps, 1]]
# Set current waveform AMPLITUDE/TCYCLE/PHASE consistently with motor speed.
case_a.restart_from_static = True
case_a.save_json()
```

Restart uses the saved source definitions and NETWORK, switching SUFCUR2 to matching PHICOIL for Static and back for Transient. The exact static input and reports are retained. Initial branch-current transients can arise because Static and Transient have different current distributions; assess the settled response before attributing a difference to incorrect restart transfer.

`heat_post_output` controls HEAT field output and `heat_print_output` controls property heat totals. `None` selects the individual-strand default (enabled). Apply changes with `analysis.apply_heat_output_settings()` and save JSON. Field output also requires Save fields. Heat generation density is HEAT-elem-1; output plots aggregate copper heat by slot, region and electrical path.

The application repository includes `Examples/WindingStrands/run_resolved_transient.py`; pass `--gmsh`, optionally `--skip-solve` or `--no-static-initial`. It writes all generated files under its output directory.
