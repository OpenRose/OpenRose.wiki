# OpenRose - Standalone Individual Application

There are multiple different ways in which OpenRose Application can be deployed. In this article, we describe simple form of deployment, which is 

- Individual Standalone Installation of OpenRose

We expect many users to use OpenRose on their own computer for their individual usage and this method might come very handy. In this method, user of OpenRose will not require to install and configure Web Application Host like IIS. 

## Video Details

**[Click Here to go to OpenRose YouTube Video](https://www.youtube.com/watch?v=yuGIZtxsXIA)**

Click on image below to watch OpenRose Introduction Video.

[<img src="https://i.ytimg.com/vi/yuGIZtxsXIA/hqdefault.jpg?sqp=-oaymwE2CNACELwBSFXyq4qpAygIARUAAIhCGAFwAcABBvABAfgB_gmAAtAFigIMCAAQARhdIF0oXTAP&rs=AOn4CLC8Nc8bvXzaH_4xk9Ip1l4e8bU6dw">](https://www.youtube.com/watch?v=yuGIZtxsXIA)

## Prerequisite

- .NET Runtime 
- SQL Server DB / Access to SQL Server.

## Running the Applications

To start both `OpenRose.API` and `OpenRose.WebUI` applications, follow these steps:

1. Unzip both `OpenRose.API.x.x.x.zip` and `OpenRose.WebUI.x.x.x.zip` into the same parent directory (e.g., `C:\OpenRose\`).
2. Navigate to the `OpenRose.WebUI.x.x.x` directory.
3. Run the `Start-OpenRose.Bat` file.

### Windows Defender SmartScreen Warning

If you see a SmartScreen warning, follow these steps:

1. Click on "More info".
2. Click the "Run anyway" button.

### Public / Private Network Access confirmation

If user is running this application for Individual Usage then there is no need to provide any network access to OpenRose via Public or Private Network. In this scenario we are expecting OpenRose to run as standalone application on user's computer.

Alternatively, you can run the batch file from the Command Prompt:

1. Open Command Prompt (optionally, as Administrator).
2. Navigate to the directory of the batch file.
3. Run the batch file by typing `Start-OpenRose.Bat`.

`Start-OpenRose.Bat` is designed to start two separate command windows. One for `OpenRose.API.exe` and another one for `OpenRose.WebUI.exe`

> **NOTE:** OpenRose Team included this helper file to start-up OpenRose as individual standalone application. Users can also modify this file to suite their deployment environment and adjust path and script accordingly. 


