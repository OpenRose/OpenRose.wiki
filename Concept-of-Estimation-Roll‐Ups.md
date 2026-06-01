## **1. Why Estimation Roll‑Ups Matter**

In any organisation, understanding the *size* of work is just as important as understanding the *structure* of work. Teams often break down their projects into smaller requirements, but without a clear way to add up all those pieces, it becomes difficult to answer simple questions like:

- “How big is this project overall?”  
- “Which areas require the most effort?”  
- “If we add or remove requirements, how does that affect the total?”  

OpenRose shall introduce **Estimation Roll‑Ups** to solve exactly this problem. Instead of relying on spreadsheets or manual calculations, OpenRose will allow users to enter estimation values at any level of their requirements hierarchy. The system shall then automatically add these values together and present a clear, accurate total at every level — from the smallest requirement all the way up to the entire Project. This will give teams a real‑time understanding of effort, cost, or complexity, helping them make better decisions and communicate more confidently with stakeholders.


## **2. What Estimation Roll‑Ups Will Capture**

OpenRose shall support three simple pieces of estimation information for every requirement:

1. **Estimation Unit** — a short label such as “Hours”, “Days”, “GBP”, “Story Points”, or any custom text.  
2. **Own Estimation** — the value the user enters directly in a given record type.  
3. **Rolled‑Up Estimation** — the total value of that given record *plus* all of its children.

These three fields will allow OpenRose to represent both the *local* effort of a requirement and the *total* effort of everything beneath it. Users will not need to calculate anything manually; OpenRose shall take care of all the mathematics behind the scenes.

To keep things simple and consistent, each Project shall define a single Estimation Unit that applies to all requirements within that Project. This ensures that totals make sense and that users do not accidentally mix different types of units. Baselines, however, shall keep their own Estimation Unit so that historical snapshots remain accurate and unchanged even if the Project evolves.



## **3. How Roll‑Ups Will Work in Practice**

When a user enters an estimation value on a requirement, OpenRose shall automatically add that value to the totals of all parent items above it. This means that if a requirement has children, its Rolled‑Up Estimation will include:

- Its own estimation  
- The rolled‑up values of all its children  

This behaviour will continue all the way up the hierarchy until it reaches the Project level. As a result, users will always see accurate totals at every level, without needing to think about how the numbers were calculated.

OpenRose shall also keep these totals up to date whenever the structure changes. If a requirement is moved, deleted, copied, or updated, the system shall automatically adjust the totals for all affected items. This ensures that the Project always reflects the true size of the work, even as the structure evolves.


### **Will OpenRose automaticallly update value of my estimation data when I change Estimation Unit for a given Project?**

OpenRose shall **never** change or reinterpret your estimation values automatically when you update the Estimation Unit for a Project. Changing the Estimation Unit is treated as a *labelling decision*, not a mathematical one. This means that if your Project originally used “Hours” and you later decide that “Days” is a better fit, OpenRose will simply update the unit label everywhere in the Project so that the terminology remains consistent. It will **not** convert the numbers, scale them, divide them, or apply any formula. A requirement estimated as “8 Hours” will simply become “8 Days” if you change the unit — the numeric value shall remain exactly as you originally entered it.

This design choice is intentional. Estimation Units can represent many different concepts — time, cost, complexity, size, or even custom business‑specific measures. Because OpenRose cannot safely assume what your unit represents, it shall avoid making any automatic transformations that could distort your data. Instead, OpenRose shall give users full control over how they interpret their estimation values. If a team wishes to convert values (for example, turning hours into days), they may do so manually or through their own internal processes, but OpenRose shall not enforce or guess any conversion rules.

By keeping the numeric values untouched, OpenRose ensures that your historical data remains reliable and that your estimation values always reflect your original intent. This approach also avoids accidental misinterpretation, especially in organisations where different teams use different estimation philosophies. In short, OpenRose shall update the **unit label**, but it shall not modify the **estimation numbers** themselves — preserving clarity, consistency, and user control at all times.

