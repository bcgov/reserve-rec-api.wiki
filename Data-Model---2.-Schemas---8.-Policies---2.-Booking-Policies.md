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
- all temporal windows from `temporalWindows` can be added to `refStore.windows`. Each window generates two temporal anchor references: `refStore.windows.<windowId>.open` and `refStore.windows.<windowId>.close`.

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
        "initTimeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": "anchors.endDate",
        "initTimeOfDay": {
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
          "weeks": 2
        },
        "direction": "before",
        "finalTimeOfDay": {
          "hour": 7
        }
      },
      "close": {
        "anchorRef": "anchors.arrivalDate",
        "initTimeOfDay": {
          "hour": 20
        }
      }
    },
    {
      "id": "checkInWindow",
      "label": "Check-In Window",
      "open": {
        "anchorRef": "anchors.arrivalDate",
        "initTimeOfDay": {
          "hour": 0
        }
      },
      "close": {
        "anchorRef": "anchors.departureDate",
        "initTimeOfDay": {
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
  "temporalWindows": [
    {
      "id": "discoveryWindow",
      "label": "Discovery Window",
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
    {
      "id": "reservationWindow",
      "label": "Reservation Window",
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
    },
    {
      "id": "checkInWindow",
      "label": "Check-In Window",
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
    {
      "id": "noShowWindow",
      "label": "No-Show Window",
      "open": {
        "anchorRef": {
          "type": "direct",
          "ref": "beginningOfTime"
        }
      },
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
    {
      "id": "restrictedBookingWindow",
      "label": "Restricted Booking Window",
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
    {
      "id": "changeWindow",
      "label": "Change Window",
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
    {
      "id": "cancellationWindow",
      "label": "Cancellation Window",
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
    }
  ],
  "minDays": 1,
  "maxDays": 14,
  "minDailyInventory": 1,
  "maxDailyInventory": 1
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
  "temporalWindows": [
    {
      "id": "discoveryWindow",
      "label": "Discovery Window",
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
    {
      "id": "reservationWindow",
      "label": "Reservation Window",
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
    {
      "id": "checkInWindow",
      "label": "Check-In Window",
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
    {
      "id": "cancellationWindow",
      "label": "Cancellation Window",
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
  ],
  "minDays": 1,
  "maxDays": 1,
  "minDailyInventory": 1,
  "maxDailyInventory": 4
}
```