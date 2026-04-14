This page contains all the decision records written for Zitadel. The order of the records is descending (oldest record at the bottom).

A template is provided at the [bottom of this page](#template).

***

# Settings & Policies Read: Merge Responsibility

* Status: draft
* Deciders: @vitorbari
* Consulted: [TBD]
* Date: 2026-04-09
* Impacts: Service-Layer, Storage-Layer

## Context and Problem Statement

The new v2 settings endpoints need to return merged values across the scope hierarchy (instance → organization). The `zitadel.settings` table stores one row per scope per setting type, with a partial JSONB `settings` column — only explicitly set fields are present.

No merging happens anywhere in the current codebase. The question is where it should live: in the Querier (Go), in the repository (Go) or in the repository (SQL).

### Use cases

1. **Management** (`GetBrandingSettings`, etc.) — Returns merged values **with per-field source tracking**. When called with an org ID, fields are merged across scopes and each field indicates its origin (`SOURCE_INSTANCE` or `SOURCE_ORGANIZATION`). When called at instance level (no org ID), no merge is needed — the instance row is returned directly.

2. **Effective** (`GetEffectiveSettings`) — Returns only the resolved values, no source tracking. Called by the hosted login. Latency-sensitive.

### Example: Branding with partial org override

An instance defines branding with nested theme objects. An organization overrides only `primaryColor` and `logoUrl` within `lightTheme`, inheriting everything else.

**Instance row** (`organization_id IS NULL`):
```json
{
  "lightTheme": {
    "primaryColor": "#5469D4",
    "backgroundColor": "#FFFFFF",
    "warnColor": "#FF4444",
    "textColor": "#1A1A1A",
    "logoUrl": "https://instance.example.com/logo.svg",
    "iconUrl": "https://instance.example.com/icon.svg"
  },
  "darkTheme": {
    "primaryColor": "#7B8CDE",
    "backgroundColor": "#1A1A2E",
    "warnColor": "#FF6B6B",
    "textColor": "#E0E0E0",
    "logoUrl": "https://instance.example.com/logo-dark.svg",
    "iconUrl": "https://instance.example.com/icon-dark.svg"
  },
  "themeMode": 1,
  "fontUrls": ["https://instance.example.com/font.woff2"]
}
```

**Organization row** (`organization_id = 'org-123'`) — only overridden fields:
```json
{
  "lightTheme": {
    "primaryColor": "#00A86B",
    "logoUrl": "https://org123.example.com/logo.svg"
  }
}
```

**Merged result** — effective values with per-field sources:
```json
{
  "settings": {
    "lightTheme": {
      "primaryColor": "#00A86B",
      "backgroundColor": "#FFFFFF",
      "warnColor": "#FF4444",
      "textColor": "#1A1A1A",
      "logoUrl": "https://org123.example.com/logo.svg",
      "iconUrl": "https://instance.example.com/icon.svg"
    },
    "darkTheme": {
      "primaryColor": "#7B8CDE",
      "backgroundColor": "#1A1A2E",
      "warnColor": "#FF6B6B",
      "textColor": "#E0E0E0",
      "logoUrl": "https://instance.example.com/logo-dark.svg",
      "iconUrl": "https://instance.example.com/icon-dark.svg"
    },
    "themeMode": 1,
    "fontUrls": ["https://instance.example.com/font.woff2"]
  },
  "sources": {
    "lightTheme": {
      "primaryColor": "SOURCE_ORGANIZATION",
      "backgroundColor": "SOURCE_INSTANCE",
      "warnColor": "SOURCE_INSTANCE",
      "textColor": "SOURCE_INSTANCE",
      "logoUrl": "SOURCE_ORGANIZATION",
      "iconUrl": "SOURCE_INSTANCE"
    },
    "darkTheme": {
      "primaryColor": "SOURCE_INSTANCE",
      "backgroundColor": "SOURCE_INSTANCE",
      "warnColor": "SOURCE_INSTANCE",
      "textColor": "SOURCE_INSTANCE",
      "logoUrl": "SOURCE_INSTANCE",
      "iconUrl": "SOURCE_INSTANCE"
    },
    "themeMode": "SOURCE_INSTANCE",
    "fontUrls": "SOURCE_INSTANCE"
  }
}
```

The effective use case returns only the `settings` object without `sources`.

The merge must be **deep** — a shallow merge on `lightTheme` would replace the entire object, losing inherited fields like `backgroundColor` and `warnColor`.

## Decision Drivers

* Performance — query count and latency, especially for the effective path
* Separation of concerns — merging is business logic; where should it live?

## Considered Options

* **Option A** — Querier merges in Go
* **Option B** — Repository merges in SQL
* **Option C** — Repository merges in Go

## Decision Outcome

TBD

### Positive Consequences

TBD

### Negative Consequences

TBD

## Pros and Cons of the Options

### Option A — Querier Merges in Go

The repository returns one row per scope. The Querier fetches the relevant rows and deep-merges in Go. Source tracking comes as a byproduct: whichever scope provided a non-nil value is the source.

```go
func (q *GetBrandingSettings) Execute(ctx, opts) error {
    repo := opts.BrandingSettingsRepo()

    instSettings := repo.Get(ctx, db, instanceCondition)

    if orgID == nil {
        // Instance-level — no merge needed
        q.result = instSettings
        return nil
    }

    // Org-level — fetch overrides and deep merge
    orgSettings := repo.Get(ctx, db, orgCondition)
    q.result, q.sources = deepMerge(orgSettings, instSettings)
    return nil
}
```

* Good, because the repository interface doesn't change
* Good, because merging is in Go — easy to unit test with mock repositories
* Good, because deep merge on nested structs is natural with pointer fields (nil = not set)
* Bad, because org-level requests require 2 queries (though both can run in parallel); instance-level needs only 1
* Bad, because the effective path pays the same multi-query cost when an org ID is provided

### Option B — Repository Merges in SQL

The repository exposes a new method that deep-merges across scopes in a single query, returning effective values and per-field sources.

Because the JSONB contains nested objects, the query must address each leaf field individually:

```sql
SELECT
  -- Effective values
  jsonb_build_object(
    'lightTheme', jsonb_build_object(
      'primaryColor',    COALESCE(org.settings#>'{lightTheme,primaryColor}',    inst.settings#>'{lightTheme,primaryColor}'),
      'backgroundColor', COALESCE(org.settings#>'{lightTheme,backgroundColor}', inst.settings#>'{lightTheme,backgroundColor}'),
      -- ... every leaf field in every nested object
    ),
    'themeMode', COALESCE(org.settings->'themeMode', inst.settings->'themeMode')
  ) AS merged,

  -- Sources: parallel structure
  jsonb_build_object(
    'lightTheme', jsonb_build_object(
      'primaryColor',    CASE WHEN org.settings#>'{lightTheme,primaryColor}'    IS NOT NULL THEN 'org' ELSE 'instance' END,
      'backgroundColor', CASE WHEN org.settings#>'{lightTheme,backgroundColor}' IS NOT NULL THEN 'org' ELSE 'instance' END,
      -- ... mirrors every field above
    ),
    'themeMode', CASE WHEN org.settings->'themeMode' IS NOT NULL THEN 'org' ELSE 'instance' END
  ) AS sources

FROM zitadel.settings inst
LEFT JOIN zitadel.settings org
  ON org.instance_id = inst.instance_id
  AND org.organization_id = $2
  AND org.type = inst.type
WHERE inst.instance_id = $1
  AND inst.organization_id IS NULL
  AND inst.type = 'branding';
```

* Good, because one query per request regardless of scope
* Bad, because every leaf field in nested JSONB must be listed explicitly — tightly coupled to the schema
* Bad, because source tracking doubles the query
* Bad, because merging logic requires integration tests with a real database

### Option C — Repository Merges in Go

The repository exposes separate methods for raw and merged access. Merging is done in Go within the repository layer, using `Get` internally to fetch rows per scope, then deep-merging with pointer fields. The merge strategy (scope order) is passed as a parameter.

```go
// Repository interface per setting type
type BrandingSettingsRepository interface {
    // Set persists settings for a specific scope
    Set(ctx, db, settings) error
    // Get returns the raw row for a single scope
    Get(ctx, db, ...opts) (*BrandingSettings, error)
    // GetMerged returns deep-merged settings across scopes, with per-field sources
    GetMerged(ctx, db, ...opts) (*BrandingSettings, *BrandingSettingsSources, error)
    // List returns all rows matching the filter
    List(ctx, db, ...opts) ([]*BrandingSettings, error)
}
```

The merge strategy defines the scope hierarchy as an ordered list of conditions. Each scope is fetched via `Get` and merged in order — later scopes override earlier ones:

```go
// MergeStrategy defines the order of scopes to merge, from lowest to highest priority.
// Example: Instance → Organization (org fields override instance fields)
type MergeStrategy []Condition

// Current: settings only support instance → organization
strategy := MergeStrategy{instanceCondition, orgCondition}

// Future: if settings are extended to project/application scopes
strategy := MergeStrategy{instanceCondition, orgCondition, projectCondition, appCondition}
```

The Querier calls `GetMerged` for both management and effective use cases, keeping the Querier thin:

```go
func (q *GetBrandingSettings) Execute(ctx, opts) error {
    repo := opts.BrandingSettingsRepo()

    strategy := MergeStrategy{instanceCondition, orgCondition}
    q.result, q.sources = repo.GetMerged(ctx, db, strategy)
    return nil
}
```

`GetMerged` internally calls `Get` per scope in the strategy and deep-merges in Go — same logic as Option A, but encapsulated in the repository.

* Good, because the Querier stays thin, it doesn't need to know about scope hierarchies or merging
* Good, because merging is in Go, easy to test
* Good, because `GetMerged` can accept a merge strategy, making it extensible to new scope levels
* Good, because the repository interface is clean: `Get` for raw, `GetMerged` for resolved
* Bad, because org-level requests still require 2 queries internally (though both can run in parallel)


***

# Error handling and API error representation

* Status: accepted
* Deciders: @livio-a
* Consulted: @vitorbari, @adlerhurst, @peitnermax
* Date: 2026-04-01
* Impacts: API (prev. service layer), internal (prev. presentation layer) and external clients

## Context and Problem Statement
ZITADEL currently lacks a stable, machine-readable error catalog. Clients rely on generated IDs and translated strings, which prevents programmatic reactions to specific states (e.g., "User Locked" vs. "Password Expired"). As we refactor the domain logic for v3, we require a system that is self-documenting, protocol-agnostic, and secure.
See also:
- https://github.com/zitadel/zitadel/issues/6305
- https://github.com/zitadel/zitadel/issues/11841
- https://github.com/zitadel/zitadel/issues/8608
- https://github.com/zitadel/zitadel/issues/1641
- https://github.com/zitadel/zitadel/issues/4393
- https://github.com/zitadel/zitadel/issues/5797

## Decision Drivers
* **Domain Isolation:** Business logic must remain "Pure Go" and agnostic of gRPC/Connect/Protobuf types.
* **Action-Oriented Granularity:** Unique error codes should reflect different logic failure cases and only be created if a client must take a different programmatic action. 
* **Developer Experience (DX):** Slugs must be human-readable and easy to filter in logs.
* **Client Sovereignty:** The backend provides the "Fact" (Slug); the client owns the translation/UI.

## Research and Comparisons
Before selecting the slug-based approach, we compared several industry-standard error patterns: 

| Pattern                              | Example                                                      | Reference                                                    | Pros                                                     | Cons                                                        |
|--------------------------------------|--------------------------------------------------------------|--------------------------------------------------------------|----------------------------------------------------------|-------------------------------------------------------------|
| **Alphanumeric Codes**               | `23505`                                                      | [PostgreSQL Error Codes](https://www.postgresql.org/docs/current/errcodes-appendix.html)<br>[Twilio Error Directory](https://www.twilio.com/docs/api/errors) | Extremely compact; stable; can be categorized            | Requires external documentation; zero context.              |
| **RFC 7807**                         | `{"type": "/..."}`                                           | [RFC 7807: Problem Details](https://datatracker.ietf.org/doc/html/rfc7807) | Standardized REST format; provides documentation URIs.   | Verbose; awkward mapping to gRPC/Connect.                   |
| **Flat Slugs**                       | `invalid_client`                                             | [OAuth2](https://datatracker.ietf.org/doc/html/rfc6749#section-5.2) / [OIDC Core](https://openid.net/specs/openid-connect-core-1_0.html#AuthError) | Human-readable; industry standard for Auth.              | Can lead to collisions as the API surface grows.            |
| **Namespaced Slugs**                 |  `auth/user-not-found` `user.not_found`                                             | [Firebase Admin  API](https://firebase.google.com/docs/auth/admin/errors) | Context-aware; easy to filter in logs; self-documenting. | Requires naming governance.                                 |
| **Hierarchical /Multi fields slugs** | Auth.User.Locked<br><br>code: badRequest<br>innererror: {code: badRequestUncategorized}<br><br>code: invalid_number<br>type: card_error<br> | [Microsoft Graph API](https://learn.microsoft.com/en-us/graph/workbook-error-codes)<br><br>[Stripe Error Codes](https://docs.stripe.com/error-codes) <br><br>[Sentry](https://develop.sentry.dev/backend/issue-platform/) | High backward compatibility; deep technical detail       | too rigid and deep<br><br>might require checking two fields |

## Decision Outcome
While some providers (Stripe, Microsoft) use single-word codes, they typically rely on nested JSON objects or "Error Types" to provide context. To remain protocol-agnostic (gRPC/Connect) and log-friendly, ZITADEL V3 flattens this context into the slug itself (resource.state). This ensures that the error is self-contained and requires no "digging" through metadata to understand the core failure.
### Positive Consequences
* **Clean Domain:** Business logic remains 100% transport-agnostic.
  * No Protobuf dependencies in business logic.
  * Centralized mapping logic in a single interceptor.
  * Decouples the domain logic and API from the UI's language requirements.
* **Type-Safe Metadata:** Use of Go structs for details prevents "magic string" metadata in the backend.
* **Automated Discovery:** Slugs can be extracted via static analysis to generate a public Error Catalog.

### Negative Consequences
* **Translation Responsibility:** Shifting to slugs requires clients (e.g., Login UI, Console) to manage their own translation maps.
* **Slug Governance:** Requires strict CI enforcement to prevent slug collisions. A slug must only be defined once to represent the unique meaning. (It can be used across different domain functions as long as the meaning stays the same)

### Naming and Terminology
To ensure consistency the following definitions and format will be introduced for errors on the API, the following definitions are enforced for errors:
* **Status Code (gRPC/Connect):** The high-level classification (e.g., `InvalidArgument`, `NotFound`). Used by transport layers for generic retry/fail logic. 
* **Slug (The ID):** The stable, two-part string (e.g., `user.not_found`). This is the **primary key** for the API error. It is stored in the `zerrors.ID` field and mapped into the error details (see below). 
  * **Part 1 (Resource):** The entity being acted upon (e.g., user, member, password, session).
  * **Part 2 (State):** The logic failure (e.g., not_found, locked, invalid, policy_violation).
* **Message:** The developer-facing English description. It is **not** for programmatic logic, but serves as a human-readable reference. Clients are encouraged **not** to present this to their end-users, but rather use their own translation logic based on the slug.
* **Details:** Structured, machine-readable facts (e.g., field name, resource ID, `violation: "already_used"`) provided via a custom type, which includes the slug.

**Example**
Below is an example on how this would look like for connectRPC/grpc clients (json representation for display purposes) as well as the same example for a REST client (using the connectRPC server):
```json
{
  "code": 6,
  "message": "the username is already taken (user.already_exists)",
  "details": [ 
    {
      "@type": "type.googleapis.com/zitadel.v2.ErrorDetail",
      "slug": "user.already_exists",
      "message": "the username is already taken",
      "details": {
        "fields": {
          "username": { "string_value": "test" }
        }
      }
    }
  ]
}
```

```json
{
  "code": "already_exists",
  "message": "the username is already taken (user.already_exists)",
  "details": [
    {
      "type": "zitadel.v2.ErrorDetail",
      "value": "ChN1c2VyLmFscmVhZHlfZXhpc3RzEh10aGUgdXNlcm5hbWUgaXMgYWxyZWFkeSB0YWtlbhoUChIKCHVzZXJuYW1lEgYaBHRlc3Q",
      "debug": {
        "slug": "user.already_exists",
        "message": "the username is already taken",
        "details": {
          "username": "test"
        }
      }
    }
  ]
}
```

This allows clients to read the details and access the slug and possible details:
```go 
st := status.Convert(err)
for _, detail := range st.Details() {
    if t, ok := detail.(*zitadelv2.ErrorDetail); ok {
        fmt.Println(t.Slug) // "user.already_exists"
    }
}
```

```js
if (err instanceof ConnectError) {
  const detail = err.findDetail(ErrorDetail);
  console.log(detail.slug); // "user.already_exists"
}
``` 

### Expilcit vs Opaque
The granularity of the slug is determined not only by the action to be taken by the caller, but also are influenced by the security context of the endpoint and the intended caller. The slug must be as explicit as possible / needed (`user.locked`, `user.inactive`, `code.invalid`, `code.expired)`, but in case it would leak sensitive information directly accessible to an unprivileged caller, it must remain hidden and an opaque slug (`user.invalid`, `code.invalid`) must be returned to prevent account enumeration or metadata leakage.

### Short overview of possible slugs
| **Category**    | **Resource** | **Slugs**                                                    |
|-----------------|--------------|--------------------------------------------------------------|
| **Identity**    | user         | user.not_found, user.locked, user.inactive, user.initial, user.invalid |
| **Credentials** | password     | password.invalid, password.invalid_current, password.policy_violation |
| **Security**    | code, mfa    | code.invalid, mfa.required, mfa.invalid                      |
| **Session**     | session      | session.not_found, session.invalid_token, session.limit_exceeded |
| **Permissions** | **auth**     | auth.permission_denied                                       |

## Implementation Plan

### Immediate actions
1. **zerrors Update:** Extend `zerrors.Error` with `Slug Slug` and `Details []interface{}`.
2. **Domain Constants:** Define slugs as typed constants in the v3 domain packages.
3. **Smart Interceptor:** Implement a ConnectRPC/gRPC interceptor that:
   * Maps the `Slug` to `ErrorDetails` message (new v2 version).
   * Transpiles Go detail structs into the `ErrorDetails` as well.
4. **API Documentation:** Add / Update endpoints with possible errors / slugs and their description.
5. **Client Guidance:** Update frontend documentation to provide a recommended "Lookup & Fallback" pattern for consuming slugs.

### Future:
1. **Governance:** Add a CI test to verify slug uniqueness across all Go packages.
2. **AI Integration:** Utilize GitHub Copilot to assist in the bulk migration of legacy `zerrors` IDs to namespaced slugs.
3. **Error Catalog:** Generate an error catalog based on slugs and provide additional information and guidance on specific errors.

***

# Simplify migration tests of relational tables

* Status: accepted
* Deciders: @adlerhurst, @IAM-marco
* Consulted: @muhlemmer
* Date: 2026-03-18
* Impacts: service, storage

## Context and Problem statement

To properly verify the correct behavior during migration from event sourced to the relational architecture an early solution was to call the api and make sure the events created were projected correctly.

Adding tests made the development lifecycle slow and hinders removal of deprecated APIs. See [issue #11430](https://github.com/zitadel/zitadel/issues/11430) for more details. Additionally tests started getting more and more flaky.

## Decision Drivers

* Time writing tests consumes
* Potential test coverage

## Considered Options

* Keep as is
* Run tests with integration of eventstore
* Test reducers without eventstore

## Decision Outcome

Chosen option: "Test reducers without eventstore", because the time writing tests decreases heavily while keeping a high test coverage.

### Positive Consequences

* time writing tests decreases
* keep high test coverage

### Negative Consequences

* potentially miss events

## Pros and Cons of the Options

### Keep as is

Write integration tests which call the API and wait until the events get reduced into the relational tables for verification.

* Good, because no rewrite of existing tests needed
* Bad, because gets impossible as soon as old APIs get removed
* Bad, because development velocity is low
* Bad, because tests are flaky already

### Run tests with integration of eventstore

Instead of calling the APIs the events are created manually in the tests and pushed via the eventstore framework. Then the test waits until the events get reduced into the relational tables for verification. During a spike this option was evaluated in [PR #11478](https://github.com/zitadel/zitadel/pull/11478).

* Good, because tests survive API removal
* Good, because development velocity gets higher
* Bad, because needs a strategy to rewrite the existing tests
* Bad, because tests can still be flaky

### Test reducers without eventstore

Instead of calling the APIs and push events via the eventstore framework the reducer gets called with the manually created events. Verification happens immediately after calling the reducer. During a spike this option was evaluated in [PR #11718](https://github.com/zitadel/zitadel/pull/11718).

* Good, because test survive API removal
* Good, because development velocity gets higher
* Good, because test flakiness doesn't happen
* Bad, because rewrite of existing tests needed

***

# Add all columns to repository definitions

* Status: accepted
* Deciders: @adlerhurst, @IAM-marco
* Consulted: @livio-a
* Date: 2026-03-18
* Impacts: service, storage

## Context and Problem statement

Currently definitions of repositories slightly differ. There are repository interfaces which define all columns of the table regardless if they are needed or not in the domain logic and others which only define the ones needed.

To maintain high code quality standards it should be clarified which approach we focus.

## Decision Drivers

* code quality
* potential of later adjustments

## Considered Options

* define all columns
* define the necessary columns only

## Decision Outcome

Chosen option: "define all columns", because it keeps the code quality at a high level and has the lowest potential of later adjustments.

### Positive Consequences

* High code quality
* Low potential of later adjustments

### Negative Consequences

* Requires adding the missing columns

## Pros and Cons of the Options

### define all columns

All columns are added to the repository no matter if they are used by the domain logic or not.

* Good, because documentation in code
* Bad, takes some additional time to fix the missing ones

### define the necessary columns only

Only the columns necessary for domain logic are added to the repository interface

* Good, because code changes are easier, only removes no additions
* Bad, still takes some additional time to fix the missing ones
* Bad, if a column gets used later it must be added later

***

# Settings & Policies Reset Granularity

* Status: accepted
* Deciders: @vitorbari
* Consulted: Service-Layer
* Date: 2026-03-17
* Impacts: Service-Layer

## Context and Problem Statement

When an organization overrides individual fields of a setting or policy (e.g., only the logo in Branding), admins need a way to reset specific fields back to inherited values without resetting the entire domain. The Reset operation should support both per-domain reset (reset all of Branding) and per-field reset (reset just the logo).

## Decision Drivers

* Consistent interface for both per-domain and per-field reset
* Type safety and autocompletion in generated clients

## Considered Options

* **Option A** — Field enum on Reset request
* **Option B** — FieldMask on Reset request
* **Option C** — Three-state Set (wrapper types, no separate Reset)

## Decision Outcome

* **Option A** — Field enum on Reset request

### Positive Consequences

* Single operation handles both per-domain and per-field reset via the same `repeated` field (empty = reset all, populated = reset specific fields)
* Type-safe — generated clients get autocompletion and compile-time validation on the field enum values, unlike FieldMask strings
* Clear separation of concerns — Set handles updates, Reset handles inheritance reversion, avoiding the implicit "null = reset" semantics of Option C

### Negative Consequences

* Each domain requires its own field enum (e.g., `BrandingSettingsField`, `PasswordPolicyField`), adding proto boilerplate
* New fields must be added in two places: the settings/policy message and the corresponding field enum
* The enum is a flat list, but some settings have nested objects (e.g., Branding has `light_theme` and `dark_theme`, each with `primary_color`, `logo_url`, etc.). The enum must use a flattened naming convention to address nested fields (e.g., `BRANDING_SETTINGS_FIELD_LIGHT_THEME_PRIMARY_COLOR`, `BRANDING_SETTINGS_FIELD_DARK_THEME_LOGO_URL`). This works but makes the enum verbose for deeply nested domains, and the mapping between enum values and proto field paths is a convention rather than something the compiler enforces

## Pros and Cons of the Options

### Option A — Field Enum on Reset Request

A per-domain enum lists the resettable fields. The Reset request takes a `repeated` list of these values. Empty list = reset whole domain, populated list = reset specific fields.

<details>
<summary>Proto example</summary>

```proto
enum PasswordPolicyField {
  PASSWORD_POLICY_FIELD_UNSPECIFIED = 0;
  PASSWORD_POLICY_FIELD_MIN_LENGTH = 1;
  PASSWORD_POLICY_FIELD_REQUIRES_UPPERCASE = 2;
  PASSWORD_POLICY_FIELD_REQUIRES_LOWERCASE = 3;
  PASSWORD_POLICY_FIELD_REQUIRES_NUMBER = 4;
  PASSWORD_POLICY_FIELD_REQUIRES_SYMBOL = 5;
}

message ResetPasswordPolicyRequest {
  RequestContext ctx = 1;
  // Empty = reset entire domain; populated = reset specific fields
  repeated PasswordPolicyField fields = 2;
}
```

</details>

<details>
<summary>Client example</summary>

```go
// Reset just min_length back to inherited
client.ResetPasswordPolicy(ctx, &ResetPasswordPolicyRequest{
  Ctx:    reqCtx,
  Fields: []PasswordPolicyField{
    PasswordPolicyField_PASSWORD_POLICY_FIELD_MIN_LENGTH,
  },
})

// Reset entire domain
client.ResetPasswordPolicy(ctx, &ResetPasswordPolicyRequest{
  Ctx: reqCtx,
  // empty Fields = reset all
})
```

</details>

* Good, because one operation handles both per-domain and per-field reset
* Good, because type-safe — autocompletion and compile-time validation
* Bad, because each domain needs its own field enum

### Option B — FieldMask on Reset Request

Uses `google.protobuf.FieldMask` to specify which fields to reset. Empty mask = reset whole domain.

<details>
<summary>Proto example</summary>

```proto
import "google/protobuf/field_mask.proto";

message ResetPasswordPolicyRequest {
  RequestContext ctx = 1;
  // Empty = reset entire domain; populated = reset specific fields
  google.protobuf.FieldMask field_mask = 2;
}
```

</details>

<details>
<summary>Client example</summary>

```go
// Reset just min_length back to inherited
client.ResetPasswordPolicy(ctx, &ResetPasswordPolicyRequest{
  Ctx: reqCtx,
  FieldMask: &fieldmaskpb.FieldMask{
    Paths: []string{"min_length"},
  },
})

// Reset entire domain
client.ResetPasswordPolicy(ctx, &ResetPasswordPolicyRequest{
  Ctx: reqCtx,
  // empty FieldMask = reset all
})
```

</details>

* Good, because it's a standard proto pattern (Google AIP)
* Good, because no extra enums per domain
* Bad, because field names are strings — no autocompletion, easy to typo

### Option C — Three-State Set (No Separate Reset)

Uses proto wrapper types (`google.protobuf.UInt32Value`, etc.) so each field can be absent (don't touch), null (reset to inherited), or a value (update). Eliminates the Reset RPC entirely.

<details>
<summary>Proto example</summary>

```proto
message SetPasswordPolicyRequest {
  RequestContext ctx = 1;
  // absent = don't touch, null = reset to inherited, value = update
  google.protobuf.UInt32Value min_length = 2;
  google.protobuf.BoolValue requires_uppercase = 3;
  // ...
}
```

</details>

<details>
<summary>Client example</summary>

```go
// Reset min_length to inherited by setting wrapper to nil
client.SetPasswordPolicy(ctx, &SetPasswordPolicyRequest{
  Ctx:       reqCtx,
  MinLength: nil, // nil wrapper = reset to inherited
})

// Update min_length normally
minLen := wrapperspb.UInt32(12)
client.SetPasswordPolicy(ctx, &SetPasswordPolicyRequest{
  Ctx:       reqCtx,
  MinLength: minLen, // non-nil wrapper = update
})

// Note: absent field (not in request) = don't touch
// nil wrapper = reset to inherited
// wrapper with value = update
```

</details>

* Good, because Set and Reset are one operation — fewer RPCs
* Bad, because the "null = reset" convention is implicit and easy to misuse

***

# Login Configuration API Design

* Status: accepted
* Deciders: @vitorbari
* Consulted: Service-Layer, Presentation-Layer
* Date: 2026-03-12
* Impacts: Service-Layer, Presentation-Layer

## Context and Problem Statement

The login UI (currently Next.js via ConnectRPC) needs all resolved/effective settings and policies for a given organization to render login pages. Today, login v2 makes multiple sequential gRPC calls per page to fetch individual settings (authentication, branding, password policy, lockout, MFA, legal, etc.). Each call is wrapped with Next.js data cache (`cacheLife("hours")`), but the calls are awaited sequentially — not in parallel.

The question is whether to keep this approach — relying on individual calls with Next.js caching — or introduce server-side endpoints that return multiple domains in one call.

## Decision Drivers

* Client simplicity — how much logic does the login UI need to fetch configuration?
* Performance — latency, bandwidth, and caching efficiency
* SettingsService coherence — does the solution fit the service's responsibility, or is it an exception?

## Considered Options

* **Option A** — Individual calls with Next.js cache (status quo)
* **Option B** — `GetEffectiveSettings` / `GetEffectivePolicies`

## Decision Outcome

**Option B** — `GetEffectiveSettings` / `GetEffectivePolicies`

### Positive Consequences

* Login UI drops from 5-8 sequential gRPC calls to 2, reducing page-load latency and client-side complexity
* Generic and reusable — any consumer (admin preview, SDK helpers, third-party integrations) can fetch resolved configuration without re-implementing multi-call fetching
* Optional domain filtering (`repeated SettingsType types`) lets callers request only what they need, keeping payloads lean for focused use cases
* Returns only effective values — clean separation from management Get endpoints which carry inheritance metadata

### Negative Consequences

* Adds RPCs that partially overlap with management Get endpoints (both return the same effective values, but with different metadata)
* Response messages grow as new settings/policy domains are added — all domains share one response shape

## Pros and Cons of the Options

### Option A — Individual Calls with Next.js Cache (Status Quo)

The login UI continues making individual gRPC calls to Get endpoints (e.g., `GetAuthenticationSettings`, `GetPasswordPolicy`, `GetBrandingSettings`). Each call is wrapped with Next.js data cache (`cacheLife("hours")`) to avoid redundant round-trips on subsequent page loads.

<details>
<summary>Client example</summary>

```typescript
// Current pattern: sequential awaits with Next.js data cache
// See apps/login/src/app/(login)/password/set/page.tsx

const branding = await getBrandingSettings({ serviceConfig, organization });

const passwordComplexity = await getPasswordComplexitySettings({
  serviceConfig,
  organization: organization ?? session?.factors?.user?.organizationId,
});

const loginSettings = await getLoginSettings({
  serviceConfig,
  organization: organization ?? session?.factors?.user?.organizationId,
});

// Each function wraps a gRPC call with cacheLife("hours")
// See apps/login/src/lib/zitadel.ts
```

</details>

* Good, because no new API surface — reuses the management endpoints
* Bad, because every consumer must re-implement multi-call fetching and caching

### Option B — `GetEffectiveSettings` / `GetEffectivePolicies`

Generic RPCs that return the resolved/merged configuration for a given scope, inspired by Google Cloud's [`getEffectivePolicy`](https://docs.cloud.google.com/resource-manager/docs/reference/orgpolicy/rest/v2/folders.policies/getEffectivePolicy) pattern. Callers can request all domains or filter to specific ones. Returns only effective values — no inheritance metadata (that's the management API's concern).

The login UI would call these two RPCs (one per service) instead of 5-8 individual ones. Any other consumer that needs resolved configuration (admin preview, SDK helpers) can use the same endpoints.

<details>
<summary>Proto example</summary>

```proto
service SettingsService {
  // ... management RPCs ...
  rpc GetEffectiveSettings(GetEffectiveSettingsRequest)
      returns (GetEffectiveSettingsResponse);
}

service PolicyService {
  // ... management RPCs ...
  rpc GetEffectivePolicies(GetEffectivePoliciesRequest)
      returns (GetEffectivePoliciesResponse);
}

message GetEffectiveSettingsRequest {
  // Scope to resolve for
  oneof context {
    string organization_id = 1;
    string auth_request_id = 2;
  }
  // Omit to get all; specify to filter
  repeated SettingsType types = 3;
}

message GetEffectiveSettingsResponse {
  optional AuthenticationSettings authentication = 1;
  optional BrandingSettings branding = 2;
  optional LegalSettings legal = 3;
  repeated IdentityProvider identity_providers = 4;
}

message GetEffectivePoliciesRequest {
  oneof context {
    string organization_id = 1;
    string auth_request_id = 2;
  }
  repeated PolicyType types = 3;
}

message GetEffectivePoliciesResponse {
  optional PasswordPolicy password = 1;
  optional MFAPolicy mfa = 2;
  optional LockoutPolicy lockout = 3;
}
```

</details>

<details>
<summary>Client example</summary>

```go
// Login UI: 2 calls instead of 5-8
settings, err := settingsClient.GetEffectiveSettings(ctx, &GetEffectiveSettingsRequest{
    Context: &GetEffectiveSettingsRequest_OrganizationId{
        OrganizationId: orgID,
    },
    // omit Types → returns all settings
})

policies, err := policyClient.GetEffectivePolicies(ctx, &GetEffectivePoliciesRequest{
    Context: &GetEffectivePoliciesRequest_OrganizationId{
        OrganizationId: orgID,
    },
    // or filter: Types: []PolicyType{POLICY_TYPE_PASSWORD, POLICY_TYPE_LOCKOUT}
})

// Use directly
authSettings := settings.Authentication
branding := settings.Branding
passwordPolicy := policies.Password
```

</details>

* Good, because it's generic and reusable — any consumer can call it, not just login
* Good, because 2 calls instead of 5-8, with optional domain filtering
* Bad, because it adds RPCs that overlap with management Get endpoints

**Note:** If Option 3 (Unified Resource CRUD) is chosen for the [management API](#option-3--unified-resource-crud), `GetSettings`/`GetPolicies` already accept domain filters and return multiple domains — making these dedicated effective RPCs redundant.

***

# Settings & Policies Get Response Shape

* Status: accepted
* Deciders: @vitorbari
* Consulted: Service-Layer, Presentation-Layer
* Date: 2026-03-12
* Impacts: Service-Layer, Presentation-Layer

## Context and Problem Statement

When an admin retrieves a setting or policy, the response needs to convey more than just the effective values. Admins need to understand: where are these values coming from? Did I explicitly set them at this scope or are they inherited?

This choice also implies **override granularity**: Option A assumes whole-resource overrides (current ZITADEL model), while Options B and C enable partial/field-level overrides.

### Partial updates

The [management API](./adr-settings-policies-management-api.md) supports partial overrides — an org can set individual fields without overriding the entire resource. The response shape determines whether and how the API can convey which fields were explicitly set vs inherited.

## Decision Drivers

* Admin clarity — can the admin UI clearly show what's inherited vs explicitly set?
* Payload simplicity — how much extra data is added to every Get response?
* Proto boilerplate — does it require parallel message types per domain?
* Consistency — does it align with existing ZITADEL patterns?

## Considered Options

* **Option A** — Whole-resource source
* **Option B** — Three-field pattern (effective + explicit)
* **Option C** — Per-field source tracking

## Decision Outcome

**Option C** — Per-field source tracking

### Positive Consequences

* Admin UI can show the exact origin of every field — enables per-field "inherited" vs "overridden" visual indicators and per-field reset controls
* Follows the existing FeatureService v2 pattern (`FeatureFlag.source` per field), so it's not a new concept in the ZITADEL codebase

### Negative Consequences

* Every domain requires a parallel `*Sources` message (e.g., `BrandingSettingsSources`, `PasswordPolicySources`), adding proto boilerplate
* Every new field must be added in two places: the settings/policy message and the corresponding sources message

## Pros and Cons of the Options

### Option A — Whole-Resource Source

A single `source` field on the response indicates where the effective values came from (instance or organization). The response contains one copy of the policy/settings with the resolved values.

<details>
<summary>Proto example</summary>

```proto
message GetPasswordPolicyResponse {
  PasswordPolicy policy = 1;
  Source source = 2;
}

enum Source {
  SOURCE_UNSPECIFIED = 0;
  SOURCE_INSTANCE = 1;
  SOURCE_ORGANIZATION = 2;
}
```

</details>


<details>
<summary>Client Experience</summary>

```go
resp, err := client.GetPasswordPolicy(ctx, req)

policy := resp.Policy   // resolved effective values
source := resp.Source   // SOURCE_INSTANCE or SOURCE_ORGANIZATION
```

</details>

* Good, because it's the simplest — one policy object, one metadata field
* Good, because it matches the current SettingsService v2 pattern
* Bad, because if an org overrides one field, you can't tell which fields are inherited vs explicit
* Bad, because admins who want to see "what did I actually set?" must compare against the parent manually

### Option B — Three-Field Pattern (effective + explicit)

The response contains two copies of the policy: `effective` (the resolved values that apply) and `explicit` (what was set at this specific scope, null if nothing was overridden). Inspired by Stripe's `preference`/`value` pattern.

<details>
<summary>Proto example</summary>

```proto
message GetPasswordPolicyResponse {
  // Effective (resolved) values — all fields populated
  PasswordPolicy effective = 1;
  // What was explicitly set at this scope (null if fully inherited)
  // Uses optional fields so unset fields are distinguishable from zero values
  optional PasswordPolicyOverride explicit = 2;
  Source source = 3;
}

// Read model — all fields always present (merged result)
message PasswordPolicy {
  uint32 min_length = 1;
  bool requires_uppercase = 2;
  bool requires_lowercase = 3;
  bool requires_number = 4;
  bool requires_symbol = 5;
}

// Override model — only explicitly set fields are present
message PasswordPolicyOverride {
  optional uint32 min_length = 1;
  optional bool requires_uppercase = 2;
  optional bool requires_lowercase = 3;
  optional bool requires_number = 4;
  optional bool requires_symbol = 5;
}
```

</details>


<details>
<summary>Client Experience</summary>

```go
resp, err := client.GetPasswordPolicy(ctx, req)

effective := resp.Effective  // always present — all fields populated
explicit := resp.Explicit    // nil if this scope inherits everything

if explicit != nil {
    // check which fields were explicitly set
    if explicit.MinLength != nil {
        fmt.Println("min_length explicitly set to", *explicit.MinLength)
    }
    if explicit.RequiresUppercase != nil {
        fmt.Println("requires_uppercase explicitly set to", *explicit.RequiresUppercase)
    }
    // unset fields → inherited from parent
} else {
    fmt.Println("all values inherited from instance")
}
```

</details>

* Good, because the admin UI can clearly show "what applies" vs "what I set"
* Good, because `explicit` being null means "this scope inherits everything"
* Bad, because each domain needs two message types: a read model and an override model with `optional` fields
* Bad, because it roughly doubles the payload when a scope has overrides
* Bad, because no existing ZITADEL service uses this pattern

### Option C — Per-Field Source Tracking

Each field in the response has a corresponding `Source` value indicating whether it came from instance or organization. Requires a parallel `*Sources` message for every settings/policy message.

<details>
<summary>Proto example</summary>

```proto
message GetPasswordPolicyResponse {
  PasswordPolicy policy = 1;
  PasswordPolicySources sources = 2;
}

// Parallel message — one Source field per policy field
message PasswordPolicySources {
  Source min_length = 1;
  Source requires_uppercase = 2;
  Source requires_lowercase = 3;
  Source requires_number = 4;
  Source requires_symbol = 5;
  Source max_age_days = 6;
  Source expire_warn_days = 7;
}
```

</details>


<details>
<summary>Client Experience</summary>

```go
resp, err := client.GetPasswordPolicy(ctx, req)

policy := resp.Policy
sources := resp.Sources

fmt.Println("min_length:", policy.MinLength, "from:", sources.MinLength)
// e.g. "min_length: 12 from: SOURCE_ORGANIZATION"

fmt.Println("requires_uppercase:", policy.RequiresUppercase, "from:", sources.RequiresUppercase)
// e.g. "requires_uppercase: true from: SOURCE_INSTANCE"
```

</details>

* Good, because each field's origin is visible — most granular option
* Good, because it follows the FeatureService v2 pattern (`FeatureFlag.source` per field)
* Bad, because every domain needs a parallel `*Sources` message (e.g. `PasswordPolicySources`)
* Bad, because every new field must be added in two places
* Bad, because most consumers won't need per-field granularity

# Settings & Policies Management API Design

* Status: accepted
* Deciders: @vitorbari
* Consulted: service-layer, presentation-layer
* Date: 2026-03-12
* Impacts: Service-Layer

## Context and Problem Statement

ZITADEL needs new v2 management APIs for settings and policies that support Get/Set/Reset operations across scopes (instance, organization), with clear inheritance semantics, partial updates, and a clean separation between settings (capability config) and policies (security enforcement). See [#11596](https://github.com/zitadel/zitadel/issues/11596).

The management API has three dimensions, and the combination of these dimensions is what makes the service structure non-trivial:

1. **Type** — Whether the configuration is a **setting** (capability/behavior config, e.g. "enable phone login") or a **policy** (security enforcement rule, e.g. "require MFA").
2. **Scope** — The level at which configuration is applied: **system**, **instance**, or **organization**. Higher scopes act as defaults for lower scopes, with inheritance rules varying by domain.
3. **Domain** — A logical grouping of related configuration fields. Setting domains include Authentication/Login, Branding, Legal, Identity Providers. Policy domains include Password, MFA, Lockout.

Each option below structures services, RPCs, and request messages differently across these three dimensions. This ADR decides on the **high-level service structure** — not on the individual fields or behavior of each domain, which will be defined separately.

### Status Quo

There are two existing v2 services that inform this decision:

* **SettingsService v2** (`zitadel.settings.v2`) — Read-only for most domains (`GetLoginSettings`, `GetPasswordComplexitySettings`, `GetBrandingSettings`, etc.). Scope is passed via `RequestContext` in the request body. Write operations exist only for `SecuritySettings` and `OrganizationSettings`. No `Reset` operation.
* **FeatureService v2** (`zitadel.feature.v2`) — Uses a `Set{Scope}Features` / `Get{Scope}Features` / `Reset{Scope}Features` triplet per scope level (system, instance, organization, user). Scope is encoded in the RPC name. All feature flags are fields on a single request message per scope, with per-field `Source` tracking in responses.

## Decision Drivers

* Generated client ergonomics — autocompletion, discoverability, readability of calling code
* Maintainability — how many RPCs and proto messages we need to keep in sync
* Consistency with existing v2 patterns (SettingsService, FeatureService)
* Extensibility — how easy it is to add new domains or scopes later

## Considered Options

* **Option 1** — Scope and Domain per RPC
* **Option 2** — Domain per RPC with RequestContext
* **Option 3** — Unified Resource CRUD

Previously considered and discarded:
* **Option 4** (Hybrid — scope-per-RPC for writes, RequestContext for reads) — Discarded because the asymmetric naming (writes use `Set{Scope}{Domain}`, reads use `Get{Domain}` with RequestContext) adds complexity without meaningful benefit under ConnectRPC, where scope is always visible in the request body.
* **Option 5** (Feature-Service style, scope-per-RPC, domain-per-service) — Discarded due to RPC explosion (~30+ RPCs across ~6-8 services). Option 1 achieves the same scope explicitness with only 2 services.
* **Option 6** (Google AIP resource-name style) — Discarded due to stringly-typed resource names, no ZITADEL precedent, and poor generated client discoverability. Overengineered for a 2-level hierarchy.

## Decision Outcome

**Option 2** — Domain per RPC with RequestContext

### Positive Consequences

* Follows the existing SettingsService v2 pattern (`RequestContext` for scoping), so developers working on ZITADEL already know the convention
* Domain-specific RPCs (`SetBrandingSettings`, `SetPasswordPolicy`) are self-documenting — easy to find in docs and generated clients
* Adding a new domain is additive — 3 new RPCs + messages, no changes to existing RPCs

### Negative Consequences

* RPC names don't reveal the target scope — callers must inspect the `RequestContext` in the request body to know if they're targeting instance or org
* Adding a new scope (e.g., application-level settings) requires changing the `RequestContext` oneof and revisiting authorization logic for all RPCs
* Slightly more RPCs than Option 3 (Unified Resource CRUD), though the per-domain naming makes each one clearer

## Pros and Cons of the Options

### Option 1 — Scope and Domain per RPC

Two services (`SettingsService` + `PolicyService`). Scope is encoded in every RPC name (`Get{Scope}{Domain}` / `Set{Scope}{Domain}` / `Reset{Scope}{Domain}`). Similar to the FeatureService pattern but without splitting into domain-per-service.

<details>
<summary>Proto example</summary>

```proto
// ConnectRPC auto-generates URLs like:
//   POST /zitadel.settings.v2.SettingsService/GetInstanceAuthenticationSettings
//   POST /zitadel.settings.v2.PolicyService/SetOrganizationPasswordPolicy

service SettingsService {
  // Authentication/Login Settings
  rpc GetInstanceAuthenticationSettings(GetInstanceAuthenticationSettingsRequest)
      returns (GetInstanceAuthenticationSettingsResponse);
  rpc SetInstanceAuthenticationSettings(SetInstanceAuthenticationSettingsRequest)
      returns (SetInstanceAuthenticationSettingsResponse);
  rpc GetOrganizationAuthenticationSettings(GetOrganizationAuthenticationSettingsRequest)
      returns (GetOrganizationAuthenticationSettingsResponse);
  rpc SetOrganizationAuthenticationSettings(SetOrganizationAuthenticationSettingsRequest)
      returns (SetOrganizationAuthenticationSettingsResponse);
  rpc ResetOrganizationAuthenticationSettings(ResetOrganizationAuthenticationSettingsRequest)
      returns (ResetOrganizationAuthenticationSettingsResponse);

  // Branding Settings — same pattern
  rpc GetInstanceBrandingSettings(...) returns (...);
  rpc SetInstanceBrandingSettings(...) returns (...);
  rpc GetOrganizationBrandingSettings(...) returns (...);
  rpc SetOrganizationBrandingSettings(...) returns (...);
  rpc ResetOrganizationBrandingSettings(...) returns (...);

  // Legal, Identity Providers follow the same pattern
  // ...
}

service PolicyService {
  rpc GetInstancePasswordPolicy(GetInstancePasswordPolicyRequest) returns (GetInstancePasswordPolicyResponse);
  rpc SetInstancePasswordPolicy(SetInstancePasswordPolicyRequest) returns (SetInstancePasswordPolicyResponse);
  rpc GetOrganizationPasswordPolicy(GetOrganizationPasswordPolicyRequest) returns (GetOrganizationPasswordPolicyResponse);
  rpc SetOrganizationPasswordPolicy(SetOrganizationPasswordPolicyRequest) returns (SetOrganizationPasswordPolicyResponse);
  rpc ResetOrganizationPasswordPolicy(ResetOrganizationPasswordPolicyRequest) returns (ResetOrganizationPasswordPolicyResponse);

  // MFA Policy, Lockout Policy follow the same pattern
  // ...
}

// --- Example request/response messages ---

message GetOrganizationPasswordPolicyRequest {
  string organization_id = 1;
}

message GetOrganizationPasswordPolicyResponse {
  zitadel.object.v2.Details details = 1;
  PasswordPolicy policy = 2;
  // Response shape (inheritance metadata) decided in separate ADR
}

message SetOrganizationPasswordPolicyRequest {
  string organization_id = 1;
  optional uint32 min_length = 2;
  optional bool has_uppercase = 3;
  optional bool has_lowercase = 4;
  optional bool has_number = 5;
  optional bool has_symbol = 6;
}

message ResetOrganizationPasswordPolicyRequest {
  string organization_id = 1;
}

// Instance-level requests have no scope field (instance is implicit from auth context)
message GetInstancePasswordPolicyRequest {}
message SetInstancePasswordPolicyRequest {
  optional uint32 min_length = 1;
  optional bool has_uppercase = 2;
  // ...
}
```

</details>


<details>
<summary>Client Experience</summary>

```go
client.SetOrganizationBrandingSettings(ctx, &settingsv2.SetOrganizationBrandingSettingsRequest{
  OrganizationId: "org-123",
  FontColor:      &fontColor,
})

client.GetOrganizationBrandingSettings(ctx, &settingsv2.GetOrganizationBrandingSettingsRequest{
  OrganizationId: "org-123",
})
```

<img width="980" alt="127 0 0 1_62217_" src="https://github.com/user-attachments/assets/a2265b21-7fbf-4ba8-a8cd-44a4d05370f0" />

</details>

* Good, because scope and domain are always obvious from the method name
* Good, because new scopes just mean new RPCs — no changes to existing ones
* Bad, because ~35 RPCs across 2 services is a lot to maintain
* Bad, because every domain × scope combination needs its own request/response messages

### Option 2 — Domain per RPC with RequestContext

Two services (`SettingsService` + `PolicyService`). Scope is determined by `RequestContext` in the request body (existing ZITADEL v2 pattern). Get/Set/Reset RPCs per domain.

<details>
<summary>Proto example</summary>

```proto
// ConnectRPC auto-generates URLs like:
//   POST /zitadel.settings.v2.SettingsService/GetAuthenticationSettings
//   POST /zitadel.settings.v2.SettingsService/SetAuthenticationSettings

service SettingsService {
  // Authentication/Login Settings
  rpc GetAuthenticationSettings(GetAuthenticationSettingsRequest) returns (GetAuthenticationSettingsResponse);
  rpc SetAuthenticationSettings(SetAuthenticationSettingsRequest) returns (SetAuthenticationSettingsResponse);
  rpc ResetAuthenticationSettings(ResetAuthenticationSettingsRequest) returns (ResetAuthenticationSettingsResponse);

  // Branding Settings
  rpc GetBrandingSettings(GetBrandingSettingsRequest) returns (GetBrandingSettingsResponse);
  rpc SetBrandingSettings(SetBrandingSettingsRequest) returns (SetBrandingSettingsResponse);
  rpc ResetBrandingSettings(ResetBrandingSettingsRequest) returns (ResetBrandingSettingsResponse);

  // Legal Settings, Identity Providers, etc. follow the same Get/Set/Reset pattern
  // ...
}

service PolicyService {
  rpc GetPasswordPolicy(GetPasswordPolicyRequest) returns (GetPasswordPolicyResponse);
  rpc SetPasswordPolicy(SetPasswordPolicyRequest) returns (SetPasswordPolicyResponse);
  rpc ResetPasswordPolicy(ResetPasswordPolicyRequest) returns (ResetPasswordPolicyResponse);

  // MFA Policy, Lockout Policy...
  // ...
}

// --- Example request/response messages ---

message GetPasswordPolicyRequest {
  zitadel.object.v2.RequestContext ctx = 1;
}

message GetPasswordPolicyResponse {
  zitadel.object.v2.Details details = 1;
  PasswordPolicy policy = 2;
  // Response shape (inheritance metadata) decided in separate ADR
}

message SetPasswordPolicyRequest {
  zitadel.object.v2.RequestContext ctx = 1;
  // optional fields — only set fields are updated (partial update)
  optional uint32 min_length = 2;
  optional bool has_uppercase = 3;
  optional bool has_lowercase = 4;
  optional bool has_number = 5;
  optional bool has_symbol = 6;
}

message SetPasswordPolicyResponse {
  zitadel.object.v2.Details details = 1;
}

message ResetPasswordPolicyRequest {
  // Only meaningful for org level — removes the override
  zitadel.object.v2.RequestContext ctx = 1;
}
```

</details>

<details>
<summary>Client Experience</summary>

```go
client.SetBrandingSettings(ctx, &settingsv2.SetBrandingSettingsRequest{
  Ctx: &shared.RequestContext{
    Scope: &shared.RequestContext_OrganizationId{
      OrganizationId: "org-123",
    },
  },
  FontColor: &fontColor,
})

client.GetBrandingSettings(ctx, &settingsv2.GetBrandingSettingsRequest{
  Ctx: &shared.RequestContext{
    Scope: &shared.RequestContext_OrganizationId{
      OrganizationId: "org-123",
    },
  },
})
```

<img width="1011" alt="127 0 0 1_62259_" src="https://github.com/user-attachments/assets/4090b7ab-f3ef-4090-9e88-d6231a53dfb3" />

</details>

* Good, because it follows the existing SettingsService v2 pattern (`RequestContext`)
* Good, because ~21 RPCs is manageable, with specific methods per domain
* Bad, because `SetPasswordPolicy` alone doesn't tell you if you're targeting instance or org
* Bad, because adding a new scope (e.g. application) means changing `RequestContext` and revisiting auth logic for all RPCs

### Option 3 — Unified Resource CRUD

Two services with generic CRUD RPCs (`GetPolicies`/`SetPolicies`/`ResetPolicies`). All domains are optional fields on a single request/response — no `oneof`, no type discriminator enums. Callers can get or set multiple domains in a single call.

<details>
<summary>Proto example</summary>

```proto
// ConnectRPC auto-generates URLs like:
//   POST /zitadel.settings.v2.SettingsService/GetSettings
//   POST /zitadel.settings.v2.PolicyService/SetPolicies

service SettingsService {
  rpc GetSettings(GetSettingsRequest) returns (GetSettingsResponse);
  rpc SetSettings(SetSettingsRequest) returns (SetSettingsResponse);
  rpc ResetSettings(ResetSettingsRequest) returns (ResetSettingsResponse);
}

service PolicyService {
  rpc GetPolicies(GetPoliciesRequest) returns (GetPoliciesResponse);
  rpc SetPolicies(SetPoliciesRequest) returns (SetPoliciesResponse);
  rpc ResetPolicies(ResetPoliciesRequest) returns (ResetPoliciesResponse);
}

// --- Example request/response messages ---

message GetPoliciesRequest {
  zitadel.object.v2.RequestContext ctx = 1;
  // Omit to get all policies; specify to filter to specific domains
  repeated PolicyType types = 2;
}

enum PolicyType {
  POLICY_TYPE_UNSPECIFIED = 0;
  POLICY_TYPE_PASSWORD = 1;
  POLICY_TYPE_MFA = 2;
  POLICY_TYPE_LOCKOUT = 3;
}

message GetPoliciesResponse {
  // Only populated domains are returned (based on types filter or all)
  optional PasswordPolicy password = 1;
  optional MFAPolicy mfa = 2;
  optional LockoutPolicy lockout = 3;
  // Response shape (inheritance metadata) decided in separate ADR
}

message SetPoliciesRequest {
  zitadel.object.v2.RequestContext ctx = 1;
  // Set one or more domains — only provided messages are updated
  // Within each message, only provided fields are updated (partial update)
  optional SetPasswordPolicy password = 2;
  optional SetLockoutPolicy lockout = 3;
  optional SetMFAPolicy mfa = 4;
}

message SetPasswordPolicy {
  optional uint32 min_length = 1;
  optional bool requires_uppercase = 2;
  optional bool requires_lowercase = 3;
  optional bool requires_number = 4;
  optional bool requires_symbol = 5;
}

message SetPoliciesResponse {}

message ResetPoliciesRequest {
  zitadel.object.v2.RequestContext ctx = 1;
  // Which domains to reset — removes the override at this scope
  repeated PolicyType types = 2;
}

message ResetPoliciesResponse {}

// Same pattern for GetSettingsRequest/Response, SetSettingsRequest, etc.
```

</details>

<details>
<summary>Client Experience</summary>

```go
// Set branding — all fields visible with autocompletion
client.SetSettings(ctx, &settingsv2.SetSettingsRequest{
  Ctx: &shared.RequestContext{
    Scope: &shared.RequestContext_OrganizationId{
      OrganizationId: "org-123",
    },
  },
  Branding: &settingsv2.SetBrandingSettings{
    FontColor: &fontColor,
  },
})

// Get a single domain
client.GetPolicies(ctx, &policyv2.GetPoliciesRequest{
  Ctx: &shared.RequestContext{
    Scope: &shared.RequestContext_OrganizationId{
      OrganizationId: "org-123",
    },
  },
  Types: []policyv2.PolicyType{policyv2.PolicyType_POLICY_TYPE_PASSWORD},
})

// Get all policies for an org in one call
client.GetPolicies(ctx, &policyv2.GetPoliciesRequest{
  Ctx: &shared.RequestContext{
    Scope: &shared.RequestContext_OrganizationId{
      OrganizationId: "org-123",
    },
  },
  // omit Types → returns all
})

// Set password + lockout in one call
client.SetPolicies(ctx, &policyv2.SetPoliciesRequest{
  Ctx: &shared.RequestContext{
    Scope: &shared.RequestContext_OrganizationId{
      OrganizationId: "org-123",
    },
  },
  Password: &policyv2.SetPasswordPolicy{MinLength: &minLen},
  Lockout:  &policyv2.SetLockoutPolicy{MaxPasswordAttempts: &maxAttempts},
})
```

<img width="1011" alt="127 0 0 1_54031_" src="https://github.com/user-attachments/assets/0cb42612-fda1-41d6-a435-b24ebfc94fb5" />

</details>

* Good, because only ~6 RPCs total — minimal proto boilerplate
* Good, because you can get or set multiple domains in a single call, which could replace the need for a dedicated login configuration endpoint
* Good, because all domains are visible as optional fields — full autocompletion, no `oneof` wrappers
* Good, because it's close to the FeatureService v2 pattern (flat fields, single Get/Set per scope)
* Bad, because request/response messages get wider as domains are added
* Bad, because developers call generic `SetPolicies` instead of `SetPasswordPolicy` — harder to find in docs
* Bad, because domains with different inheritance models (global vs instance→org) share one request shape — `RequestContext` doesn't fit all (some domains don't need scope, others need a required `organization_id`)

***

# ID's are unique on instance level

* Status: accepted
* Deciders: @stebenz @adlerhurst
* Consulted: @adlerhurst
* Date: 2025-11-04
* Impacts: storage layer

## Context and Problem statement

Depending on hierarchical dependencies, resources would need to be defined with different foreign keys, so that uniqueness of the key is guaranteed.

## Decision Drivers

* uniqueness of IDs
* handling of primary and foreign keys
* handling of cascade deletes

## Considered Options

* Add all levels of resource dependencies to the primary key
* Only use instance and specific resource ID as primary key

## Decision Outcome

Chosen option: Only use instance and specific resource ID as primary key, so that you only need the dependency and instance ID in tables for subresources, and you don't have to define foreign keys for all levels.

### Positive Consequences

* Compacted table definition with only dependencies foreign keys
* Primary keys are more compacted
* Can still be extended to uniqueness in different context

### Negative Consequences

* ID has to be unique on an instance level, which can result in security topics for custom IDs

# Consistent sub repository definition

* Status: accepted
* Deciders: @adlerhurst
* Consulted: @kkrime @IAM-marco
* Date: 2025-10-15
* Impacts: service layer, storage layer

## Context and Problem statement

Currently there are two ways repositories are designed:

1. sub resources can be accessed through methods of the parent. For example:  
    ```go
    type CommandOpts struct {
        organizationRepo       OrganizationRepository
    }
    type OrganizationRepository interface {
        Domains() OrganizationDomainRepository
    }
    type CommandOpts struct {
        organizationRepo       OrganizationRepository
    }
    ```
2. each repository has its own constructor. For example:  
    ```go
    type CommandOpts struct {
        organizationRepo       OrganizationRepository
        organizationDomainRepo OrganizationDomainRepository
    }
    ```

This decision record clarifies which design is used for Zitadel.

## Decision Drivers

* Improve ease of use for the service layer

## Considered Options

1. access sub repositories through methods of parent
2. sub resources as separate repositories

## Decision Outcome

Chosen option: "sub resources as separate repositories", because it simplifies the service layer by allowing direct access to sub-resource repositories without needing to go through the parent repository. Repositories of polymorphic objects like `User` still contain sub repositories for each manifestation.

### Positive Consequences

* sub repositories are easy to access
* clear separation of concerns

### Negative Consequences

* When filtering a list of parent objects, applying corresponding filters to their sub-resources requires passing the query to multiple, separate repository methods, which could be complex to manage.
* refactoring of existing repos needed

## Pros and Cons of the Options

### access sub repositories through methods of parent

Repository of sub objects (e.g. `OrganizationDomainRepository`) must be accessed through the parent repository (e.g. `OrganizationRepository.Domains()`). If the method is called the parent repository loads the sub resources on read operations.

#### example

```go
type OrganizationRepository interface {
    Domains() OrganizationDomainRepository
}

type OrganizationDomainRepository interface {
    Get(...) (*OrganizationDomain, error)
    List(...) ([]*OrganizationDomain, error)
}

type CommandOpts struct {
    // OrganizationDomainRepository can only be accessed through the `organizationRepo.Domains()` method
    organizationRepo OrganizationRepository
}
```

* Good, shows object graph
* Bad, managing sub-resources should not require calls to the parent repository
* Bad, it adds boilerplate calls to the domain logic
* Bad, implicit logic on the sub resource methods

### sub resources as separate repositories

All resources have their own repository, the repositories can be accessed through the constructor defined in the `CommandOpts`. If an object allows to load sub resources the repository must define a `Load<Object>` method which explicitly defines which sub resources to load.

For polymorphic objects like `User` it is still reasonable to define sub repositories which handle one manifestation each.
This is considered a special case where the sub-repositories don't represent a parent-child relationship (like an organization and its domains), but rather different facets of the same core entity (`User`). This pattern is acceptable only for handling such polymorphic resources.

#### sub resource example

```go
type OrganizationRepository interface {
    Get(...) (*Organization, error)
    // LoadDomains loads the domains of the given organizations.
    // If it is called the [Organization].Domains field will be set on future calls to Get or List.
    LoadDomains() OrganizationRepository
    ...
}

type OrganizationDomainRepository interface {
    Get(...) (*OrganizationDomain, error)
    ...
}

type CommandOpts struct {
    organizationRepo OrganizationRepository
    organizationDomainRepo OrganizationDomainRepository
}
```

#### polymorphic objects example

```go
type User struct {
    // one of the following fields is set based on the type of the user
    *Human
    *Machine
}

type UserRepository interface{
    // Returns the user with one of the manifestation fields set
    Get(...) (*User, error)
    List(...) ([]*User, error)
    Delete(...) error
    // Update allows changes which the manifestations have in common
    // e.g. setting the state
    Update(...) (int64, error)

    Human() HumanUserRepository
    Machine() MachineUserRepository
}

type HumanUserRepository interface {
    Create(...) error
    // Update allows changes which are specific for a human user
    Update(...) (int64, error)
}

type MachineUserRepository interface {
    Create(...) error
    // Update allows changes which are specific for a machine user
    Update(...) (int64, error)
}

type CommandOpts struct {
    userRepo UserRepository
}
```

* Good, no implicit logic
* Good, no additional calls in domain logic
* Good, manifestations are explicitly defined
* Bad, needs adjustments to current code

## Implementation Plan

This change will be implemented incrementally to avoid a large, disruptive refactoring.

1. **New Code:** All new repositories and services must follow the chosen "separate repositories" pattern.
2. **Refactoring:** Existing repositories will be refactored on a case-by-case basis when a feature related to them is being worked on. A tracking issue will be created to list all repositories that still need to be migrated.
3. **Priority:** The `OrganizationRepository` will be the first to be refactored to serve as a blueprint for other migrations.

***


# Expose primary key definition in Repository interfaces

* Status: approved
* Deciders: @adlerhurst, @kkrime
* Consulted: @IAM-Marco
* Date: 2025-09-27
* Impacts:
  * Storage layer
  * Service layer

## Context and Problem statement

Relational table's primary keys are part of the SQL table definition.
However, by abstraction through the repository interfaces callers (service layer) have no clear understanding of the primary key definion.
This might lead to confusion during implementation:

- The repository makes a sanity check on required conditions before query execution and returns an error if the condition was not met.
- When a `Get` method is executed, an error is returned if not exactly one row is found. `Get` replaces the legacy `GetXxxByID` methods we have on projections. However, a list of flexible conditions can be passed.
- Operations like `UPDATE` and `DELETE` should often only affect a single row, identified by the primary key. If the primary key conditions are missing an error is returned.

Because there is no "type safety" enforced here, the errors are returned during runtime.
When all possible combinations of API arguments are not properly tested such errors are actually bugs in the experience of the end-user.
(The API should do it's own input validation, but a programmer's error is easily made).

## Decision Drivers

- Expose the primary key in the repository interfaces for documentation purposes
- Ease of use of the repositories

## Considered Options

1. Use only code comments (Go doc)
2. Use type-safety in repository constructor
3. Use helper methods in the repository interfaces

## Decision Outcome

Option 3: Use helper methods in the repository interfaces. For example the `ProjectRoleRepository` introduced to two methods as part of this proposal.

1. [`PrimaryKeyColumns()`](https://github.com/zitadel/zitadel/blob/ee3654fe6f1c6f5514b7de38a54efe746f9b47cf/backend/v3/domain/project.go#L129) returns a slice of `Column` containing the underlying table's primary key columns. This method may not have a direct benefit for the package consumer, but it sets the requirement for the implementation to provide this method. In turn it allows the repository to [validate](https://github.com/zitadel/zitadel/blob/ee3654fe6f1c6f5514b7de38a54efe746f9b47cf/backend/v3/storage/database/repository/repository.go#L36-L46) set Conditions for certain operations. For example, Update and Delete of a single object should always have the primary key set.
2. [`PrimaryKeyCondition(instanceID, projectID, key string)`](https://github.com/zitadel/zitadel/blob/ee3654fe6f1c6f5514b7de38a54efe746f9b47cf/backend/v3/domain/project.go#L150) return an `And` condition containing the corresponding conditions of the arguments. Package consumers can now easily use this condition to emulate `Get` by ID / key. Or easily Update / Delete a single object without guessing the required columns.

<details>

<summary>Simplified interface with proposed methods</summary>

```go
type ProjectRoleRepository interface {
    // PrimaryKeyColumns returns the columns for the primary key fields
	PrimaryKeyColumns() []database.Column
    // PrimaryKeyCondition returns a filter on the primary key fields.
	PrimaryKeyCondition(instanceID, projectID, key string) database.Condition
}
```

</details>

<details>

<summary>Example usage</summary>

```go
// Get one role by ID and key
role, err := roleRepo.Get(CTX, pool, database.WithCondition(
    roleRepo.PrimaryKeyCondition(instanceID, projectID, key),
))

// Update one role by ID and key
rows, err := repo.Update(ctx, tx,
    roleRepo.PrimaryKeyCondition(instanceID, projectID, key),
    changes...,
)

// Delete one role by ID and key
rows, err := repo.Delete(ctx, tx,
    roleRepo.PrimaryKeyCondition(instanceID, projectID, key),
)

```

</details>

### Positive Consequences

- Clarity to the engineer integrating with the repositories
- Less bugs
- Reusable sanity checks in the repository implementations

### Negative Consequences

- Little more to implement in the repositories

## Pros and Cons of the Options

### option 1

Use only code comments (Go doc)

* Good, easiest to achieve
* Bad, we tend to neglect documenting our code.
* Bad, does not assist the engineer in preventing the documented error.

### option 2

Use type-safety in repository constructor. Previously it was proposed to pass fixed arguments to a repository's constructor for example:

```go
func ProjectRepository(instanceID, orgID string) domain.ProjectRepository
```

* Good, type safety when constructing the repository. Eg, the `instance_id` is required for each method and can never be forgotten.
* Bad, reduces flexibility when other type of queries need to be executed.

### option 3

Use helper methods in the repository interfaces.

* Good, easy to implement, consume and document
* Bad, does not eliminate the risk of runtime errors entirely


***


# Naming of relational tables and referencing columns

* Status: approved
* Deciders: @muhlemmer, @adlerhurst, @livio-a
* Consulted: Storage (internal decision)
* Date: 2025-09-26
* Impacts: Storage

## Context and Problem statement

No policy on the naming of columns which reference columns form other tables in foreign constraints.
This resulted in inconsistent naming formats while implementing the new relational tables.
Some of the names like `org_id` were used based on historical convention.

## Decision Drivers

Use a unified style for table and column names.
The decided format is opinionated, there's no technical impact.

## Considered Options

- none other than proposed

## Decision Outcome

- We use unquoted names for [identifiers](https://www.postgresql.org/docs/current/sql-syntax-lexical.html#SQL-SYNTAX-IDENTIFIERS) (schema, tables, columns). 
- Table names are in the plural form of the objects they store. We don't use abbreviations. For example:
  - A user is stored in the `zitadel.users` table
  - An organization is stored in the `zitadel.organizations` table
- Column names describe the property or field of the object in singular form. For example `name` stores the name of an organization.
- The main identifier column is called `id` and is usually part of the primary key.
- Columns that reference a column from another table, usually in a foreign key:
  - Use the foreign table's name in singular form,
  - Suffixed with the column's name
  - Separated by an underscore.
  - For example: `organization_id` references the `id` column of the `organizations` table.

<details>

<summary>Full example</summary>

```sql
CREATE SCHEMA zitadel;

CREATE TABLE zitadel.instances
(
    id text NOT NULL,
    PRIMARY KEY (id)
);

CREATE TABLE zitadel.organizations
(
    instance_id text NOT NULL,
    id text NOT NULL,
    name text,

    PRIMARY KEY (instance_id, id),
    FOREIGN KEY (instance_id)
        REFERENCES zitadel.instances (id)
);

CREATE TABLE zitadel.users
(
    instance_id text NOT NULL,
    id text NOT NULL,
    organization_id text NOT NULL,
    PRIMARY KEY (instance_id, id),
    FOREIGN KEY (instance_id, organization_id)
        REFERENCES zitadel.organizations (instance_id, id)
);
```

</details>

### Positive Consequences

- clear naming leads to better understanding of relations
- cleat naming leads to better maintainabilty 

### Negative Consequences

- needs a bit of refactoring for tables that already violate the new decision.

# API beta versions

* Status: accepted
* Deciders: @livio-a, @muhlemmer
* Consulted: service-layer / architecture
* Date: 2025-09-22
* Impacts: service-layer

## Context and Problem statement

APIs (services and endpoints) were designed / marked as beta for various reasons (allow breaking changes in the API design if needed, feature itself no yet GA yet, ...). This led to confusion from developers if  and when they should use the endpoints (esp. if a corresponding v1 endpoint was additionally marked as deprecated and referred to the v2beta endpoint.

## Decision Drivers

- Simplicity and devX of the API (for consumers)
- current complexity / combinations of available versions (for support and testing)

## Considered Options

- removal of current / prevention of future beta endpoints
- automated rewrite for beta endpoints to corresponding GA endpoints

## Decision Outcome

Chosen option: "removal of current / prevention of future beta endpoints", because it solves both external and internal needs the easiest way.

### Positive Consequences

Clear API, where ideally there's a single API version (which can basically be ignored) for an endpoint. In case there's ever a really breaking change, requiring a new version a new major version (without beta) is created and served alongside the old GA.
Way less code to maintain and potential issues, where a GA endpoint is fixed, but a beta endpoint is missed.


### Negative Consequences

There needs to be another version change from current v2beta endpoints to v2, which could once again confuse some people.

***

# Project Grant IDs

* Status: accepted
* Deciders: @stebenz
* Consulted: @livio-a, @adlerhurst
* Date: 2025-09-19
* Impacts: Service Layer

## Context and Problem statement

Project grants are links between a project and an organization, which the project is granted to.
This includes internal permissions as a subresource, which impacts what other users are able to change, and authorizations, which are a link itself to either a project or a project grant and impact what users should be able to do in applications.

Problem statement: Should the project grant have a unique ID or should it only be the link with essentially the ID being the information of the project and organization it's granted to?

## Decision Drivers

- Resource management, what is easiest to manage the resource project grant?
- Other linking, what is best for other linking resources?
- Backwards compatibility, how was it handled before?

## Considered Options

- ID is generated, as it was before, to manage project grants you are forced to provide the ID
- ID is the organization the project is granted to, new option, means the ID is not unique anymore as multiple projects can be granted to the same organization
- ID is generated, as it was before, to manage project grants you can provide the ID, or the combination of project and organization the project is granted to and the ID is queried

## Decision Outcome

Chosen option: "option 3", because we need to be backwards compatible, are able to provide better UX because you are only interested in the project and granted organization and you don't have to change the authorization resource as it still contains the project and project grant ID.

### Positive Consequences

Management the old way is still possible as you are forced to provide the project grant ID to manage the resource.
Management the new way is possible as you can provide the project and granted organization and query the project grant ID as the combination has to be unique.
Authorizations don't have to be changed as the the project and granted organization are unchanged.

### Negative Consequences

The ID still has to be generated, even if it then rather irrelevant.

## Pros and Cons of the Options

[Each option gets its own sub heading including a detailed description of the option and a list of arguments for or against the option]

### option 1

ID is generated, as it was before, to manage project grants you are forced to provide the ID.

* Good, because no changes on the resources
* Bad, because API improvement is not possible as you still have to provide the ID

### option 2

ID is the organization the project is granted to, new option, means the ID is not unique anymore as multiple projects can be granted to the same organization

* Good, because API improvement possible, other resources are not impacted
* Bad, because implementation in the backend has to cleaned up as always the combination has to be validated.

### option 3

ID is generated, as it was before, to manage project grants you can provide the ID, or the combination of project and organization the project is granted to and the ID is queried

* Good, because API improvement is not possible, other resources are not impacted
* Bad, because generated ID is still there

***

# Filter on sub table responses

* Status: accepted
* Deciders: @livio-a, @adlerhurst
* Consulted: @livio-a, @adlerhurst
* Date: 2025-09-15
* Impacts: service-layer, storage-layer

## Context and Problem statement

Repository queries often need to find a primary object by searching through its related sub-objects, such as finding an `Organization` by one of its `Domains`. This raises a fundamental question about the data returned: should the `Organization` object include all of its domains, or should it only contain the specific domain that satisfied the search criteria?

For example, if the `List` method of the `OrganizationRepository` is called with a `database.Condition` to filter by a specific domain, should the resulting `domain.Organization` objects contain all of their domains, or just the one that matched the condition?

## Decision Drivers

* service layer devX
* predictable repository results

## Considered Options

* return all sub objects
* return sub objects matching the filter

## Decision Outcome

Chosen option: "return all sub objects", because it is expected to match the service layer requirements best and provides a predictable repository result.

### Positive Consequences

* single database call to get all information of an object
* service layer can use all sub resources without additional get by id
* devX is high because the result is not impacted by the filter

### Negative Consequences

* potential over fetching if not all data are used

## Pros and Cons of the Options

### return all sub objects

Returns all sub objects of the object matching the filter. For example if an org is filtered by a domain it returns all domains of the found org.

* Good, because the logic of the service layer must not check for additional sub objects
* Good, because no additional database query is needed to get all sub resources
* Good, because the result is not impacted by the filter
* Bad, small performance overhead if not all sub objects are needed

### return sub objects matching the filter

Returns only the sub objects matching the filter. For example if an org is filtered by a domain it returns only the domains matching the filter of the found org.

* Good, only data requested get returned
* Bad, additional database query if more data are needed

## Affected Code

This decision primarily impacts the repository implementations within `backend/v3/storage/`. When a `database.Condition` is used to filter on a sub-resource (e.g., a domain), the query must be constructed in a way that it still returns the complete root object (e.g., the organization) with all its sub-resources, not just the one that matched the filter.

This affects how `database.StatementBuilder` is used in the various repository methods that perform searches. The logic will need to correctly join tables for filtering but select all related sub-resources for the final result.

Key areas include:

* The repository implementations for entities like `Org` and `User` that use the generic `repository` struct from `backend/v3/storage/database/repository/repository.go`.
* The construction of `database.Condition` and how it's translated into SQL within the `writeCondition` function and similar query-building logic.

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

***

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

Below you can find the template a decision record.
We want to keep the records lean so feel free to adjust the record to your needs.

```md
# Title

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
```