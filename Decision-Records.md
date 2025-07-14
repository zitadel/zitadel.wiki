This page contains all the decision records written for Zitadel. The order of the records is descending (oldest record at the bottom).

# Relational Tables: Soft vs. Permanent Deletes

## Context and Problem statement

During discussion of the relation table model we thought about adding a deleted at column to all objects which allows soft deletes. This is a new feature and currently not represented by the API.

## Decision Drivers

* Future proof
* DevX for API users

## Considered Options

* Soft deletes: add `deleted_at` columns and update this field instead of deleting the row.
* Permanet deletes: delete the rows permanently.

## Decision Outcome

The relational table model does permanent deletes because we currently do not support soft deletes and revert afterwards. The events can still be consumed. If we add the possibility in the API to archive objects later we can still implement an `archived_at` column.

### Positive Consequences

* No behavior change
* Development speed
* No changes for API clients

### Negative Consequences

* We cannot revert changes like removal of an instance

## Pros and Cons of the Options

### Soft deletes

* Good, because we could revert deletes
* Bad, ID's would be taken if an object gets deleted and recreated with the same ID which breaks DevX
* Bad, because a lot of workarounds needed to get it working behaving the same as now
* Bad, additional logic needed for house keeping

### Permanent deletes

* Good, because the behavior is the same as now
* Good, because SQL provides all the functionality needed out of the box
* Bad, reverting changes would need replaying events (which is currently also not possible)