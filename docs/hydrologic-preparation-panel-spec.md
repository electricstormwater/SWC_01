# Hydrologic Preparation Panel Specification

## Purpose

Define the recommended panel set for the `Hydrologic Preparation` workspace.

This document turns the agreed admin workflow into a concrete panel model that fits the existing 6-pane workspace:

- top-left pane
- bottom-left pane
- top-center pane
- bottom-center pane
- top-right pane
- bottom-right pane

The goal is to make the workspace feel like a technical production workbench for preparing reusable hydrologic terrain products, not a loose collection of unrelated tools.

## Design Principles

- panels should follow the admin preparation workflow
- panels should be understandable to an engineer, not only to a software developer
- each panel should have one clear job
- map review should remain central
- panel names should describe the work being done
- existing `DWR_UI` concepts should be reused where they still fit
- the 6-pane layout should remain flexible, but the approved panel set should stay bounded

## Admin Workflow Reference

The panel model is based on this admin workflow:

1. define a seed area
2. identify intersecting DEM tiles
3. harmonise terrain where multiple datasets are needed
4. build a working surface
5. run lightweight conditioning
6. run flow routing and accumulation
7. delineate the macro-catchment
8. expand the working extent if unresolved
9. run final conditioning
10. partition the resolved macro-catchment into reusable subcatchments
11. review the outputs
12. store prepared products in the prepared terrain library

## Panel Categories

The recommended panels fall into four groups:

### 1. Context Panels

- `Domain Context`
- `Datasets`
- `DEMs`

### 2. Production Panels

- `Seed Area`
- `Working Surface`
- `Conditioning Inputs`
- `Preparation Recipe`
- `Catchment Resolution`
- `Subcatchment Partitioning`
- `Prepared Products`

### 3. Spatial Review Panels

- `Web Map`
- `Review Layers`
- `Output Review`

### 4. Support Panels

- `Logs`
- `Run Status`
- `Map Settings`
- `Hover Info`
- `Layer Tags`
- `VM Stats`
- `GIS Map`

## Recommended Core Panels

These are the primary panels recommended for the first serious Hydrologic Preparation workspace.

### `Domain Context`

Purpose:

- show what domain the admin is currently working on
- anchor the whole workspace around a reusable terrain domain rather than a generic project record

Main contents:

- selected domain name
- domain type
- parent domain
- child domains
- readiness state
- linked prepared products summary
- related datasets summary

Main actions:

- select domain
- open domain details
- inspect linked prepared products

Comes from:

- partly replaces the current `Projects` panel in prep mode

Status:

- `core`

### `Seed Area`

Purpose:

- define the target area that starts the preparation workflow

Main contents:

- seed geometry type
- polygon input
- polyline input
- buffer-in-cells value for polyline workflows
- seed geometry summary
- status of saved seed geometry

Main actions:

- draw polygon
- draw polyline
- edit geometry
- load saved geometry
- clear geometry

Comes from:

- new panel
- may reuse map drawing concepts already present in the web map

Status:

- `core`

### `Datasets`

Purpose:

- manage dataset containers used by the current preparation workflow

Main contents:

- selected dataset set
- selected datasets
- available datasets
- dataset type
- index status
- CRS summary
- dataset health flags

Main actions:

- select dataset
- activate dataset set
- refresh dataset list
- build index
- reindex dataset

Comes from:

- existing `Datasets` panel

Status:

- `core`

### `DEMs`

Purpose:

- manage DEM tile and mosaic selection for the current workflow

Main contents:

- selected DEMs
- available DEMs
- active DEM
- filters
- map-linked selection state
- DEM source dataset summary

Main actions:

- select DEM
- deselect DEM
- reorder selected DEMs
- set active DEM
- refresh DEM footprints

Comes from:

- existing `DEMs` panel

Status:

- `core`

### `Working Surface`

Purpose:

- create and manage the working surface used for macro-catchment resolution

Main contents:

- selected source DEMs
- current working mosaic
- working surface extent summary
- source dataset coverage summary
- harmonisation status if multiple datasets are involved

Main actions:

