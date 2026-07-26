# Network Traffic Triage

**Source:** Independent defensive learning  
**Status:** Complete topic note

## Learning objective

Translate an unusual connection into an investigation plan that separates benign rarity from malicious behavior.

## Triage sequence

```mermaid
flowchart LR
    Alert["Unusual connection"] --> Asset["Identify source and destination assets"]
    Asset --> Service["Resolve service, port, and process"]
    Service --> Baseline["Compare with peer and historical baseline"]
    Baseline --> Enrich["Add DNS, proxy, identity, and threat context"]
    Enrich --> Decide{"Explained and authorized?"}
    Decide -->|"Yes"| Close["Document and tune narrowly"]
    Decide -->|"No"| Escalate["Scope, contain, and preserve evidence"]
```

## Questions to answer

- Are both endpoints expected and managed?
- Is the destination internal, external, newly observed, or rare?
- Which process and user initiated the connection?
- Does the port match the actual protocol?
- Is the timing periodic, interactive, or tied to a scheduled task?
- Did DNS, proxy, or endpoint logs show related activity?
- Is the behavior common among peer systems?

## Common false positives

Health checks, software updates, service discovery, vulnerability scanners, backup traffic, cloud metadata access, and newly deployed applications can all appear unusual before the baseline is updated.

## Escalation indicators

An unexplained process, credential access, persistence, repeated encrypted connections to a new destination, unusual data volume, or activity spanning multiple hosts increases priority.

## Key lesson

Ports and anomaly scores provide leads, not verdicts. Asset and process context determine whether an unusual connection is meaningful.
