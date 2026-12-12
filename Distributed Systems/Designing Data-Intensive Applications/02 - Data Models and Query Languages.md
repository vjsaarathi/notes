---
tags:
  - ddia
  - data-models
  - databases
  - query-languages
  - distributed-systems
  - data-models-and-query-languages
source-chapter: 2
aliases:
  - 'Data Models and Query Languages'
---
# Data Models and Query Languages

A data model makes some questions easy and others awkward. Choosing a database is less about SQL versus NoSQL labels than about data shape, relationships, and the queries the application needs.

## Relational and document models
Relational systems represent facts as rows and relationships through keys. Joins and constraints are explicit; normalization avoids copying the same fact to many places. This helps when entities are shared or queried in varied combinations.

Document systems group related fields into nested records. An aggregate such as a profile with settings may be read or changed as one unit. Costs appear when nested facts are shared, updated independently, or need joins.

Ask: **what is the natural unit of read, write, and consistency?** Embedding can reduce coordination when an object is handled whole. References are clearer when entities are shared.

Denormalization may improve reads, but every copy raises two questions: which value is authoritative, and how are others repaired after a missed update? It is a deliberate trade, not free convenience.

## Query languages express intent
An imperative query describes steps; a declarative query describes the result. Declarative expressions let an optimizer choose indexes, join order, and parallel execution.

Graph models make relationships first-class: vertices, edges, labels, properties. They fit variable-depth traversals such as finding collaborators connected through several hops. Triple stores use subject-predicate-object facts; Datalog expresses recursive relationships through rules.

## “Schemaless” still has a schema
Application code, validators, and consumers impose implicit structure. Flexible storage helps when records genuinely vary; it is risky when malformed data spreads silently. Ask where the contract is enforced and how changes roll out.

| Query shape | Often-natural model | Main concern |
|---|---|---|
| Filter, aggregate, join structured entities | Relational | Index and join cost |
| Fetch a self-contained aggregate | Document | Duplication and partial updates |
| Traverse variable-depth relationships | Graph | Traversal bounds and hot vertices |
| Retrieve by key | Key-value | Query flexibility and secondary indexes |

These are starting points. Many systems combine models or expose views over one source of truth.

## Example: course platform
A course has lessons; students enroll in many courses. Embedding every student in a course makes enrollment reads easy but creates huge, frequently changing documents. A relational Enrollment relation keeps the many-to-many link explicit. A denormalized course-page view can then be generated for fast display.

## Decision process
List entities and identity rules; mark relationship cardinalities; write representative reads and writes; decide what must update atomically; identify copies and repair rules; revisit with workload evidence.

## Connections
The model shapes [[Storage and Retrieval]] because indexes serve query patterns. [[Encoding and Evolution]] determines whether old and new model versions coexist. [[Future of Data Systems]] explains derived read views.
