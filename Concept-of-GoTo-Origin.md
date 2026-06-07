
## Introduction 

OpenRose Requirements Management Tool / Application shall introduce a powerful new capability called **GoTo Origin**, designed to help users seamlessly navigate from Baseline records back to their original live Project records. Today, users can view Baseline data in both TreeView and DetailsView, but once they are inside a Baseline, they remain isolated from the live environment. This separation is intentional for preserving historical snapshots, but it also creates a practical limitation: users often want to understand *where* a Baseline record came from, *what its current state is*, or *how it has evolved* in the live Project. GoTo Origin shall bridge this gap by allowing users to jump directly from a Baseline record to its corresponding live record with a single action.

This feature shall significantly improve traceability and user experience. Instead of manually searching through the live Project to locate the original Requirement Item, Requirement Item Type, or Project, users shall be able to rely on OpenRose to find the correct record automatically — even if the record has moved within the hierarchy. GoTo Origin shall respect the natural evolution of the Project structure, ensuring that users always land on the correct live record in its current position. This will make it easier for teams to compare historical snapshots with the present state, validate changes, and understand how requirements have shifted over time.

At the same time, GoTo Origin shall be designed with user safety and clarity in mind. If the original record no longer exists — for example, because it was deleted or replaced — OpenRose shall not attempt to navigate blindly. Instead, it shall present a clear warning explaining why navigation is not possible and what may have happened to the original record. This ensures that users remain in control and are never confused by unexpected behaviour. In essence, GoTo Origin shall transform Baselines from static snapshots into interactive gateways, allowing users to move effortlessly between historical context and the live reality of their projects.

## Will GoTo Origin work only against baseline records or it will also work when I copy record in Live Project?

GoTo Origin shall be limited only to Baseline records — it shall **not** work when users copy records within the live Project. The underlying principle of GoTo Origin is simple: whenever OpenRose creates a snapshot record (such as a Baseline), the system shall preserve a reference to the **original source record**. This reference allows OpenRose to navigate back to the origin later.

When a user copies a record in the live Project, OpenRose shall treat the copied record as a new entity. It's using original record more like a template and creates a new record based on that original record but it does not preserve any reference back to orignal record. Only when Baseline is created then it keeps track of the original record from which baseline was created.

## How does Baseline record remember it's original LIVE record?

A Baseline record shall remember its original live record through a **persistent, internal reference** that OpenRose stores at the moment the Baseline is created. When a user takes a snapshot, OpenRose does not simply copy the visible fields — it also embeds a hidden identifier that points back to the exact Project, Requirement Item Type, or Requirement Item from which the Baseline record originated. This identifier is stored as part of the Baseline’s metadata and remains unchanged for the lifetime of the Baseline. Because of this, even if the live Project evolves, restructures, or moves items around, the Baseline still “knows” precisely which record it came from.

This reference acts like a durable anchor. It does not depend on the record’s position in the hierarchy, its parent relationships, or its ordering within the Project. Instead, it relies on the unique identity of the original record — something that remains constant even when the record is moved, renamed, or reorganised. When a user invokes GoTo Origin, OpenRose shall use this stored identifier to locate the current version of the original record in the live Project. If the record still exists, OpenRose shall navigate directly to it, regardless of how much the structure has changed since the Baseline was created.

If the original record has been deleted then also  the Baseline’s stored reference still remains intact — but OpenRose shall recognise that the target no longer exists. In such cases, instead of navigating to an invalid location, the system shall present a clear warning explaining that the original record cannot be found. This ensures that Baselines remain historically accurate while still providing safe, predictable behaviour when navigating back to the live environment.

## Will GoTo Original work across two different OpenRose Repositories?

No — GoTo Origin shall **not** work across two different OpenRose Repositories, and this limitation is intentional. A Repository in OpenRose is designed to be a fully isolated environment with its own Projects, Requirement Item Types, Requirement Items, Baselines, and internal identifiers. Because of this isolation, the unique identifiers stored inside a Baseline record only make sense within the same Repository where the Baseline was created. If a user exports data from one Repository and imports it into another, the internal identity relationships are not preserved — meaning the Baseline would no longer have a valid reference to the original live record. For this reason, GoTo Origin shall only operate within the boundaries of a single Repository.

