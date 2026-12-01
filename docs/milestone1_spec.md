# Truck Platooning — Milestone 1 DPS

Tasks 1 and 2, first version. Distributed and Parallel Systems, semester project, FH Dortmund.

Word version: [Milestone1_Task1_Task2.docx](Milestone1_Task1_Task2.docx)

---

## Task 1 — Data, signals, events and protocol

### 1.1 Data and signals required for the communication

**Sent once, when a truck joins**

| Name | Type | Bytes | Meaning |
|---|---|---|---|
| truck_id | uint16 | 2 | Identifier of the truck |
| platoon_id | uint16 | 2 | Identifier of the platoon |
| predecessor_id | uint16 | 2 | The truck directly in front; 0 if this truck is the leader |
| successor_id | uint16 | 2 | The truck directly behind; 0 if this truck is last |
| role | bool | 1 | LEADER / FOLLOWER |
| vehicle_length | float | 4 | Needed to compute the gap |
| max_decel | float | 4 | Braking capability |

**Sent continuously**

| Name | Type | Bytes | Unit | Rate |
|---|---|---|---|---|
| speed | float | 4 | m/s | 20 Hz |
| acceleration | float | 4 | m/s² | 20 Hz |
| position_gps | 2 x float | 8 | degrees | 20 Hz |
| brake_active | bool | 1 | — | 20 Hz |
| sensor_ok | bool | 1 | — | 20 Hz |

**Measured locally, not communicated**

| Name | Source | Meaning |
|---|---|---|
| gap_measured | Radar / Lidar | Distance to the truck in front |

### 1.2 Events

| Event | Direction | Acknowledged |
|---|---|---|
| JOIN_REQUEST | follower → leader | yes |
| JOIN_ACCEPT | leader → follower | — |
| JOIN_REJECT | leader → follower | — |
| LEAVE_REQUEST | follower → leader | yes |
| LEAVE_ACK | leader → follower | — |
| GAP_OPEN_REQUEST | follower N → leader | yes |
| GAP_OPEN_COMMAND | leader → follower N | yes |
| GAP_CLOSE_COMMAND | leader → follower N | yes |
| NEIGHBOUR_UPDATE | leader → affected truck | yes |
| EMERGENCY_BRAKE | any → all (broadcast) | no |
| STATUS | every truck → all (broadcast) | no |

### 1.3 Protocol

**Message frame**

Every message has the same fixed size of 32 bytes: a 13 byte header and a 19 byte payload. Messages with less content than 19 bytes are padded. This removes the need for a length field, lets the receiver read every field at a fixed offset, and makes the transmission time of every message identical.

```
+-----------+------------+--------+---------+-----------+----------+----------+
| sender_id | platoon_id |  type  | seq_num | timestamp | payload  | checksum |
|  2 byte   |   2 byte   | 1 byte | 2 byte  |  4 byte   | 19 byte  |  2 byte  |
+-----------+------------+--------+---------+-----------+----------+----------+
<------------------ header, 13 byte ------------------><-- 19 --><--- 2 ---->
<------------------------------ total 32 byte ------------------------------->
```

**Header fields**

| Field | Type | Purpose |
|---|---|---|
| sender_id | uint16 | Which truck sent the message |
| platoon_id | uint16 | Which platoon the message belongs to |
| type | uint8 | STATUS, JOIN_REQUEST, EMERGENCY_BRAKE, ... |
| seq_num | uint16 | Detects lost messages and discards duplicates |
| timestamp | uint32 | Time the message was created, in ms |
| checksum | uint16 | Detects corrupted messages |

**Payload by message type**

