# RadoHook

A small user-mode **inline hook engine** for Windows, written in C++ (x86 and x64), plus a demo that
uses it to log window creation in another process.

This is an educational prototype: it shows the whole chain - create a process suspended, inject a
DLL into it, overwrite a function prologue with an absolute jump, log the call, and call the original
function through.

## Projects

| Project | What it is |
|---|---|
| `RadoHook/` | static library: `createHook`, [`removeHook`](RadoHook/HookEngine.cpp), [`restoreOriginFun`](RadoHook/HookEngine.cpp), [`restoreHook`](RadoHook/HookEngine.cpp) and the `CallOriginFun` helper |
| `HookPerformer/` | DLL that installs the hook on `DLL_PROCESS_ATTACH` and removes it on detach; logs every call |
| `SpyCreateWindow/` | console driver: starts a target executable suspended, injects `HookPerformer.dll`, resumes it and waits |

## How it works

`HookEngine` overwrites the first 16 bytes of the target function with an absolute jump:

- `VirtualProtect` makes the prologue writable.
- The original 16 bytes are copied into the engine's map.
- An absolute `jmp` is written (`FF 25` form: `jmp qword ptr [rip+disp32]` on x64, `FF 25` with an
  absolute pointer on x86), followed by the address of the replacement.
- The old page protection is restored.

To call the original function, the replacement uses `CallOriginFun`: the engine swaps the original
prologue back, calls the function, and reinstalls the hook afterwards. `removeHook` restores the
prologue and drops the bookkeeping.

The demo hooks `NtUserCreateWindowEx` from `win32u.dll` (Windows 10/11; on older systems the export
lives in `user32.dll`) and writes the window class and title to the report file. `SendMessageA/W` and
`OpenFile` hooks are present but commented out.

```
SpyCreateWindow.exe target.exe [report_dir]
   CreateProcessW(target, CREATE_SUSPENDED, REPORT_FILE_PATH=...)
   VirtualAllocEx + WriteProcessMemory + CreateRemoteThread(LoadLibraryW("HookPerformer.dll"))
   ResumeThread, WaitForSingleObject
       HookPerformer!DllMain:
           hook NtUserCreateWindowEx -> myNtUserCreateWindowEx
           log "NtUserCreateWindowEx - plstrClassName: ..., plstrWindowName: ..."
           CallOriginFun(...) -> original NtUserCreateWindowEx
   report: <report_dir>\apiCallsReport.txt, <report_dir>\logOutput.txt
```

## Build

Open `Hooks.sln` in Visual Studio. Build the static library first (the DLL links
`RadoHook_x32.lib` / `RadoHook_x64.lib` through `#pragma comment`), then `HookPerformer` and
`SpyCreateWindow`. Build both architectures if you want to handle both x86 and x64 targets.

## Run

```
SpyCreateWindow.exe C:\Path\To\target.exe reports
```

`HookPerformer.dll` must be in the working directory (the driver loads it by name) and must match the
target's architecture. The target is created with `CREATE_SUSPENDED`, so the hook is in place before
its first instruction runs.

## Limits

- **Prototype, not a framework.** It copies a fixed 16-byte block and does not relocate instructions;
  a function whose prologue cannot be replaced wholesale will not survive the hook.
- **Not thread-safe.** `CallOriginFun` temporarily restores the original prologue, so another thread
  calling the same function at that moment runs the original instead of the hook. There is no
  per-thread redirection and no trampoline.
- **One hook per function.** Re-hooking an already hooked function is not handled.
- **Undocumented target.** `NtUserCreateWindowEx` is not a stable API and its address/prototype can
  change between Windows versions.
- **Classic injection.** `CreateRemoteThread` + `LoadLibraryW` is a well-known pattern; EDR and AV
  products will flag it. Use it only on machines you own.
- Fixed 1000-byte log buffers; no error handling if allocation fails.

## License

MIT. See [LICENSE](LICENSE).
