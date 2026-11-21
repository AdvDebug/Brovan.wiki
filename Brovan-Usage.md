# Commands and General Usage

This page focuses on the command-line interface and the interactive shell exposed by the current build. The exact command set can vary slightly between builds, so the `help` command is the safest way to discover what is available in your copy, as this page might not be updated every time a new command is changed/added.

## Basic syntax

```text
Brovan [options] <path-to-binary> [program arguments...]
```

Everything before the binary path is treated as a Brovan option. Everything after the binary path is passed to the emulated program as-is.

## CLI options

Options that take a value accept both `--option=value` and `--option value`. The **Setting** column is the matching key in `settings.json` (see [Settings file](#settings-file)).

### General

| Option | Setting | Meaning |
| --- | --- | --- |
| `-h`, `--help` | | Show the built-in help text. |
| `-c`, `--command <commands>` | | Run shell commands directly, separated by `;`. Without it, Brovan stops at the interactive shell and waits for `start`. |
| `-s`, `--silent` | `log.silent` | Only show output coming from the emulated program. |
| `-q`, `--quick` | `backend.quick` | Quick mode, which uses less memory on large binaries. Currently always on. |
| `--cwd <dir>` | | Folder the emulated program starts in. Defaults to the folder of the binary. |
| `--guest-cmdline <string>` | | Command line for the emulated program, without `argv[0]`, used instead of the trailing arguments. `--cwd` and `--guest-cmdline` also accept `base64:<value>`, so quotes and spaces survive. |

### Backend and speed

| Option | Setting | Meaning |
| --- | --- | --- |
| `--backend=<unicorn\|whp\|kvm>` | `backend.kind` | Emulation backend. `unicorn` (the default) runs on every host. `whp` (Windows Hypervisor Platform, Windows only) and `kvm` (Linux only) run guest code on the real CPU and are much faster. |
| `--cores=<n>` | `backend.cores` | Guest threads a hypervisor backend runs at once, from 0 to 4096. `0` (the default) picks the host's logical processors minus one. |
| `--no-smp` | `backend.smp` | Run guest threads one at a time on a hypervisor backend, through the cooperative scheduler. |
| `--no-guest-kernel` | `backend.guest-kernel` | Send every system call to the host, even those a hypervisor backend can serve inside the guest. |
| `--no-hooks` | `backend.hooks` | Run without instrumentation hooks, except for some essential ones. Most speed, least visibility. |
| `--jit-cache[=<dir>]` | `jit.cache`, `jit.cache-dir` | Reuse a persisted Unicorn code cache, so a program does not translate itself again on every launch. On by default, in `.jitcache` next to Brovan. |
| `--no-jit-cache` | `jit.cache` | Do not read or write the code cache. |
| `--jit-cache-stats` | `jit.stats` | Print code cache statistics when the emulated program exits. |
| `--low-memory=<level>` | `platform.low-memory` | Trade speed for a smaller footprint: `off` (the default), `minimal`, `medium`, `high` or `aggressive`. Each step shrinks the caches and pools further and tells the program the machine has less memory. |
| `--render-scale=<0.25-1>` | `graphics.render-scale` | Android only. Fraction of the window the program renders at. Below 1 its render targets get smaller and the display scales the result back up. |

### Network

| Option | Setting | Meaning |
| --- | --- | --- |
| `--net=<none\|loopback\|full>` | `net.mode` | Host networking policy. `loopback` (the default) allows this computer only. |
| `--net-allow=<ip>` | `net.allow` | Allow one IPv4 or IPv6 address on top of the policy. Repeat it to allow more. |

### Setup

These options do their job and exit without running a program.

| Option | Meaning |
| --- | --- |
| `--install-dxvk[=<tag>]` | Download a DXVK release into the emulated `System32` and `SysWOW64`. Direct3D 8 to 11 programs are translated to Vulkan through it. Defaults to the newest release; pass a tag such as `v2.7.1` to pin one. |
| `--install-windows` | Extract the system libraries, registry hives and the other `C:\Windows` files Brovan needs from Windows installation media, then install the Visual C++ runtimes. Linux and Android hosts need this, because they have no Windows files of their own. |
| `--windows-iso <path>` | The ISO, `install.wim` or `install.esd` for `--install-windows`, or a direct URL to one. |
| `--windows-image <n>` | Edition index inside the installation image. Defaults to 1. |
| `--accept-windows-license` | Skip the license prompt. Using the extracted files needs a valid Windows license. |
| `--install-runtimes` | Download only the Visual C++ runtimes into `WindowsLibs`. Useful when the Windows system files are already in place. |

### Examples

```text
Brovan sample.exe
Brovan --backend=whp -c "start;exit" C:\Games\Game\Game.exe
Brovan -c "start;showinstrs;run" sample.exe
Brovan -c "syscall trace on;start;syscall export calls.json json;exit" sample.exe
Brovan --net=none -s sample.elf
Brovan --install-dxvk
Brovan --install-windows --windows-iso ~/Downloads/Win11.iso
```

## Settings file

On its first start Brovan writes `settings.json` next to itself, with a comment above each key. Every option in the **Setting** column above can be set there, so you do not have to pass it each time. `graphics.relax-vulkan`, which claims the core Vulkan features nothing stands in for, has no command-line option and is set only there.

A setting can also come from an environment variable named `BROVAN_` plus the key in capitals, with `.` and `-` written as `_`. For example, `BROVAN_BACKEND_KIND=whp` picks the WHP backend.

When the same setting is given more than once, the command line wins over the environment variable, which wins over `settings.json`.

## Interactive shell overview

After the emulator starts, Brovan exposes an interactive command shell. A practical workflow is:

1. `start` to initialize the emulator.
2. `modules`, `regions`, or `bininfo` to inspect the loaded program.
3. `hexdump`, `disasm`, or `findstr` to inspect memory.
4. `bp` and `watch` to control execution.
5. `step`, `stepover`, `run`, and `continue` to drive execution.
6. `dumpregs`, `threads`, `handles`, `syscall`, and `calltrace` to inspect runtime state.

## Core shell commands (not all)

| Command | Aliases | What it does |
| --- | --- | --- |
| `help [command]` | `?`, `commands` | Show available commands or details for one command. |
| `start` |  | Initialize the emulator instance. |
| `run` |  | Run the current thread using the scheduler. |
| `continue` | `c`, `cont` | Resume emulation from the current instruction pointer. |
| `step` |  | Execute a single instruction. |
| `stepover` |  | Step over a call instruction. |
| `clear` | `cls` | Clear the console output. |
| `exit` | `quit` | Exit the emulator. |
| `showinstrs [module_name\|start-end]` |  | Enable instruction tracing, optionally filtered. |
| `hideinstrs` |  | Disable instruction tracing. |
| `dumpconsole` |  | Dump the current console output. |
| `dumpregs` |  | Print register state. |
| `debug` |  | Toggle debug mode. |
| `set <register> <value>` |  | Set a register value. |
| `get <register>` |  | Read a register value. |
| `modules` |  | List loaded modules. |
| `regions` |  | List mapped memory regions. |
| `hexdump <address> <size>` |  | Dump memory as hex and ASCII. |
| `disasm <address> <size>` |  | Disassemble memory at the given address. |
| `findstr <text> [ascii\|utf16] [max-results]` |  | Find ASCII/UTF-16 strings in mapped memory. |
| `map <address> <size>` |  | Map memory at an address. Use `0` for auto. |
| `memwrite <addr> <hex-bytes\|file_path>` |  | Write bytes or assembled instruction bytes. |
| `gpatch <addr> <hex-bytes\|file_path>` |  | Apply a ghost patch. |
| `parse_struct <address> <struct_name>` |  | Parse and display a Windows structure. |
| `write_struct [address] <struct_name> <field=value&...>` |  | Write a Windows structure to memory. |
| `bininfo [summary\|functions\|exports\|imports\|sections\|dotnet]` | `binaryinfo` | Show parsed binary metadata. |
| `checkprot <address>` |  | Show memory protection for an address. |
| `ldrplog <address>\|off\|once` |  | Decode internal ntdll loader log calls. |
| `snap` |  | Take an emulator snapshot. |
| `restore` |  | Restore the last snapshot. |
| `funcmon <address\|symbol> [cc] [arg_types...]` |  | Monitor function enter/leave with parameters. |
| `pcap <on\|off\|status> [path]` | `netdump`, `capture` | Dump emulated network traffic to a pcap file. |

## Command families

### Breakpoints

```text
bp <add|del|list|clear>
```

Common forms:

```text
bp add <address> [condition]
bp del <address>
bp list
bp clear
```

Alias: `break`

### Watchpoints

```text
watch <add|del|list|clear>
```

Common forms:

```text
watch add <read|write|fetch|access> <address> [size]
watch del <id>
watch list
watch clear
```

Alias: `wp`

### Threads

```text
threads <list|info|switch|suspend|resume|kill|priority|rename|regs>
```

Alias: `thread`, `t`

Common forms:

```text
threads info <tid|current>
threads regs <tid|current>
threads switch <tid>
threads suspend <tid|current|all>
threads resume <tid|current|all>
threads kill <tid|current|all> [exit_code]
threads priority <tid|current> <0-31>
threads rename <tid|current> <name>
```

### Handles and file descriptors

```text
handles <list|info|refs|inspect|close|flags|access|target|dup|set|setraw>
```

Aliases: `handle`, `fds`, `fd`

Common forms:

```text
handles info <handle|fd>
handles refs <handle|fd>
handles inspect <handle|fd>
handles close <handle|fd> [force]
handles flags <handle|fd> <inherit|protect|cloexec|nonblock> <on|off>
handles access <windows_handle> <mask|AccessMaskName[|...]>
handles target <target_handle|fd> <source_handle|fd> [copyattrs]
handles dup <source_handle|fd> [minimum_fd] [copyattrs]
handles path <handle|fd> <new_path>
handles offset <handle|fd> <offset>
handles setraw <handle|fd> <field_or_property> <value>
handles set <handle|fd> <field> <value>
```

### Syscalls

```text
syscall <list|last|failed|tid|name|contains|export|clear|trace|rule|rules>
```

Alias: `syscalls`

Common forms:

```text
syscall trace [on|off]
syscall tid <id> [count]
syscall name <text> [count]
syscall number <nr> [count]
syscall rip <address> [count]
syscall contains <text> [count]
syscall info <sequence>
syscall export <path> [json|csv|txt]
syscall rule add <name|number> <allow|deny|modify> [options]
syscall rule remove <id|name>
```

### Call tracing and stack inspection

```text
calltrace <on|off|clear|list|depth>
callstack [thread_id] [max_frames]
```

Aliases: `calltrace` → `ct`, `callstack` → `bt`

### Function monitoring

```text
funcmon <address|symbol> [cc] [arg_types...]
```

Useful companion forms:

```text
funcmon del <address|symbol>
funcmon clear
funcmon help
```

### Pcap capture

```text
pcap <on|off|status> [path]
```

Examples:

```text
pcap on out.pcap
pcap status
pcap off
```

## Address and symbol syntax

Brovan uses the same address parser across most commands that accept addresses, breakpoints, watches, function monitors, memory tools, and similar actions.

### Numeric input

- `123456` → parsed as decimal
- `0x1E240` → parsed as hexadecimal

Bare hex without the `0x` prefix is not treated as hex, so use `0x` when you want to enter an address in hex.

### Symbol and module syntax

Brovan can also resolve several symbol-style forms:

- `module!export`  
  Resolves an exported function inside a loaded PE module.
- `module!export+0x20`  
  Resolves an export and adds an offset.
- `module+0x1234`  
  Resolves a module base plus an offset.
- `module#Sections!.text`  
  Resolves the virtual address of a section.
- `module#OptionalHeader!ImageBase`  
  Resolves a field inside the module’s optional header.
- `module#DataDirectory!Import`  
  Resolves a data directory entry by name.
- `module#DataDirectory!12`  
  Resolves a data directory entry by index.

Symbol lookups are case-insensitive.

### Built-in base names

These names can also be used as address bases:

- `PEB` / `_PEB`
- `TEB` / `_TEB`
- `ProcessParams` / `RTL_USER_PROCESS_PARAMETERS` / `_RTL_USER_PROCESS_PARAMETERS`
- `KUSER_SHARED_DATA` / `KUSER`

Examples:

```text
hexdump PEB 0x100
disasm ntdll.dll!RtlAllocateHeap 0x80
bp add kernel32.dll!CreateFileW
funcmon ntdll.dll!NtOpenFile
watch add write 0x401000 0x10
```

## Notes

- Use `help` first when you are unsure about a command.
- Brovan options must come before the target binary path.
- Everything after the binary path is passed to the emulated program unchanged.
- Network behavior is controlled by policy. `--net=none` is the safest choice for unknown samples.
- `--command/-c` is useful for scripting repeatable sessions, especially when you want to combine startup, tracing, and execution into one run.