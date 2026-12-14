# Security Policy

VectorCore components sit in the core of mobile networks, so we take security reports seriously.

## Reporting a vulnerability

**Please do not open a public issue for security problems.**

Report it privately through GitHub instead:

1. Go to the affected repo's **Security** tab.
2. Click **Report a vulnerability**.
3. Describe the issue, the affected component and version or commit, and how to reproduce it.

We'll acknowledge the report, work on a fix, and credit you in the advisory unless you'd rather stay anonymous.

## Scope

In scope:

- Code in any repo under [vectorcore-mobile](https://github.com/vectorcore-mobile)
- Protocol handling flaws (Diameter, GTP, PFCP, S1AP/NGAP, SIP, SMPP, IKEv2/EAP and others) that allow crashes, authentication bypass, subscriber data exposure or traffic interception

Out of scope:

- Weaknesses in the 3GPP specifications themselves, unless our implementation makes them worse
- Deployments that ignore the documented configuration (for example, exposing management interfaces to the internet)

## Supported versions

Fixes go to the default branch (or `dev`) and into the next release. Please test against the latest code before reporting.
