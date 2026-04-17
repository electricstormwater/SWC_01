# Hydrologic Preparation Layout Strategy

## Purpose

Define how the `Hydrologic Preparation` workspace should handle layout and panel organization.

This workspace should not be treated like a fixed operational screen.

It is a technical workbench where the user focus shifts between:

- source data inspection
- DEM selection and mosaicing
- stack execution
- map drawing
- catchment delineation
- trimming and refinement
- subcatchment QA
- diagnostics and logs

## Core Decision

The `Hydrologic Preparation` workspace should keep a flexible panel layout, but inside a fixed screen skeleton.

The proposed compromise is:

- 3 columns across the page
- each column split into upper and lower panes
- 6 total panes on screen
- movable vertical and horizontal gutters
- tabbed panels inside each pane

This keeps the benefits of the current `DWR_UI` workbench approach without letting the workspace become uncontrolled panel sprawl.

## Why Fixed Layout Is Not Enough

Hydrologic preparation does not have one constant screen emphasis.

At different times, the user may need to focus primarily on:

- the map
- the DEM selection and mosaic workflow
- the preparation stack
- delineation tools
- QA overlays
- logs and run diagnostics

Because the dominant task changes, a single rigid page layout is likely to work poorly.

## Recommended Approach

Use a bounded pane layout inside the `Hydrologic Preparation` workspace only.

The rest of the platform does not need this level of layout freedom.

This leads to a clean split:

- `App Admin` uses a stable tabbed layout
- `Hydrologic Modelling` uses a stable guided workspace
- `Hydrologic Preparation` uses a flexible technical workbench within a 3x2 pane grid

## Layout Skeleton

The preparation workspace should use a fixed 3x2 pane grid:

- top-left pane
- bottom-left pane
- top-center pane
- bottom-center pane
- top-right pane
- bottom-right pane

Each pane:

- can contain one or more tabs
- can host approved preparation panels
- can be resized through shared gutters

Users should be able to:

- move tabs between panes
- resize pane widths and heights
- switch between named layout presets

The system should not allow:

- arbitrary extra columns or rows
- deeply nested pane structures
- unrestricted floating panel sprawl

## Approved Panel Set

The preparation workspace should draw from a bounded set of technical panels.

Initial panel set:

- `Domain Context`
- `Datasets`
- `DEMs`
- `DEM Tools`
- `Technical Map`
- `Drawing / Geometry`
- `Cat_Delin`
- `Cat_Delin2`
- `QA Review`
- `Logs`
- `Run Status`
- `Publish / Reuse Readiness`

Additional panels can be added later if needed, but should be introduced deliberately.

Panels should remain bounded by the 3x2 pane grid rather than unconstrained docking behavior.

## Panel Responsibilities

The current panel set should be cleaned up by separating:

- data containers and selection
- terrain-processing utilities
- hydrologic preparation stacks
- delineation workflows

This keeps each panel focused and reduces the risk of one panel becoming a catch-all.

### `Datasets`

Purpose:

- browse and manage dataset containers
- inspect index and health state
- support selected vs active dataset behavior

Recommended structure:

- dataset summary
- selected datasets
- available datasets
- index / reindex actions

UI direction:

- keep the panel broadly similar to the current `DWR_UI` Datasets panel
- add `Dataset_Type` icons beside dataset names

Initial `Dataset_Type` icons should support at least:

- `Tiles`
- `Mosaics`
- `Council Overlay`

Additional icons can be added later as more dataset types are introduced.

This panel is about dataset management, not technical processing.

### `DEMs`

Purpose:

- manage DEM selection state for the current workflow
- make active vs selected DEMs obvious
- expose available DEMs from the active datasets and current map extent

Recommended structure:

- header and top rail
- active / selected DEM context
- selected DEMs
- available DEMs
- filters and display controls

This panel should remain close to the current `DWR_UI` DEMs panel in spirit.

However, it should not become a place where processing cards accumulate.