- build working mosaic
- rebuild working mosaic
- trim working surface
- save initial macro working surface
- inspect surface lineage

Comes from:

- mostly from `DEM Tools`
- partly from current mosaic concepts in `DEMs`

Status:

- `core`

### `Conditioning Inputs`

Purpose:

- choose which overlay-based inputs are used during conditioning

Main contents:

- selected council overlay layers
- per-layer use status
- simple role assignment where needed
- data quality notes

Initial role support can be:

- `Use`
- later: `Cut`
- later: `Reference`

Main actions:

- include overlay in recipe
- exclude overlay from recipe
- inspect overlay metadata
- jump to layer on map

Comes from:

- partly replaces the current `BrisbaneCC` panel as a broader prep concept

Status:

- `core`

### `Preparation Recipe`

Purpose:

- define the hydrologic conditioning logic for the current preparation job

Main contents:

- lightweight recipe
- final recipe
- ordered operations
- recipe summary
- validation warnings

Initial operation support:

- `Cut`
- `Breach`
- `Fill`

Main actions:

- enable operation
- disable operation
- reorder operations if needed
- save recipe
- load recipe
- compare lightweight and final recipe

Comes from:

- evolves the current `Stack 1` concept into a clearer engineering-facing panel

Status:

- `core`

### `Catchment Resolution`

Purpose:

- resolve the full contributing macro-catchment from the seed area and working surface

Main contents:

- current input working surface
- flow routing status
- flow accumulation status
- total catchment delineation status
- edge-contact or unresolved warnings
- expansion readiness

Main actions:

- run lightweight conditioning
- run flow routing
- run flow accumulation
- delineate total catchment
- expand working extent
- rerun after expansion

Comes from:

- largely from `Cat_Delin`
- also depends on current Stage 1 and Stage 2 execution concepts

Status:

- `core`

### `Subcatchment Partitioning`

Purpose:

- partition the resolved macro-catchment into reusable subcatchment products

Main contents:

- final flow product status
- accumulation thresholds
- generated partition summary
- candidate reusable subcatchment list
- QA warnings

Main actions:

- set threshold values
- generate subcatchments
- regenerate after threshold change
- inspect partition outputs

Comes from:

- evolves the current `Cat_Delin2` concept

Status:

- `core`

### `Prepared Products`

Purpose:

- manage the prepared output products that will be stored for reuse

Main contents:

- raw harmonised working mosaic
- resolved macro-catchment prepared DEM
- prepared reusable subcatchment DEMs
- output metadata
- publish readiness
- storage destination summary

Main actions:

- trim output products
- save prepared macro-catchment
- save prepared subcatchment products
- write metadata
- mark ready for publish

Comes from:

- partly from `DEM Tools`
- partly new

Status:

- `core`

### `Web Map`

Purpose:

- provide the main spatial inspection and QA surface for the workspace

Main contents:

- DEM footprints
- active DEM
- selected DEMs
- seed geometry
- domain boundary
- overlays
- hillshade
- contours
- flow products
- catchment outputs

Main actions:

- inspect
- select DEMs
- draw geometry
- toggle map mode
- review outputs

Comes from:

- existing `Web Map`

Status:

- `core`

### `Review Layers`

Purpose:

- control the layers used during technical review and QA

Main contents:

- review layer groups
- on/off state
- display order
- layer status
- review presets if useful later

Main actions:

- toggle layer visibility
- reorder layers
- group layers
- inspect load state

Comes from:

- existing `Layers`

Status:

- `core`

### `Output Review`

Purpose:

- summarize whether the current outputs look acceptable for reuse

Main contents:

- raw versus prepared comparison
- contour review summary
- hillshade review summary
- diff review summary
- catchment completeness flags
- known issues

Main actions:

- inspect comparison mode
- flag issue
- mark reviewed
- jump to problem area on map

Comes from:

- partly new
- may also absorb some future `QA Review` concepts

Status:

- `core`

### `Logs`

Purpose:

- provide technical traceability and step-by-step feedback

Main contents:

- recent actions
- warnings
- failures
- service messages
- technical run detail

Main actions:

- filter logs
- clear log view
- inspect error detail

Comes from:

- existing `Logs`

