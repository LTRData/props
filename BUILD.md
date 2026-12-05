# Using and validating the shared property sheets

## Build ownership

There is no standalone solution, project, makefile or test suite in this repository. A property sheet takes effect when imported by a consuming Visual C++ project. Build and validation must therefore be performed in the context of that consumer, with its actual configuration and dependencies.

Install the Visual Studio C++ toolset, SDK/WDK, CRT and associated utilities required by the selected consumer. These dependencies and any compiled support libraries are not distributed here.

## Example consumer layout

For projects using the sibling-relative paths, arrange the checkouts as follows:

```text
src/
  props/
  include/
  libsrc/
  rawcopy/
  lib/       separately supplied libraries, only if required
```

[include](https://github.com/LTRData/include) contains shared headers and inline definitions; [libsrc](https://github.com/LTRData/libsrc) provides selected non-inline implementations. Some consumers use prebuilt support libraries instead. Record the revisions of the relevant repositories and the provenance and architecture of any separately supplied binaries.

The current [rawcopy.vcxproj](https://github.com/LTRData/rawcopy/blob/master/rawcopy.vcxproj) imports winstrct.props, dbglibs.props and its local Properties.props, in that order, in Debug configurations. Its Release configurations use a maintainer-specific signing import instead of dbglibs.props. The project directly compiles three libsrc helpers and defines NO_WINSTRCT_LIB_IMPORT in its local property sheet.

For example, from a Visual Studio Developer Command Prompt with the required x64 v143 tools, Windows SDK 10.0.19041.0 and consumer dependencies installed, run in the rawcopy checkout:

```bat
msbuild rawcopy.sln /m /p:Configuration=Debug /p:Platform=x64
```

This checks one concrete consumer of the common property sheets, not all sheets. The command corresponds to a checked-in configuration; it is not evidence that a build has been executed.

## Import and evaluate

Use Visual Studio Property Manager or the appropriate conditional PropertySheets import group. For example:

```xml
<ImportGroup Label="PropertySheets">
  <Import Project="..\props\winstrct.props" />
</ImportGroup>
```

The project's import path is distinct from paths defined by the imported sheet. The latter must resolve correctly for the consuming build, including the platform-specific library directory. Other consumers retain parent-directory imports or maintainer-specific absolute paths. For example, fdf and strarc have historical layouts and WDK-related imports. Inspect and arrange the actual paths before building; do not assume merely cloning props makes them buildable.

Review the expanded import structure with the consumer project and intended configuration. For the rawcopy example:

```bat
msbuild rawcopy.vcxproj /pp:rawcopy.Debug.x64.expanded.xml /p:Configuration=Debug /p:Platform=x64
```

The preprocessed XML shows the imported definitions and their order; it is not a fully evaluated list of final compiler and linker options. Inspect the evaluated settings in Visual Studio or the actual compiler/linker invocations in an MSBuild diagnostic log or binary log. Use diagnostic options supported by the installed MSBuild version. Keep generated logs and expanded projects outside commits, and review them for private paths or environment data before sharing.

Check `$(PlatformTarget)`, `$(Platform)`, toolset and SDK variables, inherited metadata, and the actual resolved library files. Do not assume that x64, amd64, Win32 and i386 are interchangeable directory names.

## Historical configurations

- WDK 7 sheets refer to `C:\WINDDK\7600.16385.1`, older STL headers and VC/Windows SDK paths. Some require SDK 7.1A paths or properties. Preserve the intended include and library ordering when arranging the historical environment.
- Architecture/OS-specific WDK sheets select particular CRT compatibility objects. Use the actual target architecture and corresponding import libraries. The x86 Windows 2000 and XP sheets invoke editbin after linking; arrange the matching tool and inspect the resulting PE metadata.
- clrpure.props requires a toolset supporting pure managed C++ and CorFlags.exe at SDK40ToolsPath for non-library outputs. A modern compiler is not automatically a replacement for this configuration.
- Some sheets disable manifests, exception handling or buffer security checks. These are legacy exceptions; do not copy them into modern configurations merely to obtain a successful build.
- Maintainer-specific signing imports and release credentials are outside this repository. Do not fabricate credentials or bypass a production signing process. Use a permitted development configuration or report the missing dependency.

## Validation checklist

For a proposed change, identify all known affected importers and the specific configurations tested. Check resolved include/library paths, actual toolset flags, preprocessor definitions, CRT selection, target machine, linker flags and inherited post-build commands.

Run affected consumer builds where the required tools and dependencies are available. For legacy outputs, inspect imports, machine type, subsystem/OS version and other relevant PE or CLR metadata (for example with dumpbin or the appropriate SDK utilities). Test on an isolated representative target OS if claiming runtime compatibility. A successful link or edited subsystem version does not prove that the binary runs on that OS.

Report exact commands, consumer and sheet revisions, toolchain versions, build and runtime results, warnings and unverified targets. Do not claim that XML parsing or one consumer build validates every historical sheet.

## Shared checkouts

The committed .gitattributes uses `* text=auto`. Preserve existing encodings and avoid incidental normalization. When the same physical checkout is accessed from Windows and Linux/FreeBSD, inspect `git ls-files --eol` and `git diff --summary`. If needed for that filesystem, optional checkout-local settings are:

```sh
git config --local core.fileMode false
git config --local core.autocrlf input
```

Disabling file mode tracking is appropriate only where executable bits are unreliable or not meaningful. Preserve genuine local edits before rewriting any working files. The companion libsrc repository separately enforces LF in the working tree.