Recommended direction for `DEMs`:

- keep the panel focused on DEM selection and activation
- avoid adding mosaic creation cards here in future
- avoid adding DEM trim cards here in future
- keep terrain-processing actions in a separate tool panel rather than the selection panel

### `DEM Tools`

Purpose:

- handle terrain-processing operations prior to hydrologic stack execution

Recommended scope:

- create mosaic
- manage mosaic history if still useful
- trim DEMs
- other terrain-manipulation utilities

This panel should be about transforming or deriving terrain products, not running hydrologic preparation stacks.

### `Stack 1`

Purpose:

- run the current hydrologic DEM processing stack on the chosen terrain product

Recommended scope:

- Stage 1 stack
- Stage 2 stack
- run state
- hydrologic outputs
- stack-specific QA entry points if needed

This separates terrain preparation from hydrologic preparation.

That split is important because:

- creating a mosaic is not the same task as running hydrologic preparation
- trimming DEMs is not the same task as generating hydrologic products
- users benefit when those tasks are separated cleanly

UI naming guidance:

- tab label: `Stack 1`
- panel title or description: `Hydrologic DEM Processing Stack`

This keeps the tab short while still leaving room for future stacks such as rational method or URBS workflows.

### `Cat_Delin`

Purpose:

- define downstream control geometry
- delineate the total catchment to that control

### `Cat_Delin2`

Purpose:

- generate and refine subcatchments
- support later-stage catchment partitioning and QA

## Current Recommended Workflow Panels

For the current preparation workflow, the main technical panels should be:

- `Datasets`
- `DEMs`
- `DEM Tools`
- `Stack 1`
- `Cat_Delin`
- `Cat_Delin2`
- `Technical Map`
- `Logs`

This is a better fit than allowing `DEMs` or `DEM Tools` to absorb too many unrelated responsibilities.

## Persistent Context

Regardless of the current pane arrangement, the workspace should always make these objects easy to identify:

- selected domain
- active domain
- selected datasets
- active dataset
- selected DEMs
- active DEM or active mosaic
- active drawing geometry
- current run / stage status

This context reduces the risk of the user losing track of which objects are selected versus active.

This context should live in a persistent strip above the pane grid.

## Default Layouts

The workspace should offer named default layouts matched to common preparation modes.

These layouts should rearrange which tabs appear in which panes and how much space each pane receives.

### 1. Source Selection

Primary emphasis:

- datasets
- DEMs
- technical map

Purpose:

- inspect available source data
- select tiles
- confirm spatial coverage

### 2. Mosaic Build

Primary emphasis:

- DEMs
- mosaic controls
- technical map

Purpose:

- assemble source DEM coverage into a working mosaic
- inspect extent and support

### 3. Initial Prep

Primary emphasis:

- DEM Tools
- run status
- technical map

Purpose:

- run the simpler Stage 1 and Stage 2 preparation stack
- inspect first-pass outputs

### 4. Catchment Delineation

Primary emphasis:

- technical map
- drawing / geometry
- `Cat_Delin`

Purpose:

- define downstream control geometry
- delineate the total catchment

### 5. Trim and Refine

Primary emphasis:

- DEMs
- technical map
- trim controls

Purpose:

- trim the DEM to the total catchment plus buffer
- replace broad temporary mosaics with refined working support

### 6. Detailed Prep

Primary emphasis:

- DEM Tools
- run status
- logs

Purpose:

- rerun the more detailed Stage 1 and Stage 2 workflow on the refined DEM

### 7. Subcatchment QA

Primary emphasis:

- `Cat_Delin2`
- technical map
- QA review

Purpose:

- generate and inspect subcatchments
- identify issues in the current subcatchment process

### 8. Diagnostics

Primary emphasis:

- logs
- run status
- artifact inspection

Purpose:

- troubleshoot failures
- inspect technical issues
- support QA and review

## Relationship to Current Workflow