Status:

- `core`

### `Run Status`

Purpose:

- show where the current preparation job sits in the workflow

Main contents:

- current operation
- queued step
- running state
- complete state
- blocked state
- last successful run

Main actions:

- start
- stop if supported
- retry
- inspect blocking reason

Comes from:

- partly new
- may later absorb some of the current stack summary behavior

Status:

- `core`

## Recommended Optional Panels

These panels are useful support tools, but should not define the core workflow.

### `Map Settings`

Purpose:

- adjust map display behavior

Status:

- `optional`

### `Hover Info`

Purpose:

- show detailed readout under the pointer

Status:

- `optional`

### `Layer Tags`

Purpose:

- organize overlays and review layers into reusable groups

Status:

- `optional`

### `VM Stats`

Purpose:

- inspect server health during admin troubleshooting

Status:

- `optional`

### `GIS Map`

Purpose:

- future advanced GIS-style inspection and editing surface

Status:

- `future`

## Panels To Rename Or Reframe

To make the workspace easier for engineers to understand, the following panel naming changes are recommended.

- `Projects` -> `Domain Context`
- `BrisbaneCC` -> `Conditioning Inputs`
- `Stack 1` -> `Preparation Recipe`
- `Cat_Delin` -> keep for now, later consider `Catchment Resolution`
- `Cat_Delin2` -> keep for now, later consider `Subcatchment Partitioning`

The current technical names can remain internally for continuity, but the long-term user-facing direction should move toward clearer engineering language.

## Recommended First Core Set

If the first practical Hydrologic Preparation workspace must stay compact, the recommended core set is:

1. `Domain Context`
2. `Seed Area`
3. `Datasets`
4. `DEMs`
5. `Working Surface`
6. `Conditioning Inputs`
7. `Preparation Recipe`
8. `Catchment Resolution`
9. `Subcatchment Partitioning`
10. `Prepared Products`
11. `Web Map`
12. `Review Layers`
13. `Logs`
14. `Run Status`

This is a strong working set for the admin workflow and remains appropriate for a 6-pane layout with movable panel tabs.

## Suggested Default 6-Pane Distribution

The user should still be free to move panels between panes, but the default arrangement should tell a clear story.

### Top-Left Pane

- `Domain Context`
- `Seed Area`
- `Datasets`
- `DEMs`

### Bottom-Left Pane

- `Working Surface`
- `Conditioning Inputs`

### Top-Center Pane

- `Preparation Recipe`
- `Catchment Resolution`

### Bottom-Center Pane

- `Subcatchment Partitioning`
- `Prepared Products`
- `Run Status`

### Top-Right Pane

- `Web Map`
- `Review Layers`
- `Map Settings`

### Bottom-Right Pane

- `Output Review`
- `Logs`
- `Hover Info`

## Recommended MVP Scope

For MVP, not every panel needs to be fully developed at once.

The recommended MVP implementation order is:

1. `Domain Context`
2. `Seed Area`
3. `Datasets`
4. `DEMs`
5. `Working Surface`
6. `Conditioning Inputs`
7. `Preparation Recipe`
8. `Catchment Resolution`
9. `Web Map`
10. `Review Layers`
11. `Logs`
12. `Run Status`

The next layer after MVP should be:

- `Subcatchment Partitioning`
- `Prepared Products`
- `Output Review`

## Key Open Questions

- how explicit the `dataset harmonisation` panel treatment should be in the first version
- whether `Working Surface` and `Prepared Products` should remain separate panels or be merged in early MVP
- whether `Run Status` should be a dedicated panel or a persistent bottom drawer panel
- when to rename `Cat_Delin` and `Cat_Delin2` in the live system
- how much recipe flexibility should be exposed in MVP versus kept as fixed presets

## Overall Recommendation

The Hydrologic Preparation workspace should now be organized around the admin production workflow:

- define the seed
- assemble the working surface
- choose conditioning inputs
- define the recipe
- resolve the catchment
- partition reusable outputs
- review and store prepared products

That workflow should shape the panel model.

The workspace should not be driven primarily by legacy technical staging language or by inherited `DWR_UI` panel names.
