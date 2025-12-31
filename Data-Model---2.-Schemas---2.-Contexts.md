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

Public visitors and administrative staff must be able to navigate the reservation system intuitively, without needing deep knowledge of the underlying data model. Across both groups, most journeys follow three distinct phases of interaction.

<img width="1077" height="1327" alt="reservations_data_model-User Journey Phases drawio" src="https://github.com/user-attachments/assets/19a0c7c0-386a-4d2d-b3cb-78a526b7b08e" />

## Discovery Phase

The Discovery Phase is where users begin their journey, typically by arriving on a public‑facing or admin‑facing landing page. At this point, the system cannot assume any level of familiarity. Users may arrive with:

Users may have
- **Extensive system knowledge** "I know what I am looking for and I know how to find it."
- **No system knowledge** "I am not sure what I am looking for or how to start looking for it."
- **Anything in between** A partial understanding of the system and its capabilities.

Because of this wide range of familiarity, the system must introduce itself clearly to newcomers while still allowing experienced users to move quickly. The Discovery Phase is designed to support both: it exposes the breadth of what the system can do while enabling direct navigation for those who already know their path.

Schemas that support the Discovery Phase are 

- Geozones
- Facilities
- Activities

These schemas form a loosely hierarchical, many‑to‑many network that supports non‑linear exploration. They allow users to browse the system at a high level—by place or by activity—before narrowing down to specific offerings. Together, they cover the **spatial** and **intent** context of the model.

### User Questions Answered in the Discovery Phase

- **"I know where I want to go**, but I dont know what's available or when" 
   - Navigate to a geozone or facility and see the activities associated with the location.
- **"I know what I want to do**, but I don't know where it's available or when"
   - Search for an activity and the locations where it is offered.

### What the Discovery Phase *cannot* yet answer

None of the Discovery Phase schemas include **temporal** context. This makes the question:

- **"I know when I want to go**, but I don't know where or what I want to do"

...difficult to answer at this stage. Supporting this journey would require live availability indexing across the entire system - something only possible once the operational data model is fully stable. This makes it a strong candidate for future enhancement rather than a core Discovery Phase feature.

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

These schemas introduce the **temporal** and **governance** contexts absent in the Discovery Phase. Together, they form the bridge between high-level exploration 





 