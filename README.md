# Truck Platooning

Integrated semester project for **Distributed and Parallel Systems (DPS)** and **Embedded Software Engineering (ESE)**, FH Dortmund, WS 2026/27.

A leader truck with a driver is followed by driverless trucks. The trucks talk to each other over a wireless link, keep a safe distance automatically, and stay safe when the link fails.

## Team

| Member | Responsibility |
|---|---|
| _Name 1_ | _e.g. DPS Task 1 — communication_ |
| _Name 2_ | _e.g. DPS Task 2 — control_ |
| _Name 3_ | _e.g. ESE Task 1 — requirements, use cases_ |
| _Name 4_ | _e.g. DPS Task 3 — implementation_ |

## Repository structure

| Folder | Content |
|---|---|
| [`docs/`](docs/) | Specifications. Start with [`milestone1_spec.md`](docs/milestone1_spec.md) |
| [`models/`](models/) | State machines and activity diagram (Mermaid source + PNG) |
| [`src/`](src/) | C source code: sequential, Pthreads, OpenMP |
| [`tests/`](tests/) | Unit, defect and component tests |
| [`final/`](final/) | Final paper, presentation and affidavit (due 31 January) |

## Status

| Task | Status |
|---|---|
| DPS Task 1 — data, events, protocol, communication state machine | Done (first version) |
| DPS Task 2 — control behaviour, robustness, control state machine, activity diagram | Done (first version) |
| DPS Task 3 — Pthreads / OpenMP implementation | Not started |
| ESE Task 1 — requirements, use cases, block and sequence diagrams | Not started |
| ESE Task 2 — parametric, allocation, internal block diagrams, state machines, HW mapping | Not started |
| ESE Task 3 — scheduling (WCET, EDF/RMS) | Not started |
| ESE Task 4 — inspection and testing | Not started |
| ESE Task 5 — fault tree analysis | Not started |

## Changes after internal review (1 December)

| # | Problem found | Fix |
|---|---|---|
| 1 | STATUS went only to the leader, so a follower never received its predecessor's data, which the control law needs | Every truck broadcasts STATUS; each follower uses its predecessor's (Rule 7) |
| 2 | `successor_id` was used by the linked list but never sent; no message told neighbours to relink | Added `successor_id` to join data and JOIN_ACCEPT; new event NEIGHBOUR_UPDATE |
| 3 | Wrong byte counts (JOIN_REQUEST, EMERGENCY_BRAKE, largest payload) | JOIN_REQUEST drops `truck_id` (already in `sender_id`); EMERGENCY_BRAKE payload empty; largest payload is STATUS, 18 bytes |
| 4 | LEAVE_REQUEST / LEAVE_ACK copied the JOIN payloads | Both payloads empty; `sender_id` identifies the truck |

Work items are tracked as [GitHub Issues](../../issues).
