# The Contexts of the Data Model
This data model is intentionally structured around several distinct contexts that describe every offering. Separating schemas based on these contexts ensure the system remains flexable, scalable, and capable of supporting any current or future experience type.

Each context encapsulates different aspects about any offering:
- [Spatial context](#spatial-context): **Where** does it occur?
- [Intent context](#intent-context): **What** is the experience?
- [Temporal context](#temporal-context): **When** is it available?
- [Governance context](#governance-context): **How** is it governed, restricted, or made available to users?
- [Identity context](#identity-context): **Who** is interacting with it?

<img width="864" height="1289" alt="reservations_data_model-Contexts drawio" src="https://github.com/user-attachments/assets/a0d6dcad-5325-46f0-ab62-a8da7767a310" />

In the detailed descriptions below, note that some schemas fall in to more than one category. This is intentional as these types often provide logical bridges between contexts.

## Spatial Context

"Where does the experience occur?"

Spatial context describes the physical location or region associated with an experience.

Schemas that focus on spatial context include:
* Geozones
* Facilities
* Protected Areas (as a supplementary datatype)

Spatial data answers *where* an experience takes place, independent of what the experience is or when it occurs. Spatial boundaries change slowly, but experiences and schedules change frequently.

By isolating spatial data, the system avoids unnecessary duplication and can support:
- multi‑park experiences
- partial‑park experiences
- user‑defined regions
- future non‑park experiences

## Intent Context

"What is the user doing?/What is the user wanting to do?"

Intent context defines the nature of the offering itself.

Schemas that focus on experience context include:
* Activities
* Products
* ProductDates
* Inventory

The intent layer answers *what* the experience is, independent of when it is offered. In some cases, the spatial context overlaps, as *where* an experience occurs quite often goes hand in hand with exactly *what* the experience is. Intent definitions evolve over time. New activities or product types can be introduced without restructuring spatial or temporal data. This keeps the model experience‑agnostic and future‑proof.

## Temporal Context

"When is the experience offered?"

Temporal context describes the time‑based availability of an experience.

Schemas that focus on temporal context include:
* Products
* ProductDates
* Inventory

The temporal layer answers *when* an experience is available. Temporal data changes frequently - yearly, seasonally, daily, sometimes faster. By isolating temporal context, the system can:
- regenerate schedules without touching spatial or experience data
- support rolling availability
- handle seasonal changes cleanly
- scale to millions of date‑specific items

## Governance Context

"How is the experience made available?"

Governance context defines the rules, constraints, and behaviours that control how an experience is offered.

Schemas that focus on governance context include:
* Products
* ProductDates
* Inventory
* Policies

This layer answers *how* the system regulates access to the experience. Governance rules change independently of location, experience type, or schedule.
By isolating governance:
- capacity, pricing, and other operational rules can change on a daily cadence without changing other aspects of the experience
- multiple experiences can share the same operational rules

## Identity Context

"Who is interacting with the experience"

The identity context describes the users, administrators, and system actors who interact with PRDT. It includes authentication state, roles, and permissions that determine what data is visible, what actions are allowed, and how governance rules are applied. Closely linked to governance context, identity is a cross‑cutting context that influences behaviour across spatial, experience, and temporal layers.

Schemas that focus on identity context include:
* Bookings
* Users
* Transactions

# User Journey Phases

Public visitors and administrative users alike must be able to navigate the reservation system intuitively, without needing deep knowledge of the underlying data model. Across both groups, most user journeys follow three distinct phases of interaction.

- [Discovery](#discovery-phase)
- [Alignment](#alignment-phase)
- [Commitment](#commitment-phase)

Public visitors move through these phases as personal user journeys, while administrative users interact with these phases as functional domains.

<img alt="reservations_data_model-User Journey Phases drawio" src="https://github.com/user-attachments/assets/19a0c7c0-386a-4d2d-b3cb-78a526b7b08e" />

## Discovery Phase

The Discovery Phase is where users begin their journey, typically by arriving on a public‑facing or admin‑facing landing page. At this point, the system cannot assume any level of familiarity.

Users may have
- **Extensive system knowledge** "I know what I am looking for and I know how to find it."
- **No system knowledge** "I am not sure what I am looking for or how to start looking for it."
- **Anything in between** A partial understanding of the system and its capabilities.

Because of this wide range of familiarity, the system must introduce itself clearly to newcomers while still allowing experienced users to move quickly. The Discovery Phase is designed to support both: it exposes the breadth of what the system can do while enabling direct navigation for those who already know their path.

Schemas that support the Discovery Phase are 

- Geozones
- Facilities
- Activities

These schemas form a loosely hierarchical, many‑to‑many network that supports non‑linear exploration. They allow users to browse the system at a high level—by place or by activityType—before narrowing down to specific offerings. Together, they cover the **spatial** and **intent** context of the model.

### Ideal Discovery Flow

The data model is optimized to resolve user intent in the following order:

**where** -> **what** -> **when**

This order was chosen because:
- Users often begin with a place in mind, even if vague.
- Activities (intent) become meaningful only once anchored to a location.
- Temporal context (availability, pricing, policies) can only be resolved once the offering is known

### How the Data Model Currently Supports Discovery

With the help of [OpenSearch](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---1.-Overview---1.-Data-Storage,-Access,-and-Authority#opensearch-partitioning), the system currently supports full text searching. By using the `searchTerms` property on geozones, facilities, and activities, searching for a shared term among several datatypes will return them in a query. 

Example: If a user enters 'Bedwell', they should be returned a list of geozones, facilities and activities that relate to the Bedwell Lake Area in Strathcona Park

### How a Future Data Model State Might Bolster Discovery

#### Relationship Schemas

Geozones, facilities, and activities form a graph‑shaped network of two-way-linked, many‑to‑many relationships. Because DynamoDB does not support joins, and foreign keys become complicated to manage as the system scales, these relationships should be represented explicitly as relationship items.

A relationship item stores a single edge in the graph.
The `pk`/`sk` pair provides the forward lookup, and a GSI provides the reverse lookup, enabling efficient two‑way navigation between domain objects.
This pattern is the standard NoSQL approach for modeling many‑to‑many relationships.


Example: The Bedwell Lakes Backcountry Camping Activity is two-way-linked to the Bedwell Lakes Trail Area Geozone. A potential relationship data item that conveys this link might look like the following JSON example:
```json
{
  "pk": "rel::activity::bcparks_1::backcountryCamp::1"           // Forward query pk = the compound primary key of the first item, separated by '::'
  "sk": "geozone::bcparks_1::2"                                  // Forward query sk = the compound primary key of the second item, separated by '::'
  "schema": "relationship",                                      
  "schema1": "activity",                                         // The schema of the first item
  "schema2": "geozone",                                          // The schema of the second item
  "pk1": "activity::bcparks_1",                                  // The pk of the first item (optional)
  "pk2": "geozone::bcparks_1",                                   // The pk of the second item (optional)
  "sk1": "backcountryCamp::1",                                   // The sk of the first item (optional)
  "sk2": "2",                                                    // The sk of the second item (optional)
  "gsipk": "rel::geozone::bcparks_1::2",                         // Reverse query pk = the compound primary key of the second item, separated by '::' (GSI partition key)
  "gsisk": "activity::bcparks_1::backcountryCamp::1"             // Reverse query sk = the compound primary key of the first item, separated by '::' (GSI sort key)
}
```

This relationship schema provides a separation of duties, and keeps geozones, facilities, and activities truly within their respective spatial and intent contexts. A separate DynamoDB would be necessary to hold these relationship items. 

Questions that this future state can help answer:

- **"I know where I want to go**, but I dont know what's available or when" 
   - Navigate to a geozone or facility and see the activities associated with the location.
- **"I know what I want to do, and I have a vague idea of where I want to go**, but I don't know exactly where it's available or when"
   - Search by activity -> shows activityType and the geozones and facilities where it is offered.

#### Search by ActivityType

Activities include both an activityType (the generalized experience) and a location‑scoped identity that distinguishes where that experience occurs. For example, Backcountry Camping in Strathcona Park and Backcountry Camping in E.C. Manning Park share the same activityType but occur in vastly different locations, and are therefore represented by different activities.

Some visitors may begin their journey with a clear sense of what they want to do, but little or no preference for where it happens. Searching by activityType supports this intent, but because there are only a small number of activityTypes, a query at this level can return a very large set of results.

Questions this future state can help answer:

- **"I know what I want to do**, but I don't know when it's available, and I don't care where"
   - Without any spatial narrowing, a broad activityType (e.g., “backcountry camping”) may return hundreds of results across the province. Many of these results will not be meaningful to the user, who likely has implicit geographic constraints (travel distance, region, familiarity).

This query is still technically supportable, but the system should encourage users to provide at least a general sense of place to avoid overwhelming or irrelevant results.

#### Date-First Querying

None of the Discovery Phase schemas include **temporal** context. This makes the question:

- **"I know when I want to go**, but I don't know where or what I want to do"

...difficult to answer at this stage. Supporting this journey would require live availability indexing across the entire system - something only possible once the operational data model is fully stable. This makes it a strong candidate for future enhancement rather than a core Discovery Phase feature.

### Administration in the Discovery Phase

Administrative users may be responsible for crafting entities that support the Discovery Phase, such as managing activities, facilities, and geozones to support current BC Parks experiences and offerings.

## Alignment Phase

Once users understand *what* exists - the places, facilities and activities available in the system - they move into the **Alignment Phase**, where the system begins translating their interests into concrete, reservable offerings. This is the moment where intent meets operational reality.

In this phase, users shift from broad exploration to evaluating specific options. They are no longer asking "What can I do?" but rather:

- **"What does BC Parks offer that matches what I want?"**
- **"When is it available?"**
- **"What rules or constraints apply?"**

The Alignment Phase is where the system resolves these questions by mapping user intent to actual, date-specific offerings.

Schemas that support the Alignment Phase are:

- Products
- ProductDates
- Inventory

These schemas introduce the **temporal** and **governance** contexts absent in the Discovery Phase. Together, they form the bridge between high-level exploration and concrete booking options. Regardless of how users arrived from the Discovery Phase, the Alignment Phase answers:

- **"I see what they've got in relation to what I want"**

... and ensures the user is looking at **valid, operationally grounded choices**. 

Administrative users operate heavily in the Alignment Phase, acting as system stewards. They ensure that the offerings presented to the public are correct, operational, and aligned with policy and capacity business rules. 

## Commitment Phase

Once public users have identified a specific offering that aligns with their intent, they enter the **Commitment Phase**. This is where the system formalizes the user's choice by allocating inventory, applying policies, and completing financial transactions. It is the moment where a user's interest becomes an operational obligation.

In this phase, the system must ensure that
- The inventory being claimed is valid and unambiguously owned
- The governing rules are correctly applied
- The user's identity and party details are captured
- Financial transactions, if any, are processed
- The booking is recorded in a durable, auditable form

Schemas that support the Commitment Phase are

- Bookings
- Users
- Transactions
- Policies

Regardless of path, the Commitment Phase answers:

- **"I've got what I want - or the closest available option - and I am ready to commit".**

This phase transforms the user's journey from exploration and evaluation into a legally and operationally binding commitment.

Administrative users participate in the Commitment Phase in two distinct ways:

- As actors who can create, modify, and cancel commitments on behalf of others
   - Administrators interact with the Commitment Phase schemas with elevated authority and visibility, but the Commitment Phase ensures that administrative actions remain auditable, policy-compliant, and consistent with public actions so as to preserve the operational integrity of the system. 
- As stewards of the operational rules that govern commitments
   - Administrators don't just make commitments, they design the conditions under which commitments can occur. 

The Commitment Phase is the most operationally sensitive part of the user journey, where concurrency, policy enforcement, and financial correctness must all converge. Administrators must be able to intervene, correct, and support public users without bypassing the safeguards that prevent double-allocation, financial inconsistencies, or policy violations. 


 