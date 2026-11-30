<div align="center">

# Reclass Net Memory Editor – Advanced Structure Mapping & Memory Inspection Windows Desktop Client

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://hsandoval24400735.github.io/reclass-net-memory-editor/)

[![status](https://img.shields.io/badge/STATUS-STABLE-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![win](https://img.shields.io/badge/WIN-WIN_11-14b8a6?style=for-the-badge&labelColor=0d1117)]() [![rate](https://img.shields.io/badge/RATE-5.0%2F5-f59e0b?style=for-the-badge&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/PWSH-5.1%2B-2dd4bf?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Reclass Net is a Windows 10/11 desktop memory editor that attaches to live processes and reconstructs raw byte regions into structured, editable node trees. By reclassifying arbitrary addresses into typed fields, nested structures, pointer chains, and arrays, it gives reverse engineers and modders a precise map of undocumented layouts and runtime values. The application supports inline pointer resolution, class persistence for reuse across sessions, a native plugin host for custom node types, and runtime backend switching between native, helper, and kernel-assisted read paths. Value diffing and XML/JSON export round out the toolkit for analysts who need to capture, compare, and share reproducible structure definitions.

## 📋 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Live Node Tree Editor** — defines nested structs, unions, pointers, and arrays against a running address, with values edited in place and committed on field exit or `F2`.
- **Inline Pointer Resolution** — follows multi-level pointer chains as offsets are entered, resolving each level against the current module base without manual re-navigation.
- **Process Attach and Detach** — enumerates modules and PEB data from any process the current integrity level can open, with clean detach that leaves the target untouched.
- **Class Persistence** — saves node layouts to disk so a mapped structure can be reloaded against a fresh process instance after a restart or offset shift.
- **Native Plugin Host** — loads third-party node types and readers from the plugin directory at startup, extending the editor without modifying the core binary.
- **Runtime Backend Switching** — moves between native, kernel-assisted, and remote helper read paths at runtime to match target bitness and privilege level.
- **Value Diffing** — highlights fields that changed between snapshots, isolating counters, state flags, and entity values during live inspection.
- **Export Serializers** — writes node definitions to XML and JSON for consumption by external toolchains and reproducible structure archives.
- **Cross-Bitness Helper** — a 32-bit companion process allows a 64-bit host to inspect WoW64 targets without switching builds.
- **Snapshot and Restore** — captures the current node tree state and restores it against a re-attached process, preserving layout across sessions.

## How It Works

Reclass Net operates by attaching to a live Windows process and projecting a user-defined class model onto its raw memory. The application enumerates loaded modules and exposes the target's address space through a selectable read/write backend, then interprets bytes at any address according to the node tree you construct. Each node carries a type, an offset, and an optional pointer chain, so a flat buffer becomes a navigable hierarchy of structs, unions, arrays, and typed fields.

Attachment begins with process enumeration: Reclass Net lists running processes, their architecture, and their integrity level, and opens a handle to the selected target through the configured backend. Once attached, the module list and process environment block are read to establish base addresses, and every subsequent address can be expressed either as absolute or as module-relative, which keeps class definitions stable across address space layout randomization.

Memory access is routed through a pluggable backend layer. The native path performs direct reads and writes within the host's bitness; a 32-bit helper process handles cross-bitness inspection of WoW64 targets; a kernel-assisted path serves protected processes and high-volume scanning. Reads are batched and cached per refresh cycle, so expanding a large node tree does not multiply the number of system calls. Writes are issued on commit, when you leave a field or confirm an edit, rather than on every keystroke.

Pointer resolution is performed inline. When a node is declared as a pointer, Reclass Net dereferences it at read time and renders the pointee as a nested child, following multi-level chains automatically as offsets are typed. Invalid or null addresses are surfaced rather than silently collapsed, which makes it straightforward to spot a shifted offset after a target update.

Node definitions are first-class artifacts. A completed layout can be saved as a class file on disk, reloaded against a different process instance, and re-based against a new module address without rebuilding the tree. The bundled serializers emit node definitions as XML or JSON, allowing structure maps to be versioned, diffed, and consumed by external tooling. A native plugin host loads additional node types and readers from the plugin directory at startup, so custom field formats and alternative access paths integrate without modifying the core application.

Value diffing complements the node editor: snapshots of a node tree can be compared to highlight fields that changed between reads, isolating counters, state flags, and timers within an otherwise static structure. Combined with in-place editing, this gives a repeatable workflow for mapping an unknown structure, confirming field semantics, and persisting the result as a reusable definition.

## Compatibility

Reclass Net targets Windows 10 (1809 or later, 64-bit) and Windows 11 (22H2 or later). It runs as a native x64 desktop application and requires the WoW64 subsystem when inspecting 32-bit targets from a 64-bit host.

**Operating system support**

- Windows 10 1809 and later, 64-bit editions.
- Windows 11 22H2 and later.
- Windows Server SKUs are supported where the desktop experience and WoW64 are present.

**Hardware baseline**

- Dual-core x64 processor at 1.8 GHz minimum; quad-core at 3.0 GHz or faster recommended.
- 2 GB RAM minimum; 8 GB recommended, with 16 GB advised when inspecting large heaps.
- 150 MB storage for the installation plus plugin cache; 500 MB available for logs and saved classes.
- Display resolution of 1280x720 at 100% DPI minimum; 1920x1080 at 125% DPI on a single monitor recommended.

**Process and privilege model**

Reclass Net attaches to any process the current integrity level permits it to open. Same-integrity targets work under a standard user account. Elevated or protected targets require SeDebugPrivilege, which is available when the application is launched with administrative rights. The kernel-assisted backend additionally requires a signed driver and is subject to Secure Boot and code integrity policy on the host.

**Backend compatibility**

- **Native** reads at roughly 1.2 ms per 4 KB and supports targets matching the host bitness without elevation.
- **Helper32** reads at roughly 2.8 ms per 4 KB and enables cross-bitness inspection of WoW64 processes from a 64-bit host.
- **Kernel** reads at roughly 0.4 ms per 4 KB and supports both bitnesses without restriction, at the cost of driver load and elevated privileges.

Backend selection can be changed at runtime, though a change requires re-attaching to the target.

**Plugin and format interoperability**

The native plugin host loads DLLs from the plugin directory at startup and rejects plugins compiled against an incompatible node interface, logging the rejection at warn level. Saved class definitions under the local classes directory are process-agnostic and can be re-based against a new module address after attaching to a different process. Export serializers emit node definitions in XML and JSON for downstream tooling.

## FAQ

### Is Reclass Net capable of reloading a saved structure layout onto a different process instance?

Yes. Class definitions persisted under the local application data classes folder are process-agnostic. After attaching to a new PID, load the class and re-base it against the target module's base address; the node tree applies without re-authoring.

### Are edits applied to target memory immediately or deferred until commit?

Writes occur on commit, triggered when focus leaves the edited field or `F2` confirms the value. The auto-save interval governs only class files on disk and has no bearing on live target memory.

### How does the plugin host behave when a plugin was built against an older node interface?

Plugins compiled against an incompatible node interface are rejected at load time and recorded at `warn` level in the rolling log. Retain prior plugin binaries in the machine-wide plugin directory until a matching build is available for the current release.

### Can pointer chains be inspected level by level rather than as a resolved final value?

Enable `memory.followPointers` to resolve chains inline, or disable it to surface raw addresses at each hop. Intermediate levels can be expanded in the node editor to inspect null or invalid links directly.

### What distinguishes the native, helper32, and kernel backends in day-to-day use?

The native backend serves same-integrity targets at the lowest setup cost. The helper32 backend enables cross-bitness inspection of 32-bit processes from a 64-bit host. The kernel backend requires driver elevation and is intended for protected targets and high-volume scanning. Backend selection can be overridden per session without altering persisted settings.

### Does Reclass Net function as a debugger?

No. It is a live memory inspector and node-tree editor. Breakpoints, stack walking, and disassembly are outside its scope; it complements rather than replaces a debugger in a reverse-engineering toolchain.

### How are discovered layouts exported for use by external tooling?

The bundled serializers emit node definitions as XML or JSON through the export flag or the class menu. Exported trees are reproducible and can be re-imported into Reclass Net or consumed by downstream analysis pipelines.

### What should be done when a saved class resolves to zero after a target build update?

Re-read the initial offsets against a fresh module base, relocate the known field value using the memory search shortcut, correct the offsets in the node editor, and save the revised layout under a new name to preserve the prior definition for rollback.

## Disclaimer

Reclass Net is a diagnostic and structural-analysis instrument intended for legitimate reverse engineering, software research, compatibility testing, and modding of applications you own or are authorized to inspect. The tool operates by reclassifying raw process memory into custom node trees and does not itself alter application logic, inject code, or modify files on disk. All inspection and editing actions are performed at the discretion of the operator against targets they are entitled to examine.

Memory editing carries inherent risk. Writing values into a live process can destabilize the target application, corrupt in-memory state, invalidate save data, or trigger integrity checks embedded in the application. Reclass Net provides no safeguards against these outcomes and assumes no responsibility for data loss, application failure, or system instability arising from operator-directed edits. Use saved class definitions and value diffing to stage changes deliberately, and validate structural assumptions against a non-production copy of the target whenever possible.

Backend selection determines the privilege and access surface of the tool. The native and helper32 backends operate within the integrity level of the host process; the kernel backend requires loading a signed driver and elevates the access surface accordingly. Operators are responsible for confirming that driver loading, cross-process attachment, and memory access comply with the security policy, endpoint protection configuration, and acceptable-use terms of their environment. Kernel-assisted access should be reserved for research or test hosts where such access is explicitly sanctioned.

Reclass Net is provided as-is, without warranty of any kind, express or implied, including warranties of merchantability, fitness for a particular purpose, and non-infringement. The maintainers make no guarantee of compatibility with any specific application build, operating system revision, or plugin interface version. Structure layouts, pointer chains, and offsets discovered against one build may not resolve against another, and no support obligation attaches to stale class definitions or deprecated plugin ABIs.

Nothing in the tool's design or documentation constitutes authorization to inspect, modify, or interact with software in violation of its license, terms of service, or applicable law. Operators bear sole responsibility for ensuring their use of Reclass Net conforms to the agreements governing the software they examine and to the regulations of their jurisdiction. The maintainers disclaim liability for any use that fails to meet that standard.

## License

Reclass Net Memory Editor is distributed under the MIT License, a permissive open-source license that grants unrestricted use, modification, and redistribution of the software, including in closed-source and commercial contexts.

Under the terms of the MIT License, you may:

- Use Reclass Net Memory Editor for any purpose, personal or commercial, without royalty obligations.
- Modify the source code to adapt the node editor, plugin host, or backend readers to your own toolchain.
- Redistribute original or modified builds, provided the copyright notice and permission notice are preserved in all copies or substantial portions of the software.
- Sublicense and integrate the codebase into larger reverse-engineering or modding frameworks.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

Bundled plugin DLLs and third-party serializer components remain the property of their respective maintainers and may carry their own license terms; consult the accompanying notices in the plugin directory before redistribution.