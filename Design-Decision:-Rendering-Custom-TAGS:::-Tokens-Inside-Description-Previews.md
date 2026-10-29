
## Overview

OpenRose now supports a more flexible way to include requirement tags directly inside the description text for merged requirements. This is especially useful when multiple requirements are combined into a single requirement and the user still wants to preserve the tag information from each original requirement in the final merged description. Instead of losing that context, the system can now display the tags in the same narrative area as the description itself, making the merged requirement much easier to understand and review.

This enhancement improves readability and traceability without changing how users work with tags in the normal requirement views. Tags remain available in the dedicated tag areas for standard requirements, while merged descriptions can also show tag information in a visually clear and consistent way. This helps teams review combined requirements more effectively, especially when the merged result includes several related items that originally had different classifications, labels, or grouping values.

The result is a more natural and user-friendly experience for requirement review and documentation. Users can merge related content while keeping the associated tag metadata visible in the final description preview, making it easier to interpret the purpose, scope, and grouping of each merged requirement at a glance.

### Problem
OpenRose supports rich description fields that may contain:
- Markdown
- HTML
- embedded media such as YouTube iframes
- tag metadata displayed as MudBlazor-style chips

The existing description preview pipeline converts markdown text into HTML using the marked library. However, OpenRose also needs a custom syntax that allows requirement tags to be embedded directly inside the description and displayed as visual chips during preview.

Example input:
TAGS:::ABC

Desired effect:
Render a MudBlazor-style chip for ABC during preview, without breaking existing markdown and HTML rendering.

### Decision
OpenRose will support a custom description token format:

TAGS:::ABC
TAGS:::ABC|LMN|XYZ

This token is converted into HTML chip markup only in the preview pipeline, after the markdown engine has produced the HTML output.

**Important**:
- We do not try to render real MudBlazor components inside the markdown preview.
- We generate the equivalent HTML structure used by MudBlazor CSS classes.
- We do not override the normal markdown renderer globally.
- We apply the custom transformation only to the generated HTML output, preserving valid raw HTML such as iframe embeds.

**Why not render MudChip directly?**
MudChip is a Blazor component, not a browser HTML element. The description preview is rendered through JavaScript markdown processing, not a Blazor component tree. Therefore, the preview must output HTML that matches the MudBlazor chip classes so that the browser displays the appropriate visual chip.

This is the correct pattern:
- source text: TAGS:::ABC
- transformed HTML: a div/button structure using mud-chip CSS classes
- rendered result: a visible chip in the preview

Why this implementation is correct
The preview pipeline is:

Raw description text
-> markdown conversion via marked
-> HTML string
-> custom tag replacement in generated HTML
-> browser renders final HTML

This sequencing is important because:
- markdown must continue to work normally
- iframe and raw HTML must continue to render normally
- the custom token is only a special preview helper and should not disturb other output

Not doing this:
- Do not replace TAGS before markdown conversion
- Do not globally override the markdown renderer
- Do not allow all raw HTML to be re-processed through custom logic
- Do not expect <MudChip> tags to become actual Blazor components in a plain markdown preview

Design
Token format
- Single tag:
  TAGS:::ABC
- Multiple tags:
  TAGS:::ABC|LMN|XYZ

The token is treated as a preview-only convention. It does not replace the actual tags field used by the underlying requirement model. It is purely a display helper for merged descriptions.

Rendering behavior
The custom token is transformed to HTML chip markup using the same visual CSS classes used by MudBlazor chips:

- mud-chip-container
- mud-chip
- mud-chip-outlined
- mud-chip-color-success
- mud-clickable
- mud-ripple
- mud-chip-content

Implementation details
The implementation lives in the shared JavaScript preview function used by OpenRose pages that render description content:

File:
OpenRose.Web/OpenRose.WebUI/wwwroot/js/site.js

Key logic:
```javascript
window.escapeHtml = function (value) {
    if (value === null || value === undefined) {
        return '';
    }

    return String(value)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
};

window.renderMudTagChip = function (tag) {
    const cleanTag = String(tag ?? '').trim();
    if (!cleanTag) {
        return '';
    }

    return `
        <div class="mud-chip-container" aria-label="Tag: ${window.escapeHtml(cleanTag)}">
            <button tabindex="0" type="button"
                    class="mud-chip mud-chip-outlined mud-chip-size-medium mud-chip-color-success mud-clickable mud-ripple">
                <span class="mud-chip-content">${window.escapeHtml(cleanTag)}</span>
            </button>
        </div>
    `;
};

window.replaceTagTokensInGeneratedHtml = function (html) {
    if (!html || typeof html !== 'string') {
        return html ?? '';
    }

    return html
        .replace(/<p>\s*TAGS:::(.*?)\s*<\/p>/gi, function (_, rawTagList) {
            const tags = String(rawTagList)
                .split('|')
                .map(tag => tag.trim())
                .filter(tag => tag.length > 0);

            if (tags.length === 0) {
                return '';
            }

            return tags.map(tag => window.renderMudTagChip(tag)).join('');
        })
        .replace(/(^|<br\s*\/?>)\s*TAGS:::(.*?)(?=<br\s*\/?>|<\/p>|$)/gi, function (match, prefix, rawTagList) {
            const tags = String(rawTagList)
                .split('|')
                .map(tag => tag.trim())
                .filter(tag => tag.length > 0);

            if (tags.length === 0) {
                return prefix || '';
            }

            return (prefix || '') + tags.map(tag => window.renderMudTagChip(tag)).join('');
        });
};

// Keep the normal marked behavior intact
window.markdownToHtml = function (markdown) {
    if (!markdown || typeof markdown !== 'string') {
        return '';
    }

    const markedFunction = typeof marked === 'function' ? marked : marked.parse;

    const renderedHtml = markedFunction(markdown);

    if (typeof renderedHtml !== 'string') {
        return '';
    }

    return window.replaceTagTokensInGeneratedHtml(renderedHtml);
};
```

