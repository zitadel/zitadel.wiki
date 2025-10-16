> [!WARNING]  
> This document is work in progress and therefore objective to change.
>
> This document contains the design descriptions of Zitadel's software architecture. It is valid for relational tables (starting with version 5).

The architecture is split into 3 main topics namely [presentation](#presentation-layer), [service](#service-layer) and [storage](#storage-layer) layer. Detailed information about the topics can be found in separate headings.

These layers follow can different design principles and architectures based on the requirements of each layer.

```mermaid
graph TD
    subgraph "Presentation Layer"
        Console["Console (Angular)"]
        Login["Login (TypeScript)"]
    end

    subgraph "Service Layer"
        API["API (connectRPC, Go)"]
        DomainLogic["Domain Logic"]
    end

    subgraph "Storage Layer"
        Repositories["Repositories"]
        Eventstore
        Queue
    end
    
    subgraph "Database"
        DB["Relational DB (PostgreSQL)"]
    end

    Console -- "connectRPC" --> API
    Login -- "connectRPC" --> API
    API -- "uses" --> DomainLogic
    DomainLogic -- "uses" --> Repositories
    DomainLogic -- "triggers" --> Queue
    DomainLogic -- "writes" --> Eventstore
    Repositories -- "SQL" --> DB
    Eventstore -- "SQL" --> DB
    Queue -- "SQL" --> DB
```

# Presentation layer

UI to interact with Zitadel. It interacts with the API provided by the [service layer](#service-layer)

## Deliverables

* console (angular)
* typescript login (login v2)

# Service layer

Implements the API to interact with Zitadel. It provides the domain logic of Zitadel.

## Deliverables

* API definitions (proto)
* server implementation of the proto API definitions (golang)
* logic which interacts with the [storage layer](#storage-layer) (domain logic)

## Storage interaction

The interaction with the storage follows the [repository pattern](#repository-pattern). It's abstracted by a repository per object (including sub resources).

# Storage layer

Abstraction of the database to fulfill API requests.

## Deliverables

* implementation of interfaces defined by the [service layer](#service-layer) which interact with different types of storage.
* database migrations
* eventstore abstraction and implementation
* queue abstraction and implementation

## Relational Tables

Zitadel v5 and newer store and retrieve data in relational tables. The storage implements the repositories defined by the service layer.

## Events

Zitadel v5 and newer store events for auditing instead of source of truth. Events are stored in the same transaction as manipulations on database rows are made. The [service layer](#service-layer) defines the events and the storage layer is responsible for storing the data.

The events are appended to a database table which ensures ordering of the events like in versions previous v5 but does not provide the sequence field to strictly order events on an aggregate id. The ordering is guaranteed on a global level.

An event consists of:

* an event type (e.g. `user.added`)
* the payload of the event as JSON
* information about the actor who triggered the event

## Queue

The queue is used to execute tasks in an [event driven](#event-driven) fashion. It allows creating tasks and subscribing to task topics. For example, sending a notification to a user during login is handled by the queue.

# Patterns

## Repository pattern

Abstraction to interact with a storage like a database. The domain logic uses repositories as intermediate to talk to storage implementations.

Standard implementations of this pattern often define each use case to query or write data in separate methods. The repositories used in Zitadel are more generic, they do not provide a method for each use case and therefore give more flexibility to the domain logic. This is achieved by the following types:

* [database.QueryExecutor](https://github.com/zitadel/zitadel/blob/main/backend/v3/storage/database/database.go#L49): Is the abstraction of any sort of SQL connection, be it a pool, client or transaction.
* [`QueryOpts`](https://github.com/zitadel/zitadel/blob/main/backend/v3/storage/database/query.go#L89): Allows to specify a result set. Imagine everything written after the `FROM <table_name>` in SQL.
* [`QueryOption`](https://github.com/zitadel/zitadel/blob/main/backend/v3/storage/database/query.go#L3): The domain logic uses the implementations of `QueryOption` to set the fields of `QueryOpts`.
* [`database.Condition`](https://github.com/zitadel/zitadel/blob/main/backend/v3/storage/database/condition.go#L7): Is used to filter result sets. It's used to build the SQL `WHERE` clauses
* [`database.Change`](https://github.com/zitadel/zitadel/blob/main/backend/v3/storage/database/change.go#L12): describes which column is updated and how.

A basic repository provides the following methods:

### Get

Returns exactly one object. If no or multiple objects were found based on the given criteria an error is returned.

```go
type Repository[T any] interface {
    Get(context.Context, database.QueryExecutor, ...database.QueryOption) (*T, error)
}
```

### List

Returns 0 or more objects. If no object was found an empty response is returned.

```go
type Repository[T any] interface {
    List(context.Context, database.QueryExecutor, ...database.QueryOption) ([]*T, error)
}
```

### Create

Inserts the data into the storage. The storage is responsible for data integrity and uniqueness, if these checks fail an error is thrown.

It should set data which are computed by the database.

```go
type Repository[T any] interface {
    Create(context.Context, database.QueryExecutor, *T) error
}
```

### Update

Partially updates data on given criteria and returns the amount of datasets changed. The storage is responsible for data integrity and uniqueness, if these checks fail an error is thrown.

```go
type Repository[T any] interface {
    Update(context.Context, database.QueryExecutor, database.Condition, ...database.Change) (int64, error)
}
```

### Delete

Permanently deletes data on given criteria. The storage is responsible for data integrity and uniqueness, if these checks fail an error is thrown.

```go
type Repository[T any] interface {
    Delete(context.Context, database.QueryExecutor, database.Condition) (int64, error)
}
```

### ...Column

Each column which is available on the database can be accessed through the corresponding `<FieldName>Column()`-method. It is used for building queries, for example to specify sorting of the result set. To keep the repositories clean it is abstracted in a separate interface which is inherited by the repository.

```go
type repositoryColumns interface {
    InstanceIDColumn() database.Column
    IDColumn() database.Column
}

type Repository[T any] interface {
    repositoryColumns
}
```

Additionally to the columns the primary key of the table is specified through the `PrimaryKeyColumns()`-method.

```go
type repositoryColumns interface {
    PrimaryKeyColumns() []database.Column
}
```

### ...Condition

The repository defines which and how fields can be filtered. The domain logic MUST never define custom `database.Condition`s outside a repository interface. Depending on the use case a method can provide a set of filter operations but it does not have to if it doesn't make sense.
To keep the repositories clean it is abstracted in a separate interface which is inherited by the repository.

```go
type repositoryConditions interface {
    InstanceIDCondition(instanceID string) database.Condition
    NameCondition(op database.TextOperation, name string) database.Condition
}

type Repository[T any] interface {
    repositoryConditions
}
```

To make Primary key lookups easier a `PrimaryKeyCondition(...)`-method allows to filter by the primary key columns. If there are multiple columns the conditions are combined using `database.And`.

```go
type repositoryConditions interface {
    PrimaryKeyCondition(/*one parameter per column*/) database.Condition
}
```

### Field changes

The repository defines which changes are allowed and what data needed. The domain logic MUST never define custom `database.Change`s outside a repository interface.
To keep the repositories clean it is abstracted in a separate interface which is inherited by the repository.

```go
type repositoryChanges interface {
    SetName(name string) database.Change
}

type Repository[T any] interface {
    repositoryChanges
}
```

### Special cases

There are cases where the methods mentioned above do not make sense or not enough. Examples are

#### Set

[Creates](#create) or overwrites the existing data by the given object. it is also known as upsert.

It should set data which are computed by the database.

```go
type Repository[T any] interface {
    Set(context.Context, database.QueryExecutor, *T) error
}
```

#### Load_SubResource_

If objects contain sub resources the repository can define a method `Load<SubResource>()`. When this method is called the repository MUST include the sub resource in the result set.

This is useful if the domain logic wants to filter objects based on sub resources. A use case in Zitadel is getting the instance by a domain name or users by metadata.

```go
type Repository[T any] interface {
    LoadDomains() Repository[T] 
}
```

After calling the method it is safe to use conditions of the repository of the sub resource because the tables are joined in the repository implementation.

#### Polymorphic objects

For polymorphic objects like `User` repositories provide methods to work with manifestations of the object. The methods return repositories the these manifestations. Querying these objects SHOULD not be part of the repositories representing a manifestation. The base repository SHOULD still provide functionality to do operations on global fields. 

```go
type Repository[T any] interface {
    Get(context.Context, database.QueryExecutor, ...database.QueryOption) (*T, error)
    List(context.Context, database.QueryExecutor, ...database.QueryOption) ([]*T, error)
    Update(context.Context, database.QueryExecutor, database.Condition, ...database.Change) (int64, error)
    Delete(context.Context, database.QueryExecutor, database.Condition) (int64, error)

    ManifestationA() ManifestationARepository
    ManifestationB() ManifestationBRepository
}

type ManifestationARepository interface {
    manifestationAColumns
    manifestationAChanges
    manifestationAConditions
    Update(context.Context, database.QueryExecutor, database.Condition, ...database.Change) (int64, error)
    Delete(context.Context, database.QueryExecutor, database.Condition) (int64, error)
}
```

### Example repository

The [OrganizationRepository](https://github.com/zitadel/zitadel/blob/main/internal/query/organization.go) is a good example to get started. It provides the basic methods including sub resources.

## Event driven

The event-driven pattern is used for asynchronous communication between different parts of the system. When a significant action occurs (e.g., a user should get notified), an event is published. Other parts of the system can subscribe to these events and react accordingly (e.g., by sending a notification). This decouples components and improves scalability and resilience.

## Hexagonal architecture

This is work in progress. We DO intend to adjust the original pattern.

The domain package defines the structs and all other packages must use these definitions. The other packages still can extend the structs to fulfill their purpose. 

https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/hexagonal-architecture.html

## Command pattern

This is work in progress. We DO intend to adjust the original pattern.

https://refactoring.guru/design-patterns/command

## Chain of responsibility

This is work in progress. We DO intend to adjust the original pattern.

https://refactoring.guru/design-patterns/chain-of-responsibility

## Singleton

This is work in progress. We do not intend to change any behavior of the original pattern.

https://refactoring.guru/design-patterns/singleton

# Inheritance

Data like settings can be inherited through multiple levels in Zitadel. 

0. System: defined in configuration
1. Instance: can partially overwrite system settings
2. Organization: can partially overwrite system or instance settings
3. ...

To achieve inheritance on such objects we create a row in the database with an empty instance id and no organization id for system, am existing instance id and no organization id for instance and existing instance and organization ids for organization.

If an inherited instance object gets manipulated it is also reflected on org objects except if the organization has a custom overwrite for this field.

# Project structure

Overview of the file and folder structure of ZITADEL.

Files and folders not mentioned on this level are used for build pipelines, dev environments or github specific files.

## - cmd

Code for the `zitadel`-cli. It is the main entry point for the ZITADEL server.

## - console

The ZITADEL Console is the GUI to manage resources of ZITADEL. It is a single page application written in Angular.

## - docs

Code and content of [the ZITADEL docs page](https://zitadel.com/docs). It is a docusaurus project.

## - backend

Zitadel server implementation.

### -- api

Implementation of the API server. The services map the requests and responses to / from domain objects and calls the domain logic to fulfill a request.

### -- domain

Contains the domain logic of Zitadel. e.g. managing instances.

### -- storage

#### --- cache

Provides an abstraction for different caching providers.

##### ---- connector

Different adapters of the [cache](#----cache) interfaces.

#### --- database

Provides SQL dialect abstractions.

##### ---- dialect

SQL dialect specific implementations and migrations.

##### ---- repository

Implements the repositories defined in the [domain](#---domain) logic.

#### --- eventstore

Abstraction to write events on data manipulation.

### -- telemetry

Connectors to provide insights into a running Zitadel system. 

#### --- logging

Printing to standard out.

#### --- metric

Monitoring runtime statistics.

#### --- tracing

Writing distributed traces.


## - api

Protobuf API contracts.

## - load-test

Code to run load tests against Zitadel APIs.