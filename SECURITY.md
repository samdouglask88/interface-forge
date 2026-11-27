# Security policy

Please report security issues affecting the latest publicly distributed version of the skills. Examples include instructions that expose private data, execute commands outside the authorized scope, or direct an agent to an unsafe dependency or external service.

## Report privately

When private vulnerability reporting is enabled, open the repository's **Security** tab and select **Report a vulnerability**. If that option is unavailable, contact a maintainer through a private channel listed on their GitHub profile. Keep security-sensitive details out of public issues and pull requests.

Include the affected skill and version, agent and environment, expected and observed behavior, impact, and a minimal synthetic example. Redact credentials, private paths, client data, and sensitive screenshots. If a credential was exposed, revoke it through its issuer before including any evidence in a report.

Skills provide instructions to an agent. The host environment supplies the actual filesystem, permission, sandbox, and network controls.
