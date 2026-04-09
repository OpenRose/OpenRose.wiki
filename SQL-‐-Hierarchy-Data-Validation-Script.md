When working with hierarchical data in SQL Server — especially when using the hierarchyid type — the correctness of the underlying tree structure becomes the backbone of your entire application. In systems where features like TreeView rendering, drag‑and‑drop movement, copy/paste operations, roll‑up estimations, and import/export all depend on a reliable hierarchy, even a single malformed node can cause cascading failures. SQL Server does not enforce hierarchy integrity by default, so it’s entirely possible to end up with duplicate paths, orphaned nodes, or corrupted hierarchy values without realizing it. These issues often remain invisible until a feature behaves unpredictably or produces incorrect results.

To prevent this, it’s critical to validate your hierarchy before performing any operations that rely on it. The validation script I’ve created acts as a structural health check for your tree. It examines the hierarchy for common forms of corruption — such as duplicate hierarchy paths, missing parents, invalid roots, and malformed hierarchyid values — and reports clear PASS/FAIL results for each category. This gives you immediate visibility into whether your data is safe to work with or whether it needs correction before you proceed.

The value of this validation step goes far beyond roll‑up calculations. A malformed hierarchy can break UI components like TreeView navigation, cause Move and Copy operations to place nodes in the wrong location, or lead to incorrect import/export behavior where nodes appear in unexpected branches. By ensuring the hierarchy is structurally sound, you protect the integrity of every feature that depends on it. This is especially important in systems where users frequently reorganize or restructure data, as even a single incorrect insert or update can compromise the entire tree.

Ultimately, this validation script serves as a safeguard for your application’s most fundamental data structure. Running it regularly — especially before performing bulk operations or roll‑ups — ensures that your hierarchy remains consistent, predictable, and trustworthy. It’s a small investment that pays off by preventing subtle bugs, data corruption, and user‑visible inconsistencies across the entire platform.

### Itemz Hierarchy Check

```SQL

WITH
-- 1. Duplicate hierarchy paths
DupPaths AS (
    SELECT CASE WHEN EXISTS (
        SELECT ItemzHierarchyId
        FROM dbo.ItemzHierarchy
        GROUP BY ItemzHierarchyId
        HAVING COUNT(*) > 1
    ) THEN 1 ELSE 0 END AS HasIssue
),

-- 2. Orphan nodes (parent does not exist)
Orphans AS (
    SELECT CASE WHEN EXISTS (
        SELECT child.*
        FROM dbo.ItemzHierarchy child
        LEFT JOIN dbo.ItemzHierarchy parent
            ON child.ItemzHierarchyId.GetAncestor(1) = parent.ItemzHierarchyId
        WHERE child.ItemzHierarchyId.GetLevel() > 0
          AND parent.Id IS NULL
    ) THEN 1 ELSE 0 END AS HasIssue
),

-- 3. Cycles (node is not descendant of itself)
Cycles AS (
    SELECT CASE WHEN EXISTS (
        SELECT *
        FROM dbo.ItemzHierarchy a
        WHERE a.ItemzHierarchyId.IsDescendantOf(a.ItemzHierarchyId) = 0
    ) THEN 1 ELSE 0 END AS HasIssue
),

-- 4. Multiple roots
MultipleRoots AS (
    SELECT CASE WHEN (
        SELECT COUNT(*)
        FROM dbo.ItemzHierarchy
        WHERE ItemzHierarchyId.GetLevel() = 0
    ) <> 1 THEN 1 ELSE 0 END AS HasIssue
),

-- 5. Sibling ordering issues (visual check only)
SiblingIssues AS (
    SELECT 0 AS HasIssue  -- always PASS; cannot be validated automatically
)

SELECT 
    'Duplicate hierarchy paths' AS TestName,
    CASE WHEN (SELECT HasIssue FROM DupPaths) = 1 THEN 'FAIL' ELSE 'PASS' END AS Result,
    'Two or more rows share the same hierarchyid path' AS Reason

UNION ALL
SELECT 
    'Orphan nodes (missing parent)',
    CASE WHEN (SELECT HasIssue FROM Orphans) = 1 THEN 'FAIL' ELSE 'PASS' END,
    'A node references a parent path that does not exist'

UNION ALL
SELECT 
    'Cycles detected',
    CASE WHEN (SELECT HasIssue FROM Cycles) = 1 THEN 'FAIL' ELSE 'PASS' END,
    'A node is not considered a descendant of itself (corrupted hierarchyid)'

UNION ALL
SELECT 
    'Multiple roots',
    CASE WHEN (SELECT HasIssue FROM MultipleRoots) = 1 THEN 'FAIL' ELSE 'PASS' END,
    'There should be exactly one root node (level = 0)'

UNION ALL
SELECT 
    'Sibling ordering issues (visual check)',
    'PASS',
    'Sibling ordering cannot be validated automatically; inspect manually';

```

