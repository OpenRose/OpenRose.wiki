
## **Concept Introduction**

OpenRose shall introduce support for a flexible and powerful **Tagging** capability that will allow users to apply one or more descriptive labels to any requirement. This feature will serve as a lightweight classification mechanism that adapts to the diverse needs of Business Analysts, Product Owners, Systems Engineers, and project teams working across different industries. Instead of relying solely on predefined fields or rigid categorisation structures, tagging will provide a dynamic way to organise, filter, and interpret requirements.

The introduction of tagging will significantly enhance how users interact with large and complex requirement sets. As projects grow, the ability to quickly identify, group, and analyse requirements becomes essential. Tagging will offer a simple yet highly effective method for achieving this, enabling teams to create meaningful classifications that reflect their own terminology, processes, and business context. This concept will form an important foundation for improving traceability, reporting, baselining, and overall requirements management within OpenRose.



## **What is the purpose of introducing Tagging in OpenRose?**

OpenRose shall introduce tagging to provide users with a flexible way to classify requirements without altering the core data model or forcing users into predefined categories. Requirements often need to be grouped according to business rules, product lines, release cycles, or stakeholder needs. Tagging will allow users to create their own labels that reflect the unique structure and terminology of their organisation. This will make OpenRose more adaptable to different industries and project types.

The purpose of tagging will extend beyond simple categorisation. It will support better navigation, filtering, and analysis of requirements, especially in large repositories. Users will be able to quickly identify related items, isolate specific subsets of requirements, and prepare focused views for workshops, reviews, or audits. By enabling this level of flexibility, tagging will help OpenRose evolve into a more powerful and user‑centric requirements management platform.



## **Why will Business Analysts and Requirements Managers need Tags?**

Business Analysts and Requirements Managers frequently work with requirements that span multiple business domains, technical areas, and stakeholder groups. A single requirement may relate to compliance, risk, customer needs, product features, or operational constraints. Tagging will allow analysts to capture these dimensions without creating additional fields or modifying the underlying schema. This will help teams maintain clarity while avoiding unnecessary complexity in the data model.

Tags will also support the analytical work that Business Analysts perform. During workshops, prioritisation sessions, or release planning, analysts often need to quickly group requirements by theme or purpose. Tagging will provide a fast and intuitive way to do this. It will also help analysts communicate more effectively with stakeholders by presenting requirements in meaningful clusters that reflect business priorities or project phases.



## **How will Tags improve Requirements Management?**

Tags will enhance requirements management by enabling dynamic classification. Instead of relying on fixed categories, users will be able to create and apply tags that reflect their current needs. This will make OpenRose more adaptable to evolving project conditions, such as new regulatory requirements, shifting priorities, or emerging product lines. Teams will be able to reorganise and reinterpret their requirements without restructuring the entire repository.

Tags will also improve traceability and visibility. When combined with baselines, change logs, and filtering tools, tags will help users understand how requirements relate to each other and how they evolve over time. This will be particularly valuable during audits, compliance reviews, and release planning. By making requirements easier to navigate and interpret, tagging will strengthen the overall quality and reliability of requirements management in OpenRose.



## **Why will OpenRose support multiple tags per requirement?**

OpenRose shall support multiple tags per requirement because real‑world requirements often belong to several conceptual groups simultaneously. For example, a requirement may be associated with a specific release, a particular customer, a geographic region, and a technical subsystem. A single classification field cannot capture this complexity. Multiple tags will allow users to express the full context of each requirement.

Supporting multiple tags will also improve flexibility in filtering and reporting. Users will be able to create views that combine several dimensions, such as all requirements tagged with both “Security” and “High Priority”. This multi‑dimensional classification will help teams make better decisions and understand the relationships between requirements more clearly. It will also support more advanced analysis and planning activities.



## **Why will OpenRose allow special characters, Unicode, and spaces in tags?**

OpenRose shall support tags containing special characters, Unicode text, and spaces to accommodate the diverse needs of global users. Many organisations use product codes, location names, dates, or multilingual labels as part of their classification systems. Restricting tags to simple alphanumeric values would limit the usefulness of the feature and prevent teams from expressing their natural terminology.

By supporting a wide range of characters, OpenRose will allow users to create tags that are meaningful and intuitive. This will be especially important for international teams, regulated industries, and organisations that rely on structured naming conventions. The ability to use natural language and symbolic identifiers will make tagging more accessible and more aligned with real‑world practices.



## **Why will OpenRose normalise tags when loading a requirement?**

OpenRose shall normalise tags during the loading process to ensure consistency and prevent data duplication. Over time, tags may be introduced through imports, integrations, or manual entry, and inconsistencies such as extra spaces or duplicate values may appear. Normalisation will ensure that users always see a clean and standardised list of tags, regardless of how the data was originally created.

This normalisation process will also improve the user experience. By removing duplicates and trimming unnecessary whitespace, OpenRose will present a clear and predictable view of the requirement’s metadata. This will help users avoid confusion and ensure that tagging remains a reliable and trustworthy classification mechanism.



## **Why will OpenRose treat tag duplicates as case‑insensitive?**