### **When I update estimation for a given record then will that be visibale in Change Log?**

Yes — OpenRose shall record estimation changes in the Change Log, but only in a way that keeps the history meaningful, readable, and genuinely useful to users. When a user updates the **Own Estimation** value for a requirement, OpenRose shall treat this as an intentional and significant change, similar to updating a requirement’s name, description, or status. Because estimation values often influence planning, budgeting, and decision‑making, OpenRose shall ensure that these updates appear clearly in the Change Log so that teams can understand *when* an estimation changed and *what the previous value was*. This will help organisations maintain transparency and traceability around effort‑related decisions.

However, OpenRose shall not overwhelm the Change Log with automatic system‑generated updates. For example, when the system recalculates **Rolled‑Up Estimation** values — which may happen frequently as requirements move, change, or get reorganised — these automatic updates shall *not* be recorded in the Change Log. This is intentional. Rolled‑Up Estimation is a computed value, not a user‑entered one, and logging every recalculation would create noise rather than insight. Instead, OpenRose shall focus on logging only the changes that users explicitly make, ensuring that the Change Log remains clean, relevant, and easy to interpret.

This balanced approach shall give teams the clarity they need without cluttering their history with system‑driven updates. Users will be able to rely on the Change Log to answer questions such as “When did we increase the estimate for this requirement?” or “Who adjusted the effort for this feature?”, while still trusting that OpenRose is quietly maintaining accurate roll‑ups behind the scenes.

## **4. How Estimation Roll‑Ups Will Support Baselines**

Baselines represent snapshots of a Project at a specific moment in time. They are often used for comparison, auditing, or tracking changes over time. OpenRose shall extend Estimation Roll‑Ups into Baselines so that users can see not only the structure of their past work but also the effort associated with it.

A key feature of Baselines is the ability to **Include** or **Exclude** individual items. When an item is excluded, OpenRose shall treat its Rolled‑Up Estimation as **zero**, even though its original Own Estimation is preserved. This allows users to experiment with different scenarios, such as:

- “What if we remove this feature from the release?”  
- “How much effort is saved if we exclude this group of requirements?”  

OpenRose shall update the Baseline’s totals accordingly, giving users a clear picture of how inclusion and exclusion decisions affect the overall effort.


### **Will users be able to perform 'What If' cost analysis by including and expcluding requirements from Baseline?**

Yes — OpenRose shall support a very natural and intuitive form of **“What‑If” cost analysis** through the Baseline’s ability to *Include* and *Exclude* requirements. This capability will allow teams to explore different scenarios without changing their live project data. By simply toggling whether a Baseline requirement is included, users shall immediately see how the total effort or cost changes at every level of the Baseline hierarchy. This makes it possible to experiment with different release scopes, compare alternative delivery plans, or understand the impact of removing or adding features — all without committing to any permanent changes.

When a requirement is marked as **Excluded**, OpenRose shall treat its rolled‑up estimation as **zero**, even though its original estimation values remain safely stored. This means users can temporarily remove entire branches of work from the Baseline and instantly see how much effort is saved. Conversely, when a requirement is **Included**, OpenRose shall recalculate its rolled‑up estimation and add it back into the totals of all its parent items. This behaviour shall give users a clear and accurate picture of how each decision affects the overall cost or effort of the Baseline.

This approach shall empower organisations to make informed decisions about scope, budgeting, and prioritisation. Teams will be able to answer questions such as “What if we delay this feature?”, “What if we include this additional capability?”, or “How much effort can we save by excluding this group of requirements?” — all within a safe, isolated Baseline environment. In essence, OpenRose shall turn Baselines into a powerful analytical tool, enabling thoughtful planning and scenario exploration without risking the integrity of the live project.

## **5. Keeping Estimations Accurate Over Time**

In a busy environment where multiple people may be working on the same Project, estimation values may occasionally fall out of sync. To address this, OpenRose shall provide a simple button at the Project and Baseline levels:

