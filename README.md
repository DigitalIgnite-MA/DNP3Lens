# DNP3Lens

**DNP3 for Windows** · Free tool by [DIGITAL IGNITE](https://www.di-morocco.com)

DNP3Lens lets you follow a DNP3 exchange from the link header to the point value. Use it as a master over TCP/IP to monitor an outstation, or paste a captured frame into the decoder for offline analysis.

[Download the latest Windows installer](../../releases/latest) · [All releases](../../releases) · [Quick start](#quick-start) · [Features](#features)

## Installation

**System requirements** — Windows 10 or 11 (64-bit).

1. Open the [latest release](../../releases/latest) and download the **DNP3Lens** file ending in `.msi` under **Assets**.
2. Run the installer and follow the prompts.
3. Open **DNP3Lens** from the Windows Start menu.

## Quick start

1. Open the **Frame decoder** and paste a DNP3 link frame or application fragment in hexadecimal.
2. For a link frame, inspect the header, CRCs and transport information.
3. For application data, review the application header and decoded objects. On responses, check the internal indications (IIN).
4. For a live test, configure the master and test outstation addresses, connect over TCP/IP and run an integrity poll.
5. Compare the values in the live point table with the decoded response. Check quality flags and timestamps where available.

**Working with equipment** — Controls can change physical outputs. Use a test outstation for control exercises.

## Features

| Function | What you can inspect or configure |
| --- | --- |
| **Polling** | Request an integrity poll, class data or events. Read selected objects by group, variation and index range. |
| **Live points** | Review binary and double-bit inputs, counters, frozen counters, analog values, outputs and octet strings with quality flags and timestamps. |
| **Unsolicited responses** | Receive and automatically confirm unsolicited updates from the outstation. |
| **Frame analysis** | Inspect link headers, CRCs, transport fields, application headers, internal indications and objects byte by byte. |
| **Reassembly** | Follow responses across multiple application fragments and transport segments. |
| **Offline decoding** | Paste a link frame or application fragment in hexadecimal for inspection. |

### Controls and station functions

- **Binary controls** — Review control relay output blocks (CROBs) for latch, pulse, close and trip operations.
- **Analog outputs** — Group 41 supports 16-bit and 32-bit integers, single-precision floats and double-precision values.
- **Control modes** — Select-before-operate, direct operate and direct operate without acknowledgment.
- **Station functions** — LAN and non-LAN time synchronization, class assignment, counter freezing, unsolicited response settings, restart indications and warm or cold restart.

## About DIGITAL IGNITE

DIGITAL IGNITE develops software for substation automation, energy management and industrial cybersecurity.

Other free protocol tools from DIGITAL IGNITE include **ModbusLens** (Modbus TCP), **IEC850Lens** (IEC 61850), and **IEC104Lens** (IEC 60870-5-104).

[Website](https://www.di-morocco.com) · [contact@di-morocco.com](mailto:contact@di-morocco.com) · [LinkedIn](https://www.linkedin.com/company/digitignite/) · [YouTube](https://www.youtube.com/@DIGITALIGNITE-MA)

---

© 2026 DIGITAL IGNITE. All rights reserved.