This design also protects users from confusing or unsafe navigation behaviour. If GoTo Origin attempted to jump across Repositories, it would have no reliable way to determine whether the target record exists, whether it has been modified, or whether it even belongs to the same organisational context. Repositories may represent different teams, different customers, or entirely separate environments. Allowing cross‑repository navigation would risk exposing users to incorrect data or misleading navigation paths. By keeping GoTo Origin strictly within the same Repository, OpenRose ensures that navigation remains accurate, predictable, and meaningful.

## In which all scenarios will GoTo Original not really work?

#### The Original Record Has Been Deleted

If the live Project no longer contains the original Requirement Item, Requirement Item Type, or Project, GoTo Origin shall not attempt to navigate anywhere.  
This includes situations such as:

- The user deleted the original Requirement Item after creating a Baseline  
- The original Requirement Item Type was removed from the Project  
- The entire Project was deleted (which also deletes its Baselines)

In these cases, OpenRose shall show a **clear warning dialog** explaining that the original record no longer exists.

---

#### The Original Record Was Exported and Re‑Imported as a New Copy
If a user:

1. Creates a Baseline  
2. Exports the original Requirement Item or Requirement Item Type  
3. Re‑imports it into the same Project (creating a *new* copy)  
4. Deletes the original  

…then the Baseline still points to the **original**, not the copy.

Because the original is gone, GoTo Origin shall not work.  
OpenRose shall warn the user that the original record has been deleted.

#### The Original Record Was Moved to a Different Repository

GoTo Origin shall **never** cross Repository boundaries.

If the original record was:

- Exported from Repository A  
- Imported into Repository B  
- Deleted from Repository A  

…then the Baseline in Repository A has no valid origin anymore.

OpenRose shall display a message explaining that the original record belongs to a different Repository and cannot be navigated to.

####  The User Does Not Have Permission to View the Original Record
If OpenRose introduces permission‑based access in the future, GoTo Origin shall respect it.

If the user:

- Can view the Baseline  
- But does **not** have permission to view the live Project or Requirement Items

…then GoTo Origin shall not navigate and shall instead show a permission‑related warning.


## Can I ever import Baseline into OpenRose as Baseline?

Short answer: **No — you shall never be able to import a Baseline *as a Baseline*** in OpenRose.

But the *reason why* is important, because it explains the philosophy behind Baselines and why GoTo Origin works the way it does.

#### Why Baselines Cannot Be Imported as Baselines

A Baseline in OpenRose is not just a collection of records — it is a **snapshot tightly bound to the internal identity structure of a specific Repository**.  
It contains:

- A frozen hierarchy  
- A frozen set of values  
- And most importantly, **origin references** pointing back to live records in the *same* Repository  

These origin references are what make GoTo Origin possible.

When you export a Baseline to JSON, you are exporting **data**, but not the internal identity relationships that tie that Baseline to its live Project.  
If you were allowed to import that JSON back as a Baseline:

- The origin references would point to records that do not exist  
- The Baseline would be structurally invalid  
- GoTo Origin would break immediately  
- The Baseline would no longer represent a meaningful snapshot  

To avoid this confusion, OpenRose shall **never** allow Baseline JSON to be imported as a Baseline.

#### What Happens Instead

When you import a Baseline JSON file:

- OpenRose shall treat it as **ordinary Requirement Item / Requirement Item Type / Project data**  
- It shall be imported into the live Project structure  
- It shall *not* be treated as a Baseline  
- It shall *not* retain any origin metadata  
- GoTo Origin shall be disabled for those imported records  

This ensures:

- No broken origin links  
- No misleading navigation  
- No cross‑repository confusion  
- No corrupted Baseline structures  

#### Why This Design Matters

Baselines are meant to be:

- **Immutable**  
- **Repository‑bound**  
- **Identity‑consistent**  
- **Traceable back to live records**  

Allowing Requirements Baseline imports would violate all four principles.

By keeping Baselines *non‑importable*, OpenRose ensures that:

