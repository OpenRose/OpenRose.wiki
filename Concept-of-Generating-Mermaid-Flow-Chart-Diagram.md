## Purpose
OpenRose shall support exporting hierarchy and trace information into **Mermaid Flow Chart text**. This allows users to visualize Requirements Traceability Matrix in a clear, human‑readable diagram format that can be rendered in Advanced Diagraming tools like Draw.io,  diagrams.net, Mermaid.live, etc. 

---

## Scope of Support
Idea here is to support exporting data for differnt scopes that contains requirements breakdown structure. That includes

- **Project** → rendered as a circle node `((Project :: Name))`
- **ItemzType** → rendered as a rectangle `[ItemzType :: Name]`
- **Itemz** → rendered as a rectangle `[Name]`
- **Baseline** → rendered as a rectangle `[Baseline :: Name]`
- **BaselineItemzType** → rendered as a rectangle `[BaselineItemzType :: Name]`
- **BaselineItemz** → rendered as a rectangle `[Name]`

This way, users can on the fly generate diagrams to discuss different scopped data with different teams. 

For example, while discussing entire Project with Project Team, One could generate diagram for entire project and discuss and share it with entire team. On the other hand, while working with a component supplier, one could generate diagram scoped to a specific ItemzType which perhaps defines requirements for a component only. 

Another example would be to capture snapshot / baseline of the Project requirement and perform trade-off analysis and negotiation. Once that is done then one could create diagram for specific agreed baseline scoped data by excluding requirements and traces that are removed from the snapshot / baseline.

Likewise there might be many different reason for generating scoped requirements structure and traceability matrix diagrams. 


### Trace Links
Idea here is to support exporting traceability relationships between requirements. These appear in the diagram as dotted edges, helping teams visualize how different requirements connect.

- **Itemz Trace Links** → shown as dotted arrows `-.->` between Itemz nodes.  
  Users can generate these diagrams to explore how requirements within a project are linked together, making it easier to discuss dependencies or coverage with the project team.

- **BaselineItemz Trace Links** → shown as dotted arrows `-.->` between BaselineItemz nodes.  
  Users can generate these diagrams when reviewing a baseline snapshot, ensuring that only agreed and included requirements are traced. This is especially useful during trade‑off analysis or audits.

- **Scoped Filtering** → only trace links where **both ends are present in the exported hierarchy** are included.  
  Users expect that diagrams will not show dangling or irrelevant links to requirements outside the chosen scope, keeping the visualization clean and focused.


---

## Architecture Overview

The idea here is to explain how the system supports users when they ask to export a Mermaid Flow Chart. Users don’t need to know the technical plumbing, but they should understand the flow of what happens.

- **Starting Point**  
  When a user requests a diagram, the system first looks at the selected record. Users expect the system to recognize whether this record belongs to the live project hierarchy or to a baseline snapshot.

- **Live Hierarchy Case**  
  If the record is part of the live hierarchy (Project, ItemzType, Itemz), the system builds the diagram by including the chosen node, its children, and any valid trace links. Users expect to see a complete picture of the live requirements breakdown.

- **Baseline Case**  
  If the record is part of a baseline (Baseline, BaselineItemzType, BaselineItemz), the system builds the diagram from the snapshot data. Users expect that excluded requirements or traces will not appear, so the diagram reflects exactly what was agreed in the baseline.

- **Traceability**  
  In both cases, users expect that only trace links relevant to the chosen scope are shown. This keeps the diagram clean and avoids confusion with requirements outside the selected scope.

- **Fallback Behavior**  
  If the system cannot find the record in either live or baseline data, users expect a clear message that the record does not exist, rather than an empty or broken diagram.

---

## Design Decisions

When we set out to export requirements into Mermaid diagrams, we had to make some choices about how the diagrams should look and how each node should be identified. These weren’t just technical details — they were about making the diagrams easy to read, unambiguous, and reliable. Here’s what we decided and why:

- **Indentation**  
  Think of indentation like the way you write an outline or a shopping list with sub‑items. Each level of the hierarchy is indented by 4 spaces. Why? Because when you look at the raw text, you can immediately see which items belong under which parent. Even before you render the diagram, the text itself is readable and gives you a sense of structure.

- **Shapes**  
  We chose different shapes to make it obvious what role each node plays:
  - The **root node** (like the Project itself) is drawn as a circle `((...))`. Circles stand out visually, so you can instantly spot the starting point of the diagram.  
  - All **other nodes** are rectangles `[ ... ]`. Rectangles are simple, uniform, and easy to stack in a flowchart. This way, your eye is drawn to the circle at the top, and then follows the rectangles down through the hierarchy.  
  In plain terms: circles say “this is the big thing,” rectangles say “these are the parts inside it.”

- **Prefixes**  
  We add prefixes like *Project ::*, *ItemzType ::*, *Baseline ::*, and *BaselineItemzType ::* before the names. Why? Because when you’re looking at a diagram, names alone can be ambiguous. For example, “Parking Lot” could be an ItemzType or a BaselineItemzType. By adding a prefix, you always know what kind of thing you’re looking at. It’s like labeling boxes in your garage — you don’t just write “Tools,” you write “Garden Tools” or “Car Tools” so you know exactly what’s inside.

