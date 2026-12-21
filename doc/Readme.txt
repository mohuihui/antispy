AntiSpy is a free Windows toolkit for detecting and removing malware, including
rootkits. Its kernel-mode driver helps you find hidden processes, files, and
kernel modules that other security tools may miss.

You can inspect and remove user-mode and kernel-mode hooks, analyze changes to
kernel code, and restore the original instructions.

Warning

Use AntiSpy at your own risk. I cannot be held responsible for any errors or
negligence related to its use.

*************************************************************************************

Acknowledgments

Thank you to everyone who has helped improve AntiSpy by sharing feedback and
suggestions. Special thanks go to quark, xanax, EP_X0FF, STRELiTZIA, and Petra
(in no particular order).

*************************************************************************************

Contact and Support

You can reach me at zhenfei.mzf@gmail.com.

1. If you're having trouble with your system, I'll be happy to help free of charge.
2. If you have ideas for future versions of AntiSpy, I'd love to hear them.
3. If AntiSpy crashes or causes a blue screen in Windows, please send me the
   corresponding crash dump.

*************************************************************************************

Default Colors

Process Manager
    Red      Hidden processes
    Black    Microsoft processes
    Blue     Non-Microsoft processes
    Orange   Microsoft processes with non-Microsoft modules loaded

File Manager
    Red      System files and folders
    Gray     Hidden files and folders
    Black    Other files and folders

General
    Purple   Unsigned modules
    Red      Hidden objects or hooks
    Black    Microsoft modules
    Blue     Non-Microsoft modules

*************************************************************************************

Default Hotkeys

    Ctrl + Alt + Shift + A    Show the main AntiSpy window.

For the selected process

    Ctrl + Alt + Shift + M    Show loaded modules.
    Ctrl + Alt + Shift + T    Show threads.
    Ctrl + Alt + Shift + H    Show open handles.
    Ctrl + Alt + Shift + W    Show windows.
    Ctrl + Alt + Shift + E    Show memory regions.
    Ctrl + Alt + Shift + O    Show registered hotkeys.
    Ctrl + Alt + Shift + P    Show privileges.
    Ctrl + Alt + Shift + I    Show timers.

*************************************************************************************

Features

Process Manager
    - View details about running processes and threads.
    - Detect hidden processes, threads, and modules.
    - Terminate, suspend, or resume processes and threads.
    - Inspect and manage handles, windows, and memory regions for each process.
    - View and manage process hotkeys, privileges, and timers.
    - Detect and remove inline hooks and hooks in the import address table (IAT) and
      export address table (EAT).
    - Detect and revert code patches.
    - Inject DLLs and dump process memory.
    - Create minidumps and full process dumps for debugging.

Kernel Module Viewer
    - View each module's base address, size, and driver object.
    - Detect hidden kernel modules.
    - Unload kernel modules.
    - Dump kernel module images from memory.
    - View driver service details.
    - Delete driver files and their associated service entries in the registry.

Hook Detector
    - Detect and remove hooks in the System Service Descriptor Table (SSDT) and the
      shadow SSDT.
    - Detect and remove hooks in the SYSENTER and INT 0x2E system call paths.
    - Check file system and keyboard drivers for hooks and restore the original
      dispatch routines.
    - Detect and remove inline, IAT, and EAT hooks in kernel modules.
    - Detect and revert patches to kernel code.
    - Find and remove global and thread-specific Windows message hooks.
    - Detect and remove hooks in the callbacks for kernel object types.
    - View the Interrupt Descriptor Table (IDT).

Other Kernel Information
    - View and remove kernel notification callbacks.
    - View filter drivers for disks, volumes, keyboards, and network adapters.
    - Inspect I/O timers, deferred procedure call (DPC) timers, and system threads.

Registry Manager
    - View and edit the Windows registry.
    - Analyze live registry hives to detect hidden entries.

File Manager
    - View file names, sizes, and attributes.
    - Detect hidden files.
    - View and delete locked files and folders.

Service Manager
    - View details about Windows services.
    - Start, stop, or restart services.
    - Change the startup type of individual services.

Autorun Manager
    - List programs and services that run automatically at startup or sign-in.
    - Enable, disable, or permanently delete startup entries.

Network Viewer
    - View active TCP connections and UDP endpoints.
    - View and remove Internet Explorer add-ons and context menu entries.
    - List Winsock layered service providers (LSPs).
    - View and edit the hosts file.

