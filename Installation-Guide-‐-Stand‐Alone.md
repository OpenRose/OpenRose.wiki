# OpenRose Installation Guide - Stand-Alone

This guide walks you through installing **OpenRose** on a single Windows computer for personal use. It includes setup for:

- ✅ **OpenRose WebUI** (front-end)
- ✅ **OpenRose API** (back-end)
- ✅ **SQL Server Database**

🎥 _Prefer video? CheckOut Blog - [Install OpenRose on Standalone Computer](https://openroserm.blogspot.com/2025/02/install-openrose-on-standalone-computer.html)

---


## 🧱 Architecture Overview

OpenRose is designed with a modular architecture consisting of three main components:

- **WebUI** – The user-facing interface for managing requirements
- **API** – The backend service that handles business logic and database operations
- **Database** – A SQL Server instance that stores all requirement data

> 🧠 This architecture allows flexibility:
> 
> - You can install all components on a single machine for personal use
> - Or distribute them across multiple machines to scale performance and reduce load

---


## ⚙️ Prerequisites

Before you begin, ensure:

- 🖥️ Windows 10 or later
- 🔐 Admin privileges on your computer
- 🌐 Internet access to download required components

---


## 🔽 Step 1: Install .NET and ASP .NET Core Runtimes (Version 9.x)

OpenRose runs on **.NET Core 9.x**.

- Download the **.NET 9.0 x64 Runtime** from the .NET official site.
- Run the installer and follow the prompts.
- Confirm installation by running:
  ```bash
  dotnet --version
  ```
- Download the **ASP.NET Core 9.0 x64 Runtime** from the .NET official site.
- Run the installer and follow the prompts.

One can also install .NET Runtime using **winget** which is available in windows environment. You can search for available version of .NET Runtime and install it. For example, to install .NET Runtime 9 one can use following command to search available packages

```bash
winget search ".NET Runtime"

```

and then install identified package using 

```bash
winget install -e --id Microsoft.DotNet.Runtime.9

```
Following image shows how to search and then install desired package for .NET Runtime

<img width="908" height="394" alt="Winget Installing DotNet Runtime 9" src="https://github.com/user-attachments/assets/4a14fed1-ecc0-49ec-9c9a-daeebd939ceb" />

Using **winget** to search and then install **ASP .NET Runtime**

```bash
winget search "ASP.NET"

```

and then install identified package using 

```bash
winget install -e --id Microsoft.DotNet.AspNetCore.9

```
Following image shows how to search and then install desired package for **ASP.NET Core Runtime**

<img width="1151" height="536" alt="Winget Installing ASP  NET Core 9" src="https://github.com/user-attachments/assets/a19db82b-3fdc-41ef-8059-d174f9b57a89" />


> 💡 If you plan to host OpenRose on IIS later, install the **Hosting Bundle** instead.

---

## 🗃️ Step 2: Install SQL Server Express Edition

OpenRose uses **SQL Server** as its backend database.

- Download **SQL Server Express Edition** from Microsoft.
- Run the installer and follow the setup wizard.
- Use **Windows Authentication** during setup.
- Note your **SQL Server instance name** (e.g., `BAGHEERA\SQLExpress`).

Using **winget** to search and then install **SQL Server Express**

```bash
winget search "SQL Server"

```

and then install identified package using 

```bash
winget install -e --id Microsoft.SQLServer.2022.Express

```
Following image shows how to search and then install desired package for **SQL Server Express**

<img width="1240" height="663" alt="Winget Installing SQL Server Express" src="https://github.com/user-attachments/assets/192c8636-1c32-43a9-ae43-2ecc048812c1" />


---


## 🧰 Step 3: Install SQL Server Management Studio (SSMS)

SSMS helps you manage and verify your SQL Server setup.

- Download SSMS from here.
- Install using the same Windows account used for SQL Server.
- Launch SSMS and connect to your instance using **Windows Authentication**.


Using **winget** to search and then install **SQL Server Management Studio**

```bash
winget search "SQL Server"

```

and then install identified package using 

```bash
winget install -e --id Microsoft.SQLServerManagementStudio.22

```
Following image shows how to search and then install desired package for **SQL Server Management Studio**


<img width="1259" height="649" alt="Winget Installing SQL Server Management Studio" src="https://github.com/user-attachments/assets/f56d0e31-b4fa-4c7a-9cc8-93cd11abab57" />


---


## 💾 Step 4: Backup Your Database (Optional)

- In SSMS, right-click your database → **Tasks** → **Backup**.
- Follow the wizard to save a `.bak` file.
- You can restore backups later using SSMS.

---


## 📦 Step 5: Download and Extract OpenRose

- Visit the OpenRose GitHub Releases.
- Download the latest release ZIP files:
  - `OpenRose.API.zip` – contains the **backend API service** that connects to SQL Server and handles business logic
  - `OpenRose.WebUI.zip` – contains the **frontend web interface** for interacting with requirements data

🗂️ Extract both ZIPs into a folder like:

```
C:\OpenRose
```

This will create:

- `OpenRose.API` folder with `OpenRose.API.exe` and configuration files
- `OpenRose.WebUI` folder with `OpenRose.WebUI.exe` and its own settings

---


## 🔗 Step 6: Configure SQL Server Connection

### 🥇 Option A: Use Environment Variable (Recommended)

Avoid modifying config files directly by setting a system-wide environment variable.

1. Open **System Properties** → **Environment Variables**
2. Create a new **System Variable**:
   - **Name**: `ConnectionStrings__ItemzContext`
   - **Value**:
     ```
     Server=BAGHEERA\SQLExpress;Database=OpenRoseDB;Trusted_Connection=True;TrustServerCertificate=True
     ```

✅ This overrides the connection string in `appsettings.json` and persists across upgrades.

---


### 🥈 Option B: Modify `appsettings.json` (Manual)

If you prefer direct configuration:

1. Open `OpenRose.API\appsettings.json`
2. Update the connection string:
   ```json
   "ConnectionStrings": {
     "ItemzContext": "Server=BAGHEERA\\SQLExpress;Database=OpenRoseDB;Trusted_Connection=True;TrustServerCertificate=True"
   }
   ```

> ⚠️ Note: This file may be overwritten when updating OpenRose, so manual edits may not persist.

---


## 🔧 Step 7: Configure Port Numbers (Optional)

Default ports:

- WebUI: `7673`
- API: `6736`

To change:

- Edit `appsettings.json` in each folder
- Update the `Kestrel:Endpoints:Http:Url` value

> ⚠️ Note: Any changes done to **appsettings.json** file will be overwritten when you upgrade **OpenRose**. Remember to take back-up of these files and keep it safe so that custom changes can be reapplied post upgrading **OpenRose**. 

---


## 🚀 Step 8: Start OpenRose

- Navigate to the WebUI folder
- Double-click `Start_OpenRose.bat`

> 🪟 Two command windows will open — one for API, one for WebUI — showing live logs

If prompted by Windows Defender:

- Click **More Info** → **Run Anyway**

---


## 🌐 Step 9: Access OpenRose

Open your browser and go to:

```
http://localhost:7673
```

✅ You’ll see the OpenRose dashboard  
🗃️ The database will be auto-created on first launch

---


## 🧩 Optional Tips

- 🧹 Delete ZIPs after extraction to save space
- 🔁 Change ports if needed to avoid conflicts
- 🛡️ Use SSMS to inspect or back up your database
- 🆕 First-time users will start with an empty repository

---


## 📣 Share & Support

If you found this helpful, share it with others who may benefit from using OpenRose as a standalone tool.  
For issues or contributions, visit the [OpenRose GitHub repository](https://github.com/OpenRose/OpenRose).
