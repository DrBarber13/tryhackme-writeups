# Phishing Analysis Fundamentals

**Source:** Independent defensive learning  
**Status:** Complete topic note

## Learning objective

Evaluate a suspicious message safely, determine likely intent, scope exposure, and recommend proportionate containment.

## Analysis layers

1. **Message context** — expected sender, business purpose, urgency, and requested action.
2. **Identity evidence** — sender, reply-to, return path, and authentication alignment.
3. **Content** — display-name impersonation, language, branding, and credential pressure.
4. **URLs** — visible text versus destination, redirects, domain age or reputation where authorized, and credential-themed paths.
5. **Attachments** — type, hashes, static properties, and sandbox results from approved tooling.
6. **Impact evidence** — recipients, clicks, replies, downloads, sign-ins, session changes, and follow-on activity.

## Response decisions

| Situation | Response |
|---|---|
| Delivered but not opened | Remove matching messages and block confirmed indicators |
| Link clicked, no credentials entered | Review endpoint and sign-in activity; continue monitoring |
| Credentials entered | Revoke sessions, reset credentials, review authentication methods, investigate access |
| Attachment executed | Isolate the endpoint, preserve evidence, and begin host scoping |

## Safety

Links and attachments are never opened directly on a normal workstation. Analysis uses authorized tooling and preserved evidence. Public notes never contain live malicious indicators, victim information, flags, or challenge answers.

## Key lesson

Header or URL analysis alone does not establish impact. The investigation must connect the message to recipient actions, identity telemetry, endpoint evidence, and the response timeline.
