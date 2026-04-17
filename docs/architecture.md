# Architecture

## Goal

Build a structured platform for Storm Water Consulting that supports both reusable model development and project delivery workflows.

The system must support:

- internal administration
- preparation of hydrologic assets
- project-specific hydrologic modelling
- future hydrodynamic modelling
- future report preparation

## Architectural Direction

The platform should be organized around:

1. shared platform shell
2. workspace-specific frontend modules
3. domain-driven backend services
4. reusable model domains and model assets

## Top-Level Frontend Workspaces

- `App Admin`
- `Hydrologic Preparation`
- `Hydrologic Modelling`
- later: `Hydrodynamic Modelling`
- later: `Report Preparation`

## Workspace Layout Direction

- `App Admin` should use a stable tabbed layout
- `Hydrologic Modelling` should use a stable guided workspace
- `Hydrologic Preparation` should use a bounded flexible workbench based on a 3-column by 2-row pane grid with resizable gutters and tabbed panes

## Primary Actors

The platform should be designed around two primary user types:

- `Admin User`
- `General User`

These users should not share the same workflow surface.

### Admin User

The `Admin User` works in the `Hydrologic Preparation` workspace.

Their role is to prepare and maintain reusable hydrologic terrain assets for the wider platform. This includes:

- importing and managing DEM datasets
- importing and managing overlay datasets
- resolving cross-dataset terrain coverage
- building temporary working mosaics
- running lightweight hydrologic conditioning
- running final hydrologic conditioning
- generating prepared macro-catchment and subcatchment products
- maintaining the prepared terrain library used by downstream modelling workflows

### General User

The `General User` does not have access to the `Hydrologic Preparation` workspace.

The `General User` works in the `Hydrologic Modelling` workspace. Their role is to define a model area and consume prepared terrain products rather than creating them from scratch. This includes:

- defining a polygon that represents the proposed extent of a TUFLOW model
- asking BasinView to delineate the contributing catchment to that polygon
- using prepared terrain products where available
- progressing toward hydrologic model setup
- ultimately using those outputs to support URBS model assembly

## Prepared Terrain Library

The platform should include a shared internal `Prepared Terrain Library` between the two workspaces.

This library is the bridge between preparation and modelling:

- `Admin Users` create and maintain it
- `General Users` consume it

The library should contain reusable hydrologic terrain products such as:

- prepared macro-catchment DEM products
- prepared reusable subcatchment DEM products
- associated flow routing and flow accumulation products
- metadata describing source DEM datasets, conditioning recipes, and catchment coverage

## Hydrologic Preparation Direction

`Hydrologic Preparation` should be treated as an admin-only production workspace, not a general user tool.

Its purpose is to build hydrologically prepared terrain products using an iterative catchment-first workflow:

1. define a seed target area as a polygon or buffered polyline
2. identify intersecting raw DEM tiles from one or more source datasets
3. harmonise cross-dataset terrain where a catchment spans multiple datasets or CRS domains
4. build a temporary working mosaic
5. run a lightweight conditioning recipe
6. run flow routing and accumulation
7. delineate the contributing catchment to the seed target
8. test whether the resolved catchment still meets the working extent edge
9. if unresolved, add neighbouring DEM tiles and repeat
10. once resolved, run final hydrologic conditioning
11. partition the resolved catchment into reusable prepared subcatchment products
12. store those products in the prepared terrain library

This workspace should support at least two conditioning recipe classes:

- `lightweight conditioning` for iterative catchment expansion
- `final conditioning` for stored prepared products

## Hydrologic Modelling Direction

`Hydrologic Modelling` should be treated as the guided consumer workspace.

Its purpose is to let a `General User` move from a proposed model extent to modelling-ready hydrologic products with as little technical preparation burden as possible.

The expected direction is:

1. the user defines a polygon for the intended TUFLOW model extent
2. BasinView checks whether the polygon falls within an existing prepared terrain product
3. if yes, BasinView delineates the contributing catchment using the prepared terrain library
4. if not, the request is escalated to additional preparation work or a future automated expansion workflow
5. the resulting catchment products feed later hydrologic and URBS model setup steps

## Key Architectural Implications

- `Hydrologic Preparation` and `Hydrologic Modelling` must remain separate workspaces with different levels of technical control
- general users should consume prepared products, not run raw terrain preparation directly
- cross-dataset harmonisation is a first-class backend concern, especially where a catchment spans multiple DEM datasets or CRSs
- temporary working mosaics are intermediate production surfaces, not necessarily final reusable assets
- reusable prepared subcatchment products should be benchmarked to balance storage cost against delineation speed

## High-Level Backend Concerns

- authentication and users
- work item management
- project and property/site management
- domain management
- hydrologic analysis orchestration
- hydrodynamic model asset management
- reporting/export pipelines

## Initial Architectural Rules

- avoid one giant shared frontend context
- avoid one interface that tries to serve every role
- separate reusable modelling extents from client project records
- persist domain relationships explicitly
- plan selection and assignment rules before building UI flows

## Relationship to DWR_UI

`DWR_UI` remains:

- the live working system
- the source of reusable implementation ideas
- the source of candidate components or API logic

`SWC_01` should not inherit `DWR_UI` architecture by default.
Reuse must be deliberate.
