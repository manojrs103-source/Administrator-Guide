# Roles and Permissions

Use this guide to understand role-based access concepts and apply approved permissions in the sample application.

> **Sample application:** The roles and permission descriptions below are examples only. They do not represent a verified product access-control model.

## What is a role?

A role is a named collection of permissions. Assigning a role can make it easier to manage access consistently.

An illustrative application might use roles such as:

| Example role | Example responsibility |
|---|---|
| Organization administrator | Manage organization-level settings and users |
| Workspace administrator | Manage a specific workspace |
| Member | Create and update permitted work items |
| Viewer | View permitted content without editing it |

These names and capabilities are illustrative. A real product may use different roles, permissions, and inheritance rules.

## Understand permissions

A permission determines which actions a user can perform on a resource.

Examples include:

- View a workspace.
- Create or edit tasks.
- Invite workspace members.
- Manage workspace settings.
- Assign roles.
- Review administrative activity.

A role may include several permissions. Confirm the effective permissions in the target product before assigning a role.

## Apply least-privilege access

Assign users only the permissions required to perform their responsibilities.

1. Review the user's job-related access requirement.
2. Identify the resource or workspace the user needs.
3. Select the least-privileged approved role that meets the requirement.
4. Confirm whether the role grants access beyond the intended resource.
5. Assign the role through the approved process.
6. Verify the resulting access.

**Expected result:** The user receives the approved level of access.

## Review a user's permissions

1. Open the user's account or access details.
2. Review the assigned role.
3. Review any additional permissions or workspace memberships, if displayed.
4. Compare the access with the user's current responsibilities.
5. Raise or correct unexpected access through the approved process.

**Expected result:** The user's effective access is understood and any discrepancy is recorded for follow-up.

## Handle elevated access

Elevated roles can affect multiple users or organization settings.

- Grant elevated access only when approved.
- Use a separate administrator account when required by policy.
- Avoid using elevated privileges for routine tasks.
- Review elevated access periodically.
- Remove access when the business need ends.

## Related information

- [User Management](user-management.md)
- [Workspace Administration](workspace-administration.md)
- [Security and Access Management](security-and-access.md)