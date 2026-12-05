# Shared property sheet architecture

## Scope and dependencies

This repository is a collection of reusable Visual C++/MSBuild property sheets. It supplies build configuration, not application code, compiled libraries, SDKs or a standalone build orchestrator.

```text
Consuming .vcxproj (configuration and platform)
  |-- shared props/ sheets
  |-- project-specific settings and other imports
  +-- evaluated compiler/linker/post-build configuration
        |-- Windows SDK, WDK, CRT and toolchain
        |-- consumer sources and include/ headers
        +-- selected libsrc/ sources or matching libraries
```

[include](https://github.com/LTRData/include) and [libsrc](https://github.com/LTRData/libsrc) form the WinStructured header and non-inline implementation collection. The sheets can help consumers locate those dependencies but do not build or version them. The consuming project owns the toolset, target, source selection, build and release process.

## Configuration groups

| Group | Sheets and responsibilities |
| --- | --- |
| Common WinStructured settings | winstrct.props: shared header/library paths, warning level 4, warnings as errors and warning 4201 exception |
| Specific linking adjustments | dbglibs.props: excludes msvcrt.lib from default libraries; compexch32.props: adds compexch.lib |
| Historical environment | wdk7.props: WDK 7/STL70 paths, macros, disabled exceptions and msvcprt.lib; wdk7_libs.props: library paths and CRT warning macro; wdk7_secondary.props: STL60 headers, x64 path variables and CRT name mappings |
| Target-specific CRT compatibility | wdk7_w2k_x86.props, wdk7_wxp_x86.props, wdk7_wnet_x86.props, wdk7_wnet_x64.props: fixed target-specific CRT objects and associated compatibility settings |
| Historical compiler settings | vs2013_sse.props: no enhanced instruction-set extensions, default runtime checks, disabled buffer security checks |
| Historical managed output | clrpure.props: pure managed C++ and pure IL output, reference-linking behavior and post-build CorFlags |

These groups describe the actual settings, not a recommended universal import sequence. Sheets are selected and composed by consumers; they do not form one predefined configuration matrix.

## Composition and inheritance

Import order and conditions determine the meaning of a sheet. Later assignments may override earlier ones; explicit references to previous values or inherited item metadata preserve or extend those settings. For example:

- winstrct.props appends to IncludePath and preserves inherited AdditionalLibraryDirectories, but assigns warning settings and DisableSpecificWarnings directly.
- wdk7.props prepends historical paths and retains previous IncludePath and LibraryPath; wdk7_secondary.props replaces LibraryPath with its specified paths.
- compexch32.props extends AdditionalDependencies, while dbglibs.props sets IgnoreSpecificDefaultLibraries directly.
- clrpure.props and wdk7_wxp_x86.props include inherited post-build Command text; wdk7_w2k_x86.props specifies its own command.

These differences can be intentional. Do not mechanically add or remove inheritance markers, reorder imports or consolidate the files without checking the resulting consumer behavior. Empty XML elements may also affect evaluation and should not be assumed harmless.

## Legacy interface boundaries

The historical sheets preserve configurations designed around older Windows and CRT interfaces, not necessarily contemporary compiler defaults. CRT objects, calling conventions, STL headers, include precedence, compiler flags and final PE/CLR metadata interact. Keep target-specific selections local to the intended configuration.

Some legacy choices reduce protections or change output metadata. Document why a particular compatibility exception is required and its effect on the generated binary. Neither the file name, an old minimum version, a successful link nor an editbin/CorFlags command establishes runtime support. New or modern configurations should not inherit those exceptions without a specific reason.

## Consumer examples

rawcopy imports common WinStructured settings in all its checked-in configurations and dbglibs.props in Debug. fdf imports historical WDK settings, an architecture-specific compatibility sheet and vs2013_sse.props. strarc uses WDK compatibility imports for selected Release configurations. Their layouts and toolsets differ; consult the actual project files rather than inferring a uniform setup.

Shared changes belong here when they are genuinely common. Application-specific options and signing stay with the consumer. Maintain coordination with affected projects, documenting compatibility effects and the validation available for each.
