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