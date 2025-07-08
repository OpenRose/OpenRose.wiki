## Purpose of Importing Data

The purpose of allowing users to import their data into OpenRose is to enable them to restore requirements data that was previously exported from OpenRose, whether into the same repository or a different one. This provides an easy and convenient way to share, transfer, or recover requirements information.

## Importing Data Types

OpenRose shall allow users to import requirements data that was previously exported from OpenRose. The import process supports the same three primary data types as export:

- **Project**
- **ItemzType**
- **Requirements (including child requirements breakdown structure)**

If the import file contains an entire Project, OpenRose shall reconstruct the Project’s requirements breakdown structure including all ItemzTypes as well as all requirements within those ItemzTypes.

If the import file contains an ItemzType, OpenRose shall reconstruct that ItemzType and all its requirements, without affecting any other ItemzTypes or Projects.

If the import file contains a Requirement Itemz (and its hierarchy), OpenRose shall import that requirement and its child requirements breakdown structure.

The highest most hierarchical record type that can be imported is a single “Project”. If users want to import multiple projects, they must perform individual imports for each project. In the future, we may support importing multiple projects together.

## Importing Repository Details

When importing, OpenRose will recognize repository details included in the export file (such as the repository ID and origin metadata). This allows users to import data back into the same repository, or into a different one, and helps track the original source of the imported data.

In the current version, OpenRose will not implement any special logic when importing data back into the same repository. In future versions, we may support update/merge scenarios.

Repository details are expected to be the top-level container in the imported file, under which all imported data is organized.

## Attachments in Import

Currently, OpenRose does not support attaching files to Requirements Itemz, and as such, no file attachments or reference files are part of the import process. Future versions may expand support for attachments.

## Requirements Description Handling

Descriptions in OpenRose are stored as Markdown-formatted text. When importing, any special characters (such as double quotes) must be properly escaped to ensure correct JSON deserialization. The import process must handle and preserve all Markdown formatting and content.

**Example:**  
Exported:  
`"Description": "Should be organized in three categories: \"Sponsors\", \"Press Reporters\", and \"Attendees\"."`  
Imported:  
Should be restored as:  
`Should be organized in three categories: “Sponsors”, “Press Reporters”, and “Attendees”.`

## Field Metadata Information

OpenRose is designed to be accessible and usable by a wide variety of users with different skill sets, from different teams and organizations. To support this, we have made a conscious and well-considered design decision to keep the export and import process simple, consistent, and seamless.

**No Field Metadata Mapping or Customization in Current Design**

In the current version, OpenRose does not support exporting or importing field metadata (such as the configuration or possible values for dropdown fields like status, priority, or severity). Instead, all instances of OpenRose enforce a set of predefined values for these fields within each version. This ensures that any data exported from one OpenRose repository can be imported directly into another repository—without requiring users to perform any intermediate mapping or manual configuration adjustments.

**Benefits of This Approach**

- **Simplicity:** Users do not need to understand or manage complex data mapping steps during import, making the process straightforward even for those with limited technical expertise.
- **Seamless Data Exchange:** Requirements data can be shared and imported across different teams, repositories, or organizations using OpenRose, with the confidence that dropdown field values will match and data will import cleanly.
- **Consistency:** By standardizing these fields within each version, we avoid import errors and reduce the risk of incompatible configurations.

**Looking Ahead**

We recognize that different organizations may have unique processes and may, in the future, want more flexibility to customize field values and metadata. While we fully understand this need, our initial approach intentionally prioritizes ease of use and reliability in data exchange. As OpenRose evolves, we plan to revisit support for field metadata export, import, and mapping, allowing for greater customization as part of advanced or future versions.

## Traceability Data in Import

OpenRose fully supports the import of traceability data (links between requirements) as part of the import process. All traceability links included in the import file will be restored in OpenRose, provided that both ends of the trace (the "from" and "to" requirements) are within the scope of the imported data set. Any traceability link that references a requirement outside of the current import scope will be ignored, as it cannot be resolved.

Because traceability data is exported by OpenRose itself, the exported JSON is already structured to ensure that all traces are well-formed and free of duplicates. OpenRose automatically removes any duplicate traces during export, so the presence of duplicates in a genuine OpenRose export is not expected.

However, if an import file has been manually modified or if duplicate traces are somehow included, OpenRose is designed to be resilient: during the import process, any duplicate traces will be detected and ignored. OpenRose only allows one unique trace for each set of “FromTraceID + ToTraceID” in the repository. If an attempt is made to create a duplicate trace, the system will simply ignore it, ensuring that only unique traceability links are maintained.