### Flowchart for supporting Custom TAGS


```mermaid

flowchart LR
    A[User enters Description text] --> B{Contains TAGS::: tokens?}
    B -- No --> C[marked.parse / markdownToHtml]
    B -- Yes --> D[Raw text is processed by markdown engine]
    D --> E[Generated HTML from markdown]
    E --> F[Custom TAGS::: conversion step]
    F --> G[Chip HTML generated for each tag]
    G --> H[Final HTML sent to browser preview]
    H --> I[Rendered HTML in preview panel]

    subgraph "OpenRose preview pipeline"
      C
      D
      E
      F
      G
      H
    end

```

### Example
Input description:
```text
This is requirement 1

TAGS:::ABC

This is requirement 2
```

Generated HTML result:
```html
<p>This is requirement 1</p>

<div class="mud-chip-container" aria-label="Tag: ABC">
    <button tabindex="0" type="button"
            class="mud-chip mud-chip-outlined mud-chip-size-medium mud-chip-color-success mud-clickable mud-ripple">
        <span class="mud-chip-content">ABC</span>
    </button>
</div>

<p>This is requirement 2</p>
```

This is displayed in the preview as a visual MudBlazor-style chip.

Multiple tags
Input:
```text
TAGS:::ABC|LMN|XYZ
```

Output:
- 3 separate chip blocks, one for each tag in the list

This allows merged requirement descriptions to show multiple tag chips within one description preview.

Why we do the replacement after markdown conversion
This is the critical design decision.

If we transform the raw markdown before `marked` runs, we may accidentally interfere with:
- markdown structure
- HTML blocks
- embedded iframe content
- existing rich-format descriptions

Because the app already supports raw HTML and iframes, the custom tag system must be implemented as a post-processing step on the already-generated HTML output instead of altering the markdown pipeline itself.

This preserves existing behavior and keeps custom tag support isolated to the `TAGS:::...` syntax.

### Benefits
- No breakage to existing markdown preview behavior
- No breakage to iframe and raw HTML embeds
- Works for single or multiple tags
- Supports merged requirements descriptions cleanly
- Keeps tag rendering consistent with MudBlazor chip styling
- Centralized in the shared preview JS layer for all OpenRose pages

### Trade-offs
- The tag token is preview-only syntax; it is not a first-class HTML or Blazor component
- The preview is HTML-based, so the final rendered chip is a simulated MudBlazor-style chip, not a live Blazor component instance
- This design is intentionally scoped to preview rendering and does not replace the actual Tag field logic

### Consequences
#### Positive
- Fixes merged requirement previews elegantly
- Keeps the preview visually aligned with MudBlazor styling
- Protects against regressions in other markdown/HTML content
- Easy to maintain in one shared JS file

#### Negative
- Requires custom syntax awareness in the preview layer
- Developers must remember that `TAGS:::...` is a preview convention, not a formal HTML tag

### Future considerations
Potential future improvement:
- Add support for optional color metadata or custom styling tokens
- Extend to other record types using the same description preview pipeline
- Potentially move tag token processing into a more generalized content transform utility if more custom tokens are introduced

Example merged requirement pattern
A merged requirement could be assembled like this:

```csharp
var mergedDescription = string.Join(
    Environment.NewLine + Environment.NewLine,
    requirements
        .Select(r => $"TAGS:::{r.Tags}{Environment.NewLine}{r.Description}")
        .ToList()
);
```

This produces a description string such as:
```text
TAGS:::ABC
This is Requirement 1

TAGS:::LMN
This is Requirement 2

TAGS:::XYZ
This is Requirement 3
```

During preview, each token becomes a chip preview while the surrounding markdown or plain text remains part of the description.

### Conclusion
OpenRose supports custom tag tokens inside description previews by transforming the token after markdown conversion, not before. This approach preserves all existing rich content behavior while enabling visually consistent tag chips for merged requirement descriptions.

This keeps the solution aligned with the architecture of the application:
- markdown rendering remains unchanged
- preview-specific enhancement is isolated to the shared JavaScript layer
- real MudBlazor components remain in Blazor UI, while the preview uses equivalent HTML styling
