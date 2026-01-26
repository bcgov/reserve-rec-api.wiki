# Inventory

Inventory represents the most granular, indivisible unit of an offering.

It is the smallest piece of availability that can be claimed by exactly one user at a time. Once an inventory unit is claimed, it cannot be claimed by anyone else for the same date.

Inventory always corresponds to:
- a specific offering (what the user gets), and
- a specific date (when the user gets it).

This makes inventory the foundation of the reservation system’s concurrency model.

### Basic Example of Inventory
A single tentpad for a single night is one inventory item:
- Tentpad #43 at Rathtrevor Beach on 2024‑08‑15

If a user claims this inventory item:
- no other user can claim Tentpad #43 on that date
- Tentpad #43 may still be available on other dates
- other tentpads may still be available on the same date

Each date and each asset represents a distinct inventory unit.

### Multiple Asset Example of Inventory
If a user books Tentpad #43 for three nights:
- 2024‑08‑15
- 2024‑08‑16
- 2024‑08‑17
They have claimed 3 inventory items (one per night), even though it is a single booking.

If a user books three different tentpads on the same night:
- Tentpad #43
- Tentpad #44
- Tentpad #45
They have also claimed 3 inventory items, but these represent different assets on the same date.

## Types of Inventory

Inventory comes in two forms: *fixed* and *flex*.

The distinction determines how the system allocates inventory across multi-day stays.

### Fixed Inventory

