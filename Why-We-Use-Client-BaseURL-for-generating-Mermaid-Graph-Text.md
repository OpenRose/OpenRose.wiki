# OpenRose Export Architecture: Why We Use Client BaseURL

## Concept

When exporting large datasets (e.g., Mermaid flowcharts), OpenRose needs to embed **GoTo links** for each record. These links allow users to click directly into the **Blazor Web UI** to view or edit the record.

The challenge is that the **API layer** (ASP.NET Core controllers) runs on its own host/port (e.g., `http://localhost:6736`) and does not know the **public-facing URL** of the Blazor Web UI (e.g., `http://localhost:7673` or a production domain). If the API generates links using its own base URL, users would be taken to raw API endpoints instead of the UI.

To solve this, we decided that the **Blazor client must provide its own base URL** (`NavigationManager.BaseUri`) when requesting exports. The API then uses this client-provided base URL to generate GoTo links inside the exported text. This ensures that all links point to the correct user-facing interface, regardless of deployment environment.

---

## Architecture Diagram

```mermaid
flowchart LR
    subgraph Client["Blazor Web UI (Browser)"]
        UI["User Interface"]
        Nav["NavigationManager.BaseUri"]
    end

    subgraph API["ASP.NET Core API"]
        ExportCtrl["ExportController"]
        MermaidExp["MermaidExporter"]
    end

    subgraph DB["SQL Server Database"]
        Repo["Repositories"]
    end

    UI -->|Request Export| ExportCtrl
    Nav -->|BaseURL Provided| ExportCtrl
    ExportCtrl --> MermaidExp
    MermaidExp --> Repo
    Repo --> DB

    MermaidExp -->|Mermaid Text with GoTo Links| ExportCtrl --> UI
```
---

## Design Decision

We deliberately chose to **source the base URL from the client side** rather than hardcoding or configuring it in the API. This approach has several advantages:

- **Environment Agnostic**  
  Works seamlessly across IIS, NGINX reverse proxies, standalone hosting, cloud deployments, Kubernetes clusters, and Docker containers. The API doesn’t need to know how it’s exposed externally — the client already knows its own public URL.

- **Single Source of Truth**  
  The Blazor client (`NavigationManager.BaseUri`) always reflects the actual domain and port the user is interacting with. This avoids mismatches between API configuration and UI routing.

- **Resilient Exports**  
  If the client doesn’t provide a base URL, the API still generates valid Mermaid text (without hyperlinks). If provided, the export is enriched with clickable GoTo links.

- **Future-Proof**  
  As OpenRose evolves, this design ensures that exports remain correct even if the hosting topology changes (e.g., moving from on-prem IIS to cloud Kubernetes).

---

## Conclusion

By letting the **Blazor client provide the base URL**, OpenRose ensures that exported datasets always contain **user-facing links** that point back into the Web UI. This design keeps the API simple, avoids environment-specific assumptions, and guarantees correct behavior across all deployment patterns.
