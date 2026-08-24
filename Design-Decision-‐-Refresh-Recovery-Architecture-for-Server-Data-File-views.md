
OpenRose Requirements Management Tool implements a refresh‑recovery mechanism to ensure that users can safely reload the browser while working with large JSON‑based requirement datasets. In a Blazor Server application, a browser refresh resets the SignalR circuit and destroys all in‑memory state. Without a recovery mechanism, users would lose their selected node, expanded tree state, scroll position, and even the currently loaded JSON file. This was a major usability pain point, especially for users working with deep requirement hierarchies. The refresh‑recovery system solves this by storing essential UI state in `ProtectedSessionStorage` and restoring it when the user reloads the page.

However, Blazor Server introduces a unique challenge: **internal navigation does not unload the page**, while browser refresh *does*. This means Blazor cannot natively distinguish between “user refreshed the page” and “user navigated away.” The distinction is crucial. On refresh, OpenRose must *preserve* the session storage values so the JSON file and tree state can be restored. On navigation, OpenRose must *clear* the session storage so stale data does not leak into unrelated pages or modes. This is why the refresh‑recovery system requires a hybrid approach combining JavaScript and Blazor.

To detect browser‑level events such as refresh, tab close, or external navigation, OpenRose uses a small JavaScript module (`navigationEvents.js`). This script listens to the `beforeunload` event, which fires only when the browser unloads the document. Using the modern Navigation API (`performance.getEntriesByType("navigation")`), the script determines whether the user performed a reload, a back/forward navigation, or an external navigation. It then calls back into Blazor using a `[JSInvokable]` method (`OnBrowserNavigation`). This allows OpenRose to reliably detect refresh vs non‑refresh events.

Blazor internal navigation—triggered by `NavigationManager.NavigateTo()` or MudBlazor navigation components—never fires `beforeunload`. This is by design: Blazor swaps components without unloading the page. To detect these internal navigations, OpenRose subscribes to `NavigationManager.LocationChanged`. When this event fires, the system knows the user navigated away from the JSON viewer, and therefore marks the refresh‑recovery state for clearing.

Both the JavaScript callback and the Blazor navigation callback call `RefreshRecovery.MarkForClear()`. This sets a flag (`ShouldClear`) inside the `RefreshRecoveryService`. Importantly, the system does *not* clear session storage immediately. Clearing session storage during component disposal or navigation events causes Blazor Server to reset the SignalR circuit, which forces a full browser reload and breaks the debugging session. Instead, OpenRose defers clearing until the next safe render cycle.

The safe place to clear session storage is `MainLayout.OnAfterRenderAsync(firstRender)`. This method runs after the UI has stabilized and after navigation has completed. If `ShouldClear` is true, `MainLayout` calls `RefreshRecovery.ClearAllAsync()`, which safely deletes all session storage keys. Because this happens after the render cycle, it avoids the SignalR circuit reset problem. This deferred‑clear pattern is essential for Blazor Server stability.

If `ShouldClear` is false, the system interprets the page load as a browser refresh. In this case, `MainLayout` attempts to restore the previously loaded JSON file using `LoadJsonFileNameAsync()`. If a file name exists and the application is in Server JSON mode, OpenRose reloads the file, restores metadata, and navigates the user to `/jsonviewer`. This ensures a seamless refresh experience where the user returns to the exact requirement node they were viewing.

The tree component (`ProjectTreeViewForJson`) also participates in refresh‑recovery. On first render, it restores the selected node and expanded tree state using values from `RefreshRecoveryService`. This ensures that the user’s scroll position, expanded branches, and selected requirement are preserved across refreshes. The component also registers the JavaScript navigation handler so it can detect browser‑level unload events.

This hybrid architecture—JavaScript for browser unload detection, Blazor for internal navigation detection, and MainLayout for safe deferred clearing—creates a robust refresh‑recovery system. It solves a real pain point in Blazor Server applications and provides a clean, maintainable pattern for future contributors. Students studying this code will learn how to combine browser APIs with Blazor lifecycle events to build reliable state‑management systems in a real‑world application.

```mermaid


flowchart TD

    A[Browser Refresh / Reload] --> B(JS beforeunload fires)
    B --> C{Navigation API<br/>reload?}
    C -->|Yes| D[JS calls OnBrowserNavigation<'reload'>]
    D --> E[RefreshRecovery.ShouldClear = false]

    C -->|No| F[JS calls OnBrowserNavigation<'navigate'>]
    F --> G[RefreshRecovery.MarkForClear<>]

    A2[Blazor Internal Navigation] --> H[NavigationManager.LocationChanged]
    H --> G[RefreshRecovery.MarkForClear<>]

    subgraph MainLayout
        I[OnAfterRenderAsync<firstRender>]
        I --> J{ShouldClear?}
        J -->|Yes| K[ClearAllAsync<><br/>Delete session storage]
        J -->|No| L[Attempt Restore<br/>LoadJsonFileNameAsync<>]
        L --> M{File exists?<br/>Server JSON mode?}
        M -->|Yes| N[Restore JSON file<br/>Navigate to /jsonviewer]
        M -->|No| O[Do nothing]
    end

    subgraph TreeView
        P[OnAfterRenderAsync<firstRender>]
        P --> Q[Restore selected node<br/>Restore expanded nodes]
    end

    E --> I
    G --> I



```