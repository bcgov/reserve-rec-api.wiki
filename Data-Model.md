Written: 2024-11-15 Updated: 2025-12-22 Author: Team Osprey

The goal of the PRDT data model is to provide a flexible, experience‑agnostic framework designed to support any outdoor offering — campsites, cabins, trail passes, backcountry permits, parking, and future experience types. The architecture separates where an experience occurs, what the experience is, and when it is offered. This separation ensures scalability, consistency, and maintainability across the entire system.

The architecture intentionally separates the [core contextual dimensions](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---2.-Contexts) of an offering:
- **Where** an experience occurs (spatial context)
- **What** the experience is (experience context)
- **When** it is offered (temporal context)
- **How** it is made available to users and other behaviours (governance context)
- **Who** is interacting with it (identity context)

By decoupling these dimensions, the model remains scalable, consistent, and maintainable as new experience types, geographies, and operational requirements emerge.

# Why This Data Model Exists
The reservation system must support a wide range of experiences across BC Parks — from day‑use passes to backcountry camping to multi‑park experiences. These experiences can, in some cases:
- span multiple protected areas
- involve many facilities and activities
- require geospatial context
- change seasonally
- depend on both static and dynamic data

The data model provides a unified structure that can represent all of these cases consistently and flexibly.

# Core Principles

The model is built around a few key ideas:

## 1. [Collections as the Top‑Level Grouping](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---1.-Introduction#collections-and-collection-ids)
A collection represents a logical grouping of interrelated experiences.

Unlike protected areas (which are legal boundaries), collections are defined by the system and can:
- contain one or many parks
- represent partial areas of parks
- represent multi‑park experiences
- represent areas not tied to parks at all

Collections give the system full control over how experiences are grouped.
→ See: Data Model / Collections

## 2. [Experience-Agnostic Data Structures Through Context Separation](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---2.-Contexts)

This model is intentionally **experience-agnostic**, meaning no single user interface, workflow, or operation process dictates how the underlying data is structured. Instead, each 'experience' is comprised of core contexts - the 'who, what, where, when, and how' - each of which exposes a consistent, stable interface with the rest of the platform, regardless of what the 'experience' is. 

By separating the domain into these contexts, the model ensures that:
* public booking flows
* administrative staff tools
* payment handling
* reporting pipelines

...all interact with the same underlying data in the same predictable way, without having to add experience-specific logic. 

This separation allows each experience to evolve independently while the core model remains clean, durable, predictable, and extensible.

## 3. [Reference Data vs. Transactional Data](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---2.-Schemas---1.-Introduction)
The system separates data into two categories:
- Reference Data — long‑lived, mostly static information (e.g., geozones, facilities, activities).
- Transactional Data — short‑lived, frequently updated information (e.g., bookings, user interactions).

Each category is stored in a DynamoDB table tuned for its read/write patterns.
→ See: Data Model / Reference Data
→ See: Data Model / Transactional Data

## 4. [DynamoDB as the Authoritative Store](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---1.-Overview---1.-Data-Storage,-Access,-and-Authority#dynamodb-partitioning)
All authoritative data is stored in DynamoDB using a compound primary key:
- pk — groups related items
- sk — uniquely identifies items within the group

Schemas follow consistent naming conventions to ensure predictable queries and maintainability.
→ See: Data Model / DynamoDB Partitioning

## 5. [OpenSearch for Search and Geospatial Queries](https://github.com/bcgov/reserve-rec-api/wiki/Data-Model---1.-Overview---1.-Data-Storage,-Access,-and-Authority#opensearch-partitioning)
OpenSearch is used for:
- full‑text search
- geospatial search
- browsing and discovery flows
DynamoDB Streams keep OpenSearch indexes synchronized with the authoritative data.
→ See: Data Model / OpenSearch Integration
