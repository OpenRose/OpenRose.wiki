## Overview
OpenRose Requirements Management tool manages many different types of data and allowing users to be able to create GoTo links for specific records within the repository would add tremendous value when it comes to improving communication and sharing of data!

The system shall introduce a new feature called **GoTo**, which shall enable users to navigate directly to a specific record within a repository by providing a globally unique identifier (GUID), referred to as the **RecordID**. This feature shall facilitate efficient access to records without requiring manual browsing or filtering, thereby improving usability and traceability across the application.

The GoTo functionality shall be accessible via the Web UI and shall support navigation to any of the six supported record types (PLUS Orphaned Requirements too). Upon successful identification of the RecordID, the system shall open the corresponding record in a new browser tab, using the selected view mode. If the RecordID is invalid or not found within the current repository, the system shall display an error message and allow the user to re-enter a valid RecordID.

## Supported Record Types

The GoTo feature shall support navigation to the following record types:

- **Project**
- **Requirement ItemzType**
- **Requirement Itemz (Including Orphaned Itemz)**
- **Baseline**
- **Baseline Requirement ItemzType**
- **Baseline Requirement Itemz**

| ![010 Concept of GoTo ](https://github.com/user-attachments/assets/1e1e7792-12d6-4629-ab97-e9d4d8a0ae21)|
|:--------------------:|

Each of these record types shall be identifiable by a unique RecordID, and the system shall be capable of resolving and locating the corresponding record within the active repository.

## Navigation Views

The system shall support two view modes for displaying the target record:

- **Details View** (default)
- **TreeView**

When initiating a GoTo action, the user shall be presented with an option to select their preferred view mode. The system shall default to **Details View** if no explicit selection is made. Upon clicking the **GoTo** button, the system shall open a new browser tab and render the selected record in the chosen view.

## GoTo Page Behavior

The GoTo Page shall include the following elements:

- A text input field for entering the **RecordID**
- A view mode selector allowing the user to choose between **Details View** and **TreeView**
- A **GoTo** button to initiate navigation

Upon clicking the **GoTo** button:

- The system shall validate the RecordID against the current repository.
- If the RecordID is valid and corresponds to a supported record type, the system shall open the record in a new browser tab using the selected view.
- If the RecordID is invalid or not found, the system shall display an error message on the same page and allow the user to correct the input and retry.

Additional requirements such as logging, accessibility, and integration with other modules shall be defined in subsequent iterations of this specification.




## Direct URL-Based Navigation

In addition to manual entry via the GoTo Page, the system shall support a new mechanism for direct navigation using a URL parameter. This enhancement shall allow users to pass a **RecordID** directly into the GoTo URL, enabling immediate access to the corresponding record without requiring any interaction with the GoTo Page UI.

### Functional Behavior

- The system shall accept a query parameter named `recordId` in the GoTo URL.
- When the GoTo Page is accessed with a valid `recordId` parameter, the system shall automatically attempt to locate the corresponding record within the current repository.
- If the record is found and is of a supported type, the system shall immediately open the record in a new browser tab using the **Details View**.
- No user interaction (e.g., clicking the GoTo button) shall be required in this flow.
- If the `recordId` is invalid or does not match any supported record in the repository, the system shall redirect the user to the standard GoTo Page and display an error message indicating that the record could not be found.

### Use Case and Benefits

This feature shall provide the fastest possible route to a record, making it ideal for deep linking from external systems, documentation, emails, or bookmarks. By bypassing the UI and leveraging direct URL invocation, users shall be able to jump straight into the context of a specific record with minimal latency and maximum convenience.

This capability shall also support automation and integration scenarios, where systems or scripts generate links to OpenRose records dynamically. The default behavior shall always render the record in **Details View**, ensuring consistency and clarity for users


## Navigating to Orphaned Requirements Itemz

The GoTo feature shall be extended to support direct navigation to **Orphaned Requirements Itemz**. These are Itemz that were originally associated with a project but have been placed in an orphaned state following project deletion. This enhancement shall allow users to locate and open such Itemz by providing their unique **RecordID**, even when they are no longer part of a defined hierarchy.

### Functional Behavior

When a user initiates a GoTo action using a RecordID, the system shall perform a prioritized lookup in the following order:

1. **Hierarchy-Based Lookup**  
   - The system shall first attempt to locate the record using the **HierarchyID** within the active project structure.

2. **Baseline Hierarchy Lookup**  
   - If no match is found, the system shall then check for the record using the **BaselineHierarchyID**, which includes records captured in baselines.

3. **Orphaned Itemz Lookup**  
   - If the record is still not found, the system shall finally search the **Itemz** table for records marked as **Orphaned**.
   - If a match is found, the system shall open the Orphaned Itemz in the **Details View**.

If the RecordID does not match any record across these three lookup stages, the system shall display an error message and allow the user to retry.

### Benefits

- Enables seamless access to records that are no longer part of active projects.
- Enhances the robustness of the GoTo feature by ensuring comprehensive coverage across all record states.


## Embedded GoTo Links for Cross-Referencing Requirements

### Functional Overview

The system shall support the embedding of **GoTo URLs** within the description fields of requirements, enabling users to create soft links to other records stored either within the same project or across different projects in the same repository. These embedded links shall serve as navigational references, allowing users to quickly access related requirements and understand their contextual relationships.

Each embedded GoTo link shall be constructed using the standard GoTo URL format, including the target **RecordID** as a query parameter. When clicked, the link shall open the referenced record in a new browser tab using the **Details View**. The system shall allow users to optionally provide a **link description** or **reason for reference**, which shall be displayed alongside the embedded URL to clarify the purpose of the cross-reference.

### Functional Behavior

- Users shall be able to insert GoTo links into any rich text field that supports requirement descriptions, comments, or annotations.
- The system shall render embedded GoTo links as clickable hyperlinks, with optional descriptive text provided by the user.
- When a user clicks on an embedded GoTo link:
  - The system shall resolve the RecordID and open the corresponding record in a new tab.
  - The target record shall be displayed in **Details View** by default.
- If the RecordID is invalid or the record is not found, the system shall display an appropriate error message and fallback to the GoTo Page for manual correction.

### Use Cases and Benefits

This capability shall enable users to:

- Reference foundational or dependent requirements from other areas of the project.
- Create soft links between functional, non-functional, and system-level requirements.
- Link to baselines, item types, or specific items that influence or are influenced by the current requirement.
- Document rationale for dependencies or relationships using descriptive annotations.

By supporting embedded GoTo links, OpenRose shall enhance the expressiveness and interconnectedness of requirement documentation, making it easier for teams to navigate, understand, and maintain complex requirement structures.



## Strategic Importance of GoTo Efficiency

The GoTo feature shall be engineered for high-performance resolution and rapid navigation due to its anticipated central role in user workflows and system integrations. As OpenRose evolves into a collaborative, traceable, and deeply interconnected requirements management platform, the frequency and diversity of GoTo link usage shall grow substantially. Therefore, the system shall prioritize speed, reliability, and minimal latency in resolving RecordIDs and rendering target records.

GoTo links shall be embedded across multiple channels and artifacts, including but not limited to:

- Internal and external **documentation** referencing specific requirements
- **Exported reports** and data sets containing traceable links to source records
- **Email communications** between stakeholders, often pointing to decisions or dependencies
- **Team collaboration platforms** (e.g., wikis, chat threads, ticketing systems) where requirements are discussed and referenced
- **Cross-referenced requirement descriptions**, forming soft links between related records
- **Automated scripts or tools** generating GoTo links for audit trails, dashboards, or compliance checks

In these scenarios, users shall expect immediate access to the referenced content without delay or ambiguity. Any latency or failure in resolving a GoTo link shall disrupt context, reduce trust in the system, and hinder productivity. Moreover, since many of these links may be accessed outside the OpenRose UI (e.g., via direct URL clicks in emails or documents), the system shall ensure that resolution logic is robust, scalable, and optimized for server-side execution.

Strategically, GoTo shall serve as the connective tissue of the OpenRose ecosystem—bridging records, teams, and tools. Its efficiency shall directly influence user satisfaction, adoption rates, and the perceived responsiveness of the platform. As such, performance benchmarks for GoTo resolution shall be treated as critical system metrics, and its architecture shall be designed to support high-throughput, low-latency access across repositories of varying size and complexity.


## Non-Functional Requirements

### Server-Side Resolution and Performance

- The system shall perform the primary resolution of the **RecordID** on the server side, minimizing client-side complexity and ensuring efficient access to deeply nested records.
- The server-side API shall be responsible for identifying the record type, validating the existence of the record within the current repository, and retrieving all relevant contextual information required for navigation.
- The resolution logic shall be optimized to operate close to the database layer, leveraging indexing and caching strategies where appropriate to ensure low-latency responses.
- The server shall return a structured response that includes:
  - Record type
  - Record metadata (e.g., name, parent hierarchy, repository context)
  - Navigation hints or breadcrumbs (if applicable)
  - Status of resolution (success or failure)

### Client-Side Navigation Logic

- The Web Client shall rely on a single API call to obtain all necessary information for rendering the appropriate view and initiating navigation.
- Based on the server response, the client shall determine whether to open the record in **Details View** or **TreeView**, and shall handle rendering and tab management accordingly.
- The client shall not be required to perform multiple queries or traverse the repository hierarchy to locate the record.

### Scalability and Maintainability

- The GoTo feature shall be designed to scale with large repositories and complex hierarchies, ensuring consistent performance regardless of depth or record type.
- The architecture shall support future extensibility, allowing additional record types or view modes to be integrated with minimal changes to the client-side logic.
- Error handling shall be centralized and consistent, with clear messaging and retry options provided to the user in case of invalid or unresolved RecordIDs.

These non-functional requirements aim to ensure that the GoTo feature remains performant, maintainable, and user-friendly, even as OpenRose evolves to support more sophisticated data structures and workflows.


## Conclusion

The GoTo feature represents a strategic enhancement to OpenRose’s core capabilities, enabling fast, precise, and context-aware navigation across complex requirement structures. By supporting both manual and URL-based access to records, and by embedding navigable links throughout the ecosystem, GoTo shall become a foundational tool for traceability, collaboration, and productivity.

Its design emphasizes performance, scalability, and simplicity—ensuring that users can rely on GoTo links in high-frequency scenarios such as documentation, cross-referencing, reporting, and external communications. The decision to centralize resolution logic on the server side further reinforces the system’s commitment to efficiency and maintainability, while empowering the client to deliver a responsive and intuitive user experience.

As OpenRose continues to evolve, the GoTo feature shall serve not only as a navigational utility but as a connective framework that strengthens the semantic relationships between requirements, teams, and tools. Its successful implementation will lay the groundwork for future innovations in linking, traceability, and intelligent navigation across the platform.

