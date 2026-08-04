## Introduction / Summary

OpenRose now supports one-finger left/right swipe navigation for read-only detail panes (Project, Requirement Item Type, Requirement Item, Baselines and their JSON variants). This feature provides a natural, “book-like” experience on touch devices (phones, tablets, touch-enabled laptops) while preserving native gestures such as pinch-to-zoom and vertical scrolling.

Keywords: swipe gesture, touch devices, Blazor Server, MudBlazor, touch navigation, swipe left, swipe right, pinch-to-zoom, mobile UX

## Why we added swipe gestures
- Mobile-first UX: many users browse requirements on touch devices — gestures make navigation faster and more intuitive.
- “Book-like” interaction: treating records as pages where swiping turns to the next or previous item matches mental models for reading and reviewing.
- Non-disruptive: gestures are implemented only for read-only details (TreeView detail panes), so editing workflows or desktop mouse behavior are unchanged.

## User-facing behavior (what users will see)
- When viewing a read-only detail pane (opened from a TreeView node), a single-finger swipe left advances to the next record; a single-finger swipe right goes back to the previous record.
- Pinch-to-zoom (two-finger) still works.
- Vertical scrolling remains the same; the swipe detection algorithm is tolerant to avoid accidental triggers.
- Desktop mouse users still click visible Next / Previous controls; mouse behavior and clicks are unaffected.

## A short, human story: what the user sees
- You open the TreeView and tap a node (for example a requirement).
- The read-only detail pane for that item opens.
- If you swipe left with one finger over the pane, the pane animates to the next item (like turning a page).
- If you swipe right, you go back to the previous item.
- If you pinch with two fingers, the page zooms normally (pinch-to-zoom is unaffected).
- If you use a mouse, all buttons and clicks still work exactly the same — no change.

## What happens behind the scenes (visualized)
Think of the read-only pane as a little stage. The stage has an invisible listener that watches for touch activity. Here’s the story of a single swipe:

1. The audience member (your finger) touches down on the stage (touchstart).
2. The stage quietly remembers where that touch began (x/y coordinates and time).
3. As the finger moves, the stage watches movement, but does not immediately interrupt the browser. It waits to see if this is a real horizontal swipe rather than a small drift.
4. If the finger moves horizontally enough (beyond a modest “early” threshold) and is mostly horizontal rather than vertical, the stage steps in and tells the browser “don’t handle this gesture as a back/forward history swipe”. It does this only for this particular finger and only while the gesture is active.
5. When the finger lifts (touchend), the stage checks the full movement and how long it took. If the movement is large and fast enough (a real swipe), the stage notifies the C# Blazor component that a left or right swipe happened.
6. The Blazor component handles that call and navigates to the next or previous item (the same code the existing Next/Previous buttons use).
7. If at any time multiple fingers appear (two-finger pinch), the stage ignores the gesture so pinch-to-zoom and other multi-finger behaviors remain untouched.

## Why this approach?
- We avoided intercepting mouse/pointer events because doing so can break normal desktop clicks. It’s critical that desktop users never lose click behavior.
- We avoid permanently blocking browser default behaviors (zoom/scroll). Instead, we prevent the default only while a specific single-finger horizontal gesture is happening and only when we are confident the user intends a horizontal swipe.
- Dynamic prevention lets us stop browser back/forward only when relevant, and only for the active gesture. That keeps the rest of the browsing experience natural.

## Supported record types
- Project (and ProjectReadOnlyComponentForJson)
- Requirement Item Type (ItemzType and ItemzTypeReadOnlyComponentForJson)
- Requirement Item (Itemz and ItemzReadOnlyComponentForJson)
- Baseline (and BaselineReadOnlyComponentForJson.razor)
- BaselineItemzType (BaselineItemzTypeReadOnlyComponentForJson.razor)
- BaselineItemz (BaselineItemzReadOnlyComponentForJson.razor)

## High-level technical design
- Touch-only implementation:
  - The core logic lives in a single JS file: wwwroot/js/swipe.js.
  - We specifically avoid intercepting mouse actions to prevent breaking mouse click/hover UI. Mouse controls are left to the DOM and framework.
- Gesture registration:
  - Each read-only Razor component wraps its content in a container div and registers that ElementReference with swipe.js using JS interop:
    - openRoseRegisterSwipeElement(elementRef, dotNetObjectReference)
    - openRoseUnregisterSwipeElement(elementRef)
  - Components pass a DotNetObjectReference so JS can call a C# JSInvokable method when a swipe is detected.
- C# side:
  - Each read-only component exposes an OnSwipe JSInvokable method (signature: Task OnSwipe(string direction)).
  - The method maps the direction ('left' / 'right') to EventCallback invocations:
    - 'left' => OnNavigateNext (advance forward)
    - 'right' => OnNavigatePrevious (go back)
  - Disposal:
    - Components implement IAsyncDisposable and call openRoseUnregisterSwipeElement on disposal and dispose the DotNetObjectReference to avoid leaks.