| Type | Content | Used bytes |
|---|---|---|
| STATUS | speed, acceleration, position_gps, brake_active, sensor_ok | 18 |
| JOIN_REQUEST | vehicle_length, max_decel | 8 |
| JOIN_ACCEPT | platoon_id, predecessor_id, successor_id, role | 7 |
| GAP_OPEN_REQUEST | truck_id of the requesting truck | 2 |
| EMERGENCY_BRAKE | empty, the type alone carries the meaning | 0 |
| LEAVE_REQUEST | empty, sender_id identifies the leaving truck | 0 |
| LEAVE_ACK | empty, confirmation only | 0 |
| GAP_OPEN_COMMAND | truck_id of the requesting truck | 2 |
| GAP_CLOSE_COMMAND | truck_id of the requesting truck | 2 |
| NEIGHBOUR_UPDATE | predecessor_id, successor_id | 4 |

The largest payload is STATUS with 18 bytes, so a 19 byte payload fits every message. At 32 bytes and 20 messages per second, one truck sends about 640 bytes per second.

**Rules**

1. Status messages carrying the continuous data are broadcast every 50 ms and are not acknowledged.
2. Because the status message arrives on a fixed schedule, its absence is itself the signal that the link is gone.
3. If no message from the predecessor arrives within 300 ms, that is six missed status messages, and the link is declared lost.
4. Acknowledged events are retransmitted up to three times, then treated as failed.
5. EMERGENCY_BRAKE has the highest priority, is broadcast, and is acted on without waiting for an acknowledgement.
6. seq_num detects lost messages and discards duplicates. Data older than 200 ms is discarded.
7. Every truck broadcasts its STATUS every 50 ms. A follower uses the STATUS of its predecessor for the control law. The leader uses all of them to keep its copy of the platoon list.
8. A gap for crossing traffic is requested by the follower that detects it, not by the leader. The leader grants the request and commands the truck to create the gap.

### 1.4 State machine — communication

One instance runs in every truck. This machine describes platoon membership only. How the truck drives while a message is missing is described by the control state machine in Section 2.4.

Source: [`models/communication_state_machine.mmd`](../models/communication_state_machine.mmd)

```mermaid
stateDiagram-v2
    [*] --> STANDALONE

    STANDALONE --> JOINING : driver requests platooning / send JOIN_REQUEST

    JOINING --> IN_PLATOON : JOIN_ACCEPT received / store platoon_id, predecessor_id, successor_id, role
    JOINING --> STANDALONE : JOIN_REJECT or 3x timeout / notify driver

    IN_PLATOON --> STANDALONE : silence > 5s / forced decouple, notify driver
    IN_PLATOON --> LEAVING : driver requests exit / send LEAVE_REQUEST

    LEAVING --> STANDALONE : LEAVE_ACK received / relink neighbours, open gap, release control

    state IN_PLATOON {
        LEADER
        FOLLOWER
    }
```

**Transitions**

| From | Event / Guard | To | Action |
|---|---|---|---|
| STANDALONE | driver requests platooning | JOINING | send JOIN_REQUEST |
| JOINING | JOIN_ACCEPT received | IN_PLATOON | store platoon_id, predecessor_id, successor_id, role |
| JOINING | JOIN_REJECT or 3 timeouts | STANDALONE | notify driver |
| IN_PLATOON | silence > 5 s | STANDALONE | forced decouple, notify driver |
| IN_PLATOON | driver requests exit | LEAVING | send LEAVE_REQUEST |
| LEAVING | LEAVE_ACK received | STANDALONE | relink neighbours, open gap, release control |

### 1.5 Structure of the platoon

The platoon is modelled as a doubly linked list. The leader is the head. Every truck stores predecessor_id and successor_id, so no truck holds a position number that would have to be renumbered when another truck joins or leaves. A position can still be derived when needed by walking the list from the head.

```
   leader               follower             follower
  +--------+   next    +--------+   next    +--------+
  |   A    | --------> |   B    | --------> |   C    |
  |        | <-------- |        | <-------- |        |
  +--------+   prev    +--------+   prev    +--------+
  pred = 0             pred = A             pred = B
  succ = B             succ = C             succ = 0
```

**Joining** — A truck joins at the end of the list. The leader answers JOIN_REQUEST with a JOIN_ACCEPT containing predecessor_id and successor_id, and sends a NEIGHBOUR_UPDATE to the current last truck to tell it its new successor. Only two trucks change their stored data.

