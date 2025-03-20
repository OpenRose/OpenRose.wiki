# Feature: Copying a Project or ItemzType in OpenRose

**Objective:** To enable users to copy an entire project or individual ItemzTypes within a project, while maintaining the integrity of the original structure and traceability.

### 1. Copying a Project
When a project is copied:
- **Target:** The copied project will be placed within the same repository.
- **Naming Convention:**
  - The new project will have the same name as the original project, with the suffix "COPY" and a random number added as a "CopyID".
  - **Example:** If the original project is named "ProjectA", the copied project might be named "ProjectA_COPY1234".
- **ItemzType Naming:** The names of ItemzTypes within the copied project will remain the same as in the original project since they are created within the new project.

### 2. Copying ItemzTypes within a Project
When an ItemzType is copied within the same project:
- **Naming Convention:**
  - The copied ItemzType will have the same name as the original ItemzType, with a random number added as a "CopyID".
  - **Example:** If an ItemzType in the original project is named "Software", the copied ItemzType might be named "Software_COPY5678".

### 3. Traceability Data
- **Scope:** All trace links associated with the requirements in the original project or ItemzType will be copied to the new project or ItemzType.
- **Cross-Project Links:** Trace links to requirements in other projects will also be copied to maintain the integrity of traceability across the repository.
### 4. ChangeLog Data:
   - ChangeLog data will not be copied when creating a copy of a Requirement.
   - ChangeLog captures the modification history of requirements, indicating old and new values.
   - This design decision ensures that the copied requirements start with a clean change history, reflecting only new modifications made post-copy.

### 5. Baseline Data
- Baseline data will not be copied when creating a copy of a Project or ItemzType.
- **Rationale:** Baseline data is considered a separate entity and can be based on all ItemzTypes (the entire project) or a single ItemzType. The new design does not include copying baseline information to allow users to create their own Baseline from newly copied Project and ItemzType.
### 6. Example
#### Copying a Project

Original Project:
- **Project Name:** `ProjectA`
  - **ItemzType 1:** Software
    - **Requirement:** Login Functionality
      - **Sub-Requirement:** Username Field
      - **Sub-Requirement:** Password Field
  - **ItemzType 2:** Parking Lot
    - **Requirement:** Future Feature Ideas
      - **Sub-Requirement:** New User Interface
      - **Sub-Requirement:** Enhanced Security Measures

Copied Project:
- **Project Name:** `ProjectA_COPY1234`
  - **ItemzType 1:** Software
    - **Requirement:** Login Functionality
      - **Sub-Requirement:** Username Field
      - **Sub-Requirement:** Password Field
  - **ItemzType 2:** Parking Lot
    - **Requirement:** Future Feature Ideas
      - **Sub-Requirement:** New User Interface
      - **Sub-Requirement:** Enhanced Security Measures

#### Copying an ItemzType

Original ItemzType:
- **ItemzType:** `Software`
  - **Requirement:** Login Functionality
    - **Sub-Requirement:** Username Field
    - **Sub-Requirement:** Password Field

Copied ItemzType:
- **ItemzType:** `Software_COPY5678`
  - **Requirement:** Login Functionality
    - **Sub-Requirement:** Username Field
    - **Sub-Requirement:** Password Field

**NOTE**: In an OpenRose Project, Parking Lot System ItemzType can be only one. If user copies Parking Lot ItemzType and we produce a copy of it which is called 'Parking Lot_COPY5678' then user can't rename it to 'Parking Lot' as well as we can't change it's type from `Custom` to `System` ItemzType.

---


## Feature: Copy Requirement(s) in OpenRose

**Objective:** To enable users to copy a requirement along with its sub-requirements while maintaining the integrity of the original structure and traceability.

### 1. Copying Requirement(s)
When a requirement is copied:
- **Naming Convention:**
  - The new requirement will have the same name as the original requirement, with a random number added as a "CopyID" to differentiate it from the original.
  - **Example:** If the original requirement is named "Login Functionality", the copied requirement might be named "Login Functionality_COPY1234".
- **Sub-Requirements Naming:** The names of the sub-requirements within the copied requirement will remain the same as in the original requirement to maintain consistency and ease of identification.

