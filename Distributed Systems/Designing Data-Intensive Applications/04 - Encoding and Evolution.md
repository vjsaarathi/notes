---
tags:
  - ddia
  - serialization
  - schemas
  - compatibility
  - distributed-systems
  - encoding-and-evolution
source-chapter: 4
aliases:
  - 'Encoding and Evolution'
---
# Encoding and Evolution

Data formats are contracts across time. A program writes bytes today; another version may read them months later. Good formats let applications change without requiring every service and stored record to update at once.

## Durable formats
Language-native serialization can couple data to one language, class layout, or runtime. Durable formats make types, fields, and compatibility expectations explicit. Text is inspectable but verbose; binary formats can be compact and schema-aware.

Formats such as Protocol Buffers and Avro use stable field identity and type information. Never reuse a removed field identifier for a different meaning: old bytes may parse successfully but become wrong.

## Compatibility
- **Backward:** new code reads old data.
- **Forward:** old code can read new data, often by ignoring unknown fields.
- **Full:** both directions hold under the format's rules.

Removing required fields, changing meaning, or narrowing types can break a reader even if parsing succeeds.

## Rolling deployment
Old and new versions coexist during rolling deployment. A safe migration often follows **expand and contract**:
1. Deploy readers that tolerate both representations.
2. Begin writing the new representation while preserving old-reader needs.
3. Backfill historical records gradually and observe errors.
4. Wait for old code and old data to disappear.
5. Remove compatibility paths in a later release.

## Dataflow paths
A database contains records written by many generations. RPC callers and callees deploy independently. Messages may be consumed long after production. Define behavior for unknown fields, missing values, defaults, and invalid records. Missing may mean absent, or simply “not understood by an old reader.”

## Example: currency field
An application stores price in cents. A new release supports multiple currencies. Renaming to price while changing units risks mixing dollars and cents. Add amount-in-minor-units and currency, teach readers both forms, write both temporarily, backfill, then retire the old field.

## Checklist
Are identifiers stable? Can readers ignore unknown fields? What does missing mean? Can versions coexist? How are historical records verified? Are units and precision preserved?

## Connections
Evolution supports [[Reliability, Scalability, Maintainability]] and matters for long-lived logs in [[Stream Processing]]. Replicated nodes may run different versions, linking compatibility to [[Replication]].