**Leaving** — Leaving is a linked list delete. When the leader receives LEAVE_REQUEST from truck B, it sends a NEIGHBOUR_UPDATE to the predecessor A (successor_id = C) and to the successor C (predecessor_id = A), then answers B with LEAVE_ACK. The remaining trucks are unaffected.

```
before:   A --> B --> C
after:    A --------> C
```

**Repairing a broken chain** — If a truck disappears without leaving properly, its successor stops receiving messages and decouples after 5 s, which leaves a gap in the list. That truck then sends a JOIN_REQUEST to the leader and is given a new predecessor_id. The leader keeps a copy of the whole list, so it can approve joins, approve gap requests, and repair the chain.

---

## Task 2 — Control behaviour

### 2.1 How the distance to the preceding truck is guaranteed

```
d_desired = d_min + h * v_own
```

- d_min = 5 m, the standstill gap
- h = time headway, depends on the mode (Section 2.2)
- v_own = own speed

**Control law**

```
e     = gap_measured - d_desired          (from the own radar)
a_fb  = Kp*e + Ki*INTEGRAL(e) + Kd*de/dt  (PID feedback)
a_ff  = accel_predecessor                 (feedforward, received)

link OK:     a_cmd = a_fb + a_ff
link lost:   a_cmd = a_fb

a_cmd = clamp(a_cmd, a_min, a_max)        (physical limits)
```

- The PID term uses the radar, so the gap is held even without communication.
- When the link is lost the feedforward term is simply not available, and the headway h is increased to compensate for the later reaction.
- The feedforward term uses the received acceleration of the predecessor, so the follower brakes at the same moment instead of after it.

### 2.2 Operating modes

| Mode | Trigger | h | Behaviour |
|---|---|---|---|
| NORMAL | link OK and sensors OK | 0.5 s | feedforward used, up to 90 km/h |
| DEGRADED | no message for > 300 ms | 1.5 s | feedforward unavailable, up to 70 km/h |
| EMERGENCY | gap < d_critical, or EMERGENCY_BRAKE | — | full braking |
| GAP_OPENING | GAP_OPEN_COMMAND received | 3.0 s | feedforward used, up to 90 km/h |
| DECOUPLED | degraded > 5 s, or leave completed | — | manual driving |

```
d_critical = v_own^2 / (2 * max_decel) + safety_margin
```

### 2.3 Communication failure — is the system robust?

Yes. Three reasons:

1. The gap is measured by the own radar, so no safety function depends on the radio.
2. On link loss the feedforward term is dropped and the headway is increased from 0.5 s to 1.5 s, with the speed capped at 70 km/h. The later reaction is compensated by the larger gap.
3. If the link does not return within 5 s, the truck leaves the platoon and returns to manual driving, so it never stays degraded indefinitely.

If the radar fails as well, this is detected through sensor_ok and leads directly to EMERGENCY_BRAKE and then DECOUPLED.

### 2.4 State machine — control behaviour

Source: [`models/control_state_machine.mmd`](../models/control_state_machine.mmd)

```mermaid
stateDiagram-v2
    [*] --> NORMAL_FOLLOWING

    NORMAL_FOLLOWING --> GAP_OPENING : GAP_OPEN_COMMAND received
    GAP_OPENING --> NORMAL_FOLLOWING : GAP_CLOSE_COMMAND received

    NORMAL_FOLLOWING --> DEGRADED_FOLLOWING : link lost
    DEGRADED_FOLLOWING --> NORMAL_FOLLOWING : link restored
    DEGRADED_FOLLOWING --> DECOUPLED : timer > 5s

    NORMAL_FOLLOWING --> EMERGENCY_BRAKE : gap < d_critical OR EMERGENCY_BRAKE received
    DEGRADED_FOLLOWING --> EMERGENCY_BRAKE : gap < d_critical OR EMERGENCY_BRAKE received
    GAP_OPENING --> EMERGENCY_BRAKE : gap < d_critical OR EMERGENCY_BRAKE received

    EMERGENCY_BRAKE --> DECOUPLED : vehicle stopped / safe, broadcast to trucks behind

    note right of NORMAL_FOLLOWING : h = 0.5 s
    note right of DEGRADED_FOLLOWING : h = 1.5 s
    note right of GAP_OPENING : h = 3.0 s
```

