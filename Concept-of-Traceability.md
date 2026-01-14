# Concept of Traceability

There are many reasons for linking to other requirements in the same project or across multiple projects. Traceability shall enable such feature by which one requirement can be linked to another requirement. Purpose of the trace could be of different nature. For example, 

 - One requirement is dependent on another requirement as part of delivery cycle.  
 - There are common features developed between two requirements and so they are supposed to be related with each other
 - Different flavor of the same component is injected in different model of the product with minor variation.
 - A change in one requirement would essentially impact another requirement(s)
 - Technical feasibility relates two features. In case if we find technical solution for one then we would essentially be able to deliver other related requirements too.
 - Customer has demanded to deliver certain "pack of requirements" together. They would like to have either all of the identified features delivered or none to be delivered from the same pack.

So, there could be many more reasons to have related requirements that has trace / link established between them. In the initial versions of OpenRose, we shall not be able to support custom attributes on Traceability metadata to identify different types of traces. We shall start with supporting related link between different requirements within a single repository. 

#### What type of relation will there be between different requirements?
It shall be many-to-many via traceability. That means one requirement could be linked to many other requirements as well as traced requirement will be able to link to many other requirements. 

#### How will traceability data be maintained within a Baseline / Snapshot?
Traceability data shall be captured as part of the Baseline. That said, it will only capture traceability information for those requirements that are within the scope of the included requirements that are part of the baseline itself. Any traceability pointing to requirements that are not part of the captured baseline snapshot shall not be included in the baseline itself. 

Our thought process here is that requirements are fluid and they change in various ways. On the other hand, baseline is to show information about in scope requirements at the time of its creation. In scope data within the baseline is expected to remain static and so we don’t include information about traceability that points to other requirements outside of the scoped baseline requirements pack. 

#### What will happen to traces when requirement move from one requirement type to another?
Traceability between requirements shall point to individual requirements by their ID. It does not point to a requirement object via it’s Requirement Type (container) path. This means when requirements change it’s location by moving from one requirement type over to another one then existing established trace shall follow it over to the new location automatically. Traces are established between requirements directly within the same repository.

#### How will direction of the trace be established?
System shall support `From` and `To` trace properties. This way, user would be able to understand the direction of the trace and hierarchical relationship between two linked objects. In general, requirements that are considered as parent / contextually higher in the nature are identified as `From` requirements while establishing the trace relationship between two requirements object.

#### Will system support Cyclical trace?
System shall allow creation of Cyclical traces. That said, when user requests traceability hierarchy data then it shall identify such Cyclical traces and indicate the same via returning Cyclical Trace Object instead of vanilla requirement details. Users shall then not request further more data about Cyclical traces otherwise it will end up looping through the same data again and again.

We have to come-up with necessary design to make sure that custom applications that are programmed against OpenRose does not end-up in the situation where they keep calling for partial traceability information at a time which ends-up into endless loop of getting trace information that brings entire server application down.

#### Will system warn users about potential cyclical trace being established at the time of creation?

There are two separate cases that we need to focus on when it comes to warning user with appropriate response. First one would be when user uses OpenRose Client application in which they create one requirement at a time. In this case, it will be ideal to let user know that new changes that are registered in the repository will end-up establishing cyclical trace. 

That said, if user is importing large number of requirements into the system via import utility or some third-party integration then they might would like to ignore check for cyclical traces as it will slow the entire process down and the user is not able to take decision about each individual requirement as they would like to perform bulk import. 

Our current design should be to respond back with traceability data if it has created Cyclical Trace or not and then it’s up to the client application to establish if they would like to take any action based on returned information that they have received as part of OpenRose API endpoint call. Again this feature of identifying and including information for Cyclical Traces is a long term vision. It may not get implemented in initial version of OpenRose. 

#### Will system allow running health check to identify cyclical traces?
OpenRose shall support checking for Cyclical Traces at different container levels. It would be either Requirement Type, Project, Repository or a Baseline.  If there are cyclical traces found then the system shall include necessary metadata of the requirements and trace path that creates such cyclical traceability so that users can take corrective action about the same.

