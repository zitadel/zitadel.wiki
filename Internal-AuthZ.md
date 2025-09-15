
Internal AuthZ refers to the management and enforcement of Zitadel's API permissions and roles of administrator users of instances, organizations, project and project grant.
This document acts as a target design for a new "permission framework" build on top of the Relational tables.

# Definitions

## RBAC

Zitadel uses Roles which map to a set of permissions. The permissions are in the form of `user.write` or `org.read`. Permissions are defined as constants in the `internal/domains` package. Roles are defined on system and instance level. An organization or project will not have the ability of defining its own roles.

### System roles

System roles are defined in the runtime configuration and are applied to a system user, also part of the same config file.
When a system user's token is verified, the user ID, user roles and system role-permission mapping are added to the context, and then passed to a Pl/SQL permission function.

## Administrators

Administrators are users which received an Internal AuthZ role to any of the [level](#levels) objects.

## Levels

Permissions are applied in a top-down fashion. A higher level permission of an administrator applies to all descendants of the object.

### Instance

The instance acts as a top-level container for all other objects in Zitadel. Roles can be assigned to any user of the instance, which makes them *"instance administrators"*. Through [RBAC](#rbac), permissions obtained on instance level applies to all objects in the instance.

### Organization

Organizations are business-level objects that contain projects, users and are capable of overriding some instance level settings and policies.
Organization roles can be assigned to any user of the instance, which makes them *"organization administrators"*
Through [RBAC](#rbac), permissions obtained on organization level apply to all objects in the organization, with special consideration for [Project Grants](#project-grant). Any permission obtained through the [Instance](#instance) apply recursively to the organization. However, permissions obtained from an organization do not apply to the instance or other organizations.

### Project

Projects organize applications, APIs and [User Grants](#user-grants) for end-user permissions.
Projects are "owned" by one organization, currently identified through the `resource_owner`.
Project roles can be assigned to any user of the instance, which makes them *"project administrators"*
Through [RBAC](#rbac), permissions obtained on project level apply to all objects in the project, excluding [Project Grants](#project-grant).
Any permission obtained through the [Instance](#instance) or owning [Organization](#organization) apply recursively to the project.
However, permissions obtained from a project do not apply to the instance, organizations or any other project.

### Project Grant

Project Grants allow the management of [User Grants](#user-grants) through another organization then the [Project's](#project) owning [organization](#organization).
A project grant is "owned" by the granting organization the project belongs to, currently identified through the `resource_owner`.
Project Grant roles can be assigned to any user of the instance, which makes them *"project grant administrators"*
Through [RBAC](#rbac), permissions obtained on project level apply to all objects in the project grant.
Any permission obtained through the [Instance](#instance) or obtained through the **granted** organization apply recursively to the project.
Note: permissions obtained though the owning organization do not apply to the Project Grant.
However, permissions obtained though the owning organization do not apply to the Project Grant. Permissions obtained from a project grant do not apply to the instance, organizations, project or any other project grant.

### Self

Self is an implicit permission granted to all users. Users always have permission to read and write to their own user object.

**Discussion**: do we want to keep this, or just define a default role that is assigned to all users?

## User grants

End-user permissions are managed through *"user grants"* and work independent from the internal AuthZ system.
Their management and enforcement  is outside the scope of this document.

# Data model

<img alt="Zitadel internal AuthZ ERD" src="https://github.com/user-attachments/assets/e54f50a5-04d1-42a5-ab3a-0e5ffd51fae2" />

Above is a simplefied ERD drawing of the internal AuthZ related tables. The tables are simplified and only define the identifiers
used to define foreign constraints.

## Table dependencies 

Internal AuthZ depends on the following tables, however the complete definitions of these tables falls outside the scope of this document.

- `instances` is the top level table
- `organizations` are in a one-to-many relationship to instances:
  - Multiple organization reference a single instance by the `instance_id` column. 
- `projects` are in a one-to-many relationship to organizations.
  - Multiple projects reference a single organization by the `instance_id` and `organzation_id` columns. 
- `project_grants` are in a one-to-many relationship with projects and organizations as well.
  - Multiple project grants reference a single project by the `instance_id`, `owner_organization_id` and `project_id` columns.
  - Multiple project grants reference a single organization by the `instance_id` and `granted_organization_id` columns.
  - The `owner_organization_id` column may never be equal to the `granted_organization_id` column of a record.
- `users` are in a one-to-many relationship to organizations:
  - Multiple users reference a single organization by the `instance_id` and `organzation_id` columns.

## Internal Authz tables

The following tables are direct part of the Internal AuthZ schema:

- `role_permissions` define the mapping of a role name to the actual permission on instance level. There is a one-to-many relationship to instances.:
  - Multiple roles reference a single instance by the `instance_id` column.
  - The `role` column is not unique. A role may occur multiple times
  - A permission may only be defined once for a role inside the instance. The primary key uses the `instance_id`, `role` and `permission` columns.
- All the `*_administrator` tables assign administrator roles to a specific level object as a 2-dimensional join tables. It creates many-to-many relationships between the objects, users and their roles.
  - `instance_administrators`:
    - Multiple users reference a single instance by the `instance_id` column.
    - Multiple users reference multiple roles from the `role_permissions` table by the `instance_id` and `role` columns.
    - A role may only be defined once for a user on an instance. The primary key uses the `instance_id`, `user_id` and `role` columns.
  - `organization_administrators`:
    - Multiple users reference a multiple organizations by the `instance_id` and `organization_id` columns.
    - Multiple users reference multiple roles from the `role_permissions` table by the `instance_id` and `role` columns.
    - A role may only be defined once for a user on an organization. The primary key uses the `instance_id`, `organization_id`, `user_id` and `role` columns.
  - `project_administrators`:
    - Multiple users reference a multiple projects by the `instance_id` and `project_id` columns.
    - Multiple users reference multiple roles from the `role_permissions` table by the `instance_id` and `role` columns.
    - A role may only be defined once for a user on an project. The primary key uses the `instance_id`, `project_id`, `user_id` and `role` columns.
  - `project_grant_administrators`:
    - Multiple users reference a multiple projects grants by the `instance_id` and `project_grant_id` columns.
    - Multiple users reference multiple roles from the `role_permissions` table by the `instance_id` and `role` columns.
    - A role may only be defined once for a user on an project grant. The primary key uses the `instance_id`, `project_grant_id`, `user_id` and `role` columns.

# Enforcement

Section TBD
