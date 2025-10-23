> [!WARNING]
> This guide is slightly outdated and may not represent the state of the art

# Migrating Logic
Sometimes you will need to migrate endpoints that are on v2, v2beta or both. What described down below applies to the most comprehensive case, v2+v2beta migration. For the other 2 cases, you can make a v2-only development, disregarding the translation layer described below.

When you have to migrate `command` or `query` method that is used both by _v2_ and _v2beta_ endpoints, my suggestion is to create proxy methods at the beginning and end of the flow that map the `domain`/`repository` data to the _v2/v2beta_ result model. Here’s a quick summary of the changes:
  1. Implement the `Commander` interface for _v2_ requests. Return a _v2_ response through `command.ResultsToGRPC()` (see [ListOrgsCommand](https://github.com/zitadel/zitadel/blob/7d3ca4b1eba0a2c17c6c40008444c600efa6cb2a/backend/v3/domain/org_list.go#L140))
  2. Make a `command.ResultsToGRPCBeta()` (see [ListOrgsCommand](https://github.com/zitadel/zitadel/blob/7d3ca4b1eba0a2c17c6c40008444c600efa6cb2a/backend/v3/domain/org_list.go#L164)) that takes the `domain` result and converts it to the _v2beta_ result model
  3. Make a `convert` method to translate the _v2beta_ request to _v2_ request. See [convert.OrganizationBetaRequestToV2Request()](https://github.com/zitadel/zitadel/blob/7d3ca4b1eba0a2c17c6c40008444c600efa6cb2a/backend/v3/api/org/v2/convert/org.go#L9)
  4. Make 2 endpoint request receiver methods:
     - [The _main_](https://github.com/zitadel/zitadel/blob/7d3ca4b1eba0a2c17c6c40008444c600efa6cb2a/backend/v3/api/org/v2/org.go#L77) one follows the normal logic: instantiate the needed commands and the invoker
     - [The _beta_](https://github.com/zitadel/zitadel/blob/7d3ca4b1eba0a2c17c6c40008444c600efa6cb2a/backend/v3/api/org/v2/org.go#L99) one translates the request from _v2beta_ to _v2_ and then create the command(s) and the invoker.
     - The _main_ will return the results through `command.ResultsToGRPC()`
     - The _beta_ one will return the results through `command.ResultsToGRPCBeta()`

Since one of the goals of v5 release is to get rid of the beta endpoints, structuring the code this way (i.e. keep the main logic for v2 and apply translation layers at the input and the output) should make the removal of _v2beta_ logic easy.

## Migrating `query` methods
The methods that read from DB (notably those in the `query` package) are generally easy to migrate. The implementation entails:
- Implementing the `Validate()` method from the `Commander` interface. This is mostly achieved by looking at what kind of validation the code in the `query` package is doing.
- Implementing the `Execute()`: since the validation has already been done, it’s mostly a matter of parsing the parameters from the input request and convert them to their DB counterpart (e.g. organization state (active/inactive/removed))
- The `Events()` method should return `nil`
### Parsing parameters
- The gRPC request should be saved into a variable inside the _command_ implementing the `Commander` interface (e.g. [ListOrgsCommand](https://github.com/zitadel/zitadel/blob/7d3ca4b1eba0a2c17c6c40008444c600efa6cb2a/backend/v3/domain/org_list.go#L19))
- The parsing / mapping of the parameters should be done in methods belonging to the _command_ (e.g. [ListOrgCommand.conditions()](https://github.com/zitadel/zitadel/blob/7d3ca4b1eba0a2c17c6c40008444c600efa6cb2a/backend/v3/domain/org_list.go#L87)).
- [A base command](https://github.com/zitadel/zitadel/blob/bb85456dd101282fa76d2e2ad165eed4c8ef61b9/backend/v3/domain/base_command.go#L12) offers some utility methods that can be used to parse recurring gRPC data structures

## Migrating `command` methods
The methods that write to DB (those in the `command` package) are can wildly range in complexity. That depends on:
- The events that the `command` method pushes on the eventstore
- The logic used to generate those events

Just as the methods in `query` package, you may have complex request for which you will need to do some parsing, so refer to that part on how to do it.
What has been described for the `query` package applies here as well. Some details peculiar to the `command` package:

### `Events()`
Implement logic for `Events()` differs based on the initial implementation on the `command` package.
I’ve seen that some logic in the `command` package send 1 event with all needed data (also that from other resources) in it and some other times multiple events are sent.

#### Multiple events being sent
You will see that events pushed into the eventstore by the `command` package method can generally be grouped by resource (e.g. organization, instance, project, user, etc...) and by operation (e.g. update organization, set primary domain etc..). Once you’ve identified these groups, you should create a separate command per resource per operation. Example: updating an organization pushes the following events:
- Organization changed
- Domain added
- Domain set as primary
- Domain removed

For each of these events, you will have to make a separate _command_ implementing the `Commander` interface.
For example, if you’re implementing the update organization, just create draft commands for the domain part: you are not required to implement those, it would be a huge scope creep.

#### One event being sent
In the case in which one event only is being sent, it’s advisable to retrieve all needed data inside the `Events()` method. The method has access to the context and DB through the input parameters (`context` and `CommandOpts`).

In case some data is already retrieve in the `Execute()` method, please save it in the structure so you can re-use it and avoid another DB call.

### `Execute()`
This method holds the logic needed for the command. In my experience, it’s not too complex, as it mostly entails doing some easy DB calls.

Migrating `command` package methods is normally quick.

Migrating `query` package methods is slightly longer because you will need to parse the input queries. This is especially long for `List` requests (e.g. `ListOrganizations`, `ListProjects`). Parsing queries is most of the time a repetitive task. So, I have made a `BaseCommand` that offers utility methods (currently only 1) that can be reused to parse the queries. This command should be added to the command you’re building:
```go
type ListOrgsCommand struct {
	BaseCommand
    // Other data    
}
```


### Returning results
Because `Execute()` only returns an error, returning results has to be done either through `struct ` parameters or functions.

When the result to be returned is trivial and doesn’t need any conversion to its gRPC model (or needs just a cast), just make a `struct` parameter public and save the result in there. A trivial result can be values of the standard package types like an ID (type `string`), a date (`time.Time`), a boolean (`bool`). When there are multiple complex results (e.g. one or more `structs` to return that requires conversion to their gRPC counterpart), please make a function that does the conversion and returns the ready-to-use result.

# Testing
## Tips for integration testing 
- For integration tests, when you want to run the test with and without the relational flag on, use `integration.RelationalTablesEnableMatrix()` to return a testing table with the 2 cases. Then also use `integration.EnsureInstanceFeature()` to set the flag. See example usage:
  - https://github.com/zitadel/zitadel/blob/7d3ca4b1eba0a2c17c6c40008444c600efa6cb2a/internal/api/grpc/org/v2beta/integration_test/org_test.go#L386
  - https://github.com/zitadel/zitadel/blob/7d3ca4b1eba0a2c17c6c40008444c600efa6cb2a/internal/api/grpc/org/v2beta/integration_test/org_test.go#L627

## Tips for unit testing 
- For mocking the DB options, use `dbmock.QueryOptions()`:
  - `dbmock.QueryOptions()`: https://github.com/zitadel/zitadel/blob/7d3ca4b1eba0a2c17c6c40008444c600efa6cb2a/backend/v3/storage/database/dbmock/query_option.go#L9)
  - Usage example: https://github.com/zitadel/zitadel/blob/7d3ca4b1eba0a2c17c6c40008444c600efa6cb2a/backend/v3/domain/org_list_test.go#L332
- Because we are using mocks, it should be possible to parallelize all unit tests

# Linking commands to their gRPC endpoints
The operation of linking the command to the gRPC endpoint is very trivial.

1. Make a new function in `backend/v3/api/org/v2` . It should either be in an existing file, if that is related to the resource you worked on, or in a new one.
2. On the gRPC backend then call it with the feature flag:
```go
if authz.GetFeatures(ctx).EnableRelationalTables {
  // Your function
  // return here
}

// Old command/query logic
```
