
Design Decisions of Diff in Export and Import JSON

## Overview
OpenRose provides robust support for both importing and exporting repository data. While these operations may seem symmetrical, they serve distinct purposes and therefore use different Data Transfer Objects (DTOs). This separation ensures clarity, consistency, and flexibility when handling complex repository structures such as projects, item types, itemz, baselines, and trace links.

## Why Separate Import and Export DTOs?
- **Export DTOs (`RepositoryExportDTO`)**  
  - Optimized for human-readable external representation.  
  - Include optional descriptive fields (names, labels) to make exported files self-explanatory.  
  - Useful for sharing, auditing, and archiving.

- **Import DTOs (`RepositoryImportDTO`)**  
  - Optimized for system integrity and validation.  
  - Rely strictly on IDs to ensure unambiguous mapping.  
  - Keep the schema lean and reliable for re-import.

## Traceability in Exports and Imports

### Live Project Itemz Traceability
- **Export DTO (`ItemzTraceExportNodeDTO`)**  
  - Includes both GUIDs and optional names for readability.  
  - Example:
    ```json
    {
      "FromTraceName": "Monitor Event Progress",
      "ToTraceName": "Evaluate Success Metrics",
      "FromTraceItemzId": "03146038-679e-45ce-9c48-398cd52af52b",
      "ToTraceItemzId": "5f11625b-ff19-41ae-b460-28830b482a2e",
      "TraceLabel": null
    }
    ```

- **Import DTO (`ItemzTraceDTO`)**  
  - Uses IDs only, with optional `TraceLabel`.  
  - Example:
    ```json
    {
      "FromTraceItemzId": "03146038-679e-45ce-9c48-398cd52af52b",
      "ToTraceItemzId": "5f11625b-ff19-41ae-b460-28830b482a2e",
      "TraceLabel": "DependsOn"
    }
    ```

In case if user does not want to provide **TraceLabel** value then they can submit following traceability import JSON as well. This is supported because **TraceLabel** is an optional property.

  - Example:
    ```json
    {
      "FromTraceItemzId": "03146038-679e-45ce-9c48-398cd52af52b",
      "ToTraceItemzId": "5f11625b-ff19-41ae-b460-28830b482a2e"
    }
    ```

Users can also provide full content for JSON as per below but the import process is designed to only take into account mainly two properties which are "FromTraceItemzId" and "ToTraceItemzId". Import process will use value provided for "TraceLabel" but ignore any value provided for "FromTraceName" and "ToTraceName". Below is the example of full json.

  - Example:
    ```json
    {
      "FromTraceName": "Monitor Event Progress",
      "ToTraceName": "Evaluate Success Metrics",
      "FromTraceItemzId": "03146038-679e-45ce-9c48-398cd52af52b",
      "ToTraceItemzId": "5f11625b-ff19-41ae-b460-28830b482a2e",
      "TraceLabel": "DependsOn"
    }
    ```

### Baseline Itemz Traceability
- **Export DTO (`BaselineItemzTraceExportNodeDTO`)**  
  - Mirrors live trace export but applies to snapshot-based baselines.  
  - Example:
    ```json
    {
      "FromTraceBaselineItemzName": "Engage Participants and Volunteers",
      "ToTraceBaselineItemzName": "Publish and Promote",
      "FromTraceBaselineItemzId": "e32cafb3-0a03-4584-b866-2ba9134d54e8",
      "ToTraceBaselineItemzId": "639d7152-9eca-4e51-89bf-56a6c34e4c7d",
      "TraceLabel": null
    }
    ```

- **Import DTO (`BaselineItemzTraceDTO`)**  
  - Uses IDs only, with optional `TraceLabel`.  
  - Example:
    ```json
    {
      "FromTraceBaselineItemzId": "e32cafb3-0a03-4584-b866-2ba9134d54e8",
      "ToTraceBaselineItemzId": "639d7152-9eca-4e51-89bf-56a6c34e4c7d",
      "TraceLabel": null
    }
    ```

## Backward Compatibility
Backward compatibility was a key design consideration:

- **Optional Names in Export**  
  - `FromTraceName`, `ToTraceName`, `FromTraceBaselineItemzName`, and `ToTraceBaselineItemzName` are optional in the schema.  
  - This ensures that older export files (which lacked names) can still be imported successfully.  

- **Sentinel Handling for Trace Labels**  
  - In imports, `TraceLabel` uses a sentinel default to distinguish between:  
    - Explicit `null` (user wants to clear the label).  
    - Omitted value (leave existing label unchanged).  

This approach allows OpenRose to evolve without breaking older data formats, ensuring a smooth upgrade path for users.


## User Impact
- **Exports**: Rich, descriptive JSON that is easy to read and share.  
- **Imports**: Lean, validated JSON that ensures repository consistency.  
- **Backward compatibility**: Older exports remain usable, reducing friction during upgrades.  


## Summary
- Exports explain: IDs + Names for human readability.  
- Imports enforce: IDs only for system integrity.  
- Optionality ensures compatibility: Older exports remain valid, newer exports provide richer context.  

In short: IDs are for machines, names are for humans, and optionality is for compatibility.

