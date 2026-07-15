# Confluent Cloud Rekey Requirement

## Purpose

Define the vendor requirement for handling source tables that either:

- do not have a primary key, or
- have a primary key that is not suitable for downstream processing.

This capability is required because the SQL Server sink connector needs a stable key in order to correctly apply update and delete events.

## Current Architecture

1. Source systems publish change events through CDC source connectors in Confluent Cloud.
2. Kafka topics are transformed and flattened with Flink SQL statements.
3. The resulting events are written to SQL Server through a sink connector.

## Problem Statement

Some source tables cannot be migrated correctly with the current pattern because:

- the source table has no primary key,
- the source primary key is not unique from a business perspective,
- the source primary key is not the key expected by the target model, or
- the key is lost or changed during Flink SQL transformation.

Without a usable key, the SQL Server sink connector cannot reliably perform upsert or delete operations.

## Requirement Summary

The vendor must provide a configurable rekeying solution in Confluent Cloud that enables the pipeline to process tables whose source primary keys are missing or not fit for purpose, while preserving correct insert, update, and delete semantics in the SQL Server target.

## Functional Requirements

### 1. Key Assessment

The solution must support identification and classification of source tables as:

- **Standard key**: source primary key is usable as-is.
- **Alternate key**: a different business key or composite key must be used.
- **Unsupported key**: no stable unique key exists, so update/delete processing cannot be safely supported.

### 2. Configurable Rekeying

The solution must allow a table-specific key definition without requiring source schema changes.

The vendor must support the following options:

- use the source primary key as-is,
- override the source primary key with one or more configured columns,
- build a composite key from multiple columns,
- preserve the configured key through Flink SQL transformations and into the sink connector.

If a table has no deterministic and stable unique key, the solution must not invent a non-repeatable key for update/delete processing. Instead, the table must be flagged as unsupported or handled through an agreed exception path.

### 3. Update and Delete Support

For every supported table, the solution must ensure that:

- update events reach SQL Server with the correct key,
- delete events reach SQL Server with the correct key,
- the sink connector can apply the change to the intended target row,
- the key used by the sink connector remains stable across the full CDC to Flink to sink flow.

### 4. Transformation Compatibility

The rekeying approach must be compatible with existing Flink SQL flattening logic and must:

- support flattened target schemas,
- preserve key fields required by the sink connector,
- allow derived or renamed payload columns without losing the key definition,
- work with the current Confluent Cloud managed services approach.

### 5. Operational Controls

The solution must provide:

- table-level configuration for key strategy,
- validation before deployment or initial load to detect invalid key definitions,
- clear error handling for unsupported tables,
- monitoring and logging for key-related processing failures.

## Non-Functional Requirements

- The solution must be configurable per table and reusable across multiple source systems.
- The solution must minimize impact on existing CDC connector, Flink SQL, and sink connector patterns.
- The solution must be auditable so that the effective key definition for each table can be traced.
- The solution must support production operations in Confluent Cloud without requiring custom unmanaged infrastructure unless explicitly approved.

## Expected Vendor Deliverables

The vendor should provide:

1. A proposed target design for rekeying within the Confluent Cloud architecture.
2. The recommended implementation approach for CDC topics, Flink SQL processing, and SQL Server sink integration.
3. A configuration model for defining alternate or composite keys per table.
4. The handling approach for tables that have no valid deterministic key.
5. Deployment, monitoring, and operational support guidance.
6. Test evidence showing insert, update, and delete behavior for supported table types.

## Acceptance Criteria

The requirement will be considered met when:

- a source table with a valid existing primary key can be processed end-to-end without change,
- a source table with an alternate business key can be processed by configuration,
- a source table requiring a composite key can be processed by configuration,
- update and delete events are correctly applied in SQL Server for supported tables,
- unsupported tables are detected and reported clearly before production use,
- the implemented approach works with the existing Confluent Cloud, Flink SQL, and SQL Server sink pattern.

## Assumptions and Constraints

- Confluent Cloud is the target platform.
- CDC source connectors, Flink SQL, and SQL Server sink connectors remain the core integration pattern.
- The requirement is focused on key management needed for downstream upsert/delete behavior.
- Any table without a stable deterministic key cannot safely support full update/delete semantics unless the business defines an acceptable alternate key.