- JavaScript details (swipe.js):
  - Touch-only start + dynamic move handling:
    - The library listens for touchstart on the registered element (element-level).
    - On touchstart it tracks start coordinates and installs a non-passive document touchmove handler so we can call preventDefault when we detect a real horizontal one-finger gesture; this blocks browser back/forward gestures for that gesture only.
    - Multi-touch gestures (touches.length != 1) are ignored so pinch-to-zoom remains functional.
    - On touchend the library computes deltas and duration and calls dotNetRef.invokeMethodAsync('OnSwipe', 'left'/'right') for valid swipes.
  - Tuning:
    - Threshold (horizontal px required) — moderate default (50px).
    - Vertical restraint (max vertical drift) — default 120px.
    - Allowed time (max duration of swipe) — default 600ms.
  - The library avoids setPointerCapture and avoids pointer/mouse handling to keep clicks working.

## Developer’s view: key decisions and trade-offs
- Touch-only (no mouse/pointer): this prevents interfering with mouse clicks but requires devices that report touch properly. Desktop mouse users see no change.
- Dynamic prevention of default: necessary to stop the browser handling horizontal swipes as back/forward. We do this carefully and only during single-finger horizontal gestures.
- No pointer capture: pointer capture can break child element clicks; we avoided it.
- Sensitivity tuning: the default values are a compromise. They minimize accidental triggers yet keep swipes responsive. If your user testing shows a lot of false positives or missed swipes, tune threshold or allowedTime in the JS.

## Accessibility & fallback
- Visible Next/Previous buttons and keyboard navigation remain available as primary fallbacks.
- Swipe gestures are additive: they enhance mobile UX but are not required to navigate between records.
- The UI continues to show titles, breadcrumbs and copyable IDs for discoverability.

## Known limitations & edge cases
- Browser/OS edge-swipe gestures (starting at the screen edge) may still be handled by the system and cannot always be intercepted in JS. Recommend gestures start within the content area.
- Some older browsers or embedded webviews may behave differently; thresholds can be adjusted per-component if necessary.
- If devices differ materially in sensitivity, a small adjustments of threshold or allowedTime may be required; the JS exposes easy-to-edit constants.

## Testing & QA (recommended)
- Manual testing on real devices is essential:
  - Android (Chrome), iOS (Safari), Windows touch laptops (Edge/Chrome).
  - Verify: one-finger swipe triggers navigation, two-finger pinch still zooms, mouse clicks still work.
- Remote debugging tools:
  - Android: chrome://inspect
  - iOS: Safari Web Inspector (via macOS)
- Suggested test checklist:
  1. Open TreeView → select a read-only item.
  2. One-finger swipe left, ensure it navigates forward.
  3. One-finger swipe right, ensure it navigates backward.
  4. Pinch to zoom — UI zooms (not intercepted).
  5. Click Next/Previous buttons with mouse — actions work.
  6. Try starting a swipe at the absolute screen edge — note that OS may handle it.

## Configuration & debug
- debug logs:
  - swipe.js includes a debug flag (set debug = true temporarily) to log gesture events to console for troubleshooting.
- threshold / restraint / allowedTime:
  - Tunable constants in swipe.js. For aggressive detection reduce threshold; for fewer false positives increase threshold.
- Feature flag:
  - Consider adding a ViewSettings or application-level flag to enable/disable swipes for users or environments.

## Security & privacy
- Swipe scripts do not collect user data or transmit telemetry. JS only calls Blazor interop to notify which direction was swiped.
- No network calls or storage are added by gesture handling.

## Developer notes / example snippets

Component registration (Razor snippet)
```razor
<div id="@_elementId" @ref="_swipeElementRef">
  ... content ...
</div>

@code {
  private ElementReference _swipeElementRef;
  private DotNetObjectReference<MyComponent>? _dotNetRef;

  protected override async Task OnAfterRenderAsync(bool firstRender)
  {
    if (firstRender)
    {
      _dotNetRef = DotNetObjectReference.Create(this);
      await JS.InvokeAsync<bool>("openRoseRegisterSwipeElement", _swipeElementRef, _dotNetRef);
    }
  }

  [JSInvokable("OnSwipe")]
  public Task OnSwipe(string direction)
  {
      if (direction == "left") // Next
          NavigateNext();
      else if (direction == "right") // Previous
          NavigatePrevious();
      return Task.CompletedTask;
  }

  public async ValueTask DisposeAsync()
  {
    try { await JS.InvokeAsync<bool>("openRoseUnregisterSwipeElement", _swipeElementRef); } catch { }
    _dotNetRef?.Dispose();
  }
}
```

JS invocation (swipe.js)
- openRoseRegisterSwipeElement(elementRef, dotNetRef)
- openRoseUnregisterSwipeElement(elementRef)

Merging & rollout guidance
- Remove any debug logging from swipe.js before merging to main.
- Ensure the new file (wwwroot/js/swipe.js) is referenced once (layout/_Host.cshtml).
- Optionally enable a feature flag to control rollout and allow quick rollback.

## Questions / next improvements
- Provide per-component sensitivity overrides (option in register call).
- Add analytics to measure swipe adoption and tuning needs (opt-in).
- Offer toggle in user settings to disable gestures for specific users.

## License & credits
- Feature implemented in OpenRose project (Apache-2.0 licensed). JavaScript uses standard browser APIs (touch, event handlers). No external libraries added.