OpenRose shall treat tag duplicates as case‑insensitive to prevent clutter and maintain clarity. Users generally expect that “Test”, “test”, and “TEST” represent the same conceptual tag. Allowing these variations to coexist would create confusion and reduce the effectiveness of filtering and searching. By enforcing case‑insensitive uniqueness, OpenRose will ensure that tags remain meaningful and consistent.

At the same time, OpenRose will allow users to edit the casing of a tag when needed. This will support scenarios where users want to correct formatting or apply a preferred naming style. The system will balance flexibility with consistency, ensuring that tags remain both user‑friendly and logically coherent.



## **Why will OpenRose support Tags in Import and Export?**

OpenRose shall support tags in both import and export operations to ensure that classification metadata can be shared across systems, teams, and tools. Many organisations exchange requirement sets with vendors, customers, or internal departments. Tags will need to be preserved during these exchanges so that the meaning and context of each requirement remain intact.

Supporting tags in import and export will also enable offline review and long‑term archival. Users will be able to export tagged requirements, review them in external tools, and re‑import them without losing classification information. This will make OpenRose a more reliable and interoperable part of the requirements management ecosystem.



## **Why will OpenRose update JSON Schema and DTOs to support tagging?**

OpenRose shall update its JSON Schema and DTOs to include tags as optional fields. This approach will maintain backward compatibility with older exported files and existing API consumers. By marking tags as optional, OpenRose will allow older clients to continue functioning without modification while enabling newer clients to take advantage of the tagging feature.

This design will ensure a smooth transition for all users. Organisations will be able to adopt tagging at their own pace, without being forced to update integrations or workflows immediately. The system will remain stable and predictable while still offering new capabilities.



## **Why will OpenRose support Tags in Offline Read‑Only Mode?**

OpenRose shall support tags in offline read‑only mode to ensure that users can access complete requirement information even when working without network connectivity. Many teams operate in secure environments, remote locations, or situations where offline review is necessary. Tags will provide important context that must remain visible regardless of connectivity.

By displaying tags in offline mode, OpenRose will ensure that users can perform meaningful analysis and review without relying on the live system. This will improve the usability of exported JSON files and strengthen OpenRose’s role as a versatile requirements management tool.



## **Why will OpenRose include Tags in Baselines?**

OpenRose shall include tags in baselines to ensure that baselines remain accurate historical snapshots of requirements. A baseline represents the exact state of a requirement at a specific point in time. If tags are part of the requirement’s metadata, they must be preserved to maintain the integrity of the baseline.

Including tags in baselines will support audits, compliance reviews, and historical analysis. Users will be able to understand not only what the requirement said at the time but also how it was classified. This will make baselines more complete and more useful for long‑term project governance.



## **Why will OpenRose update stored procedures and entities to support tagging?**

OpenRose shall update its stored procedures and entities to ensure that tags are consistently handled across all parts of the system. Because baselines are created directly through database operations, the stored procedures responsible for copying Itemz into BaselineItemz must be updated to include tags. This will ensure that the tagging information is preserved during baseline creation.

Updating the entities and running the necessary migrations will ensure that the database schema fully supports tagging. This will create a consistent and reliable foundation for all tagging‑related operations, from UI interactions to API calls and baseline creation.



## **Why will OpenRose show Tags in UI components?**

OpenRose shall display tags prominently in the user interface to ensure that classification information is always visible and easy to interpret. Tags will appear in editable views, read‑only views, baseline views, tree views, and orphan item views. This visibility will help users quickly understand the context of each requirement and navigate large datasets more effectively.

By presenting tags in a clear and structured manner, OpenRose will improve the overall user experience. Users will be able to scan requirements more efficiently, identify patterns, and make informed decisions. The UI will reinforce the value of tagging by making it an integral part of the visual representation of requirements.


## **Why will OpenRose maintain a Change Log for Tag updates?**

OpenRose shall maintain a change log for tag updates to support traceability and accountability. Tags often reflect important business decisions, such as classification changes, release planning updates, or stakeholder input. Recording these changes will help teams understand how requirements evolve over time and why certain decisions were made.

A detailed change log will also support audits and compliance reviews. Organisations will be able to demonstrate how requirements were classified at different points in time. This will strengthen governance and improve confidence in the accuracy of the requirements repository.

## **High level Diagram Showing Tagging Lifecycle**

```mermaid
flowchart TD

    A[Requirement Loaded in OpenRose] --> B[Normalize Existing Tags]
    B -->|Trim whitespace| C[Remove Duplicate Tags]
    B -->|Preserve original order| C
    C --> D[Display Tags in UI]

    D --> E[User Adds a Tag]
    D --> F[User Edits a Tag]
    D --> G[User Removes a Tag]

    E --> E1[Check for Case‑Insensitive Duplicates]
    E1 -->|Duplicate Found| D
    E1 -->|Unique Tag| H[Update Tag List]

    F --> F1[Preserve Tag Position]
    F1 --> F2[Normalize Edited Tag]
    F2 --> H

    G --> H

    H --> I[Mark Requirement as Modified]
    I --> J[Save Updated Tags to Database]

    J --> K[Include Tags in Export]
    J --> L[Include Tags in Baseline Creation]
    J --> M[Include Tags in Change Log]
    J --> N[Include Tags in Offline JSON Views]

    K --> O[Import JSON with Tags]
    O --> P[Normalize Imported Tags]
    P --> A

```
