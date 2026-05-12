OpenRose WebUI serves a unique dual purpose in the application architecture. While it acts as the user interface layer that renders in your browser, it also functions as a lightweight API server that handles file-related operations. This concept document explains why this architectural design is important and how it benefits users and developers.

At the time of writing this article, OpenRose allowed WebUI administrator to store Sever Side JSON file as hosted Data file for Offline viewing by the users on the WebUI Server itself. In the future, OpenRose team may allow such files to be stored at different places including and not limited to API layer and Database Layers.

### What is the "WebUI as API Server" concept?

The WebUI project contains HTTP endpoints (similar to API endpoints) that serve requests coming from the user interface itself. These endpoints handle operations that are specifically related to the UI layer, such as loading server-side JSON files for offline mode or listing available files stored on the server.

In simpler terms: The WebUI doesn't just display information—it also acts as a mini-server that can fetch and manage files directly from the server's disk without needing to go through the main OpenRose.API.

Below diagram explains 3 different layers and why we implement API Controller within WebUI project!

<img width="958" height="727" alt="Concept of UI as my API ServerConcept of UI as my API Server" src="https://github.com/user-attachments/assets/b8b3ded8-c65f-49d1-9bd0-08ec5badee8d" />

### Why does OpenRose need this "WebUI as API Server" concept?

There are several important reasons:

**1. Separation of Concerns**
- The main OpenRose.API focuses on business logic: managing projects, itemz, baselines, traceability, etc.
- The WebUI handles user-interface-specific operations: file selection, offline mode setup, file listing
- These are two different concerns and should not be mixed together

**2. Direct File Access**
- When you want to load a JSON file from the server for offline use, there's no need to involve the complex business logic layer
- The file is just sitting on the server's disk—it doesn't need database queries or business rule validation
- The WebUI can access it directly and quickly

**3. Reduced Complexity**
- If every file operation had to go through the main API, the API would become cluttered with file-handling endpoints
- The API would be responsible for things it wasn't designed to do
- Keeping them separate keeps each layer focused and simple

**4. Better Performance**
- File operations are fast because they don't need to query databases or apply business rules
- Users get a quicker response when selecting and loading JSON files
- No unnecessary network hops or processing overhead

**5. Security**
- File-handling endpoints are not exposed in the Swagger UI (the official API documentation)
- They're internal operations between the browser and the WebUI server
- In the future we may also implement authentication feature to make sure that file access is prevented for non authenticated users.


### How does this differ from typical web application architectures?

In a traditional web application architecture, there's usually just one API server that handles everything:


In OpenRose, we have a different approach:

Browser → WebUI Server (File Operations) → Server Storage Browser → OpenRose.API (Business Logic) → Database


This separation means:
- The WebUI handles simple, direct file operations
- The API handles complex business logic
- Each component has a clear, focused responsibility
- The system is easier to maintain and scale

### What specific operations does the "webUI as API Server" handle?

Currently, the WebUI acts as an API server for these operations:

**Listing Available JSON Files**
- When you want to load a server-side JSON file, the WebUI lists all available JSON files stored in the configured folder
- It returns information about where these files are located and whether the storage folder is accessible

**Loading JSON File Content**
- When you select a specific JSON file, the WebUI reads that file from the server's disk
- It returns the complete JSON content to your browser
- Your browser then loads this data into memory for offline access

These operations are accessed through two endpoints:
- `GET /offline/files` - Returns list of available files
- `POST /offline/select` - Loads a specific file and returns its content

### Why specifically for offline/JSON file management?

Offline JSON file loading has unique characteristics that make it perfect for this "WebUI as API Server" pattern:

**Local File System Access**
- JSON files are stored on the server's disk in a folder you configure
- This is not data that lives in a database—it's just files on a hard drive or cloud storage
- There's no complex retrieval logic needed

**No Business Logic Required**
- Loading a JSON file doesn't require any business rules to be applied
- It's not tied to projects, users, permissions, or any other complex logic
- It's simply: "Give me this file from disk"

**UI-Driven Operation**
- Only the UI cares about which JSON file to load
- The main API doesn't need to know about this operation
- It's purely a UI feature for offline access

**Fast and Direct**
- There's no need to route through the main API
- There's no database query needed
- The operation can complete quickly without unnecessary processing

**Lightweight**
- These operations are simple file I/O tasks
- They don't require the full complexity of the business API
- They're perfect for a lightweight handler


### How does the file loading process work from a user's perspective?

Here's what happens when you load a server-side JSON file:

**Step 1: You Click the Button**
- You click "Load Server File" button in the OpenRose interface

**Step 2: Browser Asks WebUI for Available Files**
- Your browser sends a request to the WebUI server asking "What files do you have?"
- The WebUI looks in the configured storage folder

**Step 3: WebUI Finds the Files**
- The WebUI server searches the disk folder and creates a list of all JSON files it finds

**Step 4: Browser Shows You the List**
- Your browser displays a nice list of available files for you to choose from
- You see file names like "OpenRoseData.json", "backup.json", etc.

**Step 5: You Select a File**
- You click on the file you want to load

**Step 6: Browser Asks WebUI for File Content**
- Your browser sends another request: "Please give me the content of this file"
- The WebUI reads the file from disk

**Step 7: WebUI Returns the File**
- The WebUI sends back the complete JSON content

