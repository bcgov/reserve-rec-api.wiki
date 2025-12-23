# Facilities

A facility is a specific, physical feature represented by a geographic point, polyline, or polygon. Facilities describe real‑world infrastructure or natural features that visitors interact with directly. They are the most granular spatial element in the PRDT model. They typically include man-made structures such as: parking lots, campgrounds, trailheads, buildings, and viewpoints, but they may also represent natural features such as lakes, beaches or mountains when those features are meaningful to the user experience. 

A single facility may support zero, one, or many activities, and users may require permission to visit, stay at, or otherwise use certain facilities.

Although facilities may resemble legacy BC Parks concepts, they are a distinct datatype within this data model and are not derived from any preexisting structure.

## Relationship to Geozones
Facilities and geozones are both spatial concepts, but they serve different purposes:
- Facilities represent physical objects or specific locations.
- Geozones represent conceptual regions that group multiple facilities, activities, or features.

Even when a facility uses a polygon to describe its footprint, it remains a physical feature, not a regional grouping.
This distinction keeps the spatial model clear, scalable, and easy to reason about.

Like geozones, facilities can be:
- system‑defined (BC Parks infrastructure)
- user‑defined (personal points or areas of interest)

Because facilities may belong to different audiences, they are grouped using `collectionIds`.
- A facility in Strathcona Park (ORCS 1) → facility::bcparks_1

# Properties
Note: The facility configuration file is the authoritative source for the current schema.






