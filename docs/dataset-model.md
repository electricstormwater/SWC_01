# Dataset Model

## Purpose

Define a practical model for organizing source and support material used across the platform.

This document is intended to clarify how `Datasets`, `Dataset Types`, and contained items should be understood before the UI and backend are expanded further.

## Core Decision

The primary organizational container should be the `Dataset`.

Each dataset should have an assigned `Dataset_Type`.

Examples of `Dataset_Type`:

- `DEM`
- `Council Overlay`
- `Hydrologic Support`
- `Hydrodynamic Support`
- `Reference Mapping`
- additional types can be added later as the platform grows

This gives the platform a stable top-level organizing concept while still allowing new categories of technical material to be introduced over time.

## Dataset

A `Dataset` is a grouped collection of related technical material.

Examples:

- `Brisbane_2019_Pri_SW_Tiles`
- `Brisbane_2019_Pri_SW_Mosaics`
- `Brisbane City Council Drainage`
- `Logan City Council Waterway Corridors`

A dataset should be the unit that users:

- browse
- index or reindex
- inspect for health/status
- select or activate
- attach to preparation workflows

## Dataset_Type

`Dataset_Type` tells the system and the user what kind of dataset they are dealing with.

This helps with:

- filtering and searching
- deciding which workflows apply
- determining which panels/actions should be available
- future automation and validation

Initial example types:

### `DEM`

Used for:

- raw DEM tile datasets
- mosaic DEM datasets
- derived DEM support collections if needed

Typical contents:

- raster tiles
- mosaics
- hydrologically prepared DEM products

### `Council Overlay`

Used for:

- council-supplied vector layers
- drainage and waterway context layers

Typical contents:

- pipes
- culverts
- pits
- waterway centrelines
- corridor extents

### `Hydrologic Support`

Used for:

- supporting layers directly relevant to hydrologic preparation and QA

Typical contents:

- flow path references
- catchment support layers
- breakline or QA overlays

### `Reference Mapping`

Used for:

- contextual layers used for map reading and interpretation

Typical contents:

- cadastral boundaries
- aerial imagery references
- basemap-supporting vector layers

## Items Inside a Dataset

Each dataset contains one or more technical items.

This document does not need to lock the name of that lower-level object yet.

Possible terms:

- `asset`
- `dataset item`
- `layer`
- `file`

For now, the important point is:

- the dataset is the container
- the contained items are what workflows actually use

Examples:

- a DEM tile dataset contains many raster tile items
- a DEM mosaic dataset contains mosaic items
- a council drainage dataset contains pipe, pit, and culvert layer items

## Why This Is Better Than Splitting Assets, Datasets, and DEMs Too Early

This model avoids forcing three separate top-level concepts in the UI before they are fully understood.

It allows:

- `Dataset` to remain the main user-facing container
- `Dataset_Type` to distinguish categories cleanly
- DEMs to remain central without requiring DEMs to be the only important dataset concept

This is especially useful because DEMs are both:

- conceptually one kind of dataset content
- practically important enough to justify dedicated workflow panels

## Relationship to the UI

This model does not require the UI to expose every concept equally.

A likely UI interpretation is:

- `Datasets` remains a major panel
- datasets can be filtered by `Dataset_Type`
- `DEMs` can remain a dedicated workflow panel because DEM preparation is a core task
- other dataset types can gain dedicated workflow panels later if needed

That means:

- the data model stays consistent
- the UI can stay pragmatic

## Selected vs Active

The selected/active distinction should continue to apply.

At minimum, the platform should support:

- selected dataset(s)
- active dataset
- selected item(s) within a dataset
- active item where relevant

This is important for preparation workflows where multiple objects may be selected, but one object acts as the active working input or output.

## Examples

### Example 1: DEM Tiles

Dataset:

- `Brisbane_2019_Pri_SW_Tiles`

Dataset type:

- `DEM`

Contained items:

- many raw DEM tile files

### Example 2: DEM Mosaics

Dataset:

- `Brisbane_2019_Pri_SW_Mosaics`

Dataset type:

- `DEM`

Contained items:

- one or more mosaic DEMs

### Example 3: Brisbane Council Drainage

Dataset:

- `Brisbane City Council Drainage`

Dataset type:

- `Council Overlay`

Contained items:

- pipe layers
- culvert layers
- pit layers
- waterway centreline layers

## Open Questions

Questions still to resolve later:

- what should the lower-level item object be called
- whether every dataset item must have spatial metadata
- whether datasets can have multiple dataset types or only one
- whether some derived outputs should live in datasets or in a separate model-output structure

## Current Recommendation

Use this model for planning:

- `Dataset` is the main organizational container
- each dataset has one `Dataset_Type`
- datasets contain lower-level technical items
- `DEMs` remain a special workflow focus in the UI, not a separate top-level organizing concept