- Every Baseline is always valid  
- Every origin reference always points to a real record  
- GoTo Origin always behaves predictably  
- Users never end up with “orphaned Baselines” that cannot navigate anywhere  

## Will GoTo Origin work when the original record is now orphand record?

Yes — GoTo Origin **shall work** when the original record has become an **Orphan**, but only in a *very limited and controlled way*, because an Orphan record is no longer part of any Project or ItemzType hierarchy. This creates a special case that OpenRose must handle carefully to avoid confusing the user.

#### If the Original Record Still Exists as an Orphan → GoTo Origin *Shall Work
Even though an Orphan record has no Project, no ItemzType, and no parent Itemz, it is still a **real record** inside the Repository.  
It still has:

- A valid internal ID  
- A valid place in the Repository’s storage  
- A valid identity that the Baseline can reference  

Because of this, GoTo Origin **shall successfully navigate** to the Orphan record.

However, when the user arrives there, OpenRose shall show the record in the **Orphan Items View**, not in any Project TreeView or DetailsView, because the record no longer belongs to any Project.

This behaviour is intentional — it preserves traceability even when the Project structure has changed dramatically.

#### If the Original Record Was Deleted → GoTo Origin *Shall Not Work
If the original record was deleted entirely, then:

- The Baseline’s origin reference still exists  
- But the target record does not  
- Navigation becomes impossible  

In this case, OpenRose shall show a **clear warning dialog**, explaining that the original record has been deleted and cannot be opened.

This is the same behaviour as other “origin missing” scenarios.

#### If the Original Record Became Orphaned *and Then Was Deleted* → GoTo Origin *Shall Not Work
If the record first became an Orphan and was later removed by the user, then:

- The Baseline still points to the original ID  
- But the record no longer exists in the Repository  
- GoTo Origin shall fail gracefully  

OpenRose shall again show a warning explaining that the original record is no longer available.


#### Why This Behaviour Makes Sense

Orphan records are still part of the Repository — they are simply detached from the hierarchy.  
Because GoTo Origin is based on **identity**, not **position**, it can still find them.

But once the record is deleted, there is nothing to navigate to, so OpenRose must stop and inform the user.

This ensures that GoTo Origin remains:

- **Accurate**  
- **Predictable**  
- **Traceable**  
- **Safe**  

…even in unusual structural scenarios.


## What is the real business usecase for this feature of GoTo Origin?

The real business value of **GoTo Origin** is actually much bigger than “navigation.”  
It solves a deep, recurring problem in requirements management: **how do you connect historical snapshots to the living, evolving truth of the project?**

Here are the **three core business use‑cases** where GoTo Origin becomes genuinely valuable.

#### 1. Understanding How a Requirement Has Evolved Over Time

Baselines freeze requirements at a moment in time.  
Projects evolve.  
Teams change things.

Without GoTo Origin, a user looking at a Baseline has no easy way to answer:

- *What does this requirement look like today?*  
- *Has it changed since we took the snapshot?*  
- *Is it still in the same place?*  
- *Is it still relevant?*

GoTo Origin shall allow users to jump directly from the Baseline snapshot to the **current, live version** of the requirement.  
This is essential for:

- Release planning  
- Audits  
- Compliance reviews  
- Change impact analysis  
- Stakeholder discussions  

It turns Baselines from static archives into **living comparison tools**.

#### 2. Reducing Time Wasted Searching for the Original Record

In large projects, manually finding the original Itemz or ItemzType can be painful:

- Structures get reorganised  
- Items get moved  
- Names get changed  
- Entire branches get relocated  

Without GoTo Origin, users waste time scrolling, expanding trees, and guessing where the original might be.

GoTo Origin shall eliminate this friction by:

- Automatically locating the original record  
- Opening it in its *current* position  
- Respecting all structural changes  

This saves time, reduces frustration, and improves productivity across the team.

#### 3. Supporting Governance, Audits, and Traceability Requirements

Many organisations — especially in regulated industries — need to demonstrate:

- What the requirement looked like at the time of approval  
- What it looks like now  
- How it changed  
- Whether the current version still aligns with the baseline intent  

