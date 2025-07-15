This page gives an overview of the file and folder structure of Zitadel >= v5. It is currently work in progress.

# Overview

The root of the project is split into the following subcategories. 

Files and folders not mentioned on this level are used for build pipelines, dev environments or github specific files.

# cmd

Code for the `zitadel`-cli.

# console

GUI to manage resource of Zitadel.

# login

Login interface of Zitadel. It provides functionality like graphical login masks.

# docs

Code and content of [the Zitadel docs page](https://zitadel.com/docs).

# backend

Zitadel server implementation.

## api

Implementation of the API server. The services map the requests and responses to / from domain objects and calls the domain logic to fulfill a request.

## domain

Contains the domain logic of Zitadel. e.g. managing instances.

## storage

### cache

Provides an abstraction for different caching providers.

#### connector

Different adapters of the [cache](#cache) interfaces.

### database

Provides SQL dialect abstractions.

#### dialect

SQL dialect specific implementations and migrations.

#### repository

Implements the repositories defined in the [domain](#domain) logic.

### eventstore

Abstraction to write events on data manipulation.

## telemetry

Connectors to provide insights into a running Zitadel system. 

### logging

Printing to standard out.

### metric

Monitoring runtime statistics.

### tracing

Writing distributed traces.


# api

Protobuf API contracts.

# load-test

Code to run load tests against Zitadel APIs.