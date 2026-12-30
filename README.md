# JokerService

[![C#](https://img.shields.io/badge/C%23-7355DD?style=for-the-badge&logo=csharp&logoColor=white)](https://docs.microsoft.com/en-us/dotnet/csharp/)
[![.NET 10](https://img.shields.io/badge/.NET%2010-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://learn.microsoft.com/en-us/dotnet/core/extensions/windows-service)
[![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/daydin14/JokerService/actions)
[![Release](https://img.shields.io/github/v/release/daydin14/JokerService?style=for-the-badge&logo=github)](https://github.com/daydin14/JokerService/releases)
[![Serilog](https://img.shields.io/badge/Serilog-Logging-2C3E50?style=for-the-badge)](https://serilog.net/)
[![Gmail](https://img.shields.io/badge/Gmail-%23D14836.svg?style=for-the-badge&logo=gmail&logoColor=white)](https://github.com/rnwood/smtp4dev)
[![Microsoft Teams](https://img.shields.io/badge/Microsoft%20Teams-6264A7?style=for-the-badge&logo=microsoft-teams&logoColor=white)](https://www.microsoft.com/microsoft-teams/)
[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)](https://www.youtube.com/watch?v=aHC-4ivVDEQ&ab_channel=RobertsDevTalk)


This repository contains a .NET Worker Windows Service implementation using `BackgroundService`. The service performs background tasks and demonstrates how to create a long-running service in a Windows environment by logging Computer Programming Jokes.

## Table of Contents

- [Download & Install](#download--install)
- [Getting Started](#getting-started)
- [Features](#features)
- [Publishing](#publishing)
- [Credits](#credits)
- [Version History](#version-history)

## Download & Install

Ready-to-run Windows builds are published on [GitHub Releases](https://github.com/daydin14/JokerService/releases). Each `v*` tag produces a self-contained `win-x64` zip, so the target machine does not need the .NET runtime installed.

1. Download `JokerService-v*-win-x64.zip` from the latest release and extract it, for example to `C:\Services\JokerService`.

2. Edit `appsettings.json` in the extracted folder. Replace the SMTP and Microsoft Teams placeholders with your own values, and adjust joke export paths if needed.

3. Open Command Prompt or PowerShell as Administrator and install the service:

   ```bat
   sc.exe create JokerService binPath= "C:\Services\JokerService\JokerService.exe" start= auto
   ```

   Keep the spaces after `binPath=` and `start=`. Point `binPath` at the extracted `JokerService.exe`.

4. Start, stop, or delete the service:

   ```bat
   sc.exe start JokerService
   sc.exe stop JokerService
   sc.exe delete JokerService
   ```

Logs are written next to the executable in a `Logs` folder, for example `C:\Services\JokerService\Logs\log-YYYYMMDD.txt`. Exported jokes are written under `DataFiles\Jokes\`.

The zip also includes `INSTALL.txt` with the same steps.

## Getting Started

1. Clone this repository to your local machine.

2. Build the solution using Visual Studio or the command line:

   ```bash
   dotnet build
   ```

3. To run the project in development using Visual Studio, VS Code, or the command line:

   ```bash
   dotnet run
   ```

## Features

- Long-running Windows Service using `BackgroundService`.
- Background tasks and worker logic.
- Logging Computer Programming Jokes with `Serilog` to the current directory.
	- (Creates a `Logs` folder in the project's root directory.)
- Email Service to send the jokes to the specified email address.
	- Email settings are configurable in the `appsettings.json` file.
	- Email settings include the SMTP server, port, email address, and password.
	- Tested with Smtp4Dev. https://github.com/rnwood/smtp4dev
- Timer settings to control the interval of the background tasks.
- Microsoft Teams Channel Integration
- Export text file with jokes

## Publishing

To publish the service as a Windows Service, follow these steps:

1. Open a command prompt or PowerShell with administrator privileges.

2. Navigate to the project folder where the service is located.

3. Use the following command to publish the service:

   ```bash
   dotnet publish -c Release -o ./publish
   ```

   This command creates a 'JokerService.dll' in the `./publish` directory, which acts similarly to 'JokerService.exe' on Windows.

4. Create the Windows Service using the following command:

   ```bash
   sc create JokerService binPath="C:\path\to\your\service\folder\publish\JokerService.dll"
   ```

5. Start the service using:

   ```bash
   sc start JokerService
   ```

   This ensures your service is up and running as a Windows Service.

## Credits

- This project is inspired by the tutorials from:

  [RobertsDevTalk YouTube video](https://www.youtube.com/watch?v=aHC-4ivVDEQ&ab_channel=RobertsDevTalk).

  [Microsoft Learning](https://learn.microsoft.com/en-us/dotnet/core/extensions/windows-service?pivots=dotnet-7-0).

## Version History
- Version [1.1.0.0]
	- Upgraded to .NET 10 (LTS).
	- Added GitHub Actions CI and tagged GitHub Releases with a self-contained win-x64 zip.
	- Replaced committed SMTP/Teams sample values with placeholders.
	___
- Version [1.0.2.0] 
	- Added Export Service to export jokes to a text file.
	- Refactored Worker Service so its' processes and other service calls are split into separate classes.
	___
- Version [1.0.1.2] 
	- Refactored Serilog Configuration to separate class within Settings\ directory. 
	- Renamed SmtpSettings to EmailSettings and made calls configurable
	- Added XML Documentation Comments.	
	___
- Version [1.0.1.1] 
	- Updated Serilog Configuration
	- Added TimersSettings
	- WIP MS Teams Sink Integration
	___
- Version [1.0.1.0] Added Email Service 
- Version [1.0.0.1] Minor CleanUp and Refactoring
- Version [1.0.0.0] Original Release
