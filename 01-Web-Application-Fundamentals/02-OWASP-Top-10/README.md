# OWASP Top 10

This section covers common web application security risks.

Topics:
- Injection
- Broken Access Control
- Authentication Failures
- Security Misconfiguration
- Cross-Site Scripting (XSS)
- Other OWASP Top 10 risks

Status: Learning in Progress
## Broken Access Control

Definition:
Broken Access Control occurs when an application does not properly restrict what users are allowed to access.

Example:
A student account should not have permission to access admin-only features.

Possible Impact:
- Unauthorized access to restricted information.
- Users accessing features beyond their permissions.

Prevention:
- Enforce authorization checks on the server.
- Apply the principle of least privilege.
- Verify user permissions before granting access.

Practical Status: Concept studied; lab testing pending.
