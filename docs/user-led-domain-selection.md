# User-Led Domain Selection

## Purpose

Define how users choose the applicable domain for a project.

This document reflects the principle that:

- the system may identify candidate domains
- but the user decides which domain is suitable for the project

## Core Principle

Domain suitability is a professional judgement.

The platform should support that judgement by presenting useful candidate domains and relevant information, but it should not treat automatic selection as authoritative.

## Decision Model

The system should:

- identify candidate domains
- present relevant information about each candidate
- allow the user to choose the applicable domain
- allow the user to conclude that no existing domain is suitable

The user should:

- review the candidate domains
- decide which domain is appropriate
- decide whether a new domain is required

## Workflow Position

Domain selection still occurs before hydrologic analysis.

Updated sequence:

1. create/open work item and project
2. define or confirm site/property
3. system presents candidate domains
4. user selects the applicable domain or indicates that a new domain is needed
5. system checks whether existing catchments/hydrology in the selected domain can be reused
6. user proceeds with reuse or new hydrologic analysis as required

## What the System Should Do

The platform should help the user by showing:

- candidate domain name
- domain extent on map
- domain type
- parent/child relationship if relevant
- readiness/validation status
- linked hydrologic/hydrodynamic assets
- whether the domain already contains relevant hydrologic outputs

## What the User Decides

The user decides:

- whether an existing domain is suitable
- which of several candidate domains is most appropriate
- whether a child domain should be created
- whether a new standalone domain should be created instead

## Candidate Domain Presentation

The UI should present candidate domains in a way that supports comparison.

Recommended information:

- name
- extent summary
- domain type
- validation/readiness state
- parent domain if applicable
- whether project site is fully inside the domain
- whether outlet points are inside the domain
- whether reusable hydrology already exists

## Manual Creation Path

The user should be able to indicate:

- `Use existing domain`
- `Create child domain`
- `Create standalone domain`

Creation permissions may depend on role or governance rules.

## Why This Approach Is Preferred

This approach acknowledges that:

- experienced staff understand the spatial and modelling context
- domain suitability is not purely geometric
- practical project judgement matters
- automatic scoring can assist but should not replace staff judgement

## Relationship to Automatic Logic

Automatic logic is still useful, but only as support.

The system may:

- shortlist domains
- sort candidate domains
- flag likely preferred options
- flag obvious coverage problems

The system should not silently commit to a domain without user confirmation unless the business later chooses that behaviour for specific workflows.

## Open Questions

- what exact information should be shown when comparing domains?
- should ordinary staff be allowed to create new child or standalone domains?
- when should senior review be required for a new domain decision?
