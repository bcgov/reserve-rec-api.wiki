# Policies

Policies define the rules that govern how reservations behave across the entire system.

They describe:
- when users can make reservations
- how users can modify or cancel existing reservations
- who can participate in the experience they are reserving
- what they will be charged for the experience

Policies are reusable, versioned rulesets that allow BC Parks to manage complex governance without duplicating logic across thousands of products and productDates.

Although each policy type focuses on a different aspect of reservation behaviour, they all share a common structure and lifecycle:
- They are reusable - a single policy can apply to many products.
- They are versioned - once they are referenced to make bookings, they are immutable to that booking
- They are resolved into productDates - all policy logic is denormalized into each productDate for fast, predictable evaluation.
- They support granular behaviour - products can specify alternate policies for specific dates or seasons.

Policies allow the system to express governance rules in a consistent, maintainable way. Without policies, each product would need to embed its own governance rules, leading to duplication, drift, and inconsistent behaviour. By centralizing policy rules into policy objects:
- BC Parks can update rules in one place.
- Products remain lightweight and focused on describing the offering.
- ProductDates can be generated with fully resolved, immutable governance rules, and regenerated easily if necessary.
- Bookings retain the exact rules that applied at the time of purchase. 

Policies are the backbone of the system's governance model.

## Shared Policy Concepts
Every policy has:
- a policy type (booking, change, party, fee)
- a policyId (the logical identifier)
- a policyIdVersion (the version number)
- a displayName and description
- metadata such as creation and update timestamps

This ensures policies are easy to reference, audit, and evolve.

Policies are never edited in place. Instead:
- A new version is created when rules change.
- Products can preconfigured to always use the latest policy version, or lock in a specific version.
- Existing bookings retain the old version.

This protects users from retroactive rule changes and provides a clear audit trail.

All policy types share a common evaluation pattern:
- Policies are evaluated relative to arrivalDate and departureDate.
- Time‑based rules anchor to local park time, not UTC.
- Booking windows, change windows, and fee calculations are deterministic.
- Overrides are applied before denormalization, ensuring ProductDates are immutable.

This makes runtime evaluation simple and predictable.

## Policy Primitives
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
  open: WindowBoundary;      // opening time boundary
  close: WindowBoundary;     // closing time boundary
}