This approach ensures both the integrity and cleanliness of trace data in the target repository, while making the import process robust and user-friendly.

## Excluding Change History Data

OpenRose does not include any change history or audit log (ChangeLog) information in its export output. The export process is designed to exclude all audit trails and record of changes made to requirements or other data. As a result, there is no requirement for the import process to handle or restore any ChangeLog data.

When data is imported back into OpenRose, only the import event itself is recorded as a new change in the system. All prior change history that may have existed in the originating repository is not carried forward or imported. This simplifies the export and import processes and ensures that only the current state of the requirements data is transferred between repositories.

Support for exporting and importing ChangeLog or audit history may be considered in future versions if there is a need for historical traceability across repositories.

## Import Filtering Criteria

Initially, OpenRose will NOT support importing data based on filtering criteria. Imported files must contain a complete requirements breakdown structure starting from a single selected record (Project, ItemzType, or Requirement). Partial or filtered imports based on field values (e.g., only importing requirements with Status = "New") are not supported.

## Importing from Baseline Data

OpenRose allows users to export Baseline-related data at three different levels:
- An entire **Baseline**
- A specific **Baseline ItemzType**
- A particular **Baseline Itemz** (requirement)

Each of these export options includes the full requirements breakdown structure corresponding to the selected baseline scope.

When importing Baseline data, OpenRose follows a clear mapping to ensure that the requirements breakdown structure is restored appropriately:

- If you export an entire **Baseline**, you can import it as a new **Project**.
- If you export a **Baseline ItemzType**, you can import it as a new **ItemzType** within a Project.
- If you export a **Baseline Itemz** (which represents a requirement with its hierarchy), you can import it as a new **Itemz** (requirement) at any valid requirement level—either under an ItemzType or as a sub-requirement (Sub-Itemz) under any existing Itemz in the repository. This flexibility means Baseline Itemz and their breakdown structure can be imported at levels 3, 4, 5, 6, and so on, according to OpenRose's hierarchy:
    - Level 0: Repository  
    - Level 1: Project  
    - Level 2: ItemzType  
    - Level 3: Itemz  
    - Level 4+: Sub-Itemz (nested requirements)  

The import process always supports importing the entire requirements breakdown structure from the exported baseline data, preserving all child requirements and their hierarchy. While Baselines themselves cannot be directly re-imported as Baselines, their hierarchical structure and traceability information are fully retained and restored in the new Project, ItemzType, or Itemz as appropriate.

This focused design ensures that users can leverage Baseline exports to create new Projects, ItemzTypes, or Requirements in OpenRose, with all related data and traceability seamlessly maintained—regardless of the depth or position in the requirements hierarchy.

## Including Excluded Requirements (Itemz) from Baseline in Import

OpenRose shall support exporting the "Baseline Itemz Requirements Breakdown Structure" for any of the following baseline record types:
- **Baseline**
- **Baseline ItemzType**
- **Baseline Itemz** (which may itself have a nested breakdown structure)

The inclusion or exclusion status is set at the Baseline Itemz (requirement) level, not at the Baseline or Baseline ItemzType level. During export, administrators shall have the option to include all Baseline Itemz (both included and excluded) or only those marked as included, as part of the exported data.

On import, OpenRose intends to provide users with an option to decide whether to import "Excluded Baseline Itemz" in addition to included ones. By default, the import process shall import both included and excluded Baseline Itemz present in the source data. Users shall have the ability to override this behavior and choose to import only included Baseline Itemz if desired.

The import process must always maintain requirements hierarchy integrity. If a parent Baseline Itemz is excluded, all its child Baseline Itemz must also be excluded, ensuring that no requirements are left unparented after import.

These requirements are intended to guide the implementation of flexible and accurate baseline requirements data exchange in OpenRose, with clear and consistent handling of included and excluded requirements at the Baseline Itemz level.

## Import Data Format

OpenRose uses JSON format for both export and import. The import process must handle all special characters and encodings as per JSON standards.

This enables easy integration with other tools and systems, and allows future expansion for importing data from other sources.

## Import Data Format Version Numbering

The import process will check for and validate the version number of the data format in the import file. This ensures compatibility between the exported data and the target OpenRose instance.

The version number is hardcoded in the export/import codebase. In the future, OpenRose may only support importing files from up to two previous versions (subject to compatibility).

## Utilizing Copy vs. Import

For operations within the same repository, consider using the Copy feature instead of exporting and re-importing data. Copy supports duplicating Projects, ItemzTypes, or Requirements (with their hierarchy), 
