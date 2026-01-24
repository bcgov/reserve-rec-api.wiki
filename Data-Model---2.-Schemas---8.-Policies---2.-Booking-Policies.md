# Booking Policies
Booking policies govern how inventory becomes available and how users can claim it.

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
|`minDays`|Number|Minimum number of days that a booking must span|
|`maxDays`|Number|Maximum number of days that a booking can span|
|`minDailyInventory`|Number|Minimum number of inventory items that a booking must have|
|`maxDailyInventory`|Number|Maximum number of inventory items that a booking can have|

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
  "minDays": 1,
  "maxDays": 14,
  "minDailyInventory": 1,
  "maxDailyInventory": 10,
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
  "minDays": 1,
  "maxDays": 14,
  "minDailyInventory": 1,
  "maxDailyInventory": 1,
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
  "minDays": 1,
  "maxDays": 1,
  "minDailyInventory": 1,
  "maxDailyInventory": 4,
}
```