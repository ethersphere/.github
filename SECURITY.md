# Security Policy

This is the default policy for repositories in the `ethersphere` organization.
A repository with its own `SECURITY.md` uses that one instead.

## Reporting a vulnerability

**Step 1: file a private vulnerability report on GitHub.** On the affected repository, open the
**Security** tab and choose **Report a vulnerability**, or go directly to
`https://github.com/ethersphere/<repository>/security/advisories/new`. The report is visible only
to the repository's maintainers, and the fix and any advisory are coordinated in the same place.

**Step 2: send a short email to security@ethswarm.org with the link to your report.** One line
is enough. The mailbox is read by the security team across all repositories, so this makes sure
the report is seen even if the repository's maintainers are away.

If the problem is not tied to one repository (for example a Swarm Foundation service or website),
or you cannot use GitHub, email security@ethswarm.org with the full report instead.

Please do not open a public issue for a vulnerability.

Include whatever you have: the repository, the version or commit you tested, how to reproduce the
problem, and what an attacker gets out of it. A rough report is better than no report; follow-up
questions will come if more is needed.

We confirm receipt and tell you when a fix is released. We do not operate a bug bounty, and we
do not publish reporter names in release notes by default.

If two weeks pass with no human reply, assume the message got lost. Resend it, or escalate: the
[OpenSSF finder guide](https://github.com/ossf/oss-vulnerability-guide/blob/main/finder-guide.md)
lists the options, and [CERT/CC](https://kb.cert.org/vuls/report/) takes reports when
coordination with a project breaks down.

Design weaknesses that nobody can exploit today can be discussed openly in an issue.

## Reporting content on a public gateway

Malware, phishing or illegal content reachable through a Swarm gateway is not a bug in Bee.
Report it to the operator of the gateway you used. For gateways run by the Swarm Foundation,
email security@ethswarm.org.

## Everything else

For normal bugs, open an issue in the repository the bug is in.