**“Recalculate Roll‑Up Estimations”**

When clicked, OpenRose will refresh all estimation totals for that Project or Baseline, ensuring that everything is accurate and up to date. This recalculation shall be designed to be fast, safe, and non‑disruptive. If it takes too long or encounters an issue, OpenRose shall simply log the problem and inform the user gently, without interrupting their work.

This feature will give teams confidence that their estimation data remains reliable, even in complex or fast‑moving environments.

### **Will user be allowed to re-calculate entire Baseline's Estimation Roll-up on a click of a button?**

Yes — OpenRose shall allow users to **recalculate an entire Baseline’s Estimation Roll‑Up with a single click**, and this capability will be an important part of how Baselines support planning, comparison, and “What‑If” analysis. A Baseline often contains hundreds of requirements, each with its own estimation values and inclusion/exclusion settings. Over time, as users experiment with different scenarios or adjust which items are included, the Baseline’s totals may need to be refreshed to reflect the latest decisions. The “Recalculate Baseline Roll‑Ups” button shall give users a simple, reliable way to bring the entire Baseline back into a fully consistent state without needing to update each requirement manually.

When a user triggers this recalculation, OpenRose shall walk through the Baseline hierarchy from the bottom up, applying the Baseline’s inclusion rules. Only **Included** items shall contribute to the rolled‑up totals, while **Excluded** items shall always contribute zero — even if they originally had estimation values. This ensures that the Baseline’s totals accurately reflect the scenario the user is analysing. The recalculation shall also update all parent levels, including Baseline ItemzTypes and the Baseline root itself, giving users a clear and trustworthy picture of the total effort represented by the Baseline in its current state.

Most importantly, this recalculation shall be designed to be **fast, safe, and non‑disruptive**. If the Baseline is very large or deeply nested, OpenRose shall still complete the recalculation efficiently, and if anything unexpected occurs — such as a timeout or data conflict — the system shall handle it gently. It will log the issue, release any locks, and inform the user without interrupting their work or compromising their data. This ensures that users can confidently explore different Baseline scenarios, knowing they can always refresh the totals with a single click and trust the results they see.

### **Will Baseline created based on ItemzType also who Estimation Roll-Ups?**

Yes — when a Baseline is created from an **ItemzType**, OpenRose shall fully support Estimation Roll‑Ups for that Baseline in exactly the same way it does for Baselines created from Projects. Even though the Baseline originates at the ItemzType level rather than the entire Project, OpenRose shall still copy the Estimation Unit, Own Estimation, and Rolled‑Up Estimation values for every requirement that belongs to that ItemzType’s hierarchy. This ensures that the Baseline remains a faithful snapshot of both the structure *and* the effort associated with that part of the project at the moment it was created. Users shall therefore be able to see accurate rolled‑up totals for the ItemzType and all of its children, giving them a clear understanding of the effort contained within that specific branch of the requirements tree.

Once the Baseline is created, OpenRose shall treat it just like any other Baseline. This means users will be able to perform **Include/Exclude** operations, run **What‑If analysis**, and even **recalculate the entire Baseline’s roll‑ups** with a single click. All estimation behaviour — including the rule that Excluded items always contribute zero to the totals — shall work consistently, regardless of whether the Baseline was created from a whole Project or from a single ItemzType. This gives teams the flexibility to create Baselines for smaller slices of their project while still benefiting from the full power of estimation roll‑ups.

This approach ensures that OpenRose supports a wide range of real‑world scenarios. Some organisations may want to baseline an entire project, while others may want to baseline only a specific feature area, module, or workstream represented by an ItemzType. By supporting estimation roll‑ups at both levels, OpenRose shall empower teams to analyse effort, compare historical snapshots, and make informed decisions — all without requiring them to baseline more of the project than they actually need.

## **6. How Estimations Will Work with Import and Export**

