# Policy Primitives
Policy primitives are the fundamental building blocks used to define all reservation governance in the system. While the system exposes high-level [policy types](#policy-types), each of these types is ultimately composed from a shared set of primitives. These primitives provide consistent vocabulary for expressing rules, ensure predictable, deterministic behaviour across products, and make the policy layer extensible as new reservation models are introduced.

Understanding these primitives is essential for understanding how policies work, how overrides behave, and how ProductDates are generated.

All policies are composed from these seven primitives:
- [Temporal Window Primitive](#temporal-window-primitive) — define when an action is allowed
- [Temporal Anchor Primitive](#temporal-anchor-primitive) — define what point in time rules are relative to
- [Temporal Duration Primitive](#temporal-duration-primitive) — define how long something must or may last
- [Interval Primitive](#interval-primitive) — define groups of dates that behave as a unit
- [Eligibility Primitive](#eligibility-primitive) — define who or what qualifies
- [Financial Primitive](#financial-primitive) — define what fees apply and when
- [Action Primitive](#action-primitive) — define which operations are permitted

Each primitive is small and self‑contained, but together they can express the full complexity of reservation governance.

## Temporal Anchor Primitive

The date or time that temporal calculations are relative to.

Examples:
- Arrival Date (00:00 local time)
- Departure Date (00:00 local time)
- Reservation Date
- Fixed calendar datetimes (e.g., “Jan 17 at 08:00”)

Anchor rules should resolve to a single ISO 8601 timestamp (when combined with the appropriate timezone). They ensure that booking windows, change windows, and fee calculations behave consistently—even across daylight savings transitions.

Property|Type|Description  
-- | -- |  --
anchorRef| AnchorRef | The reference point used for time calculations. Determines how windows and durations are interpreted | 
anchorOffset | string | Time-of-day offset applied to the anchor. Defaults to 00:00 if omitted|
fixedDate | string | Calendar date to be used as anchor if `anchorRef` = "fixedDate"|

### AnchorRef
Property|Type|Description  
-- | -- | --
type|"direct" or "derived|Anchor is either a direct value taken from the booking request or derived from one of those values| 
ref| TemporalAnchorEnum |If `type` = direct, the reference to the direct value taken from the booking request|
derivedFrom| DerivedAnchorRef| If `type` = 'derived, the anchor is derived from another value,  reference and calculation method are provided|

```js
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
   "anchorRef": {
     "type": "direct",
     "ref": "arrivalDate"
   }
   "anchorOffset": {
      "hours": 7
   }
}
```
Some `anchorRef` values may need to be derived from calculated temporal windows - there may be a need to provide methods for determining an anchor that is calculated in reference to another anchor. 

For example, some frontcountry camping offerings enforce a **Restricted Booking Window** where a rolling window is used to make inventory progressively available. The Restricted Booking Window is a duration (often 1 day) calculated in reference to the first day the reservation became available. Bookings made within the Restricted Booking Window cannot be changed or cancelled. 

### DerivedAnchorRef

Property|Type|Description  
-- | -- | --
windowRef| string |Reference of the temporal window to use in the anchor derivation calculation| 
method|DerivedAnchorRefMethod  | Method to be used to calculate an anchor from a temporal window|

```js
"DerivedAnchorRefMethod": [
  "start",                     // Window open (first day of window)
  "end"                        // Window close (last day of window)
]
```

Example:
```json
"restrictedBookingWindowStart": {
   "anchorRef": {
     "type": "derived",
     "derivedFrom": {
       "windowRef": "reservationWindow",
       "method": "start"
     }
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
  "label": Discoverability Window",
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

## Eligibility Primitive

Whether a user, booking, or inventory item qualifies for an action.

Examples:
- Age requirements for the named occupant
- Party size limits
- Vehicle limits
- Discount eligibility (senior, youth, program‑based)

Eligibility rules are intentionally flexible. They ensure that actions are only allowed when the user or booking meets specific criteria.

```js
Eligibility {
  criteria: EligibilityCriterion[];   // required — list of rules evaluated as AND by default
  any?: boolean;                      // optional — if true, criteria are OR instead of AND
}

EligibilityCriterion {
  field: string;                      // required — attribute being evaluated (e.g., "partySize", "user.age")
  operator: EligibilityOperator;      // required — comparison operator
  value: any;                         // required — comparison value (number, string, boolean, enum)
}

EligibilityOperator:
  "eq" | "neq" | "lt" | "lte" | "gt" | "gte" |
  "in" | "notIn" | "exists" | "notExists"
```

Example: Min named occupant age is 16 AND max party size is 4 people.
```json
"eligibility": {
  "criteria": [
    { "field": "namedOccupant.age", "operator": "gte", "value": 16 },
    { "field": "partySize", "operator": "lte", "value": 4 }
  ],
  "any": false
}
```

## Financial Primitive

What fees apply and under what conditions.

Examples:
- Nightly camping fees
- Reservation fees
- Change/cancellation fees
- Penalties for late changes
- Discounts and fee modifiers

Financial rules determine the monetary impact of user actions and must be deterministic and versioned for auditability.

```js
FinancialRule {
  type: FinancialRuleType;            // required — fee, discount, penalty, modifier
  amount: Money;                      // required — fixed amount or percentage
  appliesTo: FinancialTarget;         // required — what the rule applies to
  conditions?: Eligibility;           // optional — eligibility conditions for this rule
  intervals?: Interval[];             // optional — date blocks where rule applies
}

FinancialRuleType:
  "fee" | "discount" | "penalty" | "modifier"

Money {
  currency: string;                   // e.g., "CAD"
  value: number;                      // numeric amount
  isPercentage?: boolean;             // optional — if true, value is treated as %
}

FinancialTarget:
  "reservation" | "nightly" | "perPerson" | "perVehicle" | "perAsset"
```

Example: Backcountry registrations are $10/adult, $5/youth.

```json
"backcountryRegistrationAdultFee" : {
  "type": "fee",
  "amount": {
    "currency": "CAD",
    "value": 10,
  },
  "appliesTo": "perAdult",
  "conditions": {
    "numberOfAdults": [
      {
        "field": "party.adultCount",
        "operator": "gt",
        "value": 0
      } 
    ]
  },
}

"backcountryRegistrationYouthFee" : {
  "type": "fee",
  "amount": {
    "currency": "CAD",
    "value": 5,
  },
  "appliesTo": "perYouth",
  "conditions": {
    "numberOfYouths": [
      {
        "field": "party.perYouth",
        "operator": "gt",
        "value": 0
      } 
    ]
  },
}
```

## Action Primitive

Which actions are allowed, restricted, or prohibited.

- Whether bookings are allowed.
- Whether changes or cancellations are allowed.
- Whether multi‑unit bookings are allowed.

Action rules define the operational boundaries of each policy type.

## How Primitives Compose into Policy Schemas

Policy primitives are the foundational building blocks of the reservation governance model. Each primitive represents a small, focused concept—such as a time window, a duration constraint, or an eligibility requirement. Policy types (Booking, Change, Party, Fee) are not independent inventions; they are compositions of these primitives arranged to express the rules relevant to each domain.