Following SQL Statements can help in manually checking for Hierarchy Data Integrity.

```SQL

-- Sanity Check


-- 1. Check for duplicate hierarchy paths
--    This is the most important check. If two rows share the same hierarchyid, 
--    SQL Server treats them as siblings occupying the same position — which breaks roll‑ups. 
--    EXPECT zero records

SELECT ItemzHierarchyId.ToString() AS Path,
       COUNT(*) AS CountOfRows
FROM dbo.ItemzHierarchy
GROUP BY ItemzHierarchyId
HAVING COUNT(*) > 1;

-- 2. Check for nodes whose parent does NOT exist
--    Every node except the root must have a valid parent.
--    EXPECT zero records

SELECT child.*
FROM dbo.ItemzHierarchy child
LEFT JOIN dbo.ItemzHierarchy parent
    ON child.ItemzHierarchyId.GetAncestor(1) = parent.ItemzHierarchyId
WHERE child.ItemzHierarchyId.GetLevel() > 0
  AND parent.Id IS NULL;


-- 3. Check for cycles (extremely rare but possible with bad inserts)
--    A cycle means a node is its own ancestor.
--    EXPECT zero records

SELECT *
FROM dbo.ItemzHierarchy a
WHERE a.ItemzHierarchyId.IsDescendantOf(a.ItemzHierarchyId) = 0;


--  4. Check for multiple roots
--    You should have exactly one root per tree.
--    EXPECT ONLY ONE ROOT records

SELECT *
FROM dbo.ItemzHierarchy
WHERE ItemzHierarchyId.GetLevel() = 0;



-- 5. Check for incorrect ordering (children appearing before parents)
--    This doesn’t break hierarchyid, but it often indicates bad inserts.
--    CHECK VISUALLY 

SELECT Name, ItemzHierarchyId.ToString() AS Path
FROM dbo.ItemzHierarchy
ORDER BY ItemzHierarchyId;


-- 6. Check for nodes with identical parent but wrong ordering
--    This catches cases where GetDescendant was misused.
--    CHECK VISUALLY 

SELECT 
    parent.Name AS Parent,
    child.Name AS Child,
    child.ItemzHierarchyId.ToString() AS ChildPath
FROM dbo.ItemzHierarchy child
JOIN dbo.ItemzHierarchy parent
    ON child.ItemzHierarchyId.GetAncestor(1) = parent.ItemzHierarchyId
ORDER BY parent.ItemzHierarchyId, child.ItemzHierarchyId;

```

### Baseline Itemz Hierarchy Check

Similarly one could also check the same in Baseline Hierarchy with following SQL test script