WindowBoundary {
  anchor: TemporalAnchor;         // required — reference point for boundary
  offset?: TemporalDuration;      // optional — how far before/after the anchor
  direction?: "before" | "after"; // required if offset is present
  timeOfDay?: LocalTime;          // optional — overrides anchor.offset for this boundary
}
```

Example: This TemporalWindow describes a time block from 7am on the day four months before the arrival date, to 11:59pm on the arrival date itself.
```json
"temporalWindow": {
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

# Policy Types
The system defines four core policy types:
- [Booking Policy](#booking-policies) — when users can book and how stays are structured
- [Change Policy](#change-policies) — how reservations can be modified or cancelled
- [Party Policy](#party-policies) — who can participate and how groups are structured
- [Fee Policy](#fee-policies) — what users pay and how charges are calculated

Each type has its own schema and composition of primitives, described in the following sections.

## Booking Policies

Booking policies govern how inventory becomes available and how users claim it.

They are composed from:
- Window Primitives — when reservations open and close
- Anchor Primitives — typically the arrival date at 00:00 local time
- Duration Primitives — minimum/maximum stay length
- Interval Primitives — holiday weekends or special‑event blocks
- Action Primitives — whether booking is allowed
- Operational Times — check‑in, check‑out, no‑show timing

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`pk`|String|Partition key for the item. Always begins with `policy::<policyType>::<policyId>`. Groups all versions of the same policy.|
|`sk`|String|Sort key uniquely identifying the item within the partition. For policies it is the `v<policyIdVersion>` or `latest`|
|`schema`|String|Item datatype/schema. Will always be 'policy' for policies.|
|`globalId`|String|UUID used for GSIs and cross‑collection lookups.|
|`policyType`|String|[Type of policy](#policy-types)|
|`policyId`|Number|Identifier uniquely distinguishing this particular policy from other policies of the same type|
|`identifier`|Number|See `policyId`|
|`policyIdVersion`|Number|Version of the policy this specific data item refers to|
|`displayName`|String|Human‑readable name of the item.|
|`description`|String|Optional descriptive text explaining the purpose or operational meaning of the item.|
|`defaultTimezone`|String|IANA string of the default timezone that will be applied if not overridden at the product level|
|`isChangeable`|Boolean|Whether or not changes are allowed to bookings that inherit this policy|
|`isCancellable`|Boolean|Whether or not cancellations are allowed on bookings that inherit this policy|
|`temporalWindows`|TemporalWindowSet|A collection of TemporalWindows used in the policy|
|`minStay`|TemporalDuration|Minimum length of stay|
|`maxStay`|TemporalDuration|Maximum length of stay|

TemporalWindowSet: Contains a list of TemporalWindow items that are used in this policy. Each property is a semantic key for each window. Some windows are mandatory, others are optional. This design is scalable for future window category semantics.
```js
TemporalWindowSet: {
  "visibility": TemporalWindow,                // Visibility window for products using this policy
  "reservation": TemporalWindow,               // Reservation window for products using this policy
  "change": TemporalWindow,                    // Change window for products using this policy
  "cancellation": TemporalWindow,              // Cancellation window for products using this policy
  "checkIn": TemporalWindow,                   // Check-in/check-out window for products using this policy
  "noShow": TemporalWindow,                    // No-show window for products using this policy
  "restrictedBooking": TemporalWindow,         // Restriced booking window for products using this policy
  "customWindow": TemporalWindow               // Example custom window
}
```
### Example: Backcountry Registrations
```json
{
  "pk": "policy::booking::101",
  "sk": "v1",
  "schema": "policy",
  "globalId": "8f3c1c2b-4b8e-4a9f-9f0e-2c4c1f7e9d11",
  "policyType": "booking",
  "policyId": 101,
  "identifier": 101,
  "policyIdVersion": 1,
  "displayName": "Standard Backcountry Registration Policy",
  "description": "Defines booking, visibility, and stay requirements for standard backcountry registration experiences. Backcountry registration permits are available up to two weeks before your planned arrival date. You can register between 7am PT on the first day of this two week period up until 8pm on your arrival date.",
  "defaultTimezone": "America/Vancouver",
  "isChangeable": false,
  "isCancellable": false,
  "temporalWindows": {
    "visibilityWindow": {
      "open": {
        "anchorRef": {
          "ref": "fixedDate",
          "type": "direct",
          "fixedDate": "2026-01-01",
          "anchorOffset": {
            "hour": 7
          }
        }
      },
      "close": {
        "anchorRef": {
          "ref": "fixedDate",
          "type": "direct",
          "fixedDate": "2026-12-31",
          "anchorOffset": {
            "hour": 23,
            "minute": 59
          }
        }
      }
    },
    "reservationWindow": {
      "open": {
        "anchorRef": {
          "ref": "arrivalDate""type": "direct",
        },
        "duration": {
          "weeks": 2
        },
        "direction": "before",
        "timeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": {
          "ref": "arrivalDate",
          "type": "direct",
          "anchorOffset": {
            "hour": 20
          }
        }
      }
    },
    "checkInWindow": {
      "open": {
        "anchorRef": {
          "ref": "arrivalDate",
          "type": "direct",
        }
      },
      "close": {
        "anchorRef": {
          "ref": "departureDate",
          "type": "direct",
          "anchorOffset": {
            "hour": 23,
            "minute": 59
          }
        }
      }
    }
  },
  "minStay": {
    "days": 1
  },
  "maxStay": {
    "days": 14
  }
}
```

### Example: Frontcountry Camping - Rolling Reservation Window
```json
{
  "pk": "policy::booking::102",
  "sk": "v1",
  "schema": "policy",
  "globalId": "8f3c132b-44e2-24a3-fd0e-sdf4fg17e9d11",
  "policyType": "booking",
  "policyId": 102,
  "identifier": 102,
  "policyIdVersion": 1,
  "displayName": "Standard Frontcountry Camping Policy",
  "description": "Defines booking, visibility, and stay requirements for standard frontcountry camping experiences. Froncountry camping experiences are available on a three month rolling window. New reservations become available at 7am PT daily. Most parks lack connectivity, so reservations can only be made up to 8pm 2 days in advance of the visitor's arrival date. A restricted booking window of 1 day applies. Changes and cancellations are allowed within the appropriate windows.",
  "defaultTimezone": "America/Vancouver",
  "isChangeable": true,
  "isCancellable": true,
  "temporalWindows": {
    "visibilityWindow": {
      "open": {
        "anchorRef": {
          "ref": "fixedDate",
          "type": "direct",
          "fixedDate": "2026-01-01",
          "anchorOffset": {
            "hour": 7
          }
        }
      },
      "close": {
        "anchorRef": {
          "ref": "fixedDate",
          "type": "direct",
          "fixedDate": "2026-12-31",
          "anchorOffset": {
            "hour": 23,
            "minute": 59
          }
        }
      }
    },
    "reservationWindow": {
      "open": {
        "anchorRef": {
          "type": "direct",
          "ref": "arrivalDate"
        },
        "duration": {
          "months": 3
        },
        "direction": "before",
        "timeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": {
          "type": "direct",
          "ref": "arrivalDate"
        },
        "duration": {
          "days": 2
        },
        "direction": "before",
        "timeOfDay": {
          "hour": 20
        }
      }
    }
  },
  "checkInWindow": {
    "open": {
      "anchorRef": {
        "type": "direct",
        "ref": "arrivalDate",
        "anchorOffset": {
          "hour": 13
        }
      }
    },
    "close": {
      "anchorRef": {
        "type": "direct",
        "ref": "departureDate",
        "anchorOffset": {
          "hour": 11
        }
      }
    }
  },
  "noShowWindow": {
    "close": {
      "anchorRef": {
        "type": "direct",
        "ref": "arrivalDate",
        "anchorOffset": {
          "hour": 11
        }
      },
      "duration": {
        "days": 1
      },
      "direction": "after",
      "timeOfDay": {
        "hour": 11
      }
    }
  },
  "restrictedBookingWindow": {
    "open": {
      "anchorRef": {
        "type": "derived",
        "derivedFrom": {
          "windowRef": "reservationWindow",
          "method": "start"
        }
      },
      "close": {
        "anchorRef": {
          "type": "derived",
          "derivedFrom": {
            "windowRef": "reservationWindow",
            "method": "start"
          }
        },
        "duration": {
          "hours": 24
        },
        "direction": "after"
      }
    }
  },
  "changeWindow": {
    "open": {
      "anchorRef": {
        "ref": "beginningOfTime",
        "type": "direct"
      },
      "close": {
        "anchorRef": {
          "type": "direct",
          "ref": "arrivalDate"
        },
        "duration": {
          "days": 2
        },
        "direction": "before"
      }
    }
  },
  "cancellationWindow": {
    "open": {
      "anchorRef": {
        "ref": "beginningOfTime",
        "type": "direct"
      }
    },
    "close": {
      "anchorRef": {
        "type": "direct",
        "ref": "arrivalDate"
      },
      "timeOfDay": {
        "hour": 20
      }
    }
  },
  "minStay": {
    "days": 1
  },
  "maxStay": {
    "days": 14
  }
}
```

### Example: Day Use Offerings
```json
{
  "pk": "policy::booking::103",
  "sk": "v1",
  "schema": "policy",
  "globalId": "3a7f9e2d-8c1b-4f6a-9d3e-5b8c2a1f4e7d",
  "policyType": "booking",
  "policyId": 103,
  "identifier": 103,
  "policyIdVersion": 1,
  "displayName": "Standard Day Use Booking Policy",
  "description": "Defines booking, visibility, and stay requirements for standard day use (AM) trail offerings. Day use bookings allow for reservations same-day and up to two days in advance. The maximum stay is 1 day. This booking policy governs bookings for trails that subscribe to the AM/PM time slot model, in particluar those that offer day use (AM) reservations. The AM slot is from 7am to 12pm daily. Cancellations allowed only.",
  "defaultTimezone": "America/Vancouver",
  "isChangeable": false,
  "isCancellable": true,
  "temporalWindows": {
    "visibilityWindow": {
      "open": {
        "anchorRef": {
          "ref": "fixedDate",
          "type": "direct",
          "fixedDate": "2026-01-01",
          "anchorOffset": {
            "hour": 7
          }
        }
      },
      "close": {
        "anchorRef": {
          "ref": "fixedDate",
          "type": "direct",
          "fixedDate": "2026-12-31",
          "anchorOffset": {
            "hour": 23,
            "minute": 59
          }
        }
      }
    },
    "reservationWindow": {
      "open": {
        "anchorRef": {
          "ref": "arrivalDate",
          "type": "direct"
        },
        "duration": {
          "days": 2
        },
        "direction": "before",
        "timeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": {
          "ref": "arrivalDate",
          "type": "direct",
          "anchorOffset": {
            "hour": 12
          }
        }
      }
    },
    "checkInWindow": {
      "open": {
        "anchorRef": {
          "ref": "arrivalDate",
          "type": "direct",
          "anchorOffset": {
            "hour": 7
          }
        }
      },
      "close": {
        "anchorRef": {
          "ref": "arrivalDate",
          "type": "direct",
          "anchorOffset": {
            "hour": 12
          }
        }
      }
    },
    "cancellationWindow": {
      "open": {
        "anchorRef": {
          "ref": "beginningOfTime",
          "type": "direct"
        }
      },
      "close": {
        "anchorRef": {
          "ref": "arrivalDate",
          "type": "direct",
          "anchorOffset": {
            "hour": 12
          }
        }
      }
    }
  },
  "minStay": {
    "days": 1
  },
  "maxStay": {
    "days": 1
  }
}
```

# Change Policies

Change policies govern how reservations can be modified or cancelled.

They are composed from:
- Window Primitives — when changes/cancellations are allowed
- Anchor Primitives — usually arrival or departure date
- Duration Primitives — notice periods, penalty thresholds
- Interval Primitives — blackout periods
- Eligibility Primitives — which bookings or users qualify
- Financial Primitives — change fees, penalties, forfeitures
- Action Primitives — whether changes/cancellations are allowed

# Party Policies

Party policies govern who can participate in a reservation, and what allowable compositions make up a party.

They are composed from:
- Eligibility Primitives — age, party size, vehicles, group composition

#### Party Policy
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`pk`|String|Partition key for the item. Always begins with `policy::<policyType>::<policyId>`. Groups all versions of the same policy.|
|`sk`|String|Sort key uniquely identifying the item within the partition. For policies it is the `v<policyIdVersion>` or `latest`|
|`schema`|String|Item datatype/schema. Will always be 'policy' for policies.|
|`globalId`|String|UUID used for GSIs and cross‑collection lookups.|
|`policyType`|String|[Type of policy](#policy-types)|
|`policyId`|Number|Identifier uniquely distinguishing this particular policy from other policies of the same type|
|`identifier`|Number|See `policyId`|
|`policyIdVersion`|Number|Version of the policy this specific data item refers to|
|`displayName`|String|Human‑readable name of the item.|
|`description`|String|Optional descriptive text explaining the purpose or operational meaning of the item.|
|`partyGroups`|[String]|List semantic groups that can be used to gather similar PartyCategory items in `compositionRule` calculations|
|`partyComposition`|[PartyCategory]|A list of categories of countable party units and their limits|
|`compositionRules`|[CompositionRule]|(future state) Combinations of partyCompositions and equipmentCompositions that are [allowed](https://nrs.objectstore.gov.bc.ca/kuwyyf/camping_fees_and_policies_supplement_113d76cb46.pdf)|

#### PartyCategory
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`id`|String|A unique identifier for the category. Must be unique within the party policy|
|`label`|String|Label that will be used in form fields to identify this category field|
|`subLabel`|String|Sub-label that will be used in form fields to identify this category field|
|`description`|String|Public-facing descriptive text explaining the category|
|`groups`|[String]|PartyGroups the category belongs to, if any|
|`min`|Number|Minimum number of units of this type|
|`max`|Number|Maximum number of units of this type|

CompositionRules: In a future state where the system handles frontcountry camping, there is a very specific allowable breakdown of party compositions involving the [number of adults to the number of youths](https://nrs.objectstore.gov.bc.ca/kuwyyf/camping_fees_and_policies_supplement_113d76cb46.pdf) in a single party.

#### CompositionRule
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`label`|String|Label that will be used to identify this rule|
|`failMsg`|String|A helpful error message that can be displayed in the event of a rule failing|
|`if`|[Expression]|Array of 'if' expressions, chained by AND|
|`then`|[Expression]|Array of 'then' expressions, chained by AND|

#### Expression
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`lhs`|Operand|Lefthand side expression|
|`op`|ComparisonOperator|Comparison operator|
|`rhs`|Operand|Righthand side expression|

#### Operand
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`type`|String|Operand type: "constant", "category", or "group"|
|`value`|Any|Operand value|

#### ComparisonOperator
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
A brief example:
```js
CompositionRules = [
    {
      "label": "Max 5 youths if there are 3 adults",                               // A human readable label for the rule
      "failMsg": "You can have a maximum of 5 youths if you have 3 adults",        // A helpful error message that can be displayed in the event of a rule failing  
      "if": [{                                                                     // array of 'if' expressions - chained by AND
        "lhs": { "type": "category", "value": "adult" },                           // lefthand side operand
        "op": "eq",                                                                // operator
        "rhs": { "type": "constant", "value": 3 }                                  // righthand side operand
      }],
      "then": [{                                                                   // array of 'then' expressions - chained by AND
        "lhs": { "type": "category", "value": "youth" },
        "op": "lte",
        "rhs": { "type": "constant", "value": 5 }
      }]
    }
  ]
}
```

### Example: Day use pass (trail) breakdown
This is a fictitious party policy for a trail. It enforces the following rules:
- You can have up to **4 counted people** (adults + seniors + youths), plus **up to 3 children under 5** who don't count towards the counted person limit.
- You must have at least one person considered an **adult** (adults + seniors)

```json
{
  "pk": "policy::party::101",
  "sk": "v1",
  "schema": "policy",
  "globalId": "e123f456-7890-1a2b-3c4d-567890abcdef",
  "policyType": "party",
  "policyId": 101,
  "identifier": 101,
  "policyIdVersion": 1,
  "displayName": "Standard Day Use Trail Party Policy",
  "description": "Defines party limits for trail usage, people only. Children 5 and under are not counted towards party limits.",
  "partyGroups": [
    "people",
    "adults"
  ],
  "partyComposition": [
    {
      "id": "adult",
      "label": "Adult (16+ years)",
      "groups": [
        "adults",
        "people"
      ],
      "min": 0,
      "max": 4
    },
    {
      "id": "senior",
      "label": "Senior (65+ years)",
      "groups": [
        "adults",
        "people"
      ],
      "min": 0,
      "max": 4
    },
    {
      "id": "youth",
      "label": "Youth (6-15 years)",
      "groups": [
        "people"
      ],
      "min": 0,
      "max": 3
    },
    {
      "id": "child",
      "label": "Child (5 years and under)",
      "min": 0,
      "max": 3
    }
  ],
  "compositionRules": [
    {
      "label": "At most 4 people per party",
      "errorMsg": "You may have at most four (4) people in your party. Children 5 and under are not counted towards this limit.",
      "if": [],
      "then": [
        {
          "lhs": {
            "type": "group",
            "value": "people"
          },
          "op": "leq",
          "rhs": {
            "type": "constant",
            "value": 4
          }
        }
      ]
    },
    {
      "label": "At least 1 adult per party",
      "errorMsg": "You must have at least one (1) adult per party.",
      "if": [],
      "then": [
        {
          "lhs": {
            "type": "group",
            "value": "adults"
          },
          "op": "geq",
          "rhs": {
            "type": "constant",
            "value": 1
          }
        }
      ]
    }
  ]
}
```

### Example: Camping party size breakdown for frontcountry campgrounds.
The party size rules that apply to frontcountry are outlined in [this document](https://nrs.objectstore.gov.bc.ca/kuwyyf/camping_fees_and_policies_supplement_113d76cb46.pdf).

```json
{
  "pk": "policy::party::102",
  "sk": "v1",
  "schema": "policy",
  "globalId": "3c4d5e6f-7a8b-9c0d-1e2f-3a4b5c6d7e8f",
  "policyType": "party",
  "policyId": 102,
  "identifier": 102,
  "policyIdVersion": 1,
  "displayName": "Standard Frontcountry Camping Party Policy",
  "description": "Defines party and equipment limits for frontcountry camping reservations. Parties must have at least 1 person over 16 years of age, no more than four people over 16 years of age, and a maximum of 8 total people including youths. Equipment limits include a maximum of 2 vehicles and various camping gear restrictions.",
  "partyGroups": [
    "people",
    "adults",
    "vehicles"
  ],
  "partyComposition": [
    {
      "id": "adult",
      "label": "Adult (16+ years)",
      "groups": [
        "adults",
        "people"
      ],
      "min": 0,
      "max": 4
    },
    {
      "id": "senior",
      "label": "Senior (65+ years)",
      "groups": [
        "adults",
        "people"
      ],
      "min": 0,
      "max": 4
    },
    {
      "id": "youth",
      "label": "Youth (0-15 years)",
      "groups": [
        "people"
      ],
      "min": 0,
      "max": 7
    },
    {
      "id": "standardVehicle",
      "label": "Standard Vehicle",
      "groups": [
        "vehicles"
      ],
      "min": 0,
      "max": 2
    },
    {
      "id": "camperVan",
      "label": "Camper Van",
      "groups": [
        "vehicles"
      ],
      "min": 0,
      "max": 1
    },
    {
      "id": "vehicleWithTrailerSub18ft",
      "label": "Vehicle With Trailer (less than 18ft long)",
      "groups": [
        "vehicles"
      ],
      "min": 0,
      "max": 1
    },
    {
      "id": "vehicleWithTrailerOrRVUpTo32ft",
      "label": "Vehicle With Trailer or RV (18ft to 32ft long)",
      "groups": [
        "vehicles"
      ],
      "min": 0,
      "max": 1
    },
    {
      "id": "vehicleWithTrailerOrRVOver32ft",
      "label": "Vehicle With Trailer or RV (over 32ft long)",
      "groups": [
        "vehicles"
      ],
      "min": 0,
      "max": 1
    },
    {
      "id": "motorcycle",
      "label": "Motorcycle",
      "min": 0,
      "max": 4
    }
  ],
  "compositionRules": [
    {
      "label": "At most 8 people per party",
      "errorMsg": "You may have at most eight (8) people in your party.",
      "if": [],
      "then": [
        {
          "lhs": {
            "type": "group",
            "value": "people"
          },
          "op": "leq",
          "rhs": {
            "type": "constant",
            "value": 8
          }
        }
      ]
    },
    {
      "label": "At least 1 adult per party",
      "errorMsg": "You must have at least one (1) adult per party.",
      "if": [],
      "then": [
        {
          "lhs": {
            "type": "group",
            "value": "adults"
          },
          "op": "geq",
          "rhs": {
            "type": "constant",
            "value": 1
          }
        }
      ]
    },
    {
      "label": "At most 4 adults per party",
      "errorMsg": "You may have a maximum of four (4) adults per party.",
      "if": [],
      "then": [
        {
          "lhs": {
            "type": "group",
            "value": "adults"
          },
          "op": "leq",
          "rhs": {
            "type": "constant",
            "value": 4
          }
        }
      ]
    },
    {
      "label": "At most two vehicles per party",
      "errorMsg": "You may only have a maximum of two vehicles in your party.",
      "if": [],
      "then": [
        {
          "lhs": {
            "type": "group",
            "value": "vehicles"
          },
          "op": "leq",
          "rhs": {
            "type": "constant",
            "value": 2
          }
        }
      ]
    },
    {
      "label": "At most one motorcycle per adult",
      "errorMsg": "You can only have one motorcycle per adult in your party.",
      "if": [
        {
          "lhs": {
            "type": "category",
            "value": "motorcycle"
          },
          "op": "gte",
          "rhs": {
            "type": "constant",
            "value": 1
          }
        }
      ],
      "then": [
        {
          "lhs": {
            "type": "category",
            "value": "motorcycle"
          },
          "op": "lte",
          "rhs": {
            "type": "group",
            "value": "adults"
          }
        }
      ]
    }
  ]
}
``` 
# Fee Policies

Fee policies govern what users pay based on what theyre doing, when theyre doing, what their party breakdown is, etc.

They are composed from:
- Financial Primitives — nightly fees, reservation fees, discounts
- Interval Primitives — peak season pricing, discount periods
- Anchor Primitives — typically arrival date for nightly fees

#### FeePolicy
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`pk`|String|Partition key for the item. Always begins with `policy::<policyType>::<policyId>`. Groups all versions of the same policy.|
|`sk`|String|Sort key uniquely identifying the item within the partition. For policies it is the `v<policyIdVersion>` or `latest`|
|`schema`|String|Item datatype/schema. Will always be 'policy' for policies.|
|`globalId`|String|UUID used for GSIs and cross‑collection lookups.|
|`policyType`|String|[Type of policy](#policy-types)|
|`policyId`|Number|Identifier uniquely distinguishing this particular policy from other policies of the same type|
|`identifier`|Number|See `policyId`|
|`policyIdVersion`|Number|Version of the policy this specific data item refers to|
|`displayName`|String|Human‑readable name of the item.|
|`description`|String|Optional descriptive text explaining the purpose or operational meaning of the item.|
|`feeLedger`|[FeeLedgerEntry]|A list of the types of fees, discounts, and tax rates applicable in this policy|
|`feeCalculationPlan`|[FeeStep]|A serialized array of steps, each of which incrementally changes the running fee calculation|

#### FeeLedgerEntry
A datatype describing a single fee structure. The fee structure can be a flat rate, a unitary amount, or a percentage.
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`id`|String|Identifier that uniquely identifies this entry in the fee ledger|
|`label`|A human-readable name for the entry|
|`type`|String|Entry type: 'flat', 'unit', 'percentage', 'tax'|
|`amount`|Number|The value of the entry|

#### LineItem
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`id`|String|Identifier that uniquely identifies this line item of the fee calculation plan|
|`label`|String|A human-readable name of the line item|
|`nonRefundable`|Boolean|Whether or not this line item is returnable|
|`applicableTaxes`|[String]|A list of applicable tax rates|
|`if`|[Expression]|Array of 'if' expressions, chained by AND|
|`calc`|Calculation|A calculation that calculates the delta of this line item|
|`negate`|Boolean|Whether or not to negate the calculation (multiply by -1), useful for discounts|
|`refundRules`|[RefundRule]|How this line item will be refunded|

#### Calculation
A calculation is a special datatype that is an array with an odd-number of indices. Each odd-numbered index is a [`Operand` (calculation operand)](#operand) and each even-numbered index is an `ArithmeticOperator`. Starting from the first `Operand`, each pair of following `[ArithmeticOperator, Operand]` is applied in index order until the array has been fully traversed.

#### ArithmeticOperator

#### RefundRule
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`id`|String|Identifier that uniquely identifies this refund rule|
|`label|String|Human-readable name for the rule|
|`if`

```js
ArithmeticOperators = [
  add,                     // add
  sub,                     // subtract
  mul,                     // multiply
  div                      // divide
]
```

```js
TermTypes = [
  constant,               // the term is a numerical constant
  inventory,              // the term is the number of inventory units included in the booking
  stepDelta,              // the term is the delta of the stepId provided
  currentTotal,           // the term is the current running total     
  subTotal,               // the term is what the subTotal was after the stepId provided was calculated
  partyCategory,          // the term is the sum of units of the provided party category
  partyGroup              // the term is the sum of units belonging to the provided party group
]
```

## Charge Engine (forward evaluation)
1. Resolve context
Build a context object:
- from booking, collect inventory and inventory attributes
  - including asset attributes and any other special considerations
- from booking and booking policy, collect temporal anchors and temporal windows
  - eg: reservation time, arrival and departure dates, change/cancellation windows
- from booking and party policy, collect party composition, including party categories and groups

2. Evaluate line items
For each `lineItem`:
  1. Check `if` conditions
    - if `false`, skip `lineItem
  2. Evaluate `calc`
    - Use `Calculation` operand/operator algorithm
      - resolve operands
      - apply operators left to right
  3. Store a `lineDelta` in a working ledger
    - record `amount`, `lineItemId`, `applicableTax` and other meta

3. Compute tax subtotals
For each `tax` `feeLedger` entry (eg `gst`, `pst`, `vat`...)
  1. Sum all `lineDelta`s where `applicableTax` includes the `feeLedger entry
  2. Store as `taxableSubtotal[<feeLedgerId>]`

4. Evaluate tax `lineItems`
For each `tax` `feeLedger` entry
  1. Build a tax `lineItem` definition
  2. Apply the tax with `lineItem` `calc`
    - `calc` = `taxableSubtotal[<feeLedgerId>] x ledgerRef[<feeLedgerId>]`
  3. Store a `lineDelta` for the tax item in the working ledger

5. Working ledger is the charge *for that day*.
The daily charge shows:
  - an ordered list of `lineDeltas`, each with
    - `lineItemId`
    - `amount`
    - `applicableTax`
    - `meta`
  - a total for the day (sum of all `lineDeltas`)

6. Pass booking total to transaction module
Transaction module will collect booking totals from multiple bookings in the same transaction and forward them as 