- **GUID IDs**  
  Every node in the diagram is identified by a **GUID (Globally Unique Identifier)**. Why? Because in a real project, names can be duplicated or changed over time. A GUID is like a fingerprint — it uniquely identifies each requirement, ItemzType, or baseline record. By showing GUIDs in the diagram, users can be confident they’re looking at the exact record from the system, not just something with a similar name. It’s the same way the application itself keeps track of records internally, so the diagram stays consistent with the data model.

---

## Web UI – User Expectations

When users ask to export a hierarchy as a Mermaid Flow Chart, they are not thinking about technical endpoints or file formats. What they expect is a simple, clear experience in the web interface:

- **See the result immediately**  
  As soon as they trigger the export, the diagram text should appear right there on the screen. No hidden steps, no waiting for a download — just the flowchart text shown in a large, scrollable box.

- **Copy with ease**  
  Users want to highlight the text and copy it straight into their own tools — whether that’s a wiki page, a document, or the Mermaid Live Editor. They expect the output to be ready for reuse without extra clicks.

- **Work directly in the browser**  
  There should be no surprise file downloads. Users expect to interact with the text in the browser itself, keeping the workflow lightweight and flexible.

- **Readable even as text**  
  The formatting — indentation, spacing, prefixes — should be preserved so that the hierarchy makes sense even before rendering. Users expect to be able to glance at the text and understand the structure.


## Why We Chose Mermaid Flow Chart Text Instead of a Graph Component

When designing the export feature in OpenRose, we deliberately chose **Mermaid Flow Chart text output** rather than embedding a heavy graph component directly into the Web UI. The core reason is that users need flexibility: they want diagrams that can be copied, shared, embedded in documentation, and rendered in many different environments — not locked inside one proprietary viewer.

### Advantages of Mermaid Flow Chart Text
- **Universal and Portable**  
  Mermaid diagrams are plain text. This means the output can be copied into wikis, Markdown files, Confluence pages, GitHub repositories, or the Mermaid Live Editor. Users are not tied to OpenRose alone; they can take the diagram anywhere.

- **Readable Without Rendering**  
  Because the text is indented and formatted, users can understand the hierarchy even before rendering. This makes the export useful both as a diagram and as a structured text outline.

- **Lightweight and Future‑proof**  
  A graph component embedded in the UI would require complex layout engines, canvas rendering, zooming, and printing support. Mermaid text avoids that overhead. It’s simple to generate, easy to maintain, and future‑proof because Mermaid is widely adopted across modern documentation platforms.

- **Supports Large and Complex Diagrams**  
  Advanced diagramming tools often struggle with layout, pagination, and printing when diagrams become very large. By exporting text, OpenRose sidesteps those limitations. Users can render the diagram in whichever tool best suits their needs — whether that’s a wiki for collaboration, a PDF for printing, or a live editor for interactive exploration.

- **Aligns with Modern Practices**  
  Many modern applications are moving toward text‑based diagram definitions (Mermaid, PlantUML, Graphviz). This approach separates the *definition* of the diagram from the *rendering*. It gives users control over how and where diagrams are displayed, rather than forcing them into one fixed UI component.

### Users get to choose thier preferred diagraming tool
We didn’t embed a graph component because that would have locked users into one way of viewing diagrams, with limited layout and printing options. Instead, by exporting Mermaid Flow Chart text, we give users a flexible, portable format that works across tools and scales to large projects. It’s a modern, lightweight approach that matches how teams collaborate today: copy the text, paste it where you need it, and render it in the environment that makes the most sense.

---

# Mermaid Label Transformation

Mermaid diagrams are a powerful way to visualize workflows directly in Markdown.  
However, certain characters inside node labels can cause Mermaid to misinterpret the text, break rendering, or treat labels as HTML. To ensure diagrams render consistently across tools, we apply **Mermaid Label Transformation**.

## Why Transformation Is Needed
Mermaid’s parser reserves or interprets some characters in special ways:
- **Quotes (`"`)** break string boundaries.
- **Ampersands (`&`)** can be parsed as HTML entities.
- **Angle brackets (`<` and `>`)** are treated as HTML tags.
- **Brackets and braces (`[ ]`, `{ }`)** are reserved for node definitions.
- **Percent sign (`%`)** can cause parsing errors in some Mermaid versions.
- **Keyword `end`** (lowercase) is reserved in flowcharts and can break rendering.

Without transformation, labels containing these characters may fail to render or produce unexpected results.

## Transformation Rules
We replace or adjust problematic characters with safe equivalents:

| Original Character | Transformed Into | Reason |
|--------------------|------------------|--------|
| `"` (double quote) | `'` (single quote) | Prevents breaking string boundaries |
| `&` (ampersand)    | `and`             | Avoids HTML entity parsing |
| `<` (less than)    | `(`               | Prevents HTML tag interpretation |
| `>` (greater than) | `)`               | Prevents HTML tag interpretation |
| `%` (percent)      | `percent`         | Avoids parser errors |
| `end` (lowercase)  | `END`             | Prevents reserved keyword conflict |
| `[` or `{`         | `(`               | Avoids reserved node syntax |
| `]` or `}`         | `)`               | Avoids reserved node syntax |

_**Finally, **all labels are wrapped in double quotes** to ensure Mermaid treats them as strings.**_

---

## Summary
The **Mermaid Flow Chart Export** feature in OpenRose provides a lightweight, human‑readable visualization of hierarchy and trace data. It supports both live and baseline structures, ensures scope‑correct trace links, and outputs plain text that can be rendered in any Mermaid‑compatible environment. This design balances clarity, correctness, and usability across API and Web UI layers.
