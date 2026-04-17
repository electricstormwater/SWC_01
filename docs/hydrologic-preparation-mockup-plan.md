# Hydrologic Preparation Mockup Plan

## Purpose

Define the first mockup structure for the `Hydrologic Preparation` workspace.

This workspace is the technical production workbench for building, validating, and publishing reusable hydrologic assets for domains.

It is not the client-facing project delivery interface.

## Core Outcome

The user of this workspace is trying to produce:

- a validated, reusable hydrologic asset set for a selected domain

That means the workspace should support:

- selecting domain context
- inspecting source data
- preparing hydrologic products
- QA checking outputs
- publishing outputs for reuse

## Overall Layout

Recommended first mockup layout:

- left rail: `Domain Context`, `Datasets`, `DEMs`
- center: `Technical Map`
- right rail: `Preparation`, `QA`, `Publish`
- bottom drawer: `Run Status`, `Logs`

This layout keeps the map central and makes the workflow feel production-oriented rather than tool-scattered.

## Left Rail

### 1. Domain Context

Purpose:

- show the selected domain clearly
- show parent/child relationships
- show domain status and readiness

Suggested contents:

- selected domain name
- domain type
- parent domain
- child domains count
- linked hydrologic assets summary
- current readiness state

### 2. Datasets

Purpose:

- manage source dataset availability for the selected domain

Suggested contents:

- indexed datasets
- available source datasets
- dataset refresh/reindex actions
- dataset health/status flags

### 3. DEMs

Purpose:

- show which DEM tiles or mosaics support the selected domain

Suggested contents:

- selected DEMs
- available DEMs
- mosaics
- coverage summary
- missing-coverage warnings if relevant

## Center Panel

### Technical Map

Purpose:

- provide spatial confidence while preparing and QA checking hydrologic outputs

Suggested default layers:

- DEM context
- contours
- major catchments
- flow paths
- selected domain boundary
- DEM support coverage

Suggested map modes:

- inspect source coverage
- inspect prepared outputs
- inspect QA overlays

## Right Rail

### 1. Preparation

Purpose:

- run and review the hydrologic preparation workflow for the selected domain

Suggested sections:

- preparation stack summary
- run controls
- latest run metadata
- output readiness state

Likely reuse from `DWR_UI`:

- DEM Tools concepts
- prep stack controls
- flow product generation concepts

### 2. QA

Purpose:

- inspect whether outputs are technically acceptable for reuse

Suggested sections:

- catchment QA
- flow path QA
- domain coverage QA
- known issues / warnings

Likely reuse from `DWR_UI`:

- Cat_Delin and Cat_Delin2 concepts
- technical overlays and comparisons
- logs/diagnostics ideas

### 3. Publish / Reuse Readiness

Purpose:

- make the status of domain hydrologic assets explicit

Suggested sections:

- draft / validated / published state
- last reviewed by
- publish button
- reasons blocking publish

## Bottom Drawer

### Run Status

Purpose:

- show long-running preparation/QA job states clearly

Suggested contents:

- current operation
- progress state
- warnings/errors
- last completed run

### Logs

Purpose:

- provide technical traceability during preparation

Suggested contents:

- recent actions
- service messages
- failed step detail

## Primary Workflow in the Mockup

The mockup should visually support this sequence:

1. select domain
2. inspect source datasets and DEM support
3. run hydrologic preparation
4. inspect technical outputs on the map
5. perform QA checks
6. mark outputs as validated/published for reuse

## Key Difference From Current DWR_UI

Current `DWR_UI` feels tool-first.

This workspace should feel:

- domain-first
- production-oriented
- readiness-focused

The selected domain should be the anchor of the whole screen.

## Concepts to Reuse From DWR_UI

Good candidates for reuse:

- dataset management ideas
- DEM selection and mosaic ideas
- DEM preparation workflow concepts
- catchment delineation QA ideas
- technical map overlays
- run status/log display

Poor candidates to reuse directly:

- the current overloaded panel sprawl
- internal ACTIVE1/2-style language as the primary user-facing frame
- highly fragmented control placement

## First Mockup Goal

The first Hydrologic Preparation mockup does not need to be functional.

It should answer:

- does the workspace feel like a production workbench?
- is the domain context strong enough?
- is the left/center/right/bottom structure intuitive?
- does the screen tell a clear story from source data to reusable output?
