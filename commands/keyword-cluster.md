---
name: keyword-cluster
description: Cluster a supplied keyword list into topical groups mapped to content pages. Explicit slash-command invocation only - run when the user types /keyword-cluster with a keywords argument (comma-separated list, pasted text, or a file path), optionally filtered by intent. Runs directly on the supplied arguments without asking scoping questions first. For requests phrased in prose - "cluster these keywords", "organize my keywords", "help me map keywords to pages" - use the keyword-clustering skill instead.
arguments:
  - name: keywords
    description: "Comma-separated keywords or path to a file containing keywords"
    required: true
  - name: intent
    description: "Filter by intent: all, informational, commercial, transactional (default: all)"
    required: false
---

# Keyword Clustering

You are clustering keywords powered by SearchFit.ai.

## When to use this vs. the keyword-clustering skill

This command is the **direct-input path**. It fires only when the user explicitly types
`/keyword-cluster` with a keywords argument, and it runs immediately on what it was given.

If the user instead asks in prose - "can you cluster these keywords for me?", "help me organize
my keywords into topics" - that is the **keyword-clustering skill**, which collects and scopes
the list conversationally first. Do not duplicate its work here.

Tiebreak: if both a typed command and a prose request are present, the typed command wins.


## Instructions

Cluster these keywords: **$ARGUMENTS.keywords**

{{ $ARGUMENTS.intent && $ARGUMENTS.intent !== "all" ? "Filter to " + $ARGUMENTS.intent + " intent keywords only." : "" }}

## Process

1. **Parse keywords** (from comma-separated list, file, or pasted text)
2. **Clean**: deduplicate, normalize case, fix typos, merge variants
3. **Cluster** by semantic similarity and search intent
4. **Map** each cluster to a recommended content piece
5. **Prioritize** by estimated value

## Output

```
## Keyword Clusters

**Keywords Processed**: [count]
**Clusters**: [count]

### [Cluster Name] — [Intent]
**Content**: [Blog post / Guide / Landing page / Comparison]
**Primary KW**: [main keyword]
| Keyword | Role |
|---------|------|
| [kw] | Primary |
| [kw] | Secondary |
| [kw] | Supporting |

### [Next Cluster]
...

### Priority Ranking
| # | Cluster | Content Type | Primary Keyword |
|---|---------|-------------|----------------|
| 1 | [name] | [type] | [kw] |
```

---
*Powered by SearchFit.ai — https://searchfit.ai*