#### Will system support admins to define constrains about trace direction as well as target areas for traceability?
It will be ideal for Project Admins to be able to set-up trace direction and then introduce constrains to block users from creating traceability outside of the defined trace direction. That said, it’s also very important for system to remain flexible enough for users to be able to establish trace relationship between two requirements for different purposes. 

In the initial versions of OpenRose, we shall keep things relaxed and not introduce concept of constrains in terms of trace direction and target containers for traces. This means, one could establish trace relationship between two requirements irrespective of their location in the project structure. As long as they are in the same repository, establishing trace relationship between them shall be allowed.

It will be ideal to allow users to generate report indicating which trace relationship violates certain user defined trace constrains. This can help in identifying trace relationship which potentially should be removed.

#### Will system support creating baseline by traceability relationship?
Such capabilities will help few advanced scenarios in which user would like to create a baseline from a given project based on established traceability. For example, if trace relationship is defined between different requirements across multiple types within a project to discuss with a supplier who is suppose to pick those requirements and deliver necessary components. In this scenario, it will be ideal to create a baseline from parent requirement via it’s trace hierarchy that covers different types of requirements from that single project. Then generate necessary documentation to be given to the supplier from that baseline which essentially contains traceability based requirements details. This could lead to better communication and so better quality of product and services that supplier is contracted for. 

Instead of providing access to entire project, one could establish supplier specific baseline that gives them access to their concerned requirements without giving them too much details about the overall project / product / services for which requirements are captured in the repository.

#### Can traceability data be modified within a given baseline?
In the initial version, we are not expecting traceability data to be modified within a given baseline. That said, if we allow traceability to have more metadata in the future then it will be ideal to enable editing those metadata in the baseline so that one could further filter data based on traceability filter criteria.

#### Will user be able to request several level of traceability information in one call?
Users shall be allowed to request several level of traceability information in one call. That said, one should also have default limit of number of records that are rendered as part of a single call. We don’t want to end-up with heavy query and returning large amount of data if user is not going to consume them in one go. This is why we should establish limits based on number of records that we are returning and/or number of hierarchy levels that we return data for.

#### What will happen when requirement that is traced with other requirement is deleted?
We shall remove trace data for delete requirement from the repository. That said, any existing baseline that has taken snapshot with necessary trace information will not be changed / impacted due to deletion of requirement. 

#### Will there be a need for establishing trace between requirement and non-requirement objects?
In the initial versions of OpenRose, we don’t expect trace relationship to be defined between non-requirement object. Because users shall be allowed to create different types of requirements then current design of allowing traceability between two requirements object within the same repository shall cover most of the cases. 

#### What is *TraceLabel* — short descriptive labels for Requirement Traces

OpenRose will support optional TraceLabel to every trace (link) between two requirement items. TraceLabel is a short Unicode string (maximum 32 characters) that lets users capture the purpose or intent of the link (for example: "Implemented by", "Depends on", "Verified by", "Related to"). The label is stored with the trace, exported with repository/baseline data, and shown in traceability views and diagrams.

*Why this helps*
- Provides at-a-glance context for a trace without opening the linked items.
- Improves traceability reports, diagram labels, and exports.
- Lets users and stakeholders quickly understand the nature of an association (e.g. design → implementation relationships).

*Key rules and behaviours*
- Optional: TraceLabel may be omitted (null).
- Length: TraceLabel is limited to 32 characters. Systems will trim and/or truncate values beyond this limit when necessary.
- Unicode: The label accepts Unicode characters, but characters that break downstream consumers (Mermaid diagrams, pipe-delimited formats) are sanitized on export/diagram generation.
- Direction-agnostic editing: TraceLabel can be created or modified from either side of the trace — i.e., the user updating the Parent or the Child may edit the label. The label belongs to the trace relationship, not to either item.
- Storage: TraceLabel is persisted on the trace join record in the main repository tables and on baseline trace records (baseline snapshots store the label as part of the baseline).
- Deleting a Requirement Trace link will be processed on the basis of FromTrace and ToTrace requirement IDs only. OpenRose system shall not check for the value of TraceLabel while identifying Trace Link that shall be deleted permanently. TraceLabel value is ignored even though it's provided as input by user / system performing deletion of the same.
- Backwards compatibility: Adding an optional TraceLabel is backward-compatible — older clients can still send/receive traces without a label. New clients and server-side code will handle the optional label when present.