Fixed inventory refers to inventory tied to a specific [physical asset](#assets) that must remain consistent across all dates of a user's stay.

Examples:
- a specific campsite
- a specific cabin
- a specific parking stall (if assigned parking)

For fixed inventory:
- the system must allocate the *same asset* for the entire duration of the booking.
- availability must be checked across all dates for that specific asset
- even if a campground has availability on all dates, the booking fails if *no single asset* is available for the entire stay

This matches user expectations: campers do not want to switch campsites mid-stay.

<img width="821" height="1019" alt="fixed_inventory" src="https://github.com/user-attachments/assets/c014ec03-f8ff-44f2-abf5-088a0dcf4d66" />

### Flex inventory

Flex inventory refers to inventory that is not tied to a specific asset. The system only needs to ensure that *any asset* (capacity) exists on each date of the user's stay.

#### Trail Day Use Example
* a trail has a capacity limit (e.g., 200 people per day).
* users claim capacity units, not specific assets.
* if a user wants to visit for three days, the system only needs to check that capacity exists on each day.

A unit of capacity still counts as an [asset](#asset), but a flexible, non-physical asset that is governed by less-stringent allocation rules than fixed assets. A single asset item capturing a unit of capacity may be stored in the database and used as a template from which to generate inventory. 

<img width="721" height="791" alt="flex_inventory" src="https://github.com/user-attachments/assets/92b953ea-4697-48e0-bec3-0c5918a14436" />

#### Backcountry Reservations Example
A counterintuitive, but important case:
* Backcountry reservations allocate tentpads for campers, but importantly, do NOT assign specific tentpads to specific campers.
* Users are guaranteed *a* tentpad, but not a specific one.
* The daily capacity of a backcountry reservation offering equals the number of reservable tentpad assets at that location.
* Users can stay multiple nights without being assigned to the same tentpad each night YET will not have to switch tentpads mid stay. 

If the system manages capacity the same way trail capacity is managed, then the system only needs to check that capacity exists on each date of stay. If a camper makes a reservation for three nights and the system determines there is capacity on all dates, the camper can pick ANY empty tentpad on their date of arrival and will not have to move for the duration of their stay. 

<img width="821" height="754" alt="backcountry_reservation_case" src="https://github.com/user-attachments/assets/3a44edd2-709a-4bc6-b740-504983d9d2f5" />

## Inventory Lifecycle

Inventory is the most granular unit of an offering, and therefore provides the clearest, most accurate representation of its *availability*. Any availability check, whether for a single date or an entire season, ultimately depends on the state of the underlying inventory. But before the system can report availability, the inventory must already exist. This raises an important question: when and how does inventory come into existence?

Products and ProductDates, configured by system administrators, define the operational scaffolding from which inventory is generated. Administrators determine how far into the future they want the system to support bookings, configure the product accordingly, and then run a generation script that seeds inventory for that window.

Ideally, this generation occurs well before the public begins browsing or reserving. Without pre‑seeded inventory, the system has nothing to allocate, and users may encounter gaps or degraded functionality.

However, generating too far into the future introduces its own risks. The farther ahead inventory is created, the more likely it is that operational details will change, requiring reconfiguration and reseeding. This can be complex and costly, especially if the product is already active and has existing bookings.

Products should also define sensible default behaviours for cases where the system cannot locate related inventory, ensuring predictable and user‑friendly outcomes.

Inventory acts as the allocation state machine for the system. The states that inventory can occupy are:

- [Seeding](#seeding)
- [Discovery & Alignment](#discovery-and-alignment)
- [Commitment](#commitment)
- [Retirement](#retirement)

Inventory cannot occupy more than one of these states at once, and has very strict transition options between states. 

<img width="952" height="355" alt="inventory-life-cycle" src="https://github.com/user-attachments/assets/804fc08c-1e47-4b87-b7b4-31524440913d" />

### Seeding

Inventory is generated from Product & ProductDate rules. This is where the system answers:

- Does inventory exist on this date?
- How many units of inventory exist?
- What type of inventory is it (fixed/flex)?
- What are its governing rules?
- What its its availability window? Reservability window? Other temporal windows?

Key characteristics of the **seeding** stage are:

- Inventory is *not yet discoverable*
- Inventory is *not yet claimable*
- Inventory is *purely structural*

Seeding adds Inventory to the database.

### Discovery and Alignment

Inventory exists as an *availability state machine*. This is where:

- Users can search for Inventory
- Users can see Inventory in search results (if discovery rules allow)
- Users can attempt to claim it
- Users can hold/softlock the inventory

Key characteristics of the **discovery and alignment** stage are:

- Inventory is *discoverable*
- Inventory is *claimable*
- Holds can be placed on *inventory*
- Claims are not *finalized*

### Commitment

Inventory has been claimed and transactions have been completed. The inventory is now part of a complete booking. This is where:

- Inventory is no longer available
- The booking owns the inventory, and the user owns the booking
- Inventory will remain part of the booking forever unless it is returned.

Key characteristics of the **commitment** stage are:

- Inventory *cannot* be reallocated from this stage
- The user is the only entity that can remove inventory from this stage
- Inventory is not discoverable or claimable
- Inventory is not subject to any reseeding logic if the underlying policies change.

Inventory has now become a binding element of the transaction, and cannot be changed by the system.

### Retirement

Inventory is no longer useable, allocatable, or discoverable. This is the terminal stage of the lifecycle, and it is where:

- The inventory service date has passed
- The governing rules no longer allow this inventory to exist
- A reseed invalidated the inventory
- Inventory was returned after a reseed and cannot return to the discovery and alignment stage.
- Inventory can never be removed from this stage.

Key characteristics of the **Retirement** stage are:

- Inventory cannot be discovered, reallocated, or claimed
- Inventory is immutable in this stage
- Inventory is retained for audit/history

### Reseeding

Sometimes the governing structure of a Product changes after Inventory has been initially seeded. When this happens, existing product inventory in the **Discovery and Alignment** stage moves directly to **Retirement**, and reseed should occur to replenish the database with the correct inventory. This keeps inventory immutable and is a safe and predictable mechanism to enable governance changes.

Held inventory that has not been finalized in a transaction is still part of the discovery and alignment stage and therefore subject to being invalidated while in someone's cart if the underlying policies change during the users checkout.

### Returns/Cancellations

In the event a user wants to return inventory they have committed to, the system will have to validate whether or not a return is allowed. If it is allowed, inventory should move from the **Commitment** stage back to the **Discovery and Alignment** stage. However, the inventory being returned must have been created as part of the same seeding process that created all the inventory currently in the Discovery and Alignment stage. If a reseed occurred while the inventory was in the Commitment stage, it cannot be guaranteed that the inventory is still valid, and it must go straight to **Retirement**. Only if no reseeding occurred may inventory return to the Discovery and Alignment stage. 

## Present vs Available

Inventory has two distinct qualities: **presence** and **availability**.
- **Presence** means the inventory exists in the system. Pre‑seeding brings inventory into existence and makes it “present.”
- **Availability** means the inventory can be claimed by a user.

These concepts are related but not interchangeable:
- Inventory can only be available if it is also present.
- Inventory can be present but unavailable, such as when:
   - The parent park or product is closed
   - All capacity is already claimed
   - The reservation window is not open (too early or too late)
   - A temporary hold prevents immediate allocation
- When inventory is both present and available, a user may claim it.

This distinction allows the system to differentiate between “this inventory exists but cannot be booked” and “this inventory does not exist at all.”

## Infinite Inventory
Some operational scenarios involve effectively infinite capacity. For example, certain backcountry registration products, such as Cape Scott, do not enforce a hard capacity limit.

To support these cases without breaking the standard presence/availability model, the system seeds a **single inventory item per ProductDate**. When users make bookings, their records reference this inventory item, but the item itself never transitions to an unavailable state. No write operation consumes or locks the inventory.

This approach ensures that infinite‑capacity products behave consistently with finite ones, while maintaining fast reads and avoiding unnecessary concurrency logic.

## Summary
Inventory is the atomic unit of availability in the system.
It ensures that:
- fixed assets remain consistent across multi‑day stays
- flex assets can be allocated dynamically
- concurrency is handled safely and efficiently
- ProductDates can be fulfilled without hot‑item contention

Inventory is where the system enforces the rule:

> “Only one user can claim this unit of availability on this date.”

# Assets

Assets represent persistent, non-temporal physical or conceptual objects that can eventually become [inventory](#inventory) when paired with a product/productDate. They are the "things" BC Parks manages that exist independently of time. They have spatial context as they are operationally tied to one place - a facility. 

An asset
* always exists
* does not change based on time (daily, seasonally, annually, etc)
* is NOT reservable on its own
* belongs to a parent facility
* becomes reservable only when paired with a product that makes it available on specific dates.

Assets are the foundation for *fixed inventory* (physical assets like specific tentpads) and the conceptual anchor for *flex inventory* (conceptual assets like trail capacity).

## Assets vs Inventory
*Asset* = the persistent object
*Inventory* = the asset *on a specific date*

Example:
- *Asset*: Tentpad #43 at Rathtrevor Beach
- *Inventory*: Tentpad #43 on 2024‑08‑15

The tentpad exists all year, but it only becomes reservable as inventory when a product defines
- when it is available
- how it is governed
- how many exist (in flex asset cases)

The separation keeps the system clean: assets define *what exists*, while products/productDates and inventory define *when it is reservable* and *how it behaves*.

Assets allow the system to:
- represent physical infrastructure (campsites, cabins, parking stalls)
- represent conceptual capacity (trail day‑use slots, backcountry tentpad counts)
- attach metadata (location, images, amenities)
- supplement map rendering
- supplement search and discovery
- support future features like asset‑level analytics or maintenance tracking

Assets are not created or destroyed seasonally — they persist even when the experience is closed or otherwise unavailable.

## Example: Turning an asset into inventory
A tentpad exists year‑round, but the campground is only open May–September.
- Asset: Tentpad #43
- Product: “Rathtrevor Beach Camping – Regular Site”
- ProductDate: All dates from May 1 to September 30
- Inventory: Tentpad #43 on each of those dates

The Product is what “activates” the asset for a specific season.

# Properties

## Assets

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
| `pk`                | String        | Partition key for the item. Always begins with `asset::<collectionId>::<facilityType>::<facilityId>`. Groups all assets that belong to a facility. |
| `sk`                | String              | Sort key uniquely identifying the item within the partition. Typically just `<assetType>::<assetId>` |
|`schema`|String|Item datatype/schema. Will always be 'product' for products|
| `globalId`          | String| UUID used for GSIs and cross‑collection lookups. |
| `collectionId`      | String              | Identifier linking the asset to its operational collection (e.g., `bcparks_1`). |
| `facilityType`|String| Parent `facilityType`|
|`facilitySubType`|String| Parent `facilitySubType`, if available|
|`facilityId`|String| Parent `facilityId`|
|`assetType`|String| Type of asset|
|`assetId`|String|Identifier uniquely distinguishing this particular asset from other assets of the same type within the same partition|
| `identifier`|Number| See `assetId`|
| `displayName`              | String              | Human‑readable name of the item. |
| `description`       | String              | Optional descriptive text explaining the purpose or operational meaning of the item. |
|`location`|OSGeo| Asset geospatial centroid|
|`minMapZoom`|Number|The smallest zoom level (furthest zoomed out) at which the object will render on a map if it is not in focus|
|`maxMapZoom`|Number|The largest zoom level (furthest zoomed in) at which the object will render on a map if it is not in focus|
|`imageUrls`|[String]|Array of urls of images of this data item|
|`gsipk`|String|GSIPK - for assets, this is the `pk` of the parent facility|
|`gsisk`|String|GSISK - for assets, this is the `sk` of the parent facility|
|`isVisible`|Boolean|Whether or not this item will be returned if it generates a search hit|
|`creationDate`|DateTime|Timestamp of when the item was first created|
|`lastUpdated`|DateTime|Timestamp of when the item was last updated|
|`version`|Number|Data revision number|
|`searchTerms|String|Comma-separated list of terms OpenSearch can use to link text searches to this data item|
|`adminNotes`|String|Administrative notes to describe the data, will never be surfaced to the public|

Assets may have many properties unique to their `assetType`. Some examples follow for a campsite `assetType`:

| **Property**        | **Type**            | **Description** |
|---------------------|---------------------|-----------------|
|`assetGroupIds`|[String]|Future consideration, if assets need further grouping mechanisms beyond what their parent facility and collection allow for|
|`siteNumber`|Number|The number of the campsite in the campground|
|`siteType`|String|Type of campsite, if differentiation is useful. Examples: "regular", "walk-in", "rv"...|
|`hasSani`|Boolean|Whether or not the site has a sanitary hookup|
|`hasElec`|Boolean|Whether or not the site has an electrical hookup|
|`onCampgroundPerimeter`|Boolean|Whether or not the campsite is on the edge of the campground (typically more popular)|
|`onShoreline`|Boolean|Whether or not the campsite is on the edge of a lake, river, the ocean, etc.|
|`metersToPotWater`|Number|Distance in meters to nearest source of potable water|
|`metersToToilet`|Number|Distance in meters to the nearest toilet|
|`metersToShower`|Number|Distance in meters to the nearest shower|
|`area`|Number|Square meterage of the site|

... and many more properties. These can be useful to help users narrow down exactly what they are looking for once they select a campground.