Other Tools
    - Hex editor - View and edit user-mode process memory (ring 3) and kernel memory
      (ring 0).
    - Disassembler - Disassemble code in process and kernel memory using an
      OllyDbg-style interface.

Settings
    - Customize the colors AntiSpy uses to highlight items in the interface.

*************************************************************************************

Change Log

V1.9 (2013-07-13)

    New features
    1. Added tools to list and repair file associations.
    2. Added a view of Image File Execution Options (IFEO) hijacks.
    3. Added a list of installed input method editors (IMEs).
    4. Added protection against screen capture.
    5. Added an option to restore the default hosts file.

    Fixes
    1. Fixed several bugs.

V1.8 (2013-06-28)

    New features
    1. Added a search tool for process handles.
    2. Added support for importing registry data.
    3. Added the Registry Unlocker tool.
    4. Added a tool to repair Winsock layered service providers (LSPs).
    5. Added a Self-Defense option to protect AntiSpy.
    6. Added a tool to check and repair the master boot record (MBR).
    7. Added advanced tools to force a restart and repair Windows Safe Mode.

    Changes and fixes
    1. Fixed a bug that could cause a blue screen in Windows.
    2. Changed the default hotkeys.
    3. Improved the user interface.

V1.7 (2013-06-02)

    New features
    1. Added an option in File Manager to search for file names online.
    2. Added tools to calculate and compare MD5 and SHA-1 hashes in File Manager.
    3. Updated Registry Manager to accept abbreviated key names such as HKCU for
       HKEY_CURRENT_USER.
    4. Added options to view and remove Internet Explorer add-ons and context
       menu entries.
    5. Added the Tools tab.
    6. Expanded the list of startup entries AntiSpy can detect and added options
       to enable or disable them.

    Changes and fixes
    1. Fixed a bug that could cause a blue screen in Windows.
    2. Fixed a bug that caused AntiSpy to display a blank window on some
       Windows 8 systems.
    3. Improved the user interface.

V1.6 (2013-05-16)

    New features
    1. Added the Network tab.
    2. Added a viewer and editor for the hosts file.
    3. Added a list of active network connections.
    4. Added a list of Winsock layered service providers (LSPs).

    Fixes
    1. Fixed several bugs.

V1.5 (2013-04-28)

    New features
    1. Added File Manager.
    2. Added options to customize display colors.
    3. Updated Process Manager to show when each process started.

    Changes and fixes
    1. Fixed a bug that caused AntiSpy to display a blank window on some
       computers. Thanks to EP_X0FF for the feedback and testing.
    2. Improved how AntiSpy displays Windows message hooks.
    3. Improved the user interface.
    4. Fixed several other bugs.

V1.4 (2013-03-30)

    New features
    1. Made the main window resizable.
    2. Added registry hive analysis to Registry Manager.
    3. Added the Config tab.
    4. Added a lower pane that lists modules loaded by the selected process.
    5. Added tooltips that show details about each process.
    6. Added hotkeys to view process modules, threads, handles, and other details.
    7. Added Quick Position to the Registry tab for fast access to registry keys.
    8. Added the Find command to the Registry tab.
    9. Added a hex editor to the Process Memory dialog.

    Changes and fixes
    1. Fixed several bugs.
    2. Improved the user interface.

V1.3 (2013-03-18)

    New features
    1. Added support for editing REG_BINARY registry values.
    2. Added options to rename registry keys and values.
    3. Added an option in the Process Modules dialog to unload a module and
       delete its file.
    4. Added DLL injection to Process Manager.

    Changes and fixes
    1. Improved detection of SSDT hooks.
    2. Improved Registry Manager.
    3. Improved the process tree view.
    4. Corrected several translation errors in the English version.
    5. Improved the user interface.

V1.2 (2013-03-06)

    New features
    1. Added a tree view that shows parent and child processes.
    2. Added an option to terminate an entire process tree.

    Fixes
    1. Fixed several bugs.

V1.1 (2013-02-25)

    New features
    1. Added a scanner for process hooks.
    2. Added a detailed view of each process.
    3. Added an option to create memory dumps for debugging.

    Changes and fixes
    1. Improved online search.
    2. Improved how the kernel driver opens files.
    3. Fixed two bugs that could cause a blue screen in Windows.
    4. Improved the user interface.

V1.0 (2013-01-16)

    1. Released the first version of AntiSpy.
