# Activities

An activity represents a specific type of experience offered by BC Parks. Activities describe what a visitor can do at one or more physical locations (facilities). They form the core of the experience context in this data model.

Activities are defined by
- the type of experience (e.g., day‑use, camping, backcountry, boating), and
- the set of facilities where that experience is offered

If more than one activity of the same type is offered at the same set of facilities, they are disambiguated using an atomically incrementing identifier (e.g., 1, 2, 3).

Examples of activity types include:
- Camping (frontcountry, backcountry, group)
- Cabin use (frontcountry, backcountry)
- Day‑use (parking, trail access, picnic shelters)
- Boat launching
- Canoe circuits

Activities are not tied to any legacy BC Parks concept; they are a distinct datatype within this model.

## Relationship to Facilities

Activities and facilities form a many‑to‑many relationship. A single facility may support several activities, and an activity may span multiple facilities. However, every activity must be associated with at least one facility, since an activity represents an experience that must occur at a physical location.

Activities and facilities exist at roughly the same level of the data hierarchy, but they represent different user search paths:
- Facilities answer: “Where do you want to go?”
- Activities answer: “What do you want to do?”

Users may approach their searches by using either structure:
### Location‑first example
“I want to go to Alouette Lake South Beach.”
→ The facility shows the user which activities are available there (day‑use parking, boat launching).
### Experience‑first example
“I want to go backcountry camping (in Cape Scott or some other refined geospatial region such as the extents of a map on screen)”
→ The activity shows the user which facilities support backcountry camping.
Activities and facilities form a many‑to‑many relationship, but every activity must be associated with at least one facility.

## Role in the Booking Flow
Activities are the primary entry point into the booking system. Once a user selects an activity, the system can guide them to:
- the relevant facilities
- the available products
- the specific dates that activity/product is available (ProductDates)
- the inventory and booking rules

Activities are therefore the bridge between what the user wants to do and the specific reservable offerings (products).

Collections and User‑Defined Activities
Activities are grouped using collectionIds, just like facilities and geozones.
This ensures that all experience types within a collection can be queried together.
Collection IDs:
- are not a datatype
- do not have their own schema
- are simple labels used to group related reference‑data items
User‑defined activities may also exist in the future, and would be stored in their own collections (e.g., activity::user_<userId>).

Activity Properties
Note: The activity configuration file is the authoritative source for the current schema.
The table below is descriptive and may not reflect the latest enforced structure.

(Insert your property table here.)

If you’d like, I can help you rewrite the Products section next so the entire experience flow (Activity → Product → ProductDate → Inventory) reads cleanly and consistently.

