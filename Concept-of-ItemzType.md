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

# Conclusion

Single Project can have One or more Type(s).

Single Project is expected to have Parking Lot as in-build system type.

Types and Itemz will have One to Many relationship.

One Itemz may belong to Zero to One Project.

Itemz that is not part of any Project / Itemz Type is considered to be Orphaned Itemz.

Itemz Types can be renamed but the `Parking Lot` Itemz Type shall not be renamed.











 
