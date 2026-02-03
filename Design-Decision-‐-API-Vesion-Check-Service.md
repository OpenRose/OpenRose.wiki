
OpenRose WebUI needs to know at all times whether the API layer is reachable and whether its version is compatible with the client. When things go wrong, the UI should surface that clearly and give the user a way to try again. This post walks through how we designed:

- Version compatibility checks  
- A shared state service that “holds the truth”  
- Event‑driven UI updates on the Home page  
- A manual **Reconnect** action that hooks into the same pipeline  

## Flowchart explaining overall workflow

```mermaid
flowchart TD

    %% --- Main Polling Loop ---
    A[Start WebUI] --> B[Initialize ConfigurationService]
    B --> C["Start Polling Timer<br/>(e.g., every 2 minutes)"]
    C --> D[Call API /version]

    %% --- API Reachability ---
    D -->|API unreachable| E[SetConnectionState:<br/>isConfigured=false,<br/>apiVersion=null,<br/>message='API unavailable']
    E --> F[NotifyStateChanged]
    F --> G[UI Components Re-render]

    %% --- API Reachable ---
    D -->|API reachable| H[Extract API Version]

    %% --- Version Comparison ---
    H --> I{API Version<br/>compatible?}

    I -->|No| J[SetConnectionState:<br/>isConfigured=true,<br/>apiVersion=X,<br/>message='Version mismatch']
    J --> F

    I -->|Yes| K[SetConnectionState:<br/>isConfigured=true,<br/>apiVersion=X,<br/>message=null]
    K --> F

    %% --- UI Reaction ---
    G --> L[Home Page Reads ConfigService State]
    L --> M{Error Message Present?}

    M -->|Yes| N[Show Error Banner<br/>+ Enable Reconnect Button]
    M -->|No| O[Show Normal Home UI]

    %% --- Manual Reconnect Path ---
    N --> P[User Clicks Reconnect]
    P --> Q[Disable Button<br/>Show 'Please wait...']
    Q --> R["Call ApiVersionChecker.CheckApiVersionAsync()"]
    R --> S["SetConnectionState(...)<br/>Same logic as polling"]
    S --> F
    F --> T[Home Re-renders<br/>Button Re-enabled After Delay]


```

## Version compatibility and connection checks

We introduced a **client‑side polling service** (`ApiVersionChecker` plus a monitoring service) that periodically calls the API’s `/version` endpoint. On each poll, it determines:

- **Reachability**: can we contact the API at all?  
- **Compatibility**: does the API version match (or align with) the WebUI version?  

From that, we derive three main states:

- **Healthy**: API reachable and versions compatible.  
- **Incompatible**: API reachable but version mismatch.  
- **Unavailable**: API not reachable.  

The result of each check is written into a central state service rather than pushed directly into components.

## ConfigurationService as the single source of truth

To avoid duplicating logic and state across components, we created a singleton **`ConfigurationService`**. It exposes:

- `IsOpenRoseAPIConfigured`  
- `ApiVersion`  
- `WebUiVersion`  
- `ApiVersionMismatchMessage` (used for both version issues and connection errors)  

And an `OnChange` event:

```csharp
public event Action? OnChange;

public void SetConnectionState(bool isConfigured, string? apiVersion, string? message)
{
    IsOpenRoseAPIConfigured = isConfigured;
    ApiVersion = apiVersion;
    ApiVersionMismatchMessage = message;
    NotifyStateChanged();
}

public void NotifyStateChanged()
{
    Console.WriteLine("ConfigurationService state changed");
    OnChange?.Invoke();
}
```

This makes `ConfigurationService` the **single source of truth** for API health and version compatibility. Services update it; components read from it and optionally subscribe to changes.

## Event‑driven updates in the Home page

We decided to wire the Home page directly to `ConfigurationService` rather than relying on a base component. In `Home.razor` we:

- Inject `ConfigurationService`.  
- Subscribe to `OnChange` in `OnInitialized`.  
- Unsubscribe in `Dispose`.  

