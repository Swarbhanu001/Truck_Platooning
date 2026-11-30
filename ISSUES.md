# Issues to create on GitHub

Copy each block into a new Issue. Then delete this file from the repo.
Labels to create first: `DPS`, `ESE`, `done`, `next-iteration`, `planned`, `review`.

---

## 1. DPS Task 1 — Communication: data, events, protocol, state machine
Labels: `DPS`, `done` → close after creating

Identify the data, signals and events needed between trucks, specify a protocol, model it with a state machine.

**Acceptance criteria**
- [x] Data and signals listed with type and size
- [x] Events listed with direction and acknowledgement
- [x] Fixed 32-byte message frame specified
- [x] Communication state machine (`models/communication_state_machine.mmd`)

Artifact: `docs/milestone1_spec.md`, Task 1

---

## 2. DPS Task 2 — Control behaviour and robustness
Labels: `DPS`, `done` → close after creating

Specify how distance to the preceding truck is kept and what happens on communication failure.

**Acceptance criteria**
- [x] Spacing policy and control law specified
- [x] Operating modes defined
- [x] Robustness argument for link loss
- [x] Control state machine (`models/control_state_machine.mmd`)
- [x] Activity diagram of one control cycle (`models/control_cycle_activity.mmd`)

Artifact: `docs/milestone1_spec.md`, Task 2

---

## 3. DPS Task 3.1 — Sequential functional implementation
Labels: `DPS`, `next-iteration`

Implement the control cycle and message exchange as a plain sequential C program.

**Acceptance criteria**
- [ ] One leader and at least 3 followers simulated
- [ ] Control law from Task 2 implemented
- [ ] Link loss can be simulated and DEGRADED mode is entered
- [ ] Runs and prints gap per truck over time

---

## 4. DPS Task 3.2 — Pthreads / OpenMP implementation
Labels: `DPS`, `planned`
Depends on: #3

**Acceptance criteria**
- [ ] One thread per truck (Pthreads)
- [ ] Shared data protected (mutex / condition variable)
- [ ] OpenMP used for a data-parallel part
- [ ] Runtime compared with the sequential version

---

## 5. ESE Task 1 — Requirements, use cases, context and sequence diagrams
Labels: `ESE`, `next-iteration`

**Acceptance criteria**
- [ ] At least 10 requirements
- [ ] Use case diagram
- [ ] 3 use cases refined with activity diagrams
- [ ] Block diagram with at least 10 blocks
- [ ] Sequence diagrams for main interactions

---

## 6. ESE Task 2 — Parametric, allocation, internal block diagrams, state machines, HW mapping
Labels: `ESE`, `planned`
Depends on: #5

**Acceptance criteria**
- [ ] At least 5 parametric constraints
- [ ] Allocation diagram
- [ ] Internal block diagrams (+5 blocks)
- [ ] State machines for at least 3 components
- [ ] One block mapped to prototype hardware (Arduino / Raspberry Pi / Tinkercad)

---

## 7. ESE Task 3 — Scheduling
Labels: `ESE`, `planned`
Depends on: #6

**Acceptance criteria**
- [ ] Tasks and WCET defined
- [ ] Scheduling constraints from requirements
- [ ] Schedulability shown (EDF and/or RMS)

---

## 8. ESE Task 4 — Inspection and testing
Labels: `ESE`, `planned`

**Acceptance criteria**
- [ ] Each member inspects one document of another member
- [ ] 5 unit tests traced to requirements
- [ ] 5 defect tests
- [ ] 3 component / interface tests
- [ ] One block developed test-driven

---

## 9. ESE Task 5 — Fault tree analysis
Labels: `ESE`, `planned`

**Acceptance criteria**
- [ ] At least 2 hazards, each with at least 3 events
- [ ] Probabilities added
- [ ] Mitigation on design and implementation level

---

# Review findings (1 December) — create, then close with a link to the fix commit
Label: `DPS`, `review`

## 10. Protocol: STATUS must reach the predecessor (Rule 7)
STATUS was sent only to the leader, so a follower never received its predecessor's acceleration (needed for the feedforward term) and Rule 3 could never be checked.
**Fix:** every truck broadcasts STATUS; a follower uses its predecessor's. Alternative considered: leader relays all data — rejected, adds delay to the feedforward term and makes the leader a single point of failure.

## 11. Protocol: successor_id never sent, no relink message
The linked list needs successor_id, but it was missing from the join data and JOIN_ACCEPT, and no event told neighbours to update their links on join/leave.
**Fix:** successor_id added to join data and JOIN_ACCEPT (now 7 bytes, which matches the table). New event NEIGHBOUR_UPDATE (leader → affected truck, acknowledged, 4 bytes).

## 12. Protocol: wrong byte counts
JOIN_REQUEST listed truck_id + vehicle_length + max_decel as 8 bytes (actually 10); EMERGENCY_BRAKE listed a boolean as 19 bytes; largest payload stated as 19.
**Fix:** JOIN_REQUEST drops truck_id (already in sender_id), stays 8 bytes; EMERGENCY_BRAKE payload empty (0); largest payload is STATUS, 18 bytes.

## 13. Protocol: LEAVE payloads copied from JOIN
LEAVE_REQUEST and LEAVE_ACK carried join data that leaving does not need.
**Fix:** both payloads empty; sender_id identifies the truck.
