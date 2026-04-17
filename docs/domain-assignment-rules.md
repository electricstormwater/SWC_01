# Domain Assignment Rules

## Purpose

Define how the platform should decide whether a project:

- reuses an existing domain
- creates a new child domain
- creates a new standalone domain
- requires user review or manual override

This document is intended to guide:

- backend assignment logic
- UI prompts and user decisions
- future domain governance rules

## Core Principle

The system should prefer reuse of a suitable validated domain where practical.

A new domain should only be created when:

- no suitable existing domain covers the project need, or
- the project requires a more localised or specialised modelling extent that should be represented separately.

Domain selection must occur before hydrologic analysis.

This is required so the system can decide whether:

- existing catchments and hydrologic outputs in the selected domain can be reused
- incremental hydrologic work is needed within the selected domain
- a new child or standalone domain must be established before analysis proceeds

## Inputs to Domain Assignment

The assignment process may consider:

- project/development site geometry
- user-defined study extent if available
- outlet point locations
- delineated catchments
- required modelling purpose
- available existing domains
- domain type
- domain status
- parent/child domain relationships

## Workflow Position

Domain assignment occurs before hydrologic analysis.

Suggested sequence:

1. create/open work item and project
2. define or confirm site/property
3. select or assign domain
4. inspect whether suitable existing catchments/hydrology already exist in that domain
5. reuse existing outputs or run new hydrologic analysis
6. proceed to downstream modelling and reporting workflows

## Preferred Assignment Order

### 1. Reuse existing validated domain

Prefer an existing domain when:

- the domain adequately covers the project/development site
- the domain adequately covers relevant outlet points and upstream analysis needs
- the domain is `validated` or otherwise approved for operational use
- the modelling purpose fits the domain's intended scope

### 2. Reuse existing parent domain with project-specific analysis

Use a larger parent domain when:

- it fully covers the project need
- a smaller more suitable child domain does not exist
- a separate child domain is not yet justified

### 3. Create a new child domain

Create a child domain when:

- an existing larger domain covers the project broadly
- but the project requires a more localised modelling extent
- and representing that extent as a child domain adds future reuse value

Examples:

- a localised overland flow path project within a larger catchment domain
- a corridor-scale model carved from a catchment-scale parent

### 4. Create a new standalone domain

Create a new standalone domain when:

- no suitable existing domain covers the project area
- or the project is spatially/functionally distinct from current domains
- or the work is a proactive internal domain build

## When to Reuse an Existing Domain

Reuse should be the default when all of the following are true:

- the project site sits within the domain
- required outlet points sit within the domain
- the practical study extent is sufficiently covered
- the domain status is suitable for operational use
- no major scope mismatch exists between the project need and the domain purpose

## When to Create a Child Domain

A child domain should be considered when:

- a parent domain exists and is broadly suitable
- but the project requires a more focused reusable modelling extent
- and that smaller extent is likely to support future nearby projects

Good candidates for child domain creation:

- repeated work along a particular reach or corridor
- dense urban areas with frequent project turnover
- places where a project-specific local model is likely to become reusable

## When to Create a Standalone Domain

A standalone domain should be considered when:

- the area is outside all suitable existing domains
- there is no meaningful parent domain relationship
- or the modelling work is intentionally being established as a new macro area

## Overlapping Domains

Overlapping domains are allowed.

This is expected in cases where:

- local project domains sit within larger reusable domains
- multiple modelling extents exist for different purposes or resolutions
- parallel domain strategies are being maintained over time

## Rules for Choosing Between Overlapping Domains

When multiple domains could support a project, the system should prefer:

1. a validated domain over a draft or unreviewed domain
2. the smallest suitable domain over a larger domain
3. a purpose-aligned domain over a generic but larger domain
4. a child domain over its parent if the child fully satisfies the need
5. a manually preferred domain if a user with permission has explicitly selected it

## Manual Override

Manual override should be available because automatic spatial selection will not always reflect project realities.

Manual override may be needed when:

- multiple domains are all technically valid
- project-specific assumptions favour a different extent
- an existing domain is operationally preferred even if it is not the smallest suitable option
- a new child domain should be created for strategic reuse reasons

## Suggested Manual Override Workflow

- system proposes a preferred domain
- system lists alternative candidate domains
- user can:
  - accept proposed domain
  - choose another candidate domain
  - create a new child domain
  - create a new standalone domain

## Governance Notes

- ordinary users should not be able to create or assign domains without permission unless the business wants that workflow
- child/standalone domain creation may be restricted to senior staff or domain managers
- manual override actions should be recorded with reason text

## Suggested Status Impacts

If no suitable domain exists:

- project enters `needs_domain_decision`

If system proposes a domain but user has not accepted:

- project enters `domain_review_pending`

If a domain is selected and accepted:

- project enters `domain_assigned`

If a new domain is being created:

- project enters `domain_build_in_progress`

## Open Questions

- what minimum spatial criteria define “sufficiently covered”?
- should smallest suitable domain always win, or should strategic preferred domains override this?
- who is allowed to create new domains and child domains?