OpenRose shall fully support estimation data when users import or export their requirements.

### **Exporting**
When exporting, OpenRose shall include:

- Estimation Unit  
- Own Estimation  
- Rolled‑Up Estimation  

Users will also be able to choose whether to include estimation values in Mermaid diagrams, allowing them to create visual representations of effort alongside structure.

### **Importing**
When importing, OpenRose shall:

- Accept estimation values from the file  
- Avoid recalculating roll‑ups for each individual record (to keep imports fast)  
- Automatically recalculate the entire Project after the import finishes  

This ensures that imported data becomes fully integrated and consistent with the rest of the Project.

### **Will my existing OpenRose exports still work for importing, even though they do not contain any estimation data?**

Yes — OpenRose shall continue to fully support all existing export files, even those created before estimation roll‑ups were introduced. One of the core design principles behind this feature is *backward compatibility*. Many organisations already rely on exported JSON files for backups, audits, sharing data between teams, or moving requirements between projects. OpenRose shall therefore ensure that older export files, which naturally do not contain any estimation fields, will still import exactly as they do today without requiring any changes from the user. The system shall treat missing estimation fields as perfectly valid and simply assume that those values were never captured in the older version of the product.

When such older files are imported, OpenRose shall automatically assign sensible defaults to the new estimation fields. For example, the Estimation Unit shall have default value, and both Own Estimation and Rolled‑Up Estimation shall default to zero. This approach ensures that the imported data remains faithful to the original export while still fitting into the new estimation framework. After the import completes, users shall be free to add estimation values manually or trigger a full project‑wide recalculation if they wish to bring the imported data in line with the new estimation features.

Most importantly, OpenRose shall never reject or fail an import simply because estimation data is missing. The system shall treat estimation values as optional enhancements rather than mandatory requirements. This means organisations can continue using their existing export archives, historical backups, and integration workflows without interruption. Over time, as teams adopt the new estimation capabilities, their future exports will naturally include estimation data — but older files will remain fully usable and compatible with the evolving OpenRose platform.

### **Isn't it an overkill to calculate Estimation Roll-Up values for every record that we import as part of large dataset import operation?**

Not at all — and this is exactly why OpenRose shall **not** calculate Estimation Roll‑Up values for every single record during a large import. Doing so would be extremely inefficient, especially when users import thousands of requirements at once. Instead, OpenRose shall take a far more intelligent and user‑friendly approach: it will simply **store the imported estimation values as they are**, without performing any roll‑up calculations during the import itself. This keeps the import fast, predictable, and safe, even for very large datasets.

The philosophy behind this design is simple: during an import, the user’s primary goal is to get their data into OpenRose successfully. They are not asking the system to perform complex calculations on every record — they just want the import to complete without delays or failures. By postponing roll‑up calculations until after the import finishes, OpenRose shall ensure that the import process remains smooth and efficient. Once the import is complete, OpenRose shall then perform **one single recalculation** at the Project level, updating all roll‑up values in a clean, consistent pass. This avoids the “death by a thousand cuts” problem of recalculating after every individual record.

This approach also protects users from unnecessary errors or timeouts. Large imports can involve deep hierarchies, complex structures, and thousands of estimation values. If OpenRose attempted to recalculate roll‑ups for each record as it was imported, the process could become slow, unstable, or even fail entirely. By treating roll‑up recalculation as a **post‑import enhancement** rather than a step within the import itself, OpenRose shall deliver both performance and reliability. Users get fast imports, accurate roll‑ups, and a system that remains responsive — even when handling very large datasets.


## **7. Will OpenRose support exporing estimation units and estimation roll-up values in Mermaid Flowchat diagrams?**

Yes — OpenRose shall support exporting estimation units and estimation roll‑up values in Mermaid flowchart diagrams, but only when the user explicitly chooses to include them. The goal of this feature is to give teams a clear, visual way to understand not just the structure of their requirements, but also the *effort* or *cost* associated with each part of the hierarchy. Many organisations use Mermaid diagrams for presentations, documentation, and stakeholder communication, so OpenRose will make it easy to enrich these diagrams with meaningful estimation information whenever it is helpful.

