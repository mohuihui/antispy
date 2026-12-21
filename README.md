# AntiSpy

![avatar](icon/icon.ico)

English | [简体中文](./README-CN.md)

## Overview

AntiSpy is a free Windows toolkit for detecting and removing malware, including rootkits. Its kernel-mode driver helps you find hidden processes, files, and kernel modules that other security tools may miss.

You can inspect and remove user-mode and kernel-mode hooks, analyze changes to kernel code, and restore the original instructions.

## Development Environment

* **IDE** — Visual Studio 2008
* **User interface** — Microsoft Foundation Classes (MFC)
* **Driver development** — Windows Driver Kit (WDK) 7600
* **Third-party library** — Codejock Toolkit Pro

## Project Structure

```text
AntiSpy_Root_Dir
├── LICENSE
├── README.md
├── doc                             (Documentation and release notes)
│   ├── Readme.txt
│   └── 说明.txt
├── icon
│   └── icon.ico
├── src
│   ├── Antispy                     (Main AntiSpy project)
│   │   ├── Common                  (Shared headers and data structures for the application and driver)
│   │   ├── SpyHunter               (MFC application)
│   │   ├── SpyHunter.sln           (Visual Studio 2008 solution)
│   │   └── SpyHunterDrv            (Kernel-mode driver)
│   └── ResourceEncrypt             (Resource encryption tool)
│       ├── ResourceEncrypt         (Encrypts the driver and other resources)
│       ├── ResourceEncrypt.sln     (Visual Studio 2008 solution)
│       └── clear.bat
└── tools
    ├── ResourceEncrypt.exe
    └── TestTools.exe               (Utility for testing AntiSpy features)
```

## Features

### Process Manager

* View details about running processes and threads.
* Detect hidden processes, threads, and modules.
* Terminate, suspend, or resume processes and threads.
* Inspect and manage handles, windows, and memory regions for each process.
* View and manage process hotkeys, privileges, and timers.
* Detect and remove inline hooks and hooks in the import address table (IAT) and export address table (EAT).
* Detect and revert code patches.
* Inject DLLs and dump process memory.
* Create minidumps and full process dumps for debugging.

### Kernel Module Viewer

* View each module's base address, size, and driver object.
* Detect hidden kernel modules.
* Unload kernel modules.
* Dump kernel module images from memory.
* View driver service details.
* Delete driver files and their associated service entries in the registry.

### Hook Detector

* Detect and remove hooks in the System Service Descriptor Table (SSDT) and the shadow SSDT.
* Detect and remove hooks in the `SYSENTER` and `INT 0x2E` system call paths.
* Check file system and keyboard drivers for hooks and restore the original dispatch routines.
* Detect and remove inline, IAT, and EAT hooks in kernel modules.
* Detect and revert patches to kernel code.
* Find and remove global and thread-specific Windows message hooks.
* Detect and remove hooks in the callbacks for kernel object types.
* View the Interrupt Descriptor Table (IDT).

### Other Kernel Information

* View and remove kernel notification callbacks.
* View filter drivers for disks, volumes, keyboards, and network adapters.
* Inspect I/O timers, deferred procedure call (DPC) timers, and system threads.

### Registry Manager

* View and edit the Windows registry.
* Analyze live registry hives to detect hidden entries.

### File Manager

* View file names, sizes, and attributes.
* Detect hidden files.
* View and delete locked files and folders.

### Service Manager

* View details about Windows services.
* Start, stop, or restart services.
* Change the startup type of individual services.

### Autorun Manager

* List programs and services that run automatically at startup or sign-in.
* Enable, disable, or permanently delete startup entries.

### Network Viewer

* View active TCP connections and UDP endpoints.
* View and remove Internet Explorer add-ons and context menu entries.
* List Winsock layered service providers (LSPs).
* View and edit the `hosts` file.

### Other Tools

* **Hex editor** — View and edit user-mode process memory (ring 3) and kernel memory (ring 0).
* **Disassembler** — Disassemble code in process and kernel memory using an OllyDbg-style interface.

### Settings

* Customize the colors AntiSpy uses to highlight items in the interface.

## Screenshots

**Process Tree**

![AntiSpy showing running processes in a tree view](images/process_tree.png)

**Process Menu**

![Context menu for a selected process](images/process_menu.png)

**Network Viewer**

![Network connections in AntiSpy](images/network.png)

**File Manager**

![Files and folders in the AntiSpy file manager](images/file_manager.png)

**Autorun Manager**

![Windows startup entries in AntiSpy](images/autorun.png)

## Contact

If you have questions or suggestions about AntiSpy, email me at <zhenfei.mzf@gmail.com>.

## License

Copyright (c) 2010–2027 zhenfei.mzf@gmail.com. All rights reserved.

AntiSpy is licensed under the Mulan PSL v1.
You can use this software according to the terms and conditions of the Mulan PSL v1.
You may obtain a copy of Mulan PSL v1 at:

    http://license.coscl.org.cn/MulanPSL

THIS SOFTWARE IS PROVIDED ON AN "AS IS" BASIS, WITHOUT WARRANTIES OF ANY KIND, EITHER
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO NON-INFRINGEMENT, MERCHANTABILITY OR
FIT FOR A PARTICULAR PURPOSE.
See the Mulan PSL v1 for more details.
