# Concept of ItemzType in OpenRose

Grouping of requirements by it's type is very important. Different projects shall identify different types of requirements.

Below are few of the example requirement types

* Stakeholder Requirements - Mainly describes what sponsors expects.
* Business Requirements - Capturing Need of the business
* Users Requirements - Users expectations from a given product / services
* Constrains Requirements - Boundaries and compliance related expectations
* Material Requirements - Different types of components / material that would be needed to produce a product
* Logistics Requirements - Transportantion and Frieght related expectations
* People Availability - People with different skills that would be required at different time during project / service execution
* Cost Management - Budget and estimations based on approved requirements.
etc. 

#### Purpose to classify by Requirement types

OpenRose is developed by keeping it's general use in mind. Different types of projects would need different level of classification. For example, Road Construction project would have very different types of requiremnts then a project related to building healthcare equipment. Grouping requirements by types allows capturing expectations and needs from different group of people involved in the project. For example, users group who are going to use a healthcare equipment shall provide different details of their needs v/s stakeholders of the project v/s business needs and market expectations. 

Once different types of requirements are captured then negotiation and baselining activities can be performed based on allocated budget, availability of skills, speed to market, staying ahead of competitors, etc. 

#### Where does `type` fit in the structure?

Types are containers of requirements that are sitting under project. That means we expect following structure to be implemented in OpenRose as below.

Single Repository --> Project(s) --> Type(s) --> Requirement(s)

![ConceptOfType](https://github.com/user-attachments/assets/efdc5063-3508-4f51-a664-c70f5fc49922)

#### What about requirements that do not belong to any types?

If requirement is associated with the project but does not belong to any type then, by default, they shall be part of "Parking Lot" type. This can be considered as special type that is always available in every project.

#### Is Orphan Itemz a type?

Idea of `Orphan Itemz` is to have a container of deleted project requirements. With `Orphan Itemz` in place, it will ensure that deleted items are first moved into `Orphan Itemz` and then to delete them permanently, one has to perform such deletion operation second time from within `Orphan Itemz`. 

Also, `Orphan Itemz` shall contain deleted items from different projects. 

#### Can one requirement be part of Multiple Types

First we are designing OpenRose to support single Itemz to be associated with a single ItemzType OR be marked as Orphan Itemz. 

Itemz that are part of a given Project will always be associated to ItemzType as part of Child Itemz Hierarchy structure. 

#### ItemzType Name Uniqueness Rules

OpenRose enforces **strict name uniqueness** for ItemzTypes within each project. This ensures that every project maintains a consistent and unambiguous classification structure.

##### Why is name uniqueness important?

- **Prevents classification confusion**: Duplicate ItemzType names within the same project could lead to ambiguity when organizing and retrieving requirements.
- **Maintains data integrity**: Ensures a clear one-to-one mapping between ItemzType names and their containers within a project.
- **Supports reliable operations**: Allows users, teams, and automated processes to reference ItemzTypes by name with confidence that there is only one match per project.
- **Aligns with system operations**: The uniqueness constraint is consistently applied across create, rename, and move operations.

##### Uniqueness rules in detail

**When creating a new ItemzType:**
OpenRose checks that the proposed name does not already exist in the target project. If a conflict is detected, the creation is blocked with an error message, and you are prompted to choose a different name.

**When renaming an existing ItemzType:**
The system verifies that the new name is not already used by another ItemzType in the same project. If the new name conflicts with an existing type, the rename operation is rejected.

**When moving an ItemzType between projects:**
OpenRose enforces uniqueness validation at the destination project before allowing the move.

- **Moving within the same project**: No uniqueness check is required, as the project already maintains unique ItemzType names.

- **Moving to a different project**: Before the move is completed, the system checks if the target project already contains an ItemzType with the same name.
  - If a conflict is found, the move operation is blocked and returns a **Conflict** error. You will be notified that an ItemzType with that name already exists in the target project.
  - If no conflict exists, the move proceeds successfully and hierarchy records are updated accordingly.

##### Example scenarios

**Scenario 1: Creating a duplicate ItemzType**
- Project A already has an ItemzType called *Business Requirements*.
- You attempt to create a new ItemzType in Project A with the same name *Business Requirements*.
- Result: The creation is rejected. You must choose a different name, such as *Business Requirements v2* or *Core Business Requirements*.

**Scenario 2: Successful move between projects**
- Project A has an ItemzType called *Business Requirements*.
- Project B has ItemzTypes named *Stakeholder Requirements* and *User Requirements*, but NOT *Business Requirements*.
- You move *Business Requirements* from Project A to Project B.
- Result: The move succeeds. Project B now contains *Business Requirements* in addition to its existing types.

**Scenario 3: Move blocked due to name conflict**
- Project A has an ItemzType called *Business Requirements*.
- Project B also has an ItemzType called *Business Requirements*.
- You attempt to move *Business Requirements* from Project A into Project B.
- Result: The move is blocked with a **Conflict** error. The system prevents the operation to maintain name uniqueness in Project B.

#### What about ItemzType names in Baselines?

A baseline represents a **snapshot of the entire project and its ItemzTypes from a specific point in time**. When a baseline is created, it captures a complete copy of all ItemzTypes and their associated requirements as they existed at that moment. Since baselines are read-only by design—ItemzTypes within a baseline cannot be moved or modified—the **unique ItemzType name constraint is automatically inherited and enforced within each baseline**. This ensures that the baseline maintains the same data integrity and naming consistency as the source project at the time the baseline was created. Users can reference baseline ItemzTypes by their unique names with confidence that there will be no naming conflicts within that snapshot.


# Conclusion

Single Project can have One or more Type(s).

Single Project is expected to have Parking Lot as in-build system type.

Types and Itemz will have One to Many relationship.

One Itemz may belong to Zero to One Project.

Itemz that is not part of any Project / Itemz Type is considered to be Orphaned Itemz.

Itemz Types can be renamed but the `Parking Lot` Itemz Type shall not be renamed.

**ItemzType names must be unique within each project.** This constraint is enforced consistently across all operations including creation, renaming, and moving ItemzTypes between projects.
