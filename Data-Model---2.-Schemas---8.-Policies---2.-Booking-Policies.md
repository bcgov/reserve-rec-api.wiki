# Booking Policies
Booking policies simultaneously govern two major system behaviours:

- how inventory becomes available
- how users can claim inventory.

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
|`anchorRefs`|[ReferencePrimitive]|A collection of temporal anchor Reference Primitives that will be used in the policy|
|`temporalAnchors`|[TemporalAnchors]|A collection of TemporalAnchors used in this policy|
|`temporalWindows`|[TemporalWindow]|A collection of TemporalWindows used in the policy|
|`minDays`|Number|Minimum number of days that a booking must span|
|`maxDays`|Number|Maximum number of days that a booking can span|
|`minDailyInventory`|Number|Minimum number of inventory items that a booking must have per day|
|`maxDailyInventory`|Number|Maximum number of inventory items that a booking can have per day|

When a user successfully requests and holds inventory, a booking is started and the following references can be resolved and added to the `refStore`:
- `user` - the requesting user and all relevant references
- `arrivalDate` and `departureDate` - the arrival and departure calendar dates the user is requesting. If the request is for one day, the arrival and departure dates are the same.
- `reservationDate` - the timestamp of the instant the reservation was made

As a booking policy is evaluated, the following properties will be added to the `refStore`:
- all reference primitives from `anchorRefs` can be added to `refStore.anchors`.
- all resolvable temporal anchors from `temporalAnchors` can be added to `refStore.anchors`.
- all resolvable temporal windows from `temporalWindows` can be added to `refStore.windows`. Each window generates two temporal anchor references: `refStore.windows.<windowId>.open` and `refStore.windows.<windowId>.close`.
- The process loops through `temporalAnchors` and `temporalWindows` until all are resolved and added to `refStore`.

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
  "anchorRefs": [
    {
      "id": "startDate",
      "label": "Season Start Date",
      "type": "date",
      "value": "2026-01-01"
    },
    {
      "id": "endDate",
      "label": "Season End Date",
      "type": "date",
      "value": "2026-12-31"
    }
  ],
  "temporalAnchors": [],
  "temporalWindows": [
    {
      "id": "discoveryWindow",
      "label": "Discovery Window",
      "open": {
        "anchorRef": "anchors.startDate",
        "timeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": "anchors.endDate",
        "timeOfDay": {
          "hour": 23,
          "minute": 59
        }
      }
    },
    {
      "id": "reservationWindow",
      "label": "Reservation Window",
      "open": {
        "anchorRef": "anchors.arrivalDate",
        "duration": {
          "direction": "before",
          "weeks": 2
        },
        "timeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": "anchors.arrivalDate",
        "timeOfDay": {
          "hour": 20
        }
      }
    },
    {
      "id": "checkInWindow",
      "label": "Check-In Window",
      "open": {
        "anchorRef": "anchors.arrivalDate",
        "timeOfDay": {
          "hour": 0
        }
      },
      "close": {
        "anchorRef": "anchors.departureDate",
        "timeOfDay": {
          "hour": 23,
          "minute": 59
        }
      }
    }
  ],
  "minDays": 1,
  "maxDays": 14,
  "minDailyInventory": 1,
  "maxDailyInventory": 10
}
```

### Example: Frontcountry Camping - Rolling Reservation Window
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
  "anchorRefs": [
    {
      "id": "startDate",
      "label": "Season Start Date",
      "type": "date",
      "value": "2026-01-01"
    },
    {
      "id": "endDate",
      "label": "Season End Date",
      "type": "date",
      "value": "2026-12-31"
    }
  ],
  "temporalAnchors": [],
  "temporalWindows": [
    {
      "id": "discoveryWindow",
      "label": "Discovery Window",
      "open": {
        "anchorRef": "anchors.startDate",
        "timeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": "anchors.endDate",
        "timeOfDay": {
          "hour": 23,
          "minute": 59
        }
      }
    },
    {
      "id": "reservationWindow",
      "label": "Reservation Window",
      "open": {
        "anchorRef": "anchors.arrivalDate",
        "duration": {
          "direction": "before",
          "weeks": 2
        },
        "timeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": "anchors.arrivalDate",
        "timeOfDay": {
          "hour": 20
        }
      }
    },
    {
      "id": "checkInWindow",
      "label": "Check-In Window",
      "open": {
        "anchorRef": "anchors.arrivalDate",
        "timeOfDay": {
          "hour": 0
        }
      },
      "close": {
        "anchorRef": "anchors.departureDate",
        "timeOfDay": {
          "hour": 23,
          "minute": 59
        }
      }
    }
  ],
  "minDays": 1,
  "maxDays": 14,
  "minDailyInventory": 1,
  "maxDailyInventory": 10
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
  "anchorRefs": [
    {
      "id": "startDate",
      "label": "Season Start Date",
      "type": "date",
      "value": "2026-01-01"
    },
    {
      "id": "endDate",
      "label": "Season End Date",
      "type": "date",
      "value": "2026-12-31"
    }
  ],
  "temporalAnchors": [],
  "temporalWindows": [
    {
      "id": "discoveryWindow",
      "label": "Discovery Window",
      "open": {
        "anchorRef": "anchors.startDate",
        "timeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": "anchors.endDate",
        "timeOfDay": {
          "hour": 23,
          "minute": 59
        }
      }
    },
    {
      "id": "reservationWindow",
      "label": "Reservation Window",
      "open": {
        "anchorRef": "anchors.arrivalDate",
        "duration": {
          "direction": "before",
          "days": 2
        },
        "timeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": "anchors.arrivalDate",
        "timeOfDay": {
          "hour": 12
        }
      }
    },
    {
      "id": "checkInWindow",
      "label": "Check-In Window",
      "open": {
        "anchorRef": "anchors.arrivalDate",
        "timeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": "anchors.arrivalDate",
        "timeOfDay": {
          "hour": 12
        }
      }
    },
    {
      "id": "cancellationWindow",
      "label": "Cancellation Window",
      "open": {
        "anchorRef": "anchors.reservationDateTime",
        "useAnchorTime": true
      },
      "close": {
        "anchorRef": "anchors.arrivalDate",
        "timeOfDay": {
          "hour": 12
        }
      }
    }
  ],
  "minDays": 1,
  "maxDays": 1,
  "minDailyInventory": 1,
  "maxDailyInventory": 4
}
```