# Data Dictionary

This describes every table and column exported by the Chip Go! capture tool. There are seven tables. Each is exported as one CSV file.

## Conventions

- **Timestamps** are ISO 8601 in UTC, for example `2026-12-03T21:29:26.000Z`.
- **Durations** are whole seconds, rounded to the nearest second. Columns ending in `_sec` are durations.
- **Empty values** are exported as `n/a`. This is a label, not a value. Numeric columns can therefore contain the text `n/a`, so filter those rows or wrap formulas in IFERROR.
- **Booleans** are `true` or `false`.
- **File names** are `chip_<device code>_<table>_<date>.csv`.
- **Download files** are comma-separated. The **Copy table** button copies tab-separated text so it splits into cells when pasted into a sheet.
- **Captured** columns are entered or tapped by the user. **Derived** columns are calculated by the tool from timestamps.
- **Id formats:** requests `R-<device code>-<number>`, visits `V-<device code>-<number>`, shifts `S-<device code>-<number>`. The device code is four random characters, created once per browser. Clearing the tool's data creates a new code.
- **data_source** values are `real`, `synthetic` and `test`. Keep synthetic and test data out of any analysis of real runs.

## visit

One row per visit. A visit groups a drop-off with its later retrieval.

| Column | Type | Captured or derived | Meaning |
|---|---|---|---|
| visit_id | text | Captured | Visit id. A retrieval reuses the visit id of the request before it. |
| vehicle_id | text | Captured | Vehicle id, optional |
| venue_type | text | Captured | Place type, for example restaurant, optional |
| pass_type | text | Captured | day, week, month, year or unknown, optional. The pass belongs to a person or account (Chris). |
| dwell_sec | number | Derived | Seconds from the end of the drop-off request to the start of the retrieval request. `n/a` if either is missing. |
| notes | text | Captured | Visit notes, optional |

## request

One row per request.

| Column | Type | Captured or derived | Meaning |
|---|---|---|---|
| request_id | text | Captured | Request id |
| visit_id | text | Captured | Links to visit |
| request_type | text | Captured | `dropoff_park` or `retrieval` |
| requested_at | timestamp | Captured | When the request started (the Start request tap) |
| tz_offset_min | number | Captured | Local offset from UTC, in minutes. East of UTC is positive. |
| ended_at | timestamp | Captured | When Completed or Aborted was pressed |
| final_status | text | Captured | `completed` or `aborted`. `n/a` if the request is still open. |
| recorded_by | text | Captured | Name of the person recording |
| data_source | text | Captured | real, synthetic or test |
| distance_mi | number | Captured | Distance in miles, optional |
| notes | text | Captured | Request notes, optional |
| w_sec | number | Derived | Length of the request: ended_at minus requested_at. For an open request, up to the moment of export. |
| m_sec | number | Derived | Total occupied seconds: the sum of operator_state_event time where state is occupied. Includes attach. |
| issue_sec | number | Derived | The part of m_sec where occupied_reason is issue |
| supervising_sec | number | Derived | The sum of operator_state_event time where state is supervising |
| m_over_w | number | Derived | m_sec divided by w_sec, to three decimals |
| attach_wait_sec | number | Derived | Length of the attach phase |
| interventions | number | Derived | Count of intervention incidents |
| safe_stops | number | Derived | Count of safe stop incidents |
| handoffs | number | Derived | Count of handoff events |
| occ_attach_sec | number | Derived | Occupied seconds that fell inside the attach phase |
| occ_departure_sec | number | Derived | Occupied seconds inside the departure phase |
| occ_transit_sec | number | Derived | Occupied seconds inside the transit phase |
| occ_arrival_sec | number | Derived | Occupied seconds inside the arrival phase |

## phase_event

One row per period spent in a phase. Arrival can appear more than once: the parking search is recorded as its own arrival row.

| Column | Type | Captured or derived | Meaning |
|---|---|---|---|
| request_id | text | Captured | Links to request |
| phase | text | Captured | `attach`, `departure`, `transit` or `arrival` |
| parking_search | boolean | Captured | `true` for the arrival row where the vehicle was looking for a spot |
| start_ts | timestamp | Captured | When the phase started |
| end_ts | timestamp | Captured | When the phase ended. `n/a` if never closed. |

## operator_state_event

One row per period in one operator state. Every request starts as occupied with reason attach.

| Column | Type | Captured or derived | Meaning |
|---|---|---|---|
| request_id | text | Captured | Links to request |
| state | text | Captured | `occupied` (attention fully on the vehicle) or `supervising` (watching only) |
| occupied_reason | text | Captured | `attach`, `planned_phase` or `issue`. `n/a` when state is supervising. |
| operator_load | number | Captured | Vehicles the operator is holding, including this one: 1 or 2 |
| operator_id | text | Captured | Anonymized operator id at that time. Changes after a handoff. |
| start_ts | timestamp | Captured | When this state began |
| end_ts | timestamp | Captured | When this state ended |

## incident_event

One row per intervention or safe stop.

| Column | Type | Captured or derived | Meaning |
|---|---|---|---|
| request_id | text | Captured | Links to request |
| occurred_at | timestamp | Captured | When the button was pressed |
| kind | text | Captured | `intervention` (the operator had to act) or `safe_stop` (the vehicle stopped itself) |
| phase | text | Captured | The phase the request was in at that moment |
| reason_code | text | Captured | `link_loss`, `obstacle`, `parking_blocked` or `other`. `n/a` if the reason was skipped. |
| note | text | Captured | Optional note typed before the tap |

## handoff_event

One row per handoff to another operator. Handoffs are expected only when the vehicle is at rest.

| Column | Type | Captured or derived | Meaning |
|---|---|---|---|
| request_id | text | Captured | Links to request |
| occurred_at | timestamp | Captured | When the handoff was logged |
| from_operator_id | text | Captured | The operator handing off |
| to_operator_id | text | Captured | The operator taking over |
| vehicle_stationary | boolean | Captured | Whether the vehicle was at rest. A `false` value is worth checking. |
| reason | text | Captured | `issue_elsewhere`, `shift_change` or `other` |
| note | text | Captured | Optional note |

## shift

One row per operator shift, for measuring idle paid time and utilization.

| Column | Type | Captured or derived | Meaning |
|---|---|---|---|
| shift_id | text | Captured | Shift id |
| operator_id | text | Captured | Anonymized operator id. It must match the ids used on requests. |
| shift_start | timestamp | Captured | When Start shift was pressed |
| shift_end | timestamp | Captured | When End shift was pressed. `n/a` while the shift is open. |
| data_source | text | Captured | real, synthetic or test |
| paid_sec | number | Derived | Shift length. For an open shift, up to the moment of export. |
| occupied_sec | number | Derived | Occupied seconds for this operator id, within the shift, across all recorded requests |
| supervising_sec | number | Derived | Supervising seconds for this operator id, within the shift, across all recorded requests |
| idle_sec | number | Derived | paid_sec minus occupied_sec |
| utilization | number | Derived | occupied_sec divided by paid_sec, to three decimals |

Utilization is only accurate if every request the operator handled during the shift was recorded in the tool.

## How the tables link

- `visit` to `request`: one visit has one or two requests (drop-off and retrieval), joined on `visit_id`.
- `request` to `phase_event`, `operator_state_event`, `incident_event` and `handoff_event`: joined on `request_id`.
- `shift` to `operator_state_event`: joined on `operator_id`, by overlapping times.
