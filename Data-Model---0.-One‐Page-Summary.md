# Reservations Data Model — One‑Page Non‑Technical Summary
The PRDT data model is the foundation that allows BC Parks to offer any kind of outdoor experience — from campsites to cabins, trail passes, backcountry permits, parking, and future offerings we haven’t imagined yet. It’s designed to be flexible, scalable, and easy to maintain as park operations evolve.

At its core, the model separates **where** an experience happens, **what** the experience is, **when** it’s available, **how** it’s governed, and **who** is interacting with it. By keeping these ideas separate, the system can adapt to new experience types, new rules, and new geographies without major redesign.

## Why This Model Exists
BC Parks manages a huge variety of experiences. Most are contained entirely within parks - but some span multiple parks, and some only cover part of a park. Experiences also change seasonally, depend on geospatial boundaries, and require different rules or capacities.

The data model provides a unified structure that can represent all of these cases consistently — even as offerings grow or change.

## [Collections — The Top‑Level Grouping](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---1.-Introduction#collections-and-collection-ids)
Instead of using legally defined park boundaries (ORCS numbers), the system uses collections — flexible groupings that reflect real‑world operational needs.
A collection may include:
- one park
- multiple parks
- part of a park
- areas that aren’t parks at all

Collections are not a schema or entity — they’re labels used to group related reference data so the system can reason about an experience domain consistently.

<img alt="image" src="https://github.com/user-attachments/assets/a36b3df9-8877-4925-a9bb-c85e3dbf70cf" />

## [The Five Contexts of Every Experience](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---2.-Contexts)
Every experience in the system is described through five independent “contexts.” Each context answers a different question:

### 1. Spatial Context — “Where does it happen?”
Defines the physical place or region.
- [Geozones](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---3.-Geozones) - defined spatial boundaries that group assets or regions together so products, rules, and availability can be applied consistently across a specific geographic area.
- [Facilities](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---4.-Facilities) - specific, physical elements that describe real-world infrastructure or natural features that visitors interact with directly. 
- [(Protected areas)](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---3.-Geozones#protected-areas) - a legacy datatype representing a legally-defined park unit, represented in this model as a specialized geozone rather than its own datatype. 

This allows the system to support multi‑park or partial‑park experiences without duplication.

### 2. Intent Context — “What is the user doing?” or "What does the user want to do?"
Defines the nature of the experience.
- [Activities](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---5.-Activities) - generalized recreational opportunities - such as camping or trail use - describe what experiences are potentially available to visitors without factoring in when they are actually available or which reservation policies apply.
- [Products](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---6.-Products-and-ProductDates) - reservable offerings that define what is being booked along with the general policies and other operational parameters that govern how it can be reserved

This layer is experience‑agnostic, so new experience types can be added without restructuring the rest of the model.

### 3. Temporal Context — “When is it available?”
Defines schedules and availability.
- [Products](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---6.-Products-and-ProductDates)
- [ProductDates](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---6.-Products-and-ProductDates) - fully resolved, day-specific configurations of a product that combine the governing policies into a single authoritative snapshot for that date.
- [Inventory](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---7.-Inventory-and-Assets) - date-specific availability records for an asset, representing the smallest unit of reservable capacity and serving as the concurrency boundary for bookings. 

Temporal data changes frequently (seasonally, daily, even hourly), so isolating it keeps the system fast and maintainable.

### 4. Governance Context — “How is it managed?”
Defines rules, constraints, and operational behaviour.
- [Products](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---6.-Products-and-ProductDates)
- [ProductDates](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---6.-Products-and-ProductDates)
- [Inventory](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---7.-Inventory-and-Assets)
- [Policies](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---8.-Policies) - define the rules and conditions that govern how a product can be reserved or modified. 

Governance can change independently of location, experience type, or schedule.

### 5. Identity Context — “Who is interacting with it?”
Defines users, roles, and permissions.
- Users
- Bookings
- Transactions

Identity influences what people can see or do across all other contexts.

Note that some datatypes fall in to more than one contextual category. This is intentional as these types often provide logical bridges between contexts
<img alt="image" src="https://github.com/user-attachments/assets/3a7596a6-049a-4edd-8f8c-2f3ecb6ceb87" />

## [How Data Is Stored](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---1.-Introduction#schema-categorization)
The model separates data into two major categories:

**Reference Data**
- Long‑lived, mostly static information (e.g., geozones, facilities, activities).
- Stored in a read‑optimized DynamoDB table.

**Transactional Data**
- Short‑lived, frequently updated information (e.g., bookings, user interactions).
- Stored in a write‑optimized DynamoDB table.

DynamoDB is the authoritative source of truth, using predictable partition keys for consistent access patterns.

OpenSearch is used for:
- full‑text search
- geospatial search
- browsing and discovery

It stays synchronized with DynamoDB through DynamoDB streams.

## In Plain Terms
The resevations data model works because it treats every experience like a combination of five independent dimensions — where, what, when, how, and who. By keeping these separate, the system can evolve without breaking, scale without redesign, and support any future offering BC Parks wants to introduce.

Read about the data model in more detail [on the wiki.](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model)
