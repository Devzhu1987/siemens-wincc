<h1 align="center">Siemens Wincc - SCADA HMI Plant Control Software on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-166534?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Siemens Wincc - SCADA system, HMI visualization, industrial automation, process data</i></p>

<p align="center"><img src="./assets/cover.png" alt="Siemens Wincc on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Windows 10/11 Download</h2>

<p align="center">
  <a href="https://devzhu1987.github.io/siemens-wincc/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Siemens Wincc

Siemens WinCC is SCADA software from Siemens for visualizing and operating industrial processes on Windows. It connects to PLCs and field devices, logs process data, and gives plant operators screens for monitoring and control.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 Pro 64-bit (1909) | Windows 11 Pro 64-bit |
| CPU | 2.5 GHz dual-core | 3.0 GHz quad-core or better |
| RAM | 8 GB | 16 GB or more |
| Network | 100 Mbit Ethernet adapter | Gigabit Ethernet, isolated automation network |
| Storage | 50 GB free on system drive | SSD with 100 GB free plus data archive volume |
| Runtime | WinCC RT Advanced single station | WinCC Professional with redundant server pair |

## Recipes

### Recipe 1: Create a new single-user project

Set up a fresh project bound to one engineering station.

1. Open WinCC Explorer and click **File > New Project**.
2. Choose **Single-user project**, name it, and pick a storage folder.
3. Select the target WinCC RT version in the project wizard and confirm.
4. Right-click **Computer** and set the station name to match the Windows hostname.

**Gotcha:** The station name must equal the Windows computer name, or the runtime refuses to start with an "unknown computer" error.

### Recipe 2: Connect tags to a Siemens S7 PLC

Pull live process values from an S7 controller into WinCC.

1. In WinCC Explorer, right-click **Tag Management** and choose **Add New Driver > SIMATIC S7-1200, S7-1500 Channel**.
2. Right-click the added connection and open **Connection Parameters**.
3. Enter the PLC IP address, rack and slot, then click **Test Connection**.
4. Right-click **Tags** under the connection and create tags with the PLC data types and addresses.

**Gotcha:** Optimized block access in the TIA Portal PLC hides absolute addresses; use symbolic tags or disable optimized access for the referenced DB.

### Recipe 3: Design a process screen with faceplates

Build an operator screen that reuses standard control faceplates.

1. Right-click **Graphics Designer** and create a new picture (PDL file).
2. Drag a faceplate from the **Object Palette** onto the canvas, or open the **Faceplate Designer** to make one.
3. Bind faceplate properties to the tags created in Recipe 2 via the **Properties > Tag Connections** pane.
4. Save the PDL and assign it as the start picture under **Runtime > Start Picture**.

**Gotcha:** Faceplate instance tags stored in a user-defined structure need matching structure definitions in Tag Management, or bindings silently show zero.

### Recipe 4: Configure alarm logging

Route discrete and analog alarms into the central alarm log.

1. Open **Alarm Logging** in WinCC Explorer and create an alarm log if none exists.
2. In the **Analog Alarms** editor, define limit values (high, low, tolerance) per process tag.
3. Set message class, acknowledgement type, and display duration for each alarm.
4. Open **Alarm Control** and enable the alarm window in the runtime picture.
​
**Gotcha:** Analog alarm limits evaluated on a tag whose quality is bad will not fire; check the quality and substitute value settings first.

### Recipe 5: Archive tag values to the historian

Record production data for later trend and report use.

1. In WinCC Explorer, open **Tag Logging** and create a process value archive.
2. Click **Add Timer** and define a cyclic archive cycle (for example 1 second) or an event-driven trigger.
3. Right-click the archive and choose **Add New Tag**, then link it to a tag from Tag Management.
4. Open **Trend Control** in Graphics Designer and point it at the archive.

**Gotcha:** Archive segment size is set per archive and too-small segments cause very frequent segment changes; size the archive before commissioning.

### Recipe 6: Publish the project to the Web Navigator
​
Let a remote client view runtime screens in a browser.

1. Install the **WinCC Web Navigator** server component on the engineering station.
2. Open **Web Navigator** in WinCC Explorer and assign users under the **User Administrator**.
3. Configure the Web server port and enable HTTPS in the WinCC Web settings.
4. Load the project into the Web Navigator client and start the runtime.

**Gotcha:** The Web Navigator server and runtime must run on the same PC unless the client-server setup is configured explicitly; otherwise clients see a blank page.

## FAQ

### Can WinCC run alongside TIA Portal on the same PC?
Yes, provided the WinCC version matches the TIA Portal WinCC channel (for example WinCC Professional with TIA Portal V17). Mixing versions is not supported.

### What file types does WinCC use for its projects?
The main project folder contains an MCP file (WinCC project database), PDL files for pictures, and CSV or proprietary files for tags and archives. Do not edit these outside WinCC.

### How do I open a project made on another computer?
Use **Open** in WinCC Explorer and browse to the MCP file, or use the **Project Duplicator** to transfer the project with all dependencies to the target machine.

### Does WinCC require a license dongle?
Runtime and engineering licenses are software-based, stored on a Siemens dongle or on a license server (Automation License Manager). Without a valid license, runtime runs in demo mode.

## Notes

Siemens WinCC is a trademark of Siemens AG. All product names and screenshots belong to their respective owners. Version behavior differs between WinCC Advanced, Comfort, and Professional editions; consult Siemens documentation for your exact release.

<!-- m:6911f5e476 -->