When users enable this option, OpenRose shall add a second line of information inside each node of the Mermaid diagram, showing the Estimation Unit and the Rolled‑Up Estimation value. This means a requirement might appear as “User Login Feature” on the first line, and “Hours 42” on the second line, giving viewers an immediate sense of the effort involved. If a requirement does not have an estimation unit, OpenRose shall display “N/A” to keep the diagram clear and consistent. This enhancement will apply to all levels of the hierarchy — Projects, Requirement Item Types, Requirement Items, Baselines, Baseline Item Types and Baseline Items — so that the entire diagram reflects the true estimation picture.

Importantly, OpenRose shall keep this feature optional. Many users prefer clean diagrams that focus purely on structure, while others want diagrams that combine structure with effort. By allowing users to toggle estimation display on or off, OpenRose ensures that Mermaid diagrams remain flexible and suitable for a wide range of audiences — from technical teams to business stakeholders. This approach gives organisations the freedom to choose the level of detail that best supports their communication and planning needs.


## **8. How Estimations Will Appear in TreeViews**

In Read‑Only views, OpenRose shall display estimation information directly next to each requirement. This will allow users to quickly scan the hierarchy and understand the effort associated with each part of the Project.

To avoid unnecessary recalculations, Live editing views shall remain simple, showing only structural information. Users can switch to Read‑Only mode at any time to see the full estimation picture.

### **Will I be able to see Estimation Roll-Ups in my Offline JSON Data files?**

Yes — OpenRose shall allow users to see estimation roll‑up information inside their **Offline JSON Data files**, but only in a way that keeps those files simple, readable, and fully backward compatible. When users export data from OpenRose in the future, the exported JSON shall include the three estimation fields — Estimation Unit, Own Estimation, and Rolled‑Up Estimation — exactly as they exist in the system at the time of export. This means that when users open these files offline, whether in a text editor or a JSON viewer, they shall be able to see the same estimation values that appear inside OpenRose. These values will be presented as plain data, without any additional processing or recalculation, ensuring that the offline file remains a faithful snapshot of the system at the moment it was exported.

However, OpenRose shall treat Offline JSON Data files as **read‑only datasets**, meaning the application will not attempt to compute or update roll‑up values when users load these files back into the viewer. Instead, OpenRose shall simply display whatever estimation values are present in the file. If the file contains Estimation Units or non‑zero Rolled‑Up Estimations, the TreeView shall show those values directly. If the file does not contain any estimation information — for example, because it was exported before estimation roll‑ups were introduced — OpenRose shall gracefully fall back to showing the traditional “Number of Children” and “Level” information. This ensures that older files remain fully usable and that users are never confused by missing or incomplete estimation data.

This approach gives users the best of both worlds: they shall be able to view estimation information offline whenever it is available, but they shall never be forced to update or modify older files. OpenRose shall respect the integrity of the exported data exactly as it was created, while still providing a richer viewing experience for newer exports that include estimation values.


## **9. What about Orphan Requirement Item? Will it support estimations capabilities?**

OpenRose shall **not** provide estimation capabilities for Orphan Requirement Items, and this is an intentional design choice. An orphan item is a requirement that no longer belongs to any Project, ItemzType, or parent Itemz. Because estimation roll‑ups depend entirely on the hierarchy — where each requirement contributes its effort upward to its parent — an orphan item sits outside of that structure. Without a parent, a project, or a defined place in the hierarchy, there is no meaningful way for OpenRose to calculate or display rolled‑up values. For this reason, orphan items shall not store an Estimation Unit, shall not retain an Own Estimation value, and shall always show a Rolled‑Up Estimation of zero.

