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
### 1. Resolve context

Build a context object:
- from booking, collect inventory and inventory attributes
  - including asset attributes and any other special considerations
- from booking and booking policy, collect temporal anchors and temporal windows
  - eg: reservation time, arrival and departure dates, change/cancellation windows
- from booking and party policy, collect party composition, including party categories and groups

### 2. Evaluate line items

For each `lineItem`:
  1. Check `if` conditions
    - if `false`, skip `lineItem
  2. Evaluate `calc`
    - Use `Calculation` operand/operator algorithm
      - resolve operands
      - apply operators left to right
  3. Store a `lineDelta` in a working ledger
    - record `amount`, `lineItemId`, `applicableTax` and other meta

### 3. Compute tax subtotals

For each `tax` `feeLedger` entry (eg `gst`, `pst`, `vat`...)
  1. Sum all `lineDelta`s where `applicableTax` includes the `feeLedger entry
  2. Store as `taxableSubtotal[<feeLedgerId>]`

### 4. Evaluate tax `lineItems`

For each `tax` `feeLedger` entry
  1. Build a tax `lineItem` definition
  2. Apply the tax with `lineItem` `calc`
    - `calc` = `taxableSubtotal[<feeLedgerId>] x ledgerRef[<feeLedgerId>]`
  3. Store a `lineDelta` for the tax item in the working ledger

### 5. Working ledger is the charge *for that day*.

The daily charge shows:
  - an ordered list of `lineDeltas`, each with
    - `lineItemId`
    - `amount`
    - `applicableTax`
    - `meta`
  - a total for the day (sum of all `lineDeltas`)

### 6. The sum of daily working ledgers is the total booking cost

- Fee breakdown is evaluated per-day
- Each day is comprised of `lineItems`
- Each day has a daily subtotal
- The booking total is the sum of the daily subtotals

### 7. The sum of booking costs is the total transaction cost

Transaction module will collect booking totals from multiple bookings in the same transaction and forward them.

```json
{
  "pk": "policy::fee::101",
  "sk": "v1",
  "schema": "policy",
  "globalId": "sadf432e-43we-a4df-234dfg2345df",
  "policyType": "fee",
  "policyId": 101,
  "identifier": 101,
  "policyIdVersion": 1,
  "displayName": "Standard Day Use Trail Fee Policy",
  "description": "Defines fees for standard trail use.",
  "feeLedger": [
    {
      "id": "adultFee",
      "label": "Adult Trail Fee",
      "type": "unit",
      "amount": 10.00
    },
    {
      "id": "youthFee",
      "label": "Youth Trail Fee",
      "type": "unit",
      "amount": 5.00
    },
    {
      "id": "seniorDiscount",
      "label": "Senior Discount",
      "type": "percentage",
      "amount": 0.5
    },
    {
      "id": "transactionFee",
      "label": "Transaction Fee",
      "type": "flat",
      "amount": 6.50
    }
  ],
  "lineItems": [
    {
      "id": "adultCostLine",
      "label": "Adult total cost",
      "if": [
        {
          "lhs": {
            "type": "partyGroup",
            "value": "adult"
          },
          "op": "gt",
          "rhs": {
            "type": "constant",
            "value": 0
          }
        }
      ],
      "calc": [
        {
          "type": "partyGroup",
          "value": "adult"
        },
        {
          "op": "mul"
        },
        {
          "type": "ledgerRef",
          "value": "adultFee"
        }
      ]
    },
    {
      "id": "seniorDiscountLine",
      "label": "Senior discount",
      "negate": true,
      "if": [
        {
          "lhs": {
            "type": "partyCategory",
            "value": "senior"
          },
          "op": "gt",
          "rhs": {
            "type": "constant",
            "value": 0
          }
        }
      ],
      "calc": [
        {
          "type": "partyGroup",
          "value": "senior"
        },
        {
          "op": "mul"
        },
        {
          "type": "ledgerRef",
          "value": "adultFee"
        },
        {
          "op": "mul"
        },
        {
          "type": "ledgerRef",
          "value": "seniorDiscount"
        }
      ]
    },
    {
      "id": "youthCostLine",
      "label": "Youth total cost",
      "if": [
        {
          "lhs": {
            "type": "partyCategory",
            "value": "youth"
          },
          "op": "gt",
          "rhs": {
            "type": "constant",
            "value": 0
          }
        }
      ],
      "calc": [
        {
          "type": "partyGroup",
          "value": "youth"
        },
        {
          "op": "mul"
        },
        {
          "type": "ledgerRef",
          "value": "youthFee"
        }
      ]
    },
    {
      "id": "transactionFeeLine",
      "label": "Transaction Fee",
      "if": [],
      "calc": [
        {
          "type": "ledgerRef",
          "value": "transactionFee"
        }
      ]
    }
  ]
}
```