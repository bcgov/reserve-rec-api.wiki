# Products and ProductDates

A product is a specific, governed instance of an activity. Products are coupled closely with productDates, which resolve how an experience is offered on a specific calendar day. Products act as the *definition* of the offering. ProductDates act as the *execution* of that offering. Although productDates carry the fully resolved governance rules (booking windows, fees, restrictions, reservable times, etc.), Products remain a critical layer of the model. They provide the structure, identity, and administrative control needed to generate and manage productDates at scale.

For each product, at most one productDate can exist for every date that the system must manage. On dates where no productDate exists, the system is unable to allocate products to users. 

In a potential case where the rules of a product must change on a more frequent cadence than daily, consider using multiple products for each change in rules. 

## Products vs. Activities

Activities and Products may appear similar at first glance - they both describe something a visitor can do, but they serve fundamentally different roles in the system. Keeping them separate preserves clarity in the [discovery experience](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---2.-Contexts#discovery-phase), stability in the data model, and flexibility in how offerings evolve over time.

**Activities** describe the place-anchored idea of an experience. They are discoverable at all times, so that site visitors can see the potential experiences that are associated with a specific place, essentially showing 'what the place is known for', even if it is not currently reservable.

**Products** turn the idea of an activity into one or more reservable offerings. They are not always discoverable - typically only when they are being offered - and come complete with the governing rules that enable the site visitor to actually obtain the experience described by the activity. 

If an activity is the 'experience', the product is the 'offering'.

## ProductDates as System Governance Modules

ProductDates are where the system performs the real work of governance. For each date that a product is to be managed in the system, a productDate captures specifically how that management will occur.

Each ProductDate contains:
- one calendar date (and applicable timezone!)
- a fully resolved reservation window
- the resolved change/party rules
- the resolved fee schedule
- the capacity used to generate Inventory
- any other governing rules denormalized to apply to the specific date in question

Because ProductDates are immutable, read‑optimized, and self‑contained, the system can answer operational questions like:
- “Is this reservable on this date?”
- “What rules apply on this date?”
- “How many units remain?”

ProductDates are the authoritative, day‑specific representation of the offering.

## Products as Administrative Management Modules

Even though productDates carry the operational logic, products remain essential for both administrative and public‑facing contexts.

### Public Context

Products define the identity of the offering (public context) and give users meaningful choices such as:
- “Cheakamus - Trail Day Use – Morning Pass”
- “Cheakamus - Trail Day Use – Afternoon Pass”

Products also provide stable groupings following search and discovery. Users search for experiences, which are reconciled into offerings by products.
Products allow the system to answer questions like:
- “What day‑use options currently exist at Cheakamus and are available to reserve?”
- “What backcountry camping experiences are currently available in Cape Scott?”

Products group productDates into meaningful offerings that users can understand. Without products, the system would have to expose hundreds of individual productDates with no grouping or identity. Products allow the public interface to show offerings, not raw dates.

### Administrative Context

Products also define the template used to generate productDates (administrative context). Administrators can use products to
- set default policies
- define the date range for the season
- define the time windows (AM/PM, nightly, hourly)
- define the metadata and naming
- regenerate productDates for new seasons
- apply rule changes to future dates

## Why the System Needs Both
- ProductDates are the operational backbone of the system. They contain the fully resolved rules, policies, and temporal logic that govern each day.
- Products are the structural and semantic backbone of the system. They define the offering, group ProductDates, support search, and enable administrators to manage rules and seasons efficiently.

Together, they form a clean separation between:
- what the offering is (Product)
- when it exists and how it behaves on a granular time scale (ProductDate)

This separation keeps the model scalable, maintainable, and intuitive for both users and administrators.

# Properties

See config.

## Products

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
| `pk`                | String        | Partition key for the item. Always begins with `product::<collectionId>::<activityType>::<activityId>`. Groups all products within activity. |
| `sk`                | String              | Sort key uniquely identifying the item within the partition. Typically just '<productId>::base' |
|`schema`|String|Item datatype/schema. Will always be 'product' for products|
| `globalId`          | String| UUID used for GSIs and cross‑collection lookups. |
| `collectionId`      | String              | Identifier linking the facility to its operational collection (e.g., `bcparks_1`). |
| `productId`|Number| Identifier uniquely distinguishing this particular product from other products associated with the parent activity|
| `identifier`|Number| See `productId`|
| `activityId`|Number| Identifier uniquely distinguishing this particular product from other products associated with the parent activity|
| `activityType`|String|The type of activity the item represents. See Activity -> Properties -> `activityType`|
| `activitySubType`|String|If needed, a further categorization of the `activityType`. Activity -> Properties -> `activitySubType`| 
| `displayName`              | String              | Human‑readable name of the item. |
| `description`       | String              | Optional descriptive text explaining the purpose or operational meaning of the item. |
| `rangeStart`|Date|First date in the range of dates this product enables. Can be useful in queries: 'Show me only products that have context after this date'.|
|`rangeEnd`|Date|Last date in the range of dates this product enables. Can be useful in queries: 'Show me only products that have context before this date'.|
|`timezone`|String|IANA timezone string that the product follows (may not be the same as the spatial data to which it applies!)|
|`minStay`|TemporalDuration|The minimum length of time the user must reserve|
|`maxStay`|TemporalDuration|The maximum length of time the user can reserve|
|`assets`|[AssetList](#assetlist)|List linking the assets governed by this product date and the base capacity per day|
|`isReservable`|Boolean|Indicates whether the product is currently reservable. If false, the product is visible but not reservable|
|`isChangeable`|Boolean|Indicates generally whether reservations are changeable|
|`isCancellable`|Boolean|Indicates generally whether reservations are cancellable| 
|`isVisible`|Boolean|Whether or not this item will be returned if it generates a search hit|
| `creationDate`|DateTime|Timestamp of when the item was first created|
| `lastUpdated`|DateTime|Timestamp of when the item was last updated|
|`version`|Number|Data revision number|

## ProductDates

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
| `pk`                | String        | Partition key for the item. Always begins with `product::<collectionId>::<activityType>::<activityId>`. Groups all products within activity. Note that this is the same `pk` as products.|
| `sk`                | String              | Sort key uniquely identifying the item within the partition. Typically just '<productId>::<date>' |
|`schema`|String|Item datatype/schema. Will always be 'productDate' for productDates|
| `globalId`          | String| UUID used for GSIs and cross‑collection lookups. |
| `collectionId`      | String              | Identifier linking the facility to its operational collection (e.g., `bcparks_1`). |
| `productId`|Number| Identifier uniquely distinguishing this particular product from other products associated with the parent activity|
| `activityId`|Number| Identifier uniquely distinguishing this particular product from other products associated with the parent activity|
| `activityType`|String|The type of activity the item represents. See Activity -> Properties -> `activityType`|
| `activitySubType`|String|If needed, a further categorization of the `activityType`. Activity -> Properties -> `activitySubType`| 
|`date`|Date|The calendar date to which this productDate applies|
|`capacity`|Number|Number of total inventory items for this productDate|
|`availability`|Number|Number of related inventory items still available for this productDate (not held/cla|
|`minStay`|TemporalDuration|The minimum length of time the user must reserve if the reservation includes this productDate|
|`maxStay`|TemporalDuration|The maximum length of time the user can reserve if the reservation includes this productDate|
|`temporalRules`| [TemporalRules](#temporalrules) |A list of resolved timestamps capturing when certain behaviours take effect|
|`financialRules`| [FinancialRules](#financialrules) |A list of financial behaviours that apply to the productDate|
|`partyRules`| [PartyRules](#partyrules) |A list of party behaviours that apply to the productDate|
|`isReservable`|Boolean|Indicates whether the productDate is currently reservable. If false, the productDate is visible but not reservable| 
|`isChangeable`|Boolean|Indicates whether reservations for inventory related to the productDate are changeable|
|`isCancellable`|Boolean|Indicates whether reservations for inventory related to the productDate are cancellable|
|`isVisible`|Boolean|Whether or not this item will be returned if it generates a search hit|
|`timezone`|String|IANA timezone string that the productDate follows (may not be the same as the spatial data to which it applies!)|
| `creationDate`|DateTime|Timestamp of when the item was first created|
| `lastUpdated`|DateTime|Timestamp of when the item was last updated|
|`version`|Number|Data revision number|

## AssetList

An array of assets and their default quantity per day.

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`asset`|PrimaryKey|A link to the asset in question|
|`defaultCapacity`|Number|The number of this kind of asset to make available per day by default|

Example 1: Trail Passes - 200 trail passes are offered per day for the same trail

```json
"assetList": [
  {
    "asset": {
      "pk": "asset::bcparks_1",
      "sk": "trailPass::1",
    },
    "defaultCapacity": 200
  }
]
```

Example 2: A campground with 3 individual campsites
```json
"assetList": [
  {
    "asset": {
      "pk": "asset::bcparks_1",
      "sk": "campsite::1",
    },
    "defaultCapacity": 1
  },
  {
    "asset": {
      "pk": "asset::bcparks_1",
      "sk": "campsite::2",
    },
    "defaultCapacity": 1
  },
  {
    "asset": {
      "pk": "asset::bcparks_1",
      "sk": "campsite::3",
    },
    "defaultCapacity": 1
  },
]
```


## TemporalRules

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`visibleAfter`|DateTime|The earliest possible datetime after which the item is queryable|
|`visibleUntil`|DateTime|The latest possible datetime before which the item is queryable|
|`reservableAfter`|DateTime|The earliest possible datetime after which the item is reservable|
|`reservableUntil`|DateTime|The latest possible datetime before which the item is reservable|
|`changeableUntil`|DateTime|The latest possible datetime before which the item is changeable|
|`cancellableUntil`|DateTime|The latest possible datetime before which the item is cancellable|
|`checkInAfter`|DateTime|The earliest possible datetime the user can arrive for the experience|
|`checkOutBefore`|DateTime|The latest possible datetime before which the user must depart from the experience|
|`noShowAfter`|DateTime|The earliest possible datetime that a user will be considered a 'no-show' if they have not checked in for their experience|

## PartyRules
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`categories`|[PartyCategory]|List of party categories|
|`validCompositions`|[PartyComposition]|Some offerings allow for specific combinations of categories. These combinations can be listed here.|
|`globalRules`|CategoryRules|Rules that apply to all categories|

## PartyCategory
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`categoryId`|String|Category identification, scoped to the product. eg: `adults`|
|`label`|String|Human readible category label - will be used to label fields in front ends. eg 'Number of Adults'|
|`rules`|[CategoryRules]|Rules that apply specifically to this category.|

## CategoryRules
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`maxAge`|Number|Maximum age of party members in this category|
|`minAge`|Number|Minimum age of party members in this category|
|`maxNumber`|Number|Maximum allowable number of party members of this category|
|`minNumber`|Number|Minimum allowable number of party members of this category|

## PartyComposition
| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`<categoryId>`|Number|Number of items belonging to categoryId.|

Example of PartyComposition
```json
"allValidCompositions": [
  {
    "adult": 4,
    "child": 0,
  },
  {
    "adult": 3,
    "child": 2,
  },
  {
    "adult": 2,
    "child": 3,
  },
]
```

