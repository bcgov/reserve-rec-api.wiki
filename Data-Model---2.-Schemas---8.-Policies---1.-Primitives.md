# Policy Primitives
Policy primitives are the fundamental building blocks used to define all reservation governance in the system. While the system exposes high-level [policy types](#policy-types), each of these types is ultimately composed from a shared set of primitives. These primitives provide consistent vocabulary for expressing rules, ensure predictable, deterministic behaviour across products, and make the policy layer extensible as new reservation models are introduced.

Understanding these primitives is essential for understanding how policies work, how overrides behave, and how ProductDates are generated.

All policies are composed from these primitives:
- [Temporal Window Primitive](#temporal-window-primitive) — define when an action is allowed
- [Temporal Anchor Primitive](#temporal-anchor-primitive) — define what point in time rules are relative to
- [Temporal Duration Primitive](#temporal-duration-primitive) — define how long something must or may last
- [Interval Primitive](#interval-primitive) — define groups of dates that behave as a unit
- [Arithmetic Primitive](#arithmetic-primitive) — A linear arithmetic expression that determines numerical results, evaluated left-to-right
- [Comparison Primitive)(#comparison-primitive) - Compares two arithmetic primitives using a comparison operator
- [Eligibility Primitive](#eligibility-primitive) — Uses comparison primitives to chain boolean results and drive if/then logic
- [Reference Primitive](#reference-primitive) - a named, pre-computed or derived value that is evaluated once and stored in booking context so other primitives can reference it 

Each primitive is small and self‑contained, but together they can express the full complexity of reservation governance.

## Temporal Anchor Primitive

The date or timestamp that temporal calculations can use as reference points.

Examples:
- Arrival Date
- Departure Date
- Reservation Date
- Fixed calendar datetimes (e.g., “Jan 17 at 08:00”)

Anchors should resolve to either a calendar date (YYYY-MM-DD) or a single ISO 8601 timestamp (when supplied a time-of-day offset and  combined with the appropriate timezone). They ensure that booking windows, change windows, and fee calculations behave consistently—even across daylight savings transitions.

### Evaluation procedure
1. Resolve the initial calendar date

The anchor begins by looking at the `anchorRef` property. This must reference a temporal anchor from the `refStore`. The `anchorRef` resolves to a calendar date known as the `initialDate`. If the reference is a timestamp, the calendar date is chopped from the timestamp:

> `2026-01-27T14:58:03-08:00` becomes 2026-01-27

If `anchorRef` cannot be resolved because the value in `refStore` does not exist, the resolution is skipped (see [reference primitive dependency loops](#reference-primitive).

If there are no other fields in the anchor, the anchor is resolved as a calendar date (`initialDate`) and stored.

2. Apply initial time of day offset

If the anchor contains an `initTimeOfDay` field, apply the time of day offset to the `initialDate`, resulting in an `initialDateTime`.

If there are no other fields in the anchor, the anchor is resolved as an ISO 8601 timestamp (`initialDateTime`) and stored.

3. Apply the duration in the temporal direction

If the anchor contains a `duration` and a `direction`, apply the duration to the `initialDate` (or `initialDateTime`, though an initial time of day offset is usually unnecessary when a duration is applied) in the temporal direction of `direction`. The resulting calendar date is the `finalDate`. If the reference is a timestamp, the calendar date is chopped from the timestamp.

If there is no `finalTimeOfDay` field in the anchor, the anchor is resolved as calendar date (`finalDate`) and stored.

4. Apply final time of day offset

If the anchor contains a `finalTimeOfDay` field, apply the time of day offset to the `finalDate`, resulting in a `finalDateTime`.

The anchor (`finalDateTime`) is resolved as an ISO 8601 timestamp and stored.

### Temporal Anchor
Property|Type|Description  
-- | -- |  --
`anchorRef`| ReferencePrimitive | The reference point used for time calculations. Determines how windows and durations are interpreted.| 
`initTimeOfDay` |Time| Time-of-day offset applied to the anchor. Defaults to 00:00 if omitted|
`duration`|TemporalDuration|The duration to apply to the `initialDate` to get `initialDateTime`|
`direction`|String|`"before" | "after"`|
`finalTimeOfDay`|Time| Time-of-day offset applied to the `finalDate` to get a `finalDateTime`|

### Time
```js
TimeOfDay = {
  "hour": number,      // hour of day (0-23)
  "minute?:" number,   // minute of hour (0-59)
  "second?:" number    // second of minute (0-59)
}
```


```js
// Below are some possible ReferencePrimitive points for `ref`. Except for `fixedDate`, 
TemporalAnchorEnum: {
   "arrivalDate",         // The date of visitor arrival
   "departureDate",       // The date of visitor departure
   "reservationDate",     // The date the reservation is made
   "fixedDate",           // An independent calendar date
   "rangeStart",          // Product's `rangeStart` value
   "rangeEnd",            // Product's `rangeEnd` value
   "derived",             // Anchor is derived from another TemporalWindow
   "beginningOfTime",     // Anchor is the start of the Unix epoch, to be used for 'early as possible' cases - 1970-01-01T00:00:00Z
   "endOfTime"            // Anchor is the end of ISO 8601 time representation, to be used for 'late as possible' cases - 9999-12-31T23:59:59Z
}
```

Example: 
```json
"temporalAnchor": {
   "anchorRef": 'arrivalDate',
   "anchorOffset": {
      "hours": 7
   }
}
```
Some `anchorRef` values may need to be derived from calculated temporal windows - there may be a need to provide methods for determining an anchor that is calculated in reference to another anchor. 

For example, some frontcountry camping offerings enforce a **Restricted Booking Window** where a rolling window is used to make inventory progressively available. The Restricted Booking Window is a duration (often 1 day) calculated in reference to the first day the reservation became available. Bookings made within the Restricted Booking Window cannot be changed or cancelled. 

Example:
```json
"restrictedBookingWindowStart": {
   "anchorRef": {
     "type": "derived",
     "derivedFrom": "temporalWindows.reservationWindow.open"
   }
}
```

## Temporal Duration Primitive

The length of time of an event.

Examples:
- Minimum/maximum stay length
- Length of a rolling reservation window (4 months in advance, two days in advance)
- Minimum notice before arrival
- Penalty windows (“changes within 48 hours incur a fee”)

Duration rules allow the system to express constraints that depend on how long something lasts, not just when it occurs.

Schema
```js
TemporalDuration {
  // At least one field must be present.
  years?: number;    // integer ≥ 0
  months?: number;   // integer ≥ 0
  weeks?: number;    // integer ≥ 0
  days?: number;     // integer ≥ 0
  hours?: number;    // integer ≥ 0
  minutes?: number;  // integer ≥ 0
  seconds?: number;  // integer ≥ 0
}
```
- All fields are optional, but at least one must be provided.
- All values must be non‑negative integers.
- Durations are not normalized (e.g., { months: 4 } stays as 4 months).

Example:
```json
"temporalDuration": {
  "months": 4
}
```
## Temporal Window Primitive

When an action is allowed or disallowed. They are typically comprised of a pair of temporal duration primitives and a temporal anchor primitives, one for 'open', the other for 'close'.

Examples:
- When reservations open and close
- When changes/cancellations are permitted
- When peak pricing or discounts apply

Window rules give the system deterministic control over time‑bounded actions. They are always evaluated relative to a temporal anchor (e.g., arrival date at 00:00, a fixed calendar date, or a local wall‑clock time).

```js
TemporalWindow {
  id: String                 // Identifier
  label: String              // Human-readable label
  open: WindowBoundary;      // opening time boundary
  close: WindowBoundary;     // closing time boundary
}

WindowBoundary {
  anchor: TemporalAnchor;         // required — reference point for boundary
  duration?: TemporalDuration;      // optional — how far before/after the anchor
  direction?: "before" | "after"; // required if offset is present
  timeOfDay?: LocalTime;          // optional — overrides anchor.offset for this boundary
}
```

Example: This TemporalWindow describes a time block from 7am on the day four months before the arrival date, to 11:59pm on the arrival date itself.
```json
"temporalWindow": [
  "id": "discoverabilityWindow",
  "label": "Discoverability Window",
  "open": {
    "anchorRef": {
      "ref": "arrivalDate",
      "type": "direct"
    },
    "offset": { "months": 4 },
    "direction": "before",
    "timeOfDay": { "hour": 7, "minute": 0 }
  },
  "close": {
    "anchorRef": {
      "ref": "arrivalDate",
      "type": "direct"
    },
    "timeOfDay": { "hour": 23, "minute": 59 }
  }
}
```
The order of operations is important when calculating temporal windows, so as to make the result deterministic.
1. Calculate the ISO 8601 timestamp of the `anchor` instant, including anchor offsets and timezones, resulting in an `initialInstant`
2. Perform the duration math on `initialInstant`: Apply the `offset` the appropriate `direction`, resulting in an `intermediateInstant`.
3. Apply `timeOfDay` offset to 00:00 on the calendar day of the resulting `intermediateInstant` calculated in 2), respecting timezones, resulting in a `finalInstant`  

This order is crucial to avoid temporal nondeterminism:
- Applying `finalInstant` time-of-day calculation before duration math can cause the result to shift by 1 hour over daylight savings transitions.
- Performing duration math in UTC may not respect daylight savings transitions in certain timezones. 
- All calculations must occur in the same timezone.

## Interval Primitive

Groups of dates that behave as a unit.

Examples:
- Holiday weekend minimum‑stay requirements

Intervals allow the system to express rules like “if you book any date in this block, you must book all days in the block.”

Note that similar rules like "minimum 3 nights stay" can be stored as `minStay` in a booking policy, and do not necessarily enforce the same intent. A `minStay` of 3 on long weekend nights does not force visitors to book specific days, only that their stay must be at least 3 days long. 

Schema:
```js
Interval {
  label: string                // Label of the interval (identifying what it applies to)
  description: string          // Description of the interval (describing what it applies to)
  dates: LocalDate[];          // required — list of ISO dates (YYYY-MM-DD)
}
```
Example: Special event pricing applies only if the entire stay covers July 1–3.
```json
"interval": {
  "dates": [
    "2025-07-01",
    "2025-07-02",
    "2025-07-03"
  ],
  "requireAllDates": true,
  "blockActions": false
}
```

## Arithmetic Primitive

A linear sequence of numerical operands and operators evaluated left-to-right. They are structured as array with an odd number of indices. Each odd numbered index is an [operand](#operands) and each even-numbered index is an [operator](#operators). Starting from the first operand, each pair of following `[operator, operand]` is applied in order until the array has been traversed, resulting in a final number. 

### Operand

An operand may be a constant numerical value, or a value taken from `evaluationContext` that resolves to a number.

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`type`|String|"constant | field"|
|`value`|Any|A constant numerical value, or the name of the field to resolve|

### Arithmetic Operator
```js
ArithmeticOperators = [
  add,                     // add
  sub,                     // subtract
  mul,                     // multiply
  div,                     // divide
]
```

```js
number = [ operand, operator, operand, operator, operand, ...]
```

## Comparison Primitive

A comparator that compares two arithmetic primitives. It is comprised of a left-hand-side operand, a comparison operator, and a right-hand-side operand. Evalutates to a boolean.

### Comparison
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`lhs`|ArithmeticPrimitive|An arithmetic primitive|
|`op`|ComparisonOperator|A comparison operator|
|`rhs`|ArithmeticPrimitive|An arithmetic primitive|

### Comparison Operator
```js
comparisonOperators = [
 "eq",             // equal
 "neq",            // not equal
 "lt",             // less than
 "lte",            // less than or equal
 "gt",             // greater than
 "gte",            // greater than or equal
]
```

## Eligibility Primitive

A simple conditional structure comprised of comparison primitives. It contains an `if` statement and a `then` statement. Evaluates to a boolean. 

Eligibility primitives support the following logical evaluation:

> if X is TRUE, then Y MUST also be TRUE, else the evaluation fails and the expression is FALSE.
> if X is FALSE, then the expression is never evaluated.

### Eligibility
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`id`|String|Expression identifier|
|`label`|String|Human readable label of the expression|
|`failMsg`|String|A helpful message to display in the event the expression fails|
|`if`|[ComparisonPrimitive]|An array of comparison primitives|
|`then`|[ComparisonPrimitive]|An array of comparison primitives|

### If Statement

A logical statement comprised of an array of comparison primitives and chained by a logical AND. Every comparison primitive must evaluate to TRUE for the if statement to pass and the `then` statement to be evaluated. An empty array automatically evaluates to TRUE.

### Then Statement

A logical statement comprised of an array of comparison primitives and chained by a logical AND. Every comparison primitive must evaluate to TRUE for the then statement to pass and for the eligibility primitive to resolve to TRUE.

## Reference Primitive

A reference primitive is a lightweight lookup that retrieves the value of a previously defined fact from the evaluation context so other primitives can use it without recomputing anything.

### Reference
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`id`|String|Reference identifier|
|`label`|String|Human readable label of the reference|
|`type`|String|Reference data type|
|`value`|Any|The value of the reference|

During booking evaluation, reference primitives are recorded in a lookup store called `refStore`. This way, they can be made available for other primitives, even across policies, so the whole booking maintains the same context.

The `refStore` is populated in the order that references are made available. Some are directly available at the beginning of a booking evaluation stage, others are derived/evaluated and available at the end of that stage. Each stage should have access to the references resolved in the preceding stages. The approximate ordering of stages follows:

1. User refs: information related to the user making the booking 
2. Inventory: information related to the inventory the user has selected for the booking
3. Anchors: temporal anchors that are inherently defined by the inventory selected (`arrivalDate`, `departureDate`, etc)
4. Windows: temporal windows that are derived from the previously calculated anchors.
5. Dependency Loop: Some temporal anchors & windows are derived from others. This stage loops through unresolved windows and anchors and resolves dependent ones. The looping stops when all dependencies have been resolved, or nothing new is evaluated during the loop.
6. PartyCategories: Counts of people and equipment classes defined by the party policy and provided by the user when they declare their party breakdown
7. PartyGroups: Aggregates of party counts defined by the party policy
8. Fees: Fee schedule defined in the fee policy

### RefStore
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`user`|[ReferencePrimitive]|Reference primitives related to the user making the booking|
|`inventory`|[ReferencePrimitive]|Reference primitives related to the booking inventory|
|`anchors`|[ReferencePrimitive]|Reference primitives that are temporal anchors (ISO 8601 timestamps)|
|`windows`|[ReferencePrimitive]|Reference primitives that are temporal windows (contain open and close ISO 8601 timestamps)|
|`partyCategories`|[ReferencePrimitive]|Reference primitives that are first-order party breakdown classes (people AND equipment)|
|`partyGroups`|[ReferencePrimitive]|Reference primitives that are second-order party aggregations (groups of `partyCategories`)|
|`fees`|[ReferencePrimitive]|Reference primitives that are fees|

# How Primitives Compose into Policy Schemas

Policy primitives are the foundational building blocks of the reservation governance model. Each primitive represents a small, focused concept—such as a time window, a duration constraint, or an eligibility requirement. Policy types (Booking, Change, Party, Fee) are not independent inventions; they are compositions of these primitives arranged to express the rules relevant to each domain.