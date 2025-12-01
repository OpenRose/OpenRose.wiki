## AutoMapper Usage in OpenRose

OpenRose relies on AutoMapper for object-to-object mapping within its .NET architecture. Historically, the project used the `AutoMapper.Extensions.Microsoft.DependencyInjection` package to integrate AutoMapper with the built-in dependency injection system. This package, while convenient, has since been deprecated as of AutoMapper version 13.0, where dependency injection support was folded directly into the core library.

Despite this deprecation, OpenRose has chosen to remain on AutoMapper version **12.0.1**. The primary reason is licensing: AutoMapper 13 and later releases are distributed under a commercial license, which introduces restrictions for open-source projects. By staying on 12.0.1, OpenRose ensures that its codebase remains fully compliant with the Apache 2.0 license under which AutoMapper was originally released, preserving the open-source nature of the project.

Another consideration is stability. Deprecated packages on NuGet are not removed; they remain available for download indefinitely. This means that even though `AutoMapper.Extensions.Microsoft.DependencyInjection` is no longer actively maintained, OpenRose can safely continue to reference it without risk of the package disappearing. To further safeguard against future availability issues, the project maintains a local copy of the package within its repository structure.

This decision reflects a balance between licensing compliance, long-term stability, and ease of integration. While OpenRose acknowledges that newer AutoMapper versions may offer enhancements, the project prioritizes open-source accessibility and legal clarity. Developers contributing to OpenRose should continue to use AutoMapper 12.0.1 and the associated extension package, confident that this approach aligns with both technical and community goals.

- **NuGet does not delete packages**: Even when a package is marked as *deprecated*, it remains available for download on NuGet.org. Deprecation only signals that the package is no longer maintained or recommended, not that it will be removed.  

- **Historical packages remain accessible**: Many packages published over a decade ago are still downloadable today. This demonstrates NuGet’s commitment to preserving the ecosystem’s history and ensuring long-term stability.  

- **Version pinning ensures consistency**: By explicitly referencing `AutoMapper.Extensions.Microsoft.DependencyInjection` version **12.0.1** in the project file, OpenRose guarantees that builds will always use the same version, regardless of future changes in NuGet.  

- **Local caching safeguards availability**: When developers build the project, NuGet caches the package locally. Once downloaded, the package can be reused without needing to fetch it again from NuGet.  

- **Optional private feeds for redundancy**: If desired, the `.nupkg` file can be mirrored into a private feed or stored in the repository. This provides an additional layer of assurance, though it’s not strictly necessary given NuGet’s reliability.  