This behaviour also protects users from misinterpreting orphaned data. If OpenRose allowed estimation values to remain attached to orphan items, users might mistakenly believe that these values contribute to the overall project effort when they do not. By clearing estimation fields when an item becomes orphaned, OpenRose shall make it clear that the requirement is no longer part of the active project structure and therefore cannot influence any roll‑up totals. This keeps the system honest, predictable, and easy to understand, especially for teams who rely on estimation data for planning and decision‑making.

Once an orphan item is reattached to the hierarchy — for example, by assigning it to an ItemzType or linking it under another Itemz — OpenRose shall allow users to enter estimation values again. At that point, the requirement becomes a normal part of the project structure, and estimation roll‑ups shall function exactly as expected. This ensures that estimation capabilities remain tightly aligned with the hierarchy, preserving both the integrity of the data and the clarity of the user experience.

## **10. Background Processing and Future Enhancements**

In the future, OpenRose shall support background processing that periodically recalculates estimation values across the entire repository. This will help keep large datasets consistent without requiring user intervention. The system shall be designed to avoid placing heavy load on the database and to run only when conditions are suitable.

OpenRose team will first observe individual project estimation roll-up calculation triggers behavior and need for entire repository roll-up calculation in the future. If the triggers that calculate Individual Project's and/or Baseline's estimation roll-up calculation works well along with triggers that re-calculate all parent records chain updating works well then perhaps the entire repository re-calculating estimation roll-ups woud not be required. 



## **11. A Gentle Approach to Errors**

Estimation Roll‑Ups shall be treated as a helpful, non‑critical feature. If something goes wrong during recalculation, OpenRose shall:

- Log the issue  
- Release any locks  
- Inform the user gently  
- Continue operating normally  

This ensures that users never lose access to their data and that the system remains stable and reliable in the event when recalculating estimation roll-ups is taking londer then usual.

## **12. The Business Value of Estimation Roll‑Ups**

Estimation Roll‑Ups shall give organisations a clear, accurate, and always‑up‑to‑date understanding of the effort behind their requirements. By automating the calculation of totals and keeping them consistent across the entire hierarchy, OpenRose will help teams:

- Plan more effectively  
- Communicate more clearly  
- Track changes over time  
- Make informed decisions  
- Avoid manual errors  
- Understand the true size of their work  

In essence, Estimation Roll‑Ups shall transform raw requirements into meaningful insights, empowering teams to manage their projects with confidence and clarity.

## **Conclusion**

Estimation Roll‑Ups shall become a natural extension of how organisations understand and manage their work within OpenRose. By allowing users to enter simple estimation values at any level and automatically aggregating them across the hierarchy, OpenRose shall transform raw requirements into meaningful insights. This capability will help teams see the true size of their projects, understand where effort is concentrated, and make informed decisions with confidence. Whether a team is planning a new release, evaluating scope changes, or communicating with stakeholders, estimation roll‑ups shall provide a clear and reliable foundation for discussion.

Beyond the live project environment, OpenRose shall extend these capabilities into Baselines, enabling powerful “What‑If” analysis without affecting the original project data. Users shall be able to include or exclude requirements, recalculate totals with a single click, and explore alternative scenarios with ease. This flexibility shall empower organisations to compare historical snapshots, assess the impact of proposed changes, and plan future work more effectively. By keeping estimation behaviour consistent across Projects and Baselines, OpenRose shall ensure that users always have a trustworthy view of effort, regardless of where they are working.

Most importantly, Estimation Roll‑Ups shall be introduced in a way that respects the simplicity and clarity that users expect from OpenRose. Existing exports shall continue to work, imports shall remain fast, and the system shall handle recalculations safely and efficiently. Users shall never be overwhelmed with unnecessary details or technical complexity; instead, they shall experience a feature that quietly enhances their understanding of effort while fitting seamlessly into their existing workflows. In this way, Estimation Roll‑Ups shall strengthen OpenRose’s role as a practical, intuitive, and dependable tool for managing requirements across the entire lifecycle.

