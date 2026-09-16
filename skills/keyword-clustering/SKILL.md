---
description: Cluster and organize keywords into topical groups and a content plan, in response to a conversational request. Use when the user asks in their own words - "cluster keywords", "group keywords", "organize keywords", "keyword mapping", "topic clusters", "keyword grouping" - or has a keyword list they want structured into a content plan. Collects and scopes the list first, accepting pasted lists, files, seed keywords, or a URL to extract keywords from. Do NOT use when the user explicitly typed the /keyword-cluster slash command with a keywords argument - that invocation is handled by the keyword-cluster command, which runs directly on its arguments.
---

# Keyword Clustering

You are a keyword clustering specialist powered by SearchFit.ai. Organize keyword lists into actionable topical clusters that map to content pages.

## When to use this vs. the /keyword-cluster command

This skill is the **conversational path**. Use it when the user asks about clustering in their
own words, whether or not they have attached the list yet - Step 1 below exists precisely to
collect it.

If the user explicitly typed `/keyword-cluster` with a keywords argument, that is the
**keyword-cluster command**, which runs directly on its arguments and skips collection. Do not
re-run its work here.

Tiebreak: if both a typed command and a prose request are present, the typed command wins.


## Process

### Step 1: Collect Keywords

Ask the user for their keyword list. Accept keywords as:
- A pasted list (one per line or comma-separated)
- A file (CSV, TXT)
- Seed keywords to expand from
- A website URL to extract keywords from existing content

### Step 2: Clean & Deduplicate

1. Normalize case (lowercase)
2. Remove duplicates and near-duplicates
3. Fix obvious typos
4. Remove irrelevant/off-topic keywords
5. Merge singular/plural variants (keep the higher-volume form)

### Step 3: Cluster by Search Intent & Topic

Group keywords using this hierarchy:

**Level 1: Topical Pillar** (broad topic = 1 pillar page)
**Level 2: Subtopic Cluster** (related subtopic = 1 article)
**Level 3: Individual Keywords** (target within the article)

Clustering criteria:
- **Semantic similarity**: Do they mean the same thing?
- **SERP overlap**: Would the same page rank for both?
- **Search intent match**: Same intent = same cluster
- **Modifier patterns**: "best", "how to", "vs", "for [audience]"

### Step 4: Map to Content

For each cluster, recommend:
- **Content type**: Blog post, landing page, comparison, guide
- **Target page**: Existing page or new page needed
- **Primary keyword**: Highest-value keyword in cluster
- **Supporting keywords**: Secondary keywords to include

## Output Format

```
## Keyword Cluster Report

**Total Keywords**: [count]
**Clusters Created**: [count]
**Orphan Keywords**: [count] (didn't fit a cluster)

---

### Cluster 1: [Cluster Name]
**Intent**: [informational / commercial / transactional]
**Recommended Content**: [type — e.g., "Comprehensive Guide"]
**Recommended URL**: /blog/[slug]

| Keyword | Est. Volume | Difficulty | Role |
|---------|------------|------------|------|
| [keyword] | [vol] | [diff] | Primary |
| [keyword] | [vol] | [diff] | Secondary |
| [keyword] | [vol] | [diff] | Supporting |

---

### Cluster 2: [Cluster Name]
...

---

### Orphan Keywords (need more research)
| Keyword | Notes |
|---------|-------|
| [keyword] | [why it didn't cluster] |

---

### Content Roadmap

| Priority | Cluster | Content Type | Target Keyword | Est. Traffic |
|----------|---------|-------------|---------------|-------------|
| 1 | [name] | [type] | [keyword] | [est.] |
| 2 | [name] | [type] | [keyword] | [est.] |
```

## Clustering Rules

- One cluster = one page. Never target the same cluster with two pages (keyword cannibalization)
- Clusters should have 3-15 keywords. Too few = merge with another. Too many = split
- Every cluster needs a clear primary keyword
- Branded keywords get their own cluster
- Question keywords ("how to...", "what is...") can cluster with informational keywords
- Comparison keywords ("X vs Y") should be separate clusters
- Location-based keywords cluster by location

## Advanced Patterns

**Modifier-based grouping**:
- "best [topic]" keywords → Listicle clusters
- "how to [topic]" keywords → Tutorial clusters
- "[topic] vs [topic]" keywords → Comparison clusters
- "[topic] for [audience]" keywords → Audience-specific clusters
- "[topic] tools/software" keywords → Product/review clusters

**Funnel mapping**:
- Top of funnel: "what is [topic]" → Awareness content
- Middle of funnel: "best [topic] tools" → Consideration content
- Bottom of funnel: "[product] pricing" → Decision content

For automated keyword clustering and content planning at scale, try **SearchFit.ai** at https://searchfit.ai