These default layouts should support the current preparation pattern, including:

1. ingesting raw DEM files
2. indexing and reindexing datasets
3. selecting datasets and DEM tiles
4. creating a source mosaic
5. running first-pass preparation
6. drawing downstream control geometry
7. delineating total catchment
8. trimming the DEM to the catchment
9. rerunning detailed preparation
10. generating subcatchments

The exact workflow may evolve over time, which is one of the reasons a flexible layout system remains valuable.

## Admin Configuration

`App Admin` should be able to control default pane arrangements for the workspace.

## Default Pane Assignment

The first default Hydrologic Preparation layout should be based on the current working pattern shown in `DWR_UI`.

This layout is a good baseline because it reflects a real production arrangement rather than a theoretical one.

### Pane Names

Implementation-friendly pane names:

- `topLeft`
- `bottomLeft`
- `topCenter`
- `bottomCenter`
- `topRight`
- `bottomRight`

### Baseline Layout: Current Prep Workbench

#### `topLeft`

Default tabs:

- `Datasets`
- `DEMs`
- `DEM Tools`
- `Cat_Delin`

Purpose:

- source dataset selection
- DEM and mosaic management
- quick access to preparation stack controls
- access to total catchment delineation when needed

This pane is the main source-data and prep-control entry area.

#### `bottomLeft`

Default tabs:

- `Cat_Delin2`

Purpose:

- subcatchment delineation and refinement

This pane supports deeper task work that benefits from dedicated vertical space.

#### `topCenter`

Default tabs:

- `Layers`
- `Hover Info`
- `Projects`
- `Map Settings`
- `VM Stats`

Purpose:

- map support controls
- inspection information
- project/domain context
- technical environment monitoring

This pane acts as a contextual support area rather than the primary production canvas.

#### `bottomCenter`

Default tabs:

- `Layer Tags`

Purpose:

- overlay organization and metadata management

This pane is suited to supporting admin-style or metadata-heavy tasks that do not need the main map pane.

#### `topRight`

Default tabs:

- `Map`

Purpose:

- main technical map view
- tile selection
- drawing and inspection
- overlay review

This is the primary spatial inspection pane.

#### `bottomRight`

Default tabs:

- `Logs`

Purpose:

- technical inspector output
- run feedback
- troubleshooting context

This pane supports diagnostics without taking focus away from the map.

## Meaning of the Baseline Layout

This baseline layout implies the following structure:

- left column = source data, prep tools, and delineation workflows
- center column = contextual support and metadata panels
- right column = spatial inspection and diagnostics

That is a strong starting point for the new Hydrologic Preparation workspace because it matches the way the work is already being done.

## Preset Strategy

The baseline layout above should ship as the initial preset.

Additional named presets can then adjust pane emphasis without changing the underlying 3x2 model.

Recommended early presets:

- `Current Prep Workbench`
- `Source Selection`
- `Initial Prep`
- `Catchment Delineation`
- `Subcatchment QA`
- `Diagnostics`

That includes:

- which panels appear in which panes by default
- which layouts are available as named presets
- which panels are available to ordinary users in the workspace

This supports governance without removing day-to-day flexibility from technical users.

## User Experience Goal

The user should feel that:

- they are working in one coherent technical bench
- they can quickly switch to the best layout for the current task
- they do not need to manually rebuild the screen every time their focus changes
- the layout is flexible without becoming chaotic

## Design Constraint

Flexibility should not mean unlimited freedom.

The layout system should be:

- flexible enough for real technical work
- structured enough to stay understandable
- consistent enough that training and support remain manageable
- bounded enough that all layouts still feel like the same workspace

## Implication for Mockups

Future mockups for `Hydrologic Preparation` should focus on:

- the 3x2 pane grid
- the panel set
- the persistent context strip
- the named default layouts
- the visual behavior of switching tabs and layouts

The mockup should not assume one permanently fixed composition, but it should stay inside the bounded pane model.
