# Security and Access Management

Use this guide to apply general security and access-management practices when administering the sample application.

> **Important:** This article provides general documentation guidance, not a product-specific security configuration. Follow your organization's security policies and the target product's official security documentation.

## Protect administrator accounts

- Use an individually assigned administrator account.
- Use strong, unique credentials in accordance with organizational policy.
- Enable multi-factor authentication when required and supported.
- Do not share administrator accounts.
- Do not disclose passwords, recovery codes, or authentication tokens.
- Sign out when you finish an administrative session.
- Report suspected account compromise through the approved security process.

## Manage access responsibly

1. Confirm that an access request is approved.
2. Identify the user and the resource.
3. Select the least-privileged role that meets the requirement.
4. Verify the resulting access.
5. Record the change as required by policy.

Review access when a user's responsibilities change or when an account is no longer needed.

## Review authentication settings

If the application exposes authentication settings:

1. Open the approved security or authentication area.
2. Review the available controls.
3. Compare the current configuration with the organization's security requirements.
4. Change settings only when authorized.
5. Validate the result using the approved test process.
6. Record the change.

Do not disable security controls to resolve a sign-in problem without authorization.

## Manage external access

Before granting access to an external user:

- Confirm the business purpose.
- Verify the recipient's identity.
- Obtain required approval.
- Limit access to the required resource and period.
- Follow contractual and information-handling requirements.
- Review or revoke access when it is no longer required.

The product may provide guest access or external collaboration controls, but availability and behavior must be verified.

## Handle sensitive information

- Do not place credentials or secrets in task descriptions, comments, or public documentation.
- Use approved secret-management systems for sensitive values.
- Share diagnostic files only through approved channels.
- Check screenshots for personal or confidential information before sharing.
- Follow data classification and retention policies.

## Respond to suspected unauthorized access

1. Follow the organization's incident response process immediately.
2. Record the relevant observations without altering evidence.
3. Notify the designated security or IT team.
4. Perform account or access changes only as directed by the incident response team.
5. Preserve required records according to policy.

Do not investigate beyond your authorization or make unapproved changes that could affect evidence.

## Related information

- [User Management](user-management.md)
- [Roles and Permissions](roles-and-permissions.md)
- [Audit and Routine Maintenance](audit-and-maintenance.md)
- [Troubleshooting](troubleshooting.md)