### 2.5 Activity diagram — one control cycle (every 50 ms)

Source: [`models/control_cycle_activity.mmd`](../models/control_cycle_activity.mmd)

```mermaid
flowchart TD
    start((start cycle)) --> sensors[read own sensors<br/>speed, gap_measured]
    sensors --> queue[read message queue<br/>predecessor speed, acceleration, brake]
    queue --> linkcheck{status message<br/>within 300 ms?}
    linkcheck -- no --> degraded[mode = DEGRADED]
    linkcheck -- yes --> normal[mode = NORMAL]
    degraded --> danger{gap < d_critical OR<br/>EMERGENCY_BRAKE received?}
    normal --> danger
    danger -- yes --> emerg[mode = EMERGENCY<br/>broadcast EMERGENCY_BRAKE<br/>a_cmd = a_min]
    danger -- no --> ddes[compute d_desired = d_min + h * v_own]
    ddes --> err[e = gap_measured - d_desired]
    err --> pid[a_fb = PID of e]
    pid --> ff{link OK?}
    ff -- yes --> withff[a_cmd = a_fb + a_ff]
    ff -- no --> noff[a_cmd = a_fb]
    withff --> clamp[clamp a_cmd to physical limits]
    noff --> clamp
    emerg --> clamp
    clamp --> act[apply a_cmd to actuators]
    act --> send[broadcast own STATUS<br/>speed, acceleration, brake, sensor_ok]
    send --> stop((end cycle))
```
---
# Truck Platooning — Milestone 1 ESE

Task 1 , first version. Embedded Systems Engineering, semester project, FH Dortmund.

---

## Task 1 — Model based Design with SysML

### 1.1 Requirements:


| ID | Requirement | Description |
| :--- | :--- | :--- |
| **REQ-01** | **Join a platoon** | A standalone truck shall be able to request to join a platoon; the platoon leader shall accept or reject the request within a bounded time. |
| **REQ-02** | **Leave a platoon** | A truck in a platoon shall be able to request to leave; the system shall relink the remaining trucks (predecessor/successor) and open a gap before it exits. |
| **REQ-03** | **Maintain safe following distance** | Each follower truck shall continuously adjust its acceleration to keep a target distance from its predecessor, based on a time-headway spacing policy. |
| **REQ-04** | **Exchange status data** | Every truck shall broadcast its own speed, acceleration, braking state, and sensor status at a fixed interval (50 ms), so following trucks can use it in their control loop. |
| **REQ-05** | **Detect communication loss** | Each truck shall detect when it has not received its predecessor's status within a defined timeout (300 ms) and switch to a degraded, radar-only following mode. |
| **REQ-06** | **Emergency braking** | Any truck that detects an imminent collision risk (gap below a critical threshold) shall broadcast an emergency brake signal and brake immediately; all trucks receiving it shall brake immediately too. |
| **REQ-07** | **Controlled gap opening/closing** | The leader shall be able to command a follower to open or close its gap (e.g., to let another vehicle merge in), and the follower shall adjust its headway accordingly. |


Non-functional requirements

| ID | Requirement | Description |
| :--- | :--- | :--- |
| **REQ-08** | **Bounded message size** | All inter-truck messages shall fit in a fixed-size 32-byte frame, to keep transmission time and processing predictable. |
| **REQ-09** | **Robustness to permanent link loss** | If communication with the predecessor is lost for longer than a defined threshold (5 s), the affected truck shall safely decouple from the platoon rather than remain in degraded mode indefinitely. |
| **REQ-10** | **Real-time control cycle** | The control loop (read sensors, compute commanded acceleration, apply to actuators) shall execute at a fixed cycle rate (every 50 ms) so the system behaves predictably under load. |

