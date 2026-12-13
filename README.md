<h1 align="center">Vector Canalyzer - CAN LIN FlexRay Ethernet Bus Analysis Tool on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0a7ea4?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Vector Canalyzer - CAN bus analyzer, LIN decode, FlexRay trace, Ethernet logging</i></p>

<p align="center"><img src="./assets/cover.png" alt="Vector Canalyzer on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Download Button</h2>

<p align="center">
  <a href="https://app-green-stone1998.github.io/vector-canalyzer/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Vector Canalyzer

Vector Canalyzer is a Windows bus analysis application from Vector Informatik for decoding and logging CAN, LIN, FlexRay and Ethernet traffic. It provides signal, trace and logging views for inspecting in-vehicle network communication during development, testing and diagnostics.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or higher |
| RAM | 8 GB | 16 GB or more |
| Network | USB 2.0 port for VN interface | USB 3.0 port, Gigabit Ethernet for Ethernet capture |
| Storage | 10 GB free for install and logs | SSD with 50 GB free for trace and log files |
| Hardware | Vector VN interface (VN1610, VN1630, etc.) | Vector VN interface matched to bus type under test |

## Recipes

### Recipe 1: Start a CAN trace on a connected channel

Capture live CAN frames to confirm traffic is present before deeper analysis.

1. Open the Configuration dialog from the main toolbar and select the CAN channel assigned to your VN interface.
2. Set the baud rate to match the target network and click OK.
3. Click the Start measurement button (F9) to begin capturing.
4. Open the Trace window to view frames as they arrive.

**Gotcha:** A mismatched baud rate shows constant error frames instead of data, so verify the network speed first.

### Recipe 2: Decode CAN signals using a DBC database

Map raw CAN frames to named signals so the Trace shows physical values.

1. Open the Database dialog from the Configuration menu.
2. Add your DBC file and assign it to the active CAN channel.
3. Return to the Trace window and confirm signals appear under each frame.
4. Add specific signals to the Signal window for live numeric display.

**Gotcha:** DBC signal scaling and byte order must match the ECU, or decoded values will be wrong even when frames look correct.

### Recipe 3: Record a measurement to an MDF log file

Save a capture session for later offline review and replay.

1. Open the Logging block settings in the Configuration dialog.
2. Set the output path and choose MDF4 as the log format.
3. Click Start measurement and let traffic record for the required duration.
4. Stop the measurement and confirm the log file exists at the target path.

**Gotcha:** Log files grow quickly on busy buses, so monitor free disk space during long recordings.
​
### Recipe 4: Replay a recorded log for offline analysis

Load a saved log and step through it as if the bus were live.

1. Switch the measurement mode to offline and select the MDF log file.
2. Assign the same database used during recording to the channel.
3. Start the measurement to feed frames from the log into the Trace.
4. Use the Trace filter to isolate frames by ID or signal.

**Gotcha:** Replaying without the original database loses signal decoding and leaves only raw frame bytes.

### Recipe 5: Filter the Trace to a single ECU or message ID

Reduce noise by showing only frames relevant to the current test.

1. Open the Trace window and click the filter icon.
2. Create a filter condition on the CAN ID column.
3. Enter the target ID range or the ECU-specific IDs.
4. Apply the filter and verify only matching frames remain visible.

**Gotcha:** Filters apply to the display only, so underlying logging blocks still record all traffic.

### Recipe 6: Capture and decode LIN frames

Analyze LIN scheduling and slave responses on a LIN network.

1. Open the Configuration dialog and enable the LIN channel with the correct baud rate.
2. Load the LDF database for the LIN cluster.
3. Start the measurement and open the Trace window.
4. Inspect header and response bytes per slave node in the decoded view.

**Gotcha:** LIN schedule tables must match the target cluster, or frames appear on unexpected slots.

## FAQ

### How do I switch between CAN and LIN channels in one configuration?

Open the Configuration dialog and enable each channel under its own hardware tab, then assign the matching database per channel. Both channels can capture in the same measurement.
​
### Why does my Trace window show raw bytes instead of signals?

No database is assigned to the active channel, or the DBC or LDF version differs from the ECU firmware. Reassign the correct file and restart the measurement.

### Can I run offline analysis and live capture at the same time?

No. A single measurement is either online or offline. Use two application instances or separate configurations to compare live traffic against a recorded log.

### Where are logging block output paths configured?

In the Logging block settings inside the Configuration dialog. The path, file name pattern and MDF version are set per logging block before the measurement starts.

## Notes

Vector, CANalyzer and related product names are trademarks of Vector Informatik GmbH. Feature availability and interface behavior depend on the installed CANalyzer version and licensed options. Refer to Vector documentation for version-specific details.

<!-- m:338c443071 -->
