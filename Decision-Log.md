This page contains all the decision records written for Zitadel. The order of the records is descending (oldest record at the bottom).

A template is provided at the [bottom of this page](#template).

***

# Architectural patterns of service layer

> [!NOTE]
> This decision log is work in progress.

* Status: proposed
* Deciders: @adlerhurst, ...?
* Consulted: service layer, storage layer
* Date: 2025-08-05
* Impacts: service-layer, storage-layer

## Context and Problem statement

Due to linear scalability issues Zitadel moves from event driven architecture (referred as current architecture) to a architecture which stores the state changes directly to relational tables while still writing events for event sourcing (referred as new architecture). Refer to [this issue](https://github.com/zitadel/zitadel/issues/9599) for additional information.

This decision results in an architectural shift in the service and storage layers of Zitadel. This log consolidates the decisions of architectural patterns used in the service layer (referred as domain logic).

## Decision Drivers

* Extendability
* DevX of service layer
* Simplicity of pattern(s)

## Considered Options

TODO(adlerhurst): summarize https://github.com/zitadel/zitadel/pull/9818

## Decision Outcome

Combination of the following patterns:

* **hexagonal architecture**: The domain package defines objects and behaviors of its dependencies. Details can be found in [the Software architecture wiki chapter](https://github.com/zitadel/zitadel/wiki/Software-Architecture#hexagonal-architecture).
* **repository pattern**: The storage used by the domain is abstracted in the repository pattern. It abstracts the logic of different storage solutions. Details can be found in [the Software architecture wiki chapter](https://github.com/zitadel/zitadel/wiki/Software-Architecture#repository-pattern).
* **Command pattern**: Each operation is kept in a separate command which can be invoked by an API for example. Details can be found in [the Software architecture wiki chapter](https://github.com/zitadel/zitadel/wiki/Software-Architecture#command-pattern).
* **Chain of responsibilities**: The invokers of the command pattern can be chained analog to golang's http middleware. Details can be found in [the Software architecture wiki chapter](https://github.com/zitadel/zitadel/wiki/Software-Architecture#chain-of-responsibility).
* **Functional options**: To not overload function parameters optional parameters are abstracted in [functional options](https://github.com/uber-go/guide/blob/master/style.md#functional-options).

### Positive Consequences

### Negative Consequences

# Repository definitions

* Status: proposed
* Deciders: @adlerhurst, @kkrime, @muhlemmer
* Consulted: service layer, storage layer
* Date: 2025-08-05
* Impacts: service-layer, storage-layer

## Context and Problem statement

During initial implementation of transactional tables there were multiple findings which define the default definitions of repositories. This log should provide clarity for engineers defining or implementing repositories.

## Decision Drivers

* DevX for service layer
* time to implement

## Considered Options

* unified repositories

## Decision Outcome

Chosen option: "unified repositories", because other options would result in worse DevX or take longer to implement.

### Positive Consequences

* Syntax for repositories is simple and therefore DevX for service layer is good.

### Negative Consequences

Needs small refactoring of repositories already defined.

## Pros and Cons of the Options

### unified repositories

Unified repositories with as little exceptions as possible. The unified repository provides the following methods:

* `Get(context.Context, ...database.QueryOption) (*Object, error)`
* `List(context.Context, ...database.QueryOption) ([]*Object, totalResult uint32, error)`
* `Create(ctx context.Context, instance *AddObjectCommand) error`
* `Update(context.Context, database.Condition) (int64, error)`
* `Delete(context.Context, database.Condition) (int64, error)`

Sub repositories provide the following methods:

* `Get(context.Context, ...database.QueryOption) (*InstanceDomain, error)`
* `List(context.Context, ...database.QueryOption) ([]*InstanceDomain, totalResult uint32, error)`
* `Add(context.Context, *AddInstanceDomainCommand) error`
* `Update(context.Context, database.Condition, ...database.Change) (int64, error)`
* `Remove(context.Context, database.Condition) (int64, error)`

* **Good**, because most repositories will look the same and therefore keeps the syntax for storage interaction simple
* **Good**, because only small refactoring required.
* **Bad**, because required parameters like the instance id is not required by a separate parameter

# Relational Tables: Soft vs. Permanent Deletes

* Status: accepted
* Deciders: @adlerhurst, @muhlemmer, @kkrime
* Consulted:
* Date: 2025-07-14
* Impacts: Storage

## Context and Problem statement

During discussion of the relation table model we thought about adding a deleted at column to all objects which allows soft deletes. This is a new feature and currently not represented by the API.

## Decision Drivers

* Future proof
* DevX for API users

## Considered Options

* [Soft deletes](#soft-deletes)
* [Permanent deletes](#permanent-deletes)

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

Adds a `deleted_at` columns on each database table and update this field instead of deleting the row.

* Good, because we could revert deletes
* Bad, ID's would be taken if an object gets deleted and recreated with the same ID which breaks DevX
* Bad, because a lot of workarounds needed to get it working behaving the same as now
* Bad, additional logic needed for house keeping

### Permanent deletes

Delete the rows permanently.

* Good, because the behavior is the same as now
* Good, because SQL provides all the functionality needed out of the box
* Bad, reverting changes would need replaying events (which is currently also not possible)

***

# Template

The template is based on [this template](https://github.com/joelparkerhenderson/architecture-decision-record/tree/main/locales/en/templates/decision-record-template-of-the-madr-project). Having a template does not mean that we have to follow strictly on it for each decision it sometimes makes sense to adjust to your needs. Please make sure to have at least Status, Deciders, Consulted, Date and Impacts.

* Status: [proposed | rejected | accepted | deprecated | … | superseded by <link to decision record>]
* Deciders: [list everyone involved in the decision]
* Consulted: [list everyone consulted before the decision was made] 
* Date: [YYYY-MM-DD when the decision was last updated]
* Impacts: [List of [layers](https://github.com/zitadel/zitadel/wiki/Software-Architecture) impacted]

## Context and Problem statement

[Describe the context and problem statement, e.g., in free form using two to three sentences. You may want to articulate the problem in form of a question.]

## Decision Drivers

[Which criteria were considered?]

## Considered Options

[List of options considered]

## Decision Outcome

Chosen option: "[option 1]", because [justification. e.g., only option, which meets k.o. criterion decision driver | which resolves force force | … | comes out best (see below)].

### Positive Consequences

[List of positive aspects of the decision]

### Negative Consequences

[List of negative aspects of the decision]

## Pros and Cons of the Options

[Each option gets its own sub heading including a detailed description of the option and a list of arguments for or against the option]

### option 1

[some description]

* Good, because ...
* Bad, because ...