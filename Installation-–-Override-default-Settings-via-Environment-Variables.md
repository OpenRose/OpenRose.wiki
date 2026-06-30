
## **1. Overview**

OpenRose now supports a **fully flexible configuration system** that allows administrators to control application behaviour using:

- **appsettings.json** (traditional file‑based configuration)
- **Environment Variables** (ideal for cloud, container, and enterprise deployments)
- **Command‑line parameters** (for advanced automation or scripting)

This enhancement makes OpenRose easier to deploy in:

- On‑premise servers  
- Shared network environments  
- Cloud platforms (Azure, AWS, GCP)  
- Containerized environments (Docker, Kubernetes)  
- CI/CD pipelines  

Administrators can now override any supported configuration value **without modifying appsettings.json**, enabling secure, automated, and environment‑specific deployments.

## **2. Why This Change Matters**

### **2.1 Configuration Changes Without Editing Files**

In previous versions of OpenRose, administrators had to **open and modify appsettings.json** (or its environment‑specific variants) to disable backend services such as the API server. This often required commenting out sections or manually clearing values — a process that depended on **file‑system access**, which many deployment environments restrict for security reasons.

The new version allows administrators to **override these settings using environment variables**, including setting values to **empty or null** to disable features. This means configuration changes can be made:

- **Without touching appsettings.json**  
- **Without requiring file‑system access**  
- **Even in locked‑down or containerized environments**

This update makes OpenRose safer, more flexible, and easier to deploy across modern infrastructure.

### **2.2 Modern Deployment (Cloud / Network / Containers)**  
In enterprise environments, administrators often **cannot** or **should not** modify appsettings.json directly because:

- The file may be read‑only inside a container image  
- The file may be managed by DevOps pipelines  
- The file may be shared across multiple environments  
- The file may be locked down for security reasons  

In these cases, **Environment Variables** or **Command‑line overrides** are the correct and recommended approach.

OpenRose now supports this seamlessly.

## **3. Configuration Sources (Priority Order)**

OpenRose reads configuration in the following order:

1. **Command‑line arguments**  
2. **Environment Variables**  
3. **appsettings.{Environment}.json**  
4. **appsettings.json**  
5. **Default internal values**

Higher‑priority sources override lower‑priority ones.

This means:

- An environment variable overrides appsettings.json  
- A command‑line argument overrides both  


## **4. New Normalization Logic (Important)**

OpenRose now includes robust normalization for string‑based configuration values.

This ensures that values coming from environment variables or container orchestrators are interpreted correctly.

### **4.1 Normalized as Empty**

The following are all treated as **empty**:

- `""`
- `"''"`
- `"\"\""`
- `" "` (whitespace)
- `null`

This prevents accidental misconfiguration such as:

```
APISettings__BaseUrl=""
```

which previously resulted in a literal string containing two quotes.

### **4.2 Why This Matters**

Many deployment systems (PowerShell, Docker, Kubernetes, Azure App Service) handle empty strings differently.  
Without normalization, OpenRose could incorrectly assume:

- API mode is enabled  
- Offline mode is enabled  
- Storage folders exist  

Normalization ensures consistent behaviour across all environments.

## **5. API Mode Configuration**

### **Setting the API Base URL**

**appsettings.json:**

```json
"APISettings": {
  "BaseUrl": "https://api.openrose.example.com"
}
```

### **Environment Variable Override:**

Windows CMD:

```
setx APISettings__BaseUrl "https://api.openrose.example.com"
```

Linux/macOS:

```
export APISettings__BaseUrl=https://api.openrose.example.com
```

### **Disable API Mode**

To disable API mode:

Windows CMD:

```
setx APISettings__BaseUrl ""
```

Linux/macOS:

```
export APISettings__BaseUrl=
```

After normalization, this results in:

```
ApiAvailable = false
```

## **6. Offline Mode Configuration**

### **Setting the Offline Storage Folder**

**appsettings.json:**

```json
"OfflineContent": {
  "StorageFolder": "OpenRose/OfflineFiles",
  "DefaultJsonFile": "OpenRoseData.json"
}
```

### **Environment Variable Override:**

Windows CMD:

```
setx OfflineContent__StorageFolder "D:\OpenRose\OfflineFiles"
```

Linux/macOS:

```
export OfflineContent__StorageFolder=/data/openrose/offline
```

### **Disable Offline Mode**

Windows CMD:

```
setx OfflineContent__StorageFolder ""
```

Linux/macOS:

```
export OfflineContent__StorageFolder=
```

After normalization:

```
ServerOfflineAvailable = false
```

## **7. How OpenRose Determines Startup Mode**

OpenRose evaluates two capabilities:

### **API Capability**
```
ApiAvailable = normalized(BaseUrl) is not empty
```

### **Offline Capability**
```
ServerOfflineAvailable = normalized(StorageFolder) is not empty
```

### **Startup Mode Selection**

| API Available | Offline Available | Startup Mode |
|--------------|-------------------|--------------|
| Yes          | (any)             | API Mode     |
| No           | Yes               | Offline JSON Mode |
| No           | No                | No Data Mode |

This logic is now **consistent**, **normalized**, and **environment‑safe**.


## **8. Recommended Deployment Patterns**

### **8.1 Local Development**
Use `appsettings.Development.json`.

### **8.2 On‑Premise Server**
Use `appsettings.Production.json`.

### **8.3 Cloud Deployment**
Use **Environment Variables** exclusively.

### **8.4 Docker / Kubernetes**
Use:

- `docker run -e APISettings__BaseUrl=...`
- Kubernetes ConfigMaps / Secrets

### **8.5 CI/CD Pipelines**
Use command‑line overrides:

```
dotnet OpenRose.WebUI.dll --APISettings:BaseUrl=https://api.example.com
```
## **9. Explanation Diagram**

```mermaid
flowchart TD

    A[Application Starts] --> B[Load appsettings.json]
    B --> C[Load environment-specific appsettings file]
    C --> D[Apply Environment Variables]
    D --> E[Apply Command-line Arguments]

    E --> F[Normalize configuration values]

    F --> G[Check APISettings.BaseUrl]
    F --> H[Check OfflineContent.StorageFolder]

    G --> I{BaseUrl empty?}
    H --> J{StorageFolder empty?}

    I -- No --> K[ApiAvailable = true]
    I -- Yes --> L[ApiAvailable = false]

    J -- No --> M[OfflineAvailable = true]
    J -- Yes --> N[OfflineAvailable = false]

    %% Startup mode overview (conceptual)
    O[Default Startup Mode Options In the Order of Presidence] --> P[1. API Mode]
    O --> Q[2. Offline JSON Mode]
    O --> R[3. Client JSON Mode]
```


## **10. Summary**

OpenRose now supports a modern, flexible configuration system that:

- Works across all deployment environments  
- Allows administrators to override settings without modifying files  
- Normalizes empty values to prevent misconfiguration  
- Provides clear startup diagnostics  
- Enables API mode, offline mode, or hybrid deployments  

This enhancement significantly improves the reliability and usability of OpenRose in enterprise environments.



