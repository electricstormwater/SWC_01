# Work Item Decision Table

## Purpose

Define how a new piece of work leads to:

- a project using an existing domain
- a project creating a new domain
- a proactive domain build for future reuse

## Decision Table

| Work Item Type | Client Project Exists? | Suitable Domain Exists? | Create Project? | Create Domain? | Link Project to Domain? | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| `project_using_existing_domain` | Yes | Yes | Yes | No | Yes | Normal client job in an already covered area |
| `project_creating_new_domain` | Yes | No | Yes | Yes | Yes | Client job requires a new project-specific or reusable domain |
| `domain_build_for_future_reuse` | No | No or not relevant | No | Yes | No | Internal proactive build for future project use |

## Interpretation Notes

- A project may use more than one domain if required.
- A new domain created for a project may later be reused by other projects.
- A proactive domain build may later gain one or more child projects.
- A project-linked domain may be a standalone project domain or part of a larger reusable hierarchy.

## Open Questions

- when multiple suitable domains exist, how is the preferred one chosen?
- when should a project create a child domain instead of reusing a parent domain?
- when should users be able to override an automatic domain assignment?
