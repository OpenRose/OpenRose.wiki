It's very common that users modify data on a form but then forget to save it. They, sometimes, by mistake click on some other nodes / links on the page and they lose their changes. This can be handled effectively by showing users an alert before they move away from the modified form data. In OpenRose Requirements Management Tool, we have several such records for which data can be modified by the users on the Web UI and it will be ideal to show users option to save or cancel their changes either in TreeView or in DetailsView of the given record type. Briefly speaking we have following record types that should be taken care.

1. Project
2. Requirement Item Type
3. Requirement Item
4. Baseline 

Once we introduce such feature then we have to also make sure that we support it in the future as well when we introduce new type of forms data as well as new record types. 

## Purpose
The **Stay On Page Alert** is a design pattern in OpenRose that ensures users are warned before leaving a view with unsaved changes. Its goal is to prevent accidental data loss and provide a consistent, predictable experience across all parts of the application.

---

## Centralized Service Layer
- A **single service layer** will be responsible for tracking whether any record has been modified but not yet saved.  
- This service acts as the **system-wide authority** for dirty state management.  
- All components, modules, and navigation elements query this service to determine whether an alert should be shown.  
- By centralizing this logic, duplication is avoided and consistency is guaranteed.
- This service will be scoped down to a single user browser UI session to support concurrency. So the service implementation will be a local client side implementation in the Web UI itself.

---

## User Decision Flow
When unsaved changes exist:
- The user is prompted with a **choice**:
  - **Leave the Page** → discard changes and continue navigation.  
  - **Stay on the Page** → cancel navigation and remain on the current view.  
- OpenRose supports both branches:
  - If leaving, the service clears the dirty state and updates the UI to show the new view.  
  - If staying, the UI reverts to the current component and maintains the unsaved changes.  

Below Diagram shows high level information about the process

```mermaid
flowchart TD
    A[User initiates navigation or action] --> B{Central Service: Is record dirty?}
    B -- No --> C[Proceed with navigation/action]
    B -- Yes --> D[Show Stay On Page Alert]
    D -- Stay on Page --> E[Cancel navigation, keep current view and unsaved changes]
    D -- Leave the Page --> F[Discard changes, clear dirty state]
    F --> G[Load new view / perform requested action]

```
---

## Component-Level Integration
Each detail component (e.g., baselines, items, projects) integrates with the service:
- **Save button** → commits changes and clears dirty state.  
- **Cancel button** → reverts changes and clears dirty state.  
- **Delete button** → removes the record and clears dirty state.  
- **Child record creation** → marks the parent as dirty until saved.  

This ensures that every user action updates the centralized service appropriately.

Following diagram shows when different buttons will be in which state based on form's data modification actions.

```mermaid
flowchart TD
    %% Start point
    Start((Start)) --> Clean[Record Clean]

    %% Initial button states
    Clean --> SaveBtnClean[Save - Disabled]
    Clean --> CancelBtnClean[Cancel - Disabled]
    Clean --> CreateBtnClean[Create Child/Sibling - Enabled]
    Clean --> DeleteBtnClean[Delete - Enabled]

    %% User modifies record
    Clean --> Modify[User modifies record]
    Modify --> Dirty[Record Dirty]

    %% Dirty button states
    Dirty --> SaveBtnDirty[Save - Enabled]
    Dirty --> CancelBtnDirty[Cancel - Enabled]
    Dirty --> CreateBtnDirty[Create Child/Sibling - Disabled]
    Dirty --> DeleteBtnDirty[Delete - Disabled]

    %% User saves or cancels
    SaveBtnDirty --> SaveAction[User saves changes]
    CancelBtnDirty --> CancelAction[User cancels changes]

    SaveAction --> Clean
    CancelAction --> Clean
```

### Action buttons behavior

Our design logic for enabling and disabling buttons is driven entirely by the **state of the record and the user’s actions**: when a record is first loaded, all action buttons such as *save* and *cancel* are disabled because there are no unsaved changes; once the user modifies any field, the centralized service marks the record as dirty, which immediately enables *save* and *cancel* so the user can either commit or discard their edits; if the user reverts the changes back to the original values, the service clears the dirty state and those buttons are disabled again to prevent redundant actions; 

When a record is first loaded and is in a **clean state**, the system enables structural actions such as *create child/sibling records* and *delete*, while disabling *save* and *cancel* since there are no unsaved changes to commit or discard. As soon as the user modifies any field and the record becomes **dirty**, the centralized service flips the state: *save* and *cancel* are enabled to let the user either commit or revert their edits, while *create child/sibling* and *delete* are disabled to prevent branching or destructive actions until the current changes are resolved. This design ensures users must first settle the current record’s state before performing broader operations, keeping workflows safe and predictable.

---

## TreeView Integration
- When a user clicks another node in a TreeView, the system checks the centralized service.  
- If unsaved changes exist, the alert is shown before switching nodes.  
- If the user cancels, the TreeView reverts to the previously selected node.  
- If the user confirms, the dirty state is cleared and the new node’s details are loaded.  

This keeps hierarchical navigation safe and consistent.

---

## Application Navigation Integration
- Side panel navigation links also query the centralized service.  
- If unsaved changes exist, the alert is shown before navigating away.  
- This ensures consistency across both local component navigation and global application navigation.

---

## Browser-Level Integration
- The system integrates with browser events such as refresh or tab close.  
- If unsaved changes exist, the alert is shown before the browser unloads the page.  
- This prevents accidental data loss when users attempt to close or refresh the application.

---

## Design Decisions
- **Centralized service** chosen to avoid duplication and ensure consistency.  
- **Unified alert dialog** ensures users always see the same prompt regardless of navigation type.  
- **Component integration** ensures buttons and child record actions directly update the service.  
- **TreeView and navigation integration** provides seamless experience across hierarchical and global navigation.  
- **Browser integration** extends protection to external actions beyond the application itself.  

---

## Future Enhancements
- As OpenRose evolves with new components, buttons, or hierarchies, each new element must integrate with the centralized service.  
- This design ensures scalability: any new module can adopt the same pattern without reinventing dirty state management.  
- Potential enhancements include more granular prompts (e.g., highlighting which fields are unsaved) or customizable alert messages.  

---

### Outcome
This high‑level design document serves as a **conceptual blueprint** for the Stay On Page Alert. It explains the rationale behind decisions and provides a framework for extending the pattern consistently across OpenRose.  