GoTo Origin shall make this historical and current requirements traceability effortless.

Instead of manually cross‑referencing IDs or exporting spreadsheets, users can:

- Open the Baseline  
- Click GoTo Origin  
- Instantly see the live record  
- Compare the two views side‑by‑side  

This strengthens:

- Governance  
- Accountability  
- Compliance  
- Audit readiness  

…and reduces the risk of misinterpretation or missed changes.


#### 4. Understanding the Real Cost Impact When Scope Changes

Now that OpenRose shall support Estimation Units, Own Estimations, and full Estimation Roll‑Ups, the **GoTo Origin** feature becomes even more valuable for understanding the *financial and effort‑based consequences* of scope changes. When a user views a Baseline, they are looking at a historical snapshot — a moment in time when the project had a specific size, cost, and effort profile. But projects evolve. Requirements grow, shrink, split, merge, or move. Without GoTo Origin, users would have no easy way to understand how these structural changes have affected the **overall cost or effort** of the project.

GoTo Origin shall allow users to jump directly from a Baseline requirement to its **current live version**, where they can immediately see how the estimation values have changed. This makes it possible to answer critical business questions such as:

- *Has this requirement become more expensive since the Baseline?*  
- *Has the effort reduced because the scope was refined?*  
- *Did splitting this requirement into multiple children increase the total cost?*  
- *Is the current project still aligned with the original budget assumptions?*

By comparing the Baseline snapshot with the live estimation roll‑ups, teams shall gain a clear understanding of how scope changes translate into **budget impact**, **resource needs**, and **delivery timelines**.

This capability becomes especially important for organisations that operate under fixed budgets, strict governance, or formal change‑control processes. GoTo Origin shall make it effortless to trace how a requirement’s cost has evolved, helping teams justify budget adjustments, explain overruns, or demonstrate savings. In this way, GoTo Origin shall not only support structural traceability — it shall also become a key tool for **financial traceability**, ensuring that every scope change is understood not just in terms of content, but also in terms of cost.


## Under the hood, what feature of OpenRose shall GoTo Original rely upon?

GoTo Origin shall rely on **one specific internal capability of OpenRose** — the system’s **immutable identity model**, also known as the **Unique Identifier (ID) Preservation Mechanism**.  
This is the foundational feature that makes the entire GoTo Origin concept possible.

#### The Core Feature Behind GoTo Origin: Immutable Identity Tracking

Every Project, ItemzType, and Itemz in OpenRose is created with a **globally unique, permanent identifier**.  
This ID:

- Never changes  
- Never gets reused  
- Never depends on hierarchy or position  
- Survives moves, renames, reordering, and restructuring  

This means that even if a record is:

- Moved to a different ItemzType  
- Reparented under a different Itemz  
- Renamed  
- Reordered  
- Orphaned  

…it still remains the **same record** because its identity is fixed.

This identity system is the “under the hood” engine that GoTo Origin shall rely upon.

#### How GoTo Origin Uses This Identity System

When a Baseline is created, OpenRose shall store:

- A frozen copy of the record  
- **Plus the original record’s immutable ID**  

This ID becomes the Baseline’s “origin pointer.”

Later, when the user clicks GoTo Origin:

1. OpenRose reads the stored origin ID  
2. Searches the Repository for a record with that exact ID  
3. If found → navigates to it  
4. If not found → shows a clear warning  

This is why GoTo Origin works even when:

- The original record has moved  
- The hierarchy has changed  
- The record is now an Orphan  
- The record has been renamed  
- The record is in a different part of the Project  

Because the ID is the truth — not the position.

#### Why This Identity System Is So Important

Without immutable IDs:

- Baselines would lose their connection to live records  
- GoTo Origin would be impossible  
- Moving or renaming items would break traceability  
- Copies and imports would create ambiguity  
- Audits and compliance workflows would be unreliable  

With immutable IDs:

- Traceability becomes effortless  
- Baselines remain meaningful  
- Navigation is always accurate  
- Users can trust the system’s internal consistency  

This is why OpenRose’s identity model is the **single most important internal feature** that GoTo Origin shall depend on.