### 2. Traceability Data
- **Scope:** All trace links associated with the copied requirement and its sub-requirements will be copied. This includes both parent and child trace links.
- **Cross-Project Links:** Trace links to requirements in other projects will also be copied to maintain the integrity of traceability across the repository.

### 3. ChangeLog Data:
   - ChangeLog data will not be copied when creating a copy of a Requirement.
   - ChangeLog captures the modification history of requirements, indicating old and new values.
   - This design decision ensures that the copied requirements start with a clean change history, reflecting only new modifications made post-copy.
### 4. Example

Original Requirement:
- **Requirement Name:** Login Functionality
  - **Sub-Requirement 1:** Username Field
  - **Sub-Requirement 2:** Password Field

Copied Requirement:
- **Requirement Name:** Login Functionality_COPY1234
  - **Sub-Requirement 1:** Username Field
  - **Sub-Requirement 2:** Password Field

--- 

## Overall Benefits of allowing Copy

- **Consistency:** The copied `Project` or `ItemzType` or `Requirement(s)` retains the same structure and naming conventions as the original, making it easier to navigate and understand.
- **Traceability:** By copying all trace links, users can maintain the relationships and dependencies between requirements, ensuring a seamless transition and continuity.
- **Efficiency:** Users will save significant time and effort by being able to easily copy large amounts of requirements data. This feature streamlines the process of duplicating projects and ItemzTypes, allowing users to quickly set up new projects or variants without manually recreating each element. This efficiency boost is particularly valuable for managing large-scale projects and ensures that users can focus on innovation and execution rather than repetitive tasks.
- **Template Projects:** Users can create template projects with predefined ItemzTypes, requirements, and sub-requirements. By copying these template projects, users can quickly create real projects tailored to their specific needs. This approach simplifies project setup, ensures consistency, and allows users to leverage best practices and standard structures across multiple projects.

--- 

## Design Decisions: Adding Random CopyID number at the end of the copied object name

**Objective:** To enable users to copy Projects, ItemzTypes, or Requirements (including subrequirements) within the repository while ensuring efficient operation and maintaining the integrity of the original structure and traceability.

#### Naming Convention:
1. **CopyID Implementation:**
   - A random number, termed as "CopyID," will be appended to the name of copied Projects, ItemzTypes, or Requirements.
   - This approach avoids the issues associated with incrementing copy numbers (e.g., "Copy 1," "Copy 2," etc.).

#### Justification:
1. **Database Efficiency:**
   - Incrementing copy numbers requires checking all sibling elements to determine the next available number.
   - This can lead to unnecessary database load, which can be avoided by using a random CopyID.
   
2. **Concurrency Handling:**
   - Incrementing copy numbers can create concurrency issues if multiple users attempt to copy elements simultaneously.
   - Using a random CopyID mitigates these concurrency issues and ensures smooth operation.

---

## Design Decisions: Orphan Itemz / Requirements copy is not supported

Orphan Itemz copy will not be supported to start with. Team agreed that requirements to create copies of Orphan Itemz will be very very low. Also there will be a workaround by which user can move Orphan Itemz to a project and then create a copy of the same if needed.

Technically it can be easily done but we would also like users to not use Orphan Itemz bucket to manage requirements. OpenRose Team recommends to use a separate project in which such Itemz should to placed as it will also enable users to take advantage of Hierarchy and Traceability. 

---

## Design Decisions: Support copy of empty Project and ItemzType 

In few scenarios, users of OpenRose may require us to support copying 'Empty Project' and 'Empty ItemzType' that does not contain any requirements. So we are going to support it as part of current proposed Copy Requirements concept. This may be useful in cases where one user / team is responsible to create structure as template for new Project and others who are going to work on requirements management for actual project will have to start by copying structure from template project into their own actual project. 

One other observation was that when user copies Project, then we support full copy for all data below project that includes ItemzType. Now it's possible that ItemzType within the project may not contain any requirements and so essentially it's considered to be empty ItemzType. We still have to support creating copy of that virtually empty ItemzType when we copy Project. This is the reason we decided to anyway support copying ItemzType even though it does not contain any requirements. This way, we keep it smooth for our users to use OpenRose by allowing Copy of Requirements including empty Projects and empty Itemztype.