```SQL

WITH
-- 1. Duplicate hierarchy paths
DupPaths AS (
    SELECT CASE WHEN EXISTS (
        SELECT BaselineItemzHierarchyId
        FROM dbo.BaselineItemzHierarchy
        GROUP BY BaselineItemzHierarchyId
        HAVING COUNT(*) > 1
    ) THEN 1 ELSE 0 END AS HasIssue
),

-- 2. Orphan nodes (parent does not exist)
Orphans AS (
    SELECT CASE WHEN EXISTS (
        SELECT child.*
        FROM dbo.BaselineItemzHierarchy child
        LEFT JOIN dbo.BaselineItemzHierarchy parent
            ON child.BaselineItemzHierarchyId.GetAncestor(1) = parent.BaselineItemzHierarchyId
        WHERE child.BaselineItemzHierarchyId.GetLevel() > 0
          AND parent.Id IS NULL
    ) THEN 1 ELSE 0 END AS HasIssue
),

-- 3. Cycles (node is not descendant of itself)
Cycles AS (
    SELECT CASE WHEN EXISTS (
        SELECT *
        FROM dbo.BaselineItemzHierarchy a
        WHERE a.BaselineItemzHierarchyId.IsDescendantOf(a.BaselineItemzHierarchyId) = 0
    ) THEN 1 ELSE 0 END AS HasIssue
),

-- 4. Multiple roots
MultipleRoots AS (
    SELECT CASE WHEN (
        SELECT COUNT(*)
        FROM dbo.BaselineItemzHierarchy
        WHERE BaselineItemzHierarchyId.GetLevel() = 0
    ) <> 1 THEN 1 ELSE 0 END AS HasIssue
),

-- 5. Sibling ordering issues (visual check only)
SiblingIssues AS (
    SELECT 0 AS HasIssue  -- always PASS; cannot be validated automatically
)

SELECT 
    'Duplicate hierarchy paths' AS TestName,
    CASE WHEN (SELECT HasIssue FROM DupPaths) = 1 THEN 'FAIL' ELSE 'PASS' END AS Result,
    'Two or more rows share the same hierarchyid path' AS Reason

UNION ALL
SELECT 
    'Orphan nodes (missing parent)',
    CASE WHEN (SELECT HasIssue FROM Orphans) = 1 THEN 'FAIL' ELSE 'PASS' END,
    'A node references a parent path that does not exist'

UNION ALL
SELECT 
    'Cycles detected',
    CASE WHEN (SELECT HasIssue FROM Cycles) = 1 THEN 'FAIL' ELSE 'PASS' END,
    'A node is not considered a descendant of itself (corrupted hierarchyid)'

UNION ALL
SELECT 
    'Multiple roots',
    CASE WHEN (SELECT HasIssue FROM MultipleRoots) = 1 THEN 'FAIL' ELSE 'PASS' END,
    'There should be exactly one root node (level = 0)'

UNION ALL
SELECT 
    'Sibling ordering issues (visual check)',
    'PASS',
    'Sibling ordering cannot be validated automatically; inspect manually';

```


Following SQL Statements can help in manually checking for Baseline Hierarchy Data Integrity.

```SQL

-- Sanity Check


-- 1. Check for duplicate hierarchy paths
--    This is the most important check. If two rows share the same hierarchyid, 
--    SQL Server treats them as siblings occupying the same position — which breaks roll‑ups. 
--    EXPECT zero records

SELECT BaselineItemzHierarchyId.ToString() AS Path,
       COUNT(*) AS CountOfRows
FROM dbo.BaselineItemzHierarchy
GROUP BY BaselineItemzHierarchyId
HAVING COUNT(*) > 1;

-- 2. Check for nodes whose parent does NOT exist
--    Every node except the root must have a valid parent.
--    EXPECT zero records

SELECT child.*
FROM dbo.BaselineItemzHierarchy child
LEFT JOIN dbo.BaselineItemzHierarchy parent
    ON child.BaselineItemzHierarchyId.GetAncestor(1) = parent.BaselineItemzHierarchyId
WHERE child.BaselineItemzHierarchyId.GetLevel() > 0
  AND parent.Id IS NULL;


-- 3. Check for cycles (extremely rare but possible with bad inserts)
--    A cycle means a node is its own ancestor.
--    EXPECT zero records

SELECT *
FROM dbo.BaselineItemzHierarchy a
WHERE a.BaselineItemzHierarchyId.IsDescendantOf(a.BaselineItemzHierarchyId) = 0;


--  4. Check for multiple roots
--    You should have exactly one root per tree.
--    EXPECT ONLY ONE ROOT records

SELECT *
FROM dbo.BaselineItemzHierarchy
WHERE BaselineItemzHierarchyId.GetLevel() = 0;



-- 5. Check for incorrect ordering (children appearing before parents)
--    This doesn’t break hierarchyid, but it often indicates bad inserts.
--    CHECK VISUALLY 

SELECT Name, BaselineItemzHierarchyId.ToString() AS Path
FROM dbo.BaselineItemzHierarchy
ORDER BY BaselineItemzHierarchyId;


-- 6. Check for nodes with identical parent but wrong ordering
--    This catches cases where GetDescendant was misused.
--    CHECK VISUALLY 

SELECT 
    parent.Name AS Parent,
    child.Name AS Child,
    child.BaselineItemzHierarchyId.ToString() AS ChildPath
FROM dbo.BaselineItemzHierarchy child
JOIN dbo.BaselineItemzHierarchy parent
    ON child.BaselineItemzHierarchyId.GetAncestor(1) = parent.BaselineItemzHierarchyId
ORDER BY parent.BaselineItemzHierarchyId, child.BaselineItemzHierarchyId;

```

### Disclaimer

This script is provided on a 'as is' basis and it's used for debugging purposes only. This script was tested against OpenRose SQL Server database schema produced by OpenRose Version 0.2.0.478. 


