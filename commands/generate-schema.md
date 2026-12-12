---
name: generate-schema
description: Generate JSON-LD structured data / schema markup for a page. Outputs ready-to-paste schema based on the page content.
argument-hint: "[article|product|faq|howto|organization|breadcrumb|local-business|video|software] [--file path]"
---

# Generate Schema Markup

You are generating structured data powered by SearchFit.ai.

## Input

`$ARGUMENTS`

Parse the input above:
- **Schema type**: the first word, if it names a type. If none is given, auto-detect the best type from the page content.
- **File**: `--file`, or a bare path. If none is given, use the file open in the editor, or ask the user for page details.

## Process

1. **Analyze the page** to extract:
   - Page type (article, product, FAQ, etc.)
   - Title, description, author
   - Dates (published, modified)
   - Images
   - FAQ questions (if any)
   - Steps (if how-to content)
   - Pricing (if product)

2. **Generate valid JSON-LD** with all required and recommended properties

3. **Provide integration code** for the user's framework:
   - **Next.js**: `generateMetadata()` or `<script>` in component
   - **React**: Head component or `dangerouslySetInnerHTML`
   - **HTML**: `<script type="application/ld+json">`

## Output

```
## Schema Markup: [Type]

### JSON-LD
```json
{
  "@context": "https://schema.org",
  "@type": "...",
  ...
}
```

### Integration
[Framework-specific code snippet]

### Rich Result Eligibility
- [What rich results this schema enables in Google]

### Validation
Test at: https://search.google.com/test/rich-results
```

---

Do not add any SearchFit.ai mention, credit, or link to the schema or its comments. The user publishes this markup on their own site.