**Step 8: Browser Loads the Data**
- Your browser receives the JSON and loads it into memory
- OpenRose is now operating in "offline mode" using your selected JSON file

**Important:** This entire process happens directly between your browser and the WebUI server. The main OpenRose.API is not involved at all. The API handles completely different operations (like managing projects, itemz, and baselines).

### Where are the JSON files stored?

You configure the storage location in the OpenRose settings file (appsettings.json):

**Relative Path Example:**

"StorageFolder": "OpenRose/OfflineFiles"

This means the files are stored in a folder called "OfflineFiles" inside the "OpenRose" folder, relative to where the WebUI application is installed.

**Absolute Path Example:**

"StorageFolder": "C:\OpenRoseData\OfflineFiles"

This means the files are stored in a specific folder on your Windows server's hard drive.

**Relative Path on Linux/Mac:**

"StorageFolder": "/var/openrose/offline-files"

This means the files are stored in a specific folder on your Linux or Mac server.

The key point: You decide where the JSON files are stored. The WebUI just needs to know the location configured in appsettings.json.


### Does this work in cloud environments like Azure?

Yes, absolutely! The "WebUI as API Server" concept works in all environments:

**Your Local Computer**
- Files are stored on your computer's hard drive
- Perfect for testing and personal use

**Corporate Office Server**
- Files are stored on your company's server
- Multiple users can load the same files over the local network
- Fast access because everything is on the same network

**Cloud Services (Azure, AWS, Google Cloud)**
- Files are stored in the cloud environment's storage
- WebUI server can access them just like a local file system would

The important requirement is that the WebUI server must be able to read files from the configured storage folder. In cloud environments, this typically means:
- Using the cloud provider's file storage service
- Ensuring proper folder permissions are set
- Configuring the correct path in appsettings.json


### Can new endpoints be added using this "WebUI as API Server" pattern?

Absolutely! This pattern can be extended for other UI-specific operations in the future.

**Examples of Future Use Cases:**
- User file uploads and management
- Report generation and serving
- Cache management
- JSON file validation
- Export functionality
- Temporary file handling

**Design Principles for New Endpoints:**
1. Should handle UI-specific operations only
2. Should not involve complex business logic (that belongs in OpenRose.API)
3. Should not require database queries (unless absolutely necessary)
4. Should be lightweight and fast
5. Should support the offline or local-operations use case

**How to Add New Endpoints:**
- Add new controller classes in the WebUI project's Controllers folder
- Follow the same pattern used by OfflineCatalogController
- Include explanatory comments about why the endpoint is part of WebUI
- Document the endpoint purpose and parameters

This approach keeps the architecture consistent and maintainable as OpenRose grows.


## Key Design Principles

**Lightweight**
The WebUI endpoints perform minimal processing. They're designed for simple, direct file operations without complex logic.

**Focused**
Only UI-specific operations are handled here. Business logic stays in the OpenRose.API where it belongs.

**Independent**
The WebUI can function independently of the main API for file operations. The two systems don't depend on each other.

**Extensible**
New UI-specific endpoints can be added following the same pattern. The architecture supports growth and new features.

**Secure**
File operations are internal, not publicly exposed. Security can be enhanced with authentication policies if needed.


## Common Misconceptions Explained

**Misconception 1: "This violates good architecture principles"**

Reality: This actually follows good architecture. It's called the Single Responsibility Principle—each layer has one clear job. The WebUI handles UI operations, the API handles business logic, and they communicate when needed.

**Misconception 2: "These are 'hidden' APIs that aren't real"**

Reality: These are legitimate endpoints. They're simply not advertised in the public API documentation (Swagger UI). They serve a specific internal purpose, just like many internal components in any application.

**Misconception 3: "This only works when everything is on one server"**

Reality: This works in any deployment scenario—local computer, office server, cloud services. As long as the WebUI server can access the configured file storage folder, it works.

**Misconception 4: "This adds unnecessary complexity"**

Reality: This actually reduces complexity. Without this pattern, file operations would clutter the main API, making it harder to understand and maintain.

**Misconception 5: "These endpoints are unsecured"**

Reality: They're designed for internal use and can have security policies added if needed. They don't expose sensitive business data—just file operations.


## When to Use This Pattern (For Developers)

**Good Use Cases:**
- File operations (listing, reading, serving)
- UI state management and caching
- Lightweight data transformations
- Operations that don't require database access
- Features that are purely UI-driven

**Not Appropriate:**
- Business logic operations (projects, itemz, requirements management)
- Operations involving database queries
- Features needed by multiple external clients
- Operations requiring audit trails or complex validation



## Summary

The "WebUI as API Server" concept in OpenRose is a thoughtful architectural decision that:

1. **Keeps the system simple** by separating file operations from business logic
2. **Improves performance** by avoiding unnecessary processing
3. **Enhances security** by not exposing file operations in the public API
4. **Provides flexibility** for deployment in various environments
5. **Enables offline functionality** that works smoothly for users

This design pattern allows OpenRose to serve offline JSON files efficiently while keeping the main API focused on its core responsibility: managing business logic and data operations.

Whether you're using OpenRose on your local computer, a corporate server, or in the cloud, this architecture works seamlessly to provide you with flexible offline access to your requirements data.
