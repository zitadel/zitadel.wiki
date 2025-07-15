This page contains all the decision records written for Zitadel. The order of the records is descending (oldest record at the bottom).

A template is provided at the [bottom of this page](#template).

***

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
* Impacts: [List of [layers](https://github.com/zitadel/zitadel/wiki/WIP:-Software-Architecture) impacted]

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