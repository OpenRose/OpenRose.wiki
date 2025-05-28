Purpose of allowing users to export their data from OpenRose is to help them with importing it back in the same repository or another repository. This way they can easily and conveniently share their requirements data. 

## Exporting Data Types
OpenRose shall allow users to choose from 3 options to export requirements data. They are

* Project
* ItemzType
* Requirements (including child requirements breakdown structure). 

So if the Project is selected then OpenRose shall export entire Project’s requirements breakdown structure including all ItemzTypes as well as all the requirements within those ItemzType. 

If ItemzType is selected then OpenRose shall export requirements breakdown structure data for a single ItemzType. It will not export any data for Project or other ItemzType within that project. 

If requirement is selected then OpenRose shall export select requirement and all it’s child requirements breakdown structure. This is nothing but requirements hierarchy data under the  selected requirement.

The highest most hierarchical record type that we allow to be selected for exporting data from OpenRose will be a single “Project”. If user want’s to export multiple projects then they have to export each project separately. In future version we may support exporting multiple projects together in a single operation. 

## Exporting Repository Details
It will be ideal to export information about origin repository details that shall mainly include repository ID. Users may decide to import data back into the same repository but at different location. This is where having information about origin of the repository could help further. In the first version we will not be introducing any business logic while we import data back into the same origin repository but in future we may support update scenarios. 

Repository details should be the top container below which different types of exported data information shall be captured. 

## Excluding Attachments from Export
Currently, we do not support attaching files to Requirements Itemz in OpenRose. But in future we may introduce this feature. For now we do not export any File Attachments or Reference Files as part of data export process.

## Exporting Requirements Description
Description in OpenRose is a Markdown formatted data and it’s a large text content. This is why it’s important to encode any characters that could come in the way of JSON object serialization and deserialization processes. First example that comes to our mind is character double quote (i.e. “) in JSON format we store Key and Value text data surrounded by double quotes. Now if the key or value itself has double quote value in it then it should be escaped with a backslash character in front of it. This way, when we convert those objects back and forth against markdown formatted text then it should work well.  

Here is a simple example. Lets say we want key to be Description and it’s value is as per below

Description: Charity Fundraising Invitee List Preparation should be organized in three categories and they are “Sponsors”, “Press Reporters” and “Attendees”. 

This same values in JSON format should be stored as 

“Description”: “Charity Fundraising Invitee List Preparation should be organized in three categories and they are \“Sponsors\”, \“Press Reporters\” and \“Attendees\”.”

## Exporting Field Metadata Information
We have few fields which are of type Drop Down list box and they have pre-defined options that users should chose from. For example, Requirements status, priority, severity are drop down fields having list values in them. Users are suppose to select a value from the drop down list box and submit their updates into OpenRose repository via OpenRose API. 

In the export output, we should have a section about field types and values that it contains for selection drop down list boxes. 

We should also keep in mind that there are three main types of data that we support for users to select from. They are Project, ItemzType and Itemz / Requirements. Now if user selects Project to be exported then in our exported data file we should have covered exporting field data for Project, ItemzType and Itemz. 

On the other hand if we are exporting only Requirement Itemz then in that case exporting Field Values should only include data for type Requirement Itemz.

## Exporting Traceability data
All traceability data for the requirements that are in the scope of the set of requirements data that is selected for exporting should be included in the output file. Any traceability links outside of the "selected set of requirements data for exporting" should not be included. 

Circular traces should be identified and ignored from exporting. Example of circular traces would be that “A” links to “B” links to “C” which links back to “A”. So now when we export the data we will find following trace links.

| From Trace | To Trace | Already Included |
|------------|---------|------------------|
| A          | B       | False            |
| B          | C       | False            |
| C          | A       | False            |
| A          | B       | True             |

Also we should be able to make sure that all three requirements i.e. “A”, “B” and “C” should be part of the exported requirements scope. 

## Exclude Change History Data
Over the time, users will keep updating requirements information and associated field data. Fields like status, priority, name, severity, description will be updated by users over time. OpenRose keeps a change log of changes users have introduced to requirements data. This change log data will not be part of exported data from OpenRose. 

This means when data is exported and then imported back then ChangeLog will only show one entry which is import related but any ChangeLog history that was there from the past will not be carried forward in the imported data. 

## Export data by filtering criteria

Initially, we will NOT support exporting data based on filtering criteria. We believe that the main purpose of exporting data in JSON format would be to allow users to import it back into another system. This should include hierarchy structure and so we decided to allow users to only export data based on Single Record Selection. This means they could select from record of type “Project”, “ItemzType” or “Itemz” (i.e. Requirement) and we will allow exporting entire Requirements Breakdown Structure below that selected record. This means we export entire “Project” OR entire “ItemzType” or entire “Requirements Itemz Breakdown Structure”. 

An example of filtering criteria would be, export requirements data where Status is In-Progress, or Export requirements data where Status is New and Priority is High. Well in such case, it’s not easy to understand Hierarchy of requirements being exported. Because requirements that satisfies filtering criteria may not have any established hierarchy between them and so it does not work well for importing them into another project / repository. Due to this, we decided not to export data by filtering criteria but to always export entire Requirements Breakdown Structure to allow data to be imported back. 

