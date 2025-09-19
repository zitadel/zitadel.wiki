Internal AuthZ refers to the management and enforcement of Zitadel's API permissions and roles of administrator users of instances, organizations, project and project grant. This document acts as a target design for a new "permission framework" built on top of the Relational tables.

# Definitions

## RBAC

Zitadel uses Roles which map to a set of permissions. The permissions are in the form of `user.write` or `org.read`. Permissions are defined as constants in the `internal/domains` package. Roles are defined on system and instance level. An organization or project will not have the ability of defining its own roles.

### System roles

System roles are defined in the runtime configuration and are applied to a system user, also part of the same config file. When a system user's token is verified, the user ID, user roles and system role-permission mapping are added to the context, and then passed to a Pl/SQL permission function.

## Administrators

Administrators are users which received an Internal AuthZ role to any of the [level](#levels) objects.

## Levels

Permissions are applied in a top-down fashion. A higher level permission of an administrator applies to all descendants of the object.

### Instance

The instance acts as a top-level container for all other objects in Zitadel. Roles can be assigned to any user of the instance, which makes them _"instance administrators"_. Through [RBAC](#rbac), permissions obtained on instance level applies to all objects in the instance.

### Organization

Organizations are business-level objects that contain projects, users and are capable of overriding some instance level settings and policies. Organization roles can be assigned to any user of the instance, which makes them _"organization administrators"_ Through [RBAC](#rbac), permissions obtained on organization level apply to all objects in the organization, with special consideration for [Project Grants](#project-grant). Any permission obtained through the [Instance](#instance) apply recursively to the organization. However, permissions obtained from an organization do not apply to the instance or other organizations.

### Project

Projects organize applications, APIs and [User Grants](#user-grants) for end-user permissions. Projects are "owned" by one organization, currently identified through the `resource_owner`. Project roles can be assigned to any user of the instance, which makes them _"project administrators"_ Through [RBAC](#rbac), permissions obtained on project level apply to all objects in the project, excluding [Project Grants](#project-grant). Any permission obtained through the [Instance](#instance) or owning [Organization](#organization) applies recursively to the project. However, permissions obtained from a project do not apply to the instance, organizations or any other project.

### Project Grant

Project Grants allow the management of [User Grants](#user-grants) through another organization than the [Project's](#project) owning [organization](#organization). A project grant is "owned" by the granting organization the project belongs to, currently identified through the `resource_owner`. Project Grant roles can be assigned to any user of the instance, which makes them _"project grant administrators"_ Through [RBAC](#rbac), permissions obtained on project level apply to all objects in the project grant. Any permission obtained through the [Instance](#instance) or obtained through the **granted** organization applies recursively to the project. Note: permissions obtained though the owning organization do not apply to the Project Grant. However, permissions obtained though the owning organization do not apply to the Project Grant. Permissions obtained from a project grant do not apply to the instance, organizations, project or any other project grant.

### Self

Self is an implicit permission granted to all users. Users always have permission to read and write to their own user object.

**Discussion**: do we want to keep this, or just define a default role that is assigned to all users?

## Authorizations

End-user permissions are managed through _"authorizations"_ and work independent from the internal AuthZ system. Their management and enforcement is outside the scope of this document.

# Visualization

This visualization shows how the current resources are managed and to which resourceowner they belong.
The color provides information on use cases and how the resources are structured on the different levels.

![Zitadel internal AuthZ Visualization](https://github.com/user-attachments/assets/78882bc8-9379-4c76-8ccf-db1e1b1b70c3)

# Data model

![Zitadel internal AuthZ ERD](https://github.com/user-attachments/assets/e54f50a5-04d1-42a5-ab3a-0e5ffd51fae2) Above is a simplified ERD drawing of the internal AuthZ related tables. The tables are simplified and only define the identifiers used to define foreign constraints.

## Table dependencies

Internal AuthZ depends on the following tables, however the complete definitions of these tables falls outside the scope of this document.

- `instances` is the top level table
- `organizations` are in a one-to-many relationship to instances:
  - Multiple organizations reference a single instance by the `instance_id` column.
- `projects` are in a one-to-many relationship to organizations.
  - Multiple projects reference a single organization by the `instance_id` and `organization_id` columns.
- `project_grants` are in a one-to-many relationship with projects and organizations as well.
  - Multiple project grants reference a single project by the `instance_id`, `owner_organization_id` and `project_id` columns.
  - Multiple project grants reference a single organization by the `instance_id` and `granted_organization_id` columns.
  - The `owner_organization_id` column may never be equal to the `granted_organization_id` column of a record.
- `users` are in a one-to-many relationship to organizations:
  - Multiple users reference a single organization by the `instance_id` and `organization_id` columns.

## Internal Authz tables

The following tables are direct part of the Internal AuthZ schema:

- `role_permissions` define the mapping of a role name to the actual permission on instance level. There is a one-to-many relationship to instances.:
  - Multiple roles reference a single instance by the `instance_id` column.
  - The `role` column is not unique. A role may occur multiple times
  - A permission may only be defined once for a role inside the instance. The primary key uses the `instance_id`, `role` and `permission` columns.
- All the `*_administrator` tables assign administrator roles to a specific level object as a 2-dimensional join table. It creates many-to-many relationships between the objects, users and their roles.
  - `instance_administrators`:
    - Multiple users reference a single instance by the `instance_id` column.
    - Multiple users reference multiple roles from the `role_permissions` table by the `instance_id` and `role` columns.
    - A role may only be defined once for a user on an instance. The primary key uses the `instance_id`, `user_id` and `role` columns.
  - `organization_administrators`:
    - Multiple users reference multiple organizations by the `instance_id` and `organization_id` columns.
    - Multiple users reference multiple roles from the `role_permissions` table by the `instance_id` and `role` columns.
    - A role may only be defined once for a user in an organization. The primary key uses the `instance_id`, `organization_id`, `user_id` and `role` columns.
  - `project_administrators`:
    - Multiple users reference multiple projects by the `instance_id` and `project_id` columns.
    - Multiple users reference multiple roles from the `role_permissions` table by the `instance_id` and `role` columns.
    - A role may only be defined once for a user on a project. The primary key uses the `instance_id`, `project_id`, `user_id` and `role` columns.
  - `project_grant_administrators`:
    - Multiple users reference multiple projects grants by the `instance_id` and `project_grant_id` columns.
    - Multiple users reference multiple roles from the `role_permissions` table by the `instance_id` and `role` columns.
    - A role may only be defined once for a user on a project grant. The primary key uses the `instance_id`, `project_grant_id`, `user_id` and `role` columns.

# Enforcement

## Service layer

The service layer sets a required permission through a repository _option_. For example during a "Get User" API request, the service layer sets `user.write` as a required permission the the repository call. It may be desired to make repository calls without permissions, for example during OIDC requests where resources need to be read for token claims, outside the internal permission model. In such cases no permission option is passed to the repository package.

## Repository

The repository package is responsible for enforcing a particular permission. There is three modes of operation when interacting with resources.

1. Writing to a resource (command);
2. Getting a single object from a resource;
3. Searching a resource;

### Write commands

Before a write command is processed by the repository, a single check is made if the authenticated user has the required permission by the command package.
Through a helper function in Go an SQL query executes the following logic:

1. Find if the user has a role at the applicable `level` or higher. (Through a `*_administrator` table)
2. Find if an of the roles provide the required permission. (Through the `role_permissions` table)
3. When the user has the role, process the command. Otherwise return a permission denied error.

### Getting an object

When a get query for a single object is executed, a SQL function can assert if the required permission is given to read the object.
This saves a permission check roundtrip.

1. Find if the user has a role at the applicable `level` or higher. (Through a `*_administrator` table)
2. Find if an of the roles provide the required permission. (Through the `role_permissions` table)
3. When the user has the role, process the query. Otherwise return a permission denied error.

### Searching a resource

After a search, multiple objects may be returned. Enforcing permissions per object has a big impact on performance.
For each object, a permission function would need to be executed.
Instead, a determination is made which resources a user is allowed to access and that resulting list is applied as a filter to the search query.
A SQL function finds a list of resources the users has the required permission to. It may return a boolean variable if the permission was granted on instance level. In that case all objects in the resource are accessible to the user.

1. Use the required permission to find all roles that grant it. (Through the `role_permissions` table)
2. Find if the role is granted to the user on instance level. (Through the `instance_administrators` table). Terminate and return `true` if the role was found.
3. When the resource belongs to an organization or lower level, find all the organizations the user has any of the granting roles. (Through the `organization_administrators` table).
4. When the resource belongs to an project, find all the projects the user has any of the granting roles. (Though the `project_administrators` table).
5. When the resource belongs to an project grant, find all the project grants the user has any of the granting roles. (Though the `project_grant_administrators` table).
6. Return the found arrays of organization, project and project grant IDs.

**Note:** from a permission perspective project grants belong to the granted organization.