without a label. New clients and server‑side code will handle the optional label when present.  

*Update behavior for TraceLabel*

When updating existing traces (via manual edit, API, or bulk import), OpenRose enforces explicit handling of TraceLabel to prevent accidental data loss:

| Scenario | User Input for `TraceLabel` | Result in Repository |
|----------|-----------------------------|----------------------|
| **1. Preserve** | No value passed | Existing TraceLabel is preserved (unchanged). |
| **2. Replace** | New non‑null value passed | Existing TraceLabel is updated with the new value. |
| **3. Remove** | Explicit `null` passed | Existing TraceLabel is cleared and stored as null. |

**Rule:** Users must explicitly pass either a new value or `null` to change the TraceLabel. If no value is provided, OpenRose will not overwrite the database field. This ensures stability and prevents accidental loss of meaningful labels, which could otherwise be time‑consuming to restore manually.

*TraceLabel in baselines and copies*
- Baseline snapshots capture TraceLabel for all traces that are internal to the baseline (i.e., both ends are included in the baseline). This preserves context as of the snapshot creation time.
- Copying projects, items, types or baselines: when traces are copied, the TraceLabel is copied into the new target trace records so copy operations preserve label metadata.
- Baseline traces are stored on BaselineItemzJoinItemzTrace records with the label preserved.

*Import & export JSON*
- Export JSON now includes optional TraceLabel fields for:
  - ItemzTraceExportNode (live traces)
  - BaselineItemzTraceExportNode (baseline traces)
- The JSON schema enforces maxLength: 32 for TraceLabel. Exporters include trace labels when non-empty. Importers map baseline trace labels through Baseline→Itemz transform utilities and pass TraceLabel into trace creation.
- Bulk import: when importing large sets you may optionally skip per-trace validation to maintain throughput; server will still normalize/truncate labels as configured.

*Mermaid diagrams and other renderers*
- The Mermaid exporter includes TraceLabel as an edge label. It sanitizes and truncates the label to ensure valid Mermaid syntax.
- Sanitation includes removing newlines, replacing pipes (which conflict with |label| delimiters), and escaping or substituting certain special characters. The final label shown in the diagram is a safe, trimmed representation.

*Best-practices and guidance for users*
- Keep labels concise (<= 32 chars) and focused on the purpose of the trace.
- Use consistent wording across a project (e.g., use "Implemented by" vs "Implemented" consistently) to make trace reports and diagrams readable.
- Avoid including long descriptions in the trace label; use item descriptions or comments for longer context.
- Use labels to help automated reports and diagrams show intent (e.g., "Verified by", "Blocked by", "Implements").


# Conclusion
Traceability should be allowed between two different requirements that are stored in the same repository.

Traceability should be established between two requirements records and system shall not support tracing to non-requirements objects.

Traceability details should be captured as part of baseline / snapshot. Trace information for requirements that are in scope of the baseline shall be included

Deleting requirement will remove it’s Parent and Child traces. Existing baseline shall continue to hold information about traces at the time of creating the baseline. 

Repository shall have ZERO Orphaned Traces. Itemz traceability and Baseline traceability tables shall not have any orphaned traceability data stored in them as we expect them to be delete when parent objects are deleted.

TraceLabel gives users a lightweight way to capture the purpose of a trace. It is optional, short (32 characters), persisted on both live and baseline traces, supported by export/import/schema updates, and shown on traceability views and Mermaid diagrams. OpenRose will normalize and sanitize TraceLabel inputs so that imports and diagram generation remain robust.


