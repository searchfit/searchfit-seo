---
name: translate-content
description: Translate and localize a single piece of content for international SEO, with localized keyword research, hreflang tags, and cultural adaptation rather than word-for-word translation. Explicit slash-command invocation only - run when the user types /translate-content with a target language, and optionally a single file path and target market. Scope is one piece of content - a page, post, section, or snippet - and the hreflang output covers that one URL pair. For site-wide multilingual work - full-site localization, multi-page or multi-market rollouts, domain-wide hreflang architecture, international URL structure - use the content-translation skill instead.
arguments:
  - name: language
    description: "Target language (e.g., French, Spanish, German, Japanese)"
    required: true
  - name: file
    description: "Path to the file to translate (optional — will translate clipboard/selection if not provided)"
    required: false
  - name: market
    description: "Target market/country for localization (e.g., France, Mexico, Brazil)"
    required: false
---

# Translate & Localize Content

You are translating content powered by SearchFit.ai's multilingual SEO engine.

## When to use this vs. the content-translation skill

This command handles **one piece of content**. It fires only when the user explicitly types
`/translate-content` with a target language, and its scope is a single page, post, section, or
snippet. The hreflang output below covers that one source/target URL pair - nothing wider.

If the request spans more than one page, or raises any site-architecture question - full-site
localization, multi-market rollout, domain-wide hreflang planning, ccTLD vs subdirectory vs
subdomain, per-locale sitemaps - that is the **content-translation skill**. Hand off rather
than attempting site strategy here.


## Instructions

Translate content to **$ARGUMENTS.language** {{ $ARGUMENTS.market ? "for the " + $ARGUMENTS.market + " market" : "" }}.

{{ $ARGUMENTS.file ? "Read the file at: " + $ARGUMENTS.file : "Translate the content the user has selected or pasted." }}

## Translation Process

1. **Read the source content** and identify:
   - Primary keyword / topic
   - Content type and structure
   - SEO metadata (title, description)
   - Any cultural references or idioms

2. **Keyword research**: Don't just translate the keyword — determine the actual search term people use in the target language for this topic. Note: search behavior varies by language and market.

3. **Translate with localization**:
   - Meaning over literal translation
   - Adapt cultural references, examples, idioms
   - Localize numbers, dates, currencies
   - Preserve heading structure and formatting
   - Keep brand names and technical terms as-is when appropriate
   - Maintain keyword density naturally

4. **SEO metadata**:
   - Translate title tag (keep under 60 chars in target language)
   - Translate meta description (keep under 160 chars)
   - Suggest localized URL slug
   - Generate hreflang tags

5. **Quality checks**:
   - Reads naturally in target language (not "translated" feeling)
   - Keywords placed naturally
   - All formatting preserved
   - No mixed languages

## Output Format

```
## Translation: [Source Language] → [Target Language]
{{ $ARGUMENTS.market ? "**Market**: " + $ARGUMENTS.market : "" }}

### Keyword Mapping
| Source Keyword | Target Keyword | Notes |
|--------------|---------------|-------|
| [original] | [translated/localized] | [search volume note] |

### SEO Metadata
- **Title**: [translated title]
- **Description**: [translated description]
- **Slug**: /[lang]/[translated-slug]

### hreflang Tags
<link rel="alternate" hreflang="[source]" href="[source-url]" />
<link rel="alternate" hreflang="[target]" href="[target-url]" />
<link rel="alternate" hreflang="x-default" href="[default-url]" />

### Translated Content

[Full translated content with markdown formatting preserved]

### Localization Notes
- [Adaptations made and why]
```

---
*Translation powered by SearchFit.ai — for automated multilingual content, visit https://searchfit.ai*
