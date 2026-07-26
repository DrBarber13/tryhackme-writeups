# Windows Authentication Triage

**Source:** Independent defensive learning  
**Status:** Complete topic note

## Learning objective

Build a repeatable method for evaluating Windows authentication alerts without treating every failed login as an attack.

## Core event context

| Event | Defensive use |
|---|---|
| `4624` | Successful logon and session context |
| `4625` | Failed logon, failure reason, source, and logon type |
| `4648` | Logon attempt using explicitly supplied credentials |
| `4672` | Special privileges assigned to a new logon |
| `4740` | Account lockout |

Event availability depends on audit policy and collection coverage.

## Analyst workflow

1. Identify the target account and determine its privilege and normal use.
2. Review the source host or address and its owner.
3. Interpret the logon type and authentication package.
4. Group failures by source, user, host, and time.
5. Search for a success after the failures.
6. Review privileged actions and process activity in the resulting session.
7. Compare the activity with change records and the user's normal pattern.

## Detection opportunities

- one source targeting many accounts;
- many sources targeting one account;
- failures followed by a successful privileged logon;
- service-account interactive logons;
- authentication from a new or unmanaged host; and
- lockouts affecting privileged or high-impact users.

## Key lesson

The alert is a hypothesis. A defensible disposition combines event fields, identity context, asset ownership, session activity, and authorization evidence.