```csharp
@implements IDisposable

@code {
    [Inject] private ConfigurationService ConfigService { get; set; } = default!;

    protected override void OnInitialized()
    {
        Console.WriteLine("Home subscribing directly to ConfigService.OnChange");
        ConfigService.OnChange -= HandleConfigChanged; // avoid duplicates
        ConfigService.OnChange += HandleConfigChanged;
    }

    private void HandleConfigChanged()
    {
        Console.WriteLine("Home component received change event");
        InvokeAsync(StateHasChanged);
    }

    public void Dispose()
    {
        Console.WriteLine("Home unsubscribing from ConfigService.OnChange");
        ConfigService.OnChange -= HandleConfigChanged;
    }
}
```

The markup binds directly to the shared state:

```razor
@if (!string.IsNullOrEmpty(ConfigService.ApiVersionMismatchMessage))
{
    <MudText Typo="Typo.h5" Align="Align.Left" Color="Color.Error">
        @ConfigService.ApiVersionMismatchMessage
    </MudText>

    <MudButton Color="Color.Primary"
               Variant="Variant.Filled"
               Disabled="@_isReconnectDisabled"
               OnClick="Reconnect">
        @(_isReconnectDisabled ? "Please wait..." : "Reconnect to API")
    </MudButton>
}
```

This gives us **event‑driven updates** when the component is alive, and **state‑based rendering** when it’s re‑created: even if an event is missed due to lifecycle timing, the latest truth still lives in `ConfigurationService`.

## The Reconnect button: manual trigger into the same pipeline

We also wanted users to have a **manual way to retry** connecting to the API, instead of waiting for the next scheduled poll. That’s what the **Reconnect** button on the Home page does.

The button calls back into the same `ApiVersionChecker` used by the background monitor:

```csharp
[Inject] private ApiVersionChecker VersionChecker { get; set; } = default!;
private bool _isReconnectDisabled;

private async Task Reconnect()
{
    _isReconnectDisabled = true;
    await VersionChecker.CheckApiVersionAsync();   // triggers SetConnectionState(...)
    StateHasChanged();

    await Task.Delay(TimeSpan.FromSeconds(5));
    _isReconnectDisabled = false;
    StateHasChanged();
}
```

Key points:

- **No special path**: Reconnect doesn’t bypass anything; it simply invokes the same version‑check logic the monitor uses.  
- **Shared state**: `CheckApiVersionAsync` updates `ConfigurationService` via `SetConnectionState`, which in turn raises `OnChange`.  
- **UI feedback**: `_isReconnectDisabled` prevents spamming the button and gives a simple “Please wait…” state while the check runs.  

This keeps the design clean: whether the check is triggered by the **background poller** or by the **user clicking Reconnect**, the result flows through the same state service and event pipeline.

## Polling strategy: steady checks with reactive behaviour

Instead of trying to fully pause and resume polling, we opted for a **steady, low‑frequency polling loop** on the WebUI side:

- The WebUI periodically calls the API’s version endpoint (e.g. every two minutes).  
- Each poll checks reachability and version compatibility.  
- On any change (mismatch, recovery, or connection loss), the monitoring service updates `ConfigurationService` via `SetConnectionState`.  

We initially considered pausing polling entirely when versions were compatible and only resuming when the connection was lost. In practice, this made it harder to detect changes that occur while everything appears healthy (for example, the API being upgraded). The current design keeps polling always on, at a sensible interval, and focuses on making the **reaction** to failures and mismatches clear and immediate in the UI.

The Reconnect button complements this: it gives users a **manual, on‑demand check** without changing the underlying polling strategy.

## A service that “holds the truth”

The core architectural decision is to treat `ConfigurationService` as the **truth holder** for API state and version compatibility:

- **Services** (like `ApiVersionChecker` and the monitor) write into it.  
- **Components** (like Home) read from it and optionally subscribe to `OnChange`.  
- The WebUI doesn’t need to call the API from every component; it just consults the shared state.  

This yields:

- A single, testable place to reason about API health.  
- Simple, declarative UI code that binds to properties.  
- A clean way to add more consumers (e.g. a global banner in `MainLayout`) without touching the monitoring logic.  

## Conclusion

By combining:

- A central `ConfigurationService` that holds the truth,  
- A lightweight, steady polling strategy,  
- Explicit event subscriptions in components, and  
- A manual **Reconnect** button that feeds into the same pipeline,

OpenRose WebUI maintains a clear, consistent picture of API health and version compatibility. The service knows the truth; the UI simply reflects it—whether the update came from a background poll or from a user who decided, “let’s try that connection again.”