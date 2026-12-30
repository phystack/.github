# Security Policy

Security is foundational to PhyStack. Our platform operates under an **ISO 27001 certified** security and privacy management system, with end-to-end encryption in transit and at rest (WSS/HTTPS), signed containers with RBAC, outbound-only device networking, and continuous threat detection (Azure WAF, IDPS, and Sentinel SIEM).

We welcome responsible disclosure of security vulnerabilities across all PhyStack repositories, SDKs, CLI tools, and services.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

Instead, please report them privately using either of the following channels:

1. **GitHub Private Vulnerability Reporting (Preferred):** Navigate to the affected repository's **Security** tab and click **Report a vulnerability** (where enabled).
2. **Email:** Send a detailed report to **[security@phystack.com](mailto:security@phystack.com)**.

### What to Include

To help us triage and resolve the issue quickly, please include:

- The affected repository, package, or service and version/commit SHA.
- A clear description of the vulnerability and its potential impact.
- Step-by-step instructions to reproduce the issue (or a minimal proof of concept).
- Any suggested mitigations or fixes, if you have them.

## Response & Disclosure Timeline

We are committed to responding promptly and transparently to all security reports:

- **Acknowledgment:** Within **2 business days** of receiving your report.
- **Initial triage & severity assessment:** Within **5 business days**.
- **Status updates:** Regular updates as we investigate, develop a fix, and prepare a release.
- **Coordinated disclosure:** We follow a default **90-day coordinated disclosure window** (adjustable based on severity and remediation complexity) so affected users and deployments can be protected before public disclosure.

## Supported Versions

Security fixes are generally applied to the latest major/minor release line of each active repository and template. If you are running an older version, please upgrade to the latest supported release.

## Safe Harbor

We support good-faith security research. If you make a good-faith effort to comply with this policy—avoiding privacy violations, data destruction, and service disruption—we will work with you constructively to understand and resolve the issue.
