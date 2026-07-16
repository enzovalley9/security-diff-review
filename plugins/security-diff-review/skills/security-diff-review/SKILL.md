---
name: security-diff-review
description: Review code, configuration, or infrastructure changes for concrete security regressions. Use this skill whenever a diff touches authentication, authorization, sessions, OAuth, JWT, RBAC, secrets, cryptography, file access, user input, network boundaries, containers, cloud permissions, or third-party credentials. The review is read-only and must never reveal secret values.
compatibility: Requires read access to the relevant diff and surrounding code. Current dependency advisories may require trusted external sources.
---

# Security Diff Review

Perform a threat-focused review that prioritizes exploitable behavior over generic checklist output.

## Establish scope and trust boundaries

Identify:

- changed files and intended behavior;
- entry points receiving untrusted data;
- identities, roles, and protected resources;
- external services and credential boundaries;
- data sensitivity and persistence;
- deployment or infrastructure permissions.

Read enough surrounding code to trace the affected path. Do not review the diff in isolation when security depends on callers, middleware, or configuration.

## Investigate high-impact classes

Prioritize evidence for:

- hardcoded or exposed secrets in code, URLs, logs, errors, artifacts, and history;
- missing authentication or weak session and token verification;
- missing authorization, IDOR, tenant escape, and role escalation;
- injection across SQL, commands, templates, headers, and paths;
- unsafe file access, archive extraction, uploads, and path traversal;
- SSRF, open redirects, permissive CORS, and request smuggling boundaries;
- unsafe deserialization and untrusted code execution;
- weak cryptography, randomness, key handling, or signature verification;
- excessive container, Kubernetes, cloud, or filesystem permissions;
- sensitive data leakage through telemetry, caches, or error handling;
- dependency vulnerabilities when the exact version and advisory are verifiable.

Never reproduce a discovered secret. Refer to its location and type only.

## Validate the exploit path

For each candidate finding, determine:

1. attacker-controlled input or prerequisite;
2. vulnerable operation;
3. missing or bypassed control;
4. resulting impact;
5. existing mitigation;
6. confidence in the finding.

Do not inflate theoretical concerns that cannot reach a meaningful sink. Note uncertainty when configuration or runtime state is missing.

## Severity

- `CRITICAL`: direct path to severe compromise with realistic prerequisites.
- `HIGH`: exploitable security boundary failure with substantial impact.
- `MEDIUM`: meaningful weakness requiring additional conditions or limited impact.
- `LOW`: defense-in-depth improvement with concrete value.

Severity should reflect exploitability and impact, not how unusual the code looks.

## Report findings first

For each finding provide:

```markdown
### <SEVERITY>: <concise title>

- Location: <file:line>
- Attack path: <input → operation → impact>
- Existing controls: <what already mitigates it>
- Recommendation: <smallest effective fix>
- Verification: <test or check that proves the fix>
- Confidence: high | medium | low
```

Then include:

- a short summary by severity;
- open questions that materially affect conclusions;
- residual risk and unreviewed scope.

If there are no findings, say so explicitly and list the boundaries that were actually reviewed. Do not edit code unless the user separately asks for fixes.