## Exporting from a Baseline
OpenRose supports Baselines to be created by “Project” or by “ItemzType”. When Baselines are created then it takes snapshot of data including traceability of "in scope requirements" for the entire requirements breakdown structure identified by either, “Project” OR “ItemzType”.

So the way we support exporting data from the “Project”, in similar ways,  we should also allow exporting of data based on “Baseline”. That said, any data exported via baseline can not be imported back as “Baseline”. This is because Baselines are supposed to be always sitting under a Project and it refers back to Project Data as it’s Parent. Exported Baseline can be imported back as new “Project” OR “ItemzType” OR “Itemz” with it’s child requirements breakdown structure.  

Though there is a need to indicate in the exported data that the primary selection of the record was of type Baseline but when we import it we should import it as a new Project. Same way if the primary exported record type is a “Baseline ItemzType” then we should allow it to be imported back as “ItemzType” in a OpenRose Project. Same way if the primary exported record type is a “Baseline Itemz” then we should allow it to be imported back as “Itemz” in a OpenRose project.

With respect to Baseline Itemz Traceability, we should include all the trace data that are "in scope of the selected baseline records" that we are exporting. This means any traceability data that has from and to trace to baseline requirements in scope of the exported data shall be included in the export. Also we will not export circular traces multiple times if they are found in the data set that we are exporting. 

## Exporting Baseline with Excluded Requirements (Itemz)
Post capturing baseline, users of OpenRose can decide upon which requirements to be included and which requirements should be excluded from the baseline. As per the Baseline feature implementation, when a parent requirement is excluded then all it’s child requirements breakdown structure is also marked as excluded. Due to this, we always are able to maintain a legitimate hierarchy structure in the baseline. That means, for all included “Baseline Requirements Itemz” we will not have any of them being left out as unparented. This enables us to maintain hierarchy structure in the exported JSON file as well and then use the same for importing in the target repository.  

While exporting Baseline, users should be given choice to export only “Included” Itemz or both “Included + Excluded” (i.e. all Baseline Requirements) Itemz. Irrespective of user attempting to export Entire “Baseline” OR “Baseline ItemzType” OR “Baseline Itemz”, we should give them option of choosing from exporting either only “Included” Itemz or both “Included + Excluded” Baseline Requirements Itemz. 

Again, when we export from Baseline then we should consider to include only those Traceability data that is in scope of exported “Baseline Requirements Itemz” only. That means every traceability record containing “From Trace” and “To Trace” IDs should be those which are actually included in the exported “Baseline Requirements Itemz” data. PLUS we should not export same trace information multiple times to avoid circular traces in the output.  

## Export data format 
Ideally we should use JSON format as interim data storage mechanism. To start with, we will use exported data to be imported back into OpenRose repositories. But in the future, we could use this exported JSON data format to be used for importing it into another tool. 

While exporting data to JSON format we need to make sure that we take care of special characters that needs to be escaped for data encoding purposes. 

Ref: Here is the excellent article that provides information about using JSON format for data exchange and how to handle escaping special characters.

[https://www.devzery.com/post/json-escaping-guide-to-properly-escaping-json-strings](https://www.devzery.com/post/json-escaping-guide-to-properly-escaping-json-strings)

JSON format that we use for exporting data into will enable customers, partners and community to write integration software that allows data to be used in other products easily. 

For example, if you have a software that produces Mindmaps then exported JSON data will be very easy to import within MindMap software. Integration software engineer will be able to work with JSON data format and map it to the target required format for creating MindMap. This will enable visualization of Requirements Hierarchy data as Mindmap diagram and traceability data to be visualized as links between nodes in Mindmap diagram. 

## Export Data Format Version Numbering
When we export data from OpenRose into JSON format to be used for importing into target OpenRose repository, it would be ideal to include information about export version number. Version Number for exported data format should be hardcoded within the code repository to make sure that users do not override this at runtime. 

This enables custom and dynamic import logics to be implemented while we process exported data. We may change the schema as well as data formats to make sure that exported data is flexible in the future to accommodate future changes. Our import process shall recognize the export data structure schema based on it’s version number and then accordingly process the data. Import process may not support very old formatted schema over time to avoid import data conflicts and issues. 

By including export data format version number in the output, we also enable import data format to first identify check for supported data file format version number in the target environment and then process the data only if it’s supported. For example, future version of OpenRose may only support upto 2 older version of exported data format in the import process. 

## Utilizing Copy Feature then Export and Import
Consider using Copy feature over exporting and importing data into the same repository. Copy feature also allows copying data at 3 different levels which are similar to data export and import record type. They are ... 

* Project
* ItemzType
* Requirements (including child requirements breakdown structure). 

Once data is successfully copied then user can rename "copied data name" as well as move it to another place if copied data is either "ItemzType" OR "Requirements Itemz". (Copied Project can not be moved as it's already created under the top level repository node). 






