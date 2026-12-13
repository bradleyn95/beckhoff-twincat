<h1 align="center">Beckhoff Twincat - PLC and Motion Control IDE on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-ea580c?style=flat&labelColor=161b22" alt="Release 2026"></p>

<p align="center"><i>Beckhoff Twincat - PLC programming, motion control, EtherCAT configuration, TwinSAFE</i></p>

<p align="center"><img src="./assets/cover.png" alt="Beckhoff Twincat on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ One-Click Setup</h2>

<p align="center">
  <a href="https://bradleyn95.github.io/beckhoff-twincat/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Beckhoff Twincat
​
TwinCAT 3 is Beckhoff Automation's Windows engineering suite for programming PLCs, configuring EtherCAT I/O, and commissioning motion control from a single IDE built on Visual Studio. It targets the company's own industrial PCs and embedded controllers as well as supported third-party hardware.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or better |
| RAM | 8 GB | 16 GB |
| Network | One Ethernet NIC | Dedicated NIC for EtherCAT |
| Storage | 20 GB free | SSD with 50 GB free |
| Product-specific | TwinCAT 3 XAE build 4024 or later | Latest 4026 build with Team Server |

## Recipes

### Recipe 1: Create a PLC project and link it to an EtherCAT terminal

Start a new standard PLC solution and map a real I/O channel to a variable.

1. Open TwinCAT XAE, then choose File > New > Project and pick the TwinCAT Projects template.
2. In Solution Explorer, right-click PLC and select Add New Item > Standard PLC Project.
3. Under I/O > Devices, right-click and choose Scan Devices to detect the EtherCAT master and terminals.
4. Expand the terminal node in the PLC instance tree, right-click the channel, and choose Change Link to bind it to your declared variable.
​
**Gotcha:** Scanning devices overwrites the I/O tree in the current solution, so save a backup .tszip before you scan on a live machine.

### Recipe 2: Activate a configuration and switch the target to Run mode

Push your compiled project to the controller and put the PLC into execution.
​
1. Set the target under TwinCAT > Change Target System and enter the AMS Net ID of the controller.
2. Click Build > Build Solution and resolve any compiler errors in the Error List.
3. Choose TwinCAT > Activate Configuration and confirm the restart prompt.
4. Set the TwinCAT system to Run in the taskbar tray icon, then log in to the PLC runtime.

**Gotcha:** Activating a configuration restarts the runtime, so any unsaved retain variables not marked persistent will be lost.

### Recipe 3: Add a PTP motion axis in NC and jog it

Configure a point-to-point axis and verify motor movement before writing motion logic.

1. Right-click Motion > NC Task and choose Add New Item > NC PTP Axis.
2. Link the axis to the drive terminal under the Axis > Settings > Link tab.
3. Open the Online tab for the axis, click Set, then Enable to bring the axis into operation.
4. Use the jog buttons in the Online tab to move the axis a short distance in each direction.

**Gotcha:** The axis will not enable if the drive reports a hardware fault or the soft limits are set inside the current position.

### Recipe 4: Record a scope trace of a cyclic variable

Capture a fast signal with the TwinCAT Scope to diagnose a timing problem.
​
1. Add a Scope View to the solution via Add New Item > TwinCAT Measurement > Scope View.
2. Drag the PLC variable you want to watch from the PLC instance tree into the chart.
3. Set the sampling rate and record duration in the channel properties.
4. Click Record in the Scope toolbar, trigger your machine sequence, then stop and inspect the trace.

**Gotcha:** Scope sampling competes with the real-time task, so a rate faster than the task cycle produces misleading interpolation.

### Recipe 5: Export a library and reuse it in another project

Package your function blocks into a .library file for a second machine project.

1. In the PLC project, right-click the folder holding your POUs and choose Save as Library.
2. Name the library, set a version, and save the .library file to a shared folder.
3. In the second project, right-click References and choose Add Library > Browse to select the file.
4. Rebuild the solution and confirm the referenced POUs resolve without namespace errors.

**Gotcha:** Changing a library's version breaks an existing reference until you update it manually under References.

### Recipe 6: Save and restore a full project archive

Produce a portable archive that preserves all project settings for another engineer.

1. Choose File > Save All, then Project > Archive to open the archive dialog.
2. Select the solution, tick Include TwinCAT project data, and set the save path.
3. Name the .tszip file and click OK to generate the archive.
4. To restore, choose File > Open and select the .tszip; TwinCAT extracts it to a new folder.

**Gotcha:** An archive taken while the target is in Run mode captures live values, so activate and log out first if you need a clean state.

## FAQ

### Why does my EtherCAT master show as "PreOp" after activation?

The master stays in PreOp when one or more slaves fail to reach Op, usually because of a missing ESI file, a cabling fault, or a mismatched terminal configuration. Check the EtherCAT diagnostics tab for the first slave that reports an error.

### How do I move a TwinCAT 2 project into TwinCAT 3?

Open the TwinCAT 2 .pro file in the TwinCAT 3 XAE through File > Open, then let the import wizard convert the PLC project. Motion and I/O configuration need to be rebuilt manually because the object model changed.

### What is the difference between the XAE and XAR installers?

XAE is the full engineering environment with the Visual Studio shell, while XAR installs only the runtime on a target controller. Install XAR on production IPCs to avoid pulling a full IDE onto the machine.

### Can I run TwinCAT on a virtual machine?

Yes, on a hypervisor that exposes a dedicated physical NIC to the VM for EtherCAT. Shared or bridged virtual NICs add latency and will not sustain a deterministic cycle.

## Notes

TwinCAT, EtherCAT, and TwinSAFE are trademarks of Beckhoff Automation GmbH. This page is an independent guide and is not affiliated with or endorsed by Beckhoff. Feature availability depends on the installed TwinCAT build and the licensed level.

<!-- m:e206af4247 -->

