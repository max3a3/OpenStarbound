# Toolchain files

`toolchains/` contains two CMake toolchain files. They are not used directly by
the top-level project build; they are chainloaded from vcpkg triplets (see
[triplets.md](./triplets.md)), so they configure how dependencies are compiled.

| File | Target | Compiler |
| --- | --- | --- |
| `linux-clang.cmake` | Linux | Clang (`/usr/bin/clang`, `/usr/bin/clang++`) |
| `x64-win-llvm.cmake` | Windows x64 | clang-cl (LLVM), with `lld-link`, `llvm-lib`, `ml64`, `rc.exe`, `mt.exe` |

## What a toolchain file is

CMake reads a toolchain file before project configuration to set compilers,
system name, flags and target properties. vcpkg exposes
`VCPKG_CHAINLOAD_TOOLCHAIN_FILE` for exactly this: vcpkg keeps its own triplet
logic, then chainloads a project-provided toolchain for compiler details. The
triplets that do so are:

```cmake
# triplets/x64-linux-mixed-clang.cmake and arm64-linux-mixed-clang.cmake
set(VCPKG_CHAINLOAD_TOOLCHAIN_FILE ${CMAKE_CURRENT_LIST_DIR}/../toolchains/linux-clang.cmake)

# triplets/x64-windows-mixed-md-clang.cmake
set(VCPKG_CHAINLOAD_TOOLCHAIN_FILE ${CMAKE_CURRENT_LIST_DIR}/../toolchains/x64-win-llvm.cmake)
```

## `linux-clang.cmake`

```cmake
include($ENV{VCPKG_ROOT}/scripts/toolchains/linux.cmake)

set(CMAKE_C_COMPILER "/usr/bin/clang")
set(CMAKE_CXX_COMPILER "/usr/bin/clang++")
```

- Starts from vcpkg's own Linux toolchain, so all of vcpkg's Linux defaults
  (system name, linker setup, flags) come first.
- Then hardcodes the Clang binaries at `/usr/bin/clang` and `/usr/bin/clang++`.
- Requires `VCPKG_ROOT` to be set in the environment; if it is not, the
  `include()` fails.
- Requires Clang to be installed at exactly those paths; a Clang elsewhere on
  `PATH` is ignored.
- Used by the two `*-linux-mixed-clang` triplets, i.e. the
  `linux-release-clang` and `linux-arm-release-clang` presets.

Note that the project's own CMake presets also set
`CMAKE_C_COMPILER=clang` / `CMAKE_CXX_COMPILER=clang++` for Clang presets. This
toolchain is specifically about how vcpkg builds the dependencies, not about
compiling OpenStarbound itself.

## `x64-win-llvm.cmake`

A much larger clang-cl toolchain for Windows x64. Key parts:

### Options

```cmake
option(VCPKG_USE_COMPILER_FOR_LINKAGE "Invoke the compiler for linking instead of the linker" OFF)
option(VCPKG_USE_LTO "Enable full LTO for release builds" OFF)
```

When `VCPKG_USE_COMPILER_FOR_LINKAGE` is on, it points CMake at
`Platform/Clang-CL-override.cmake`, `Platform/Clang-CL-C.cmake` and
`Platform/Clang-CL-CXX.cmake`. **Those files are not present in this
repository** (`toolchains/Platform/` does not exist), so that option is broken
as checked in. The default (`OFF`) path does not touch them.

When `VCPKG_USE_LTO` is on, release flags gain `-flto` and
`-fwhole-program-vtables`.

### Triplet round-trip

```cmake
function(get_vcpkg_triplet_variables)
  include("${CMAKE_CURRENT_LIST_DIR}/../triplets/${VCPKG_TARGET_TRIPLET}.cmake")
  set(VCPKG_CRT_LINKAGE "${VCPKG_CRT_LINKAGE}" PARENT_SCOPE)
endfunction()
```

The toolchain re-includes its own triplet just to read `VCPKG_CRT_LINKAGE`,
because the CRT setting decides `/MD` versus `/MT`. The comment in the file
warns that `PORT` is **not** defined at this point, so port-specific branches in
the triplet are not meaningful during this include.

### Definitions and flags

- `CMAKE_MSVC_DEBUG_INFORMATION_FORMAT` is `Embedded`.
- Windows defines: `WIN32`, `_WIN64` for x64, `_WIN32_WINNT=0x0A00`,
  `WINVER=0x0A00`, plus the usual MSVC deprecation/security macros
  (`_CRT_SECURE_NO_WARNINGS`, `_CRT_NONSTDC_NO_DEPRECATE`, `_FORCENAMELESSUNION`,
  etc.).
- `/WX-` is added at the end via `cmake_language(DEFER CALL ...)` to neutralize
  `/WX` or `-Werror` that ports add themselves.
- Architecture flags: `-mcrc32 -msse4.2 -maes -mpclmul`. For `x86` it adds
  `-m32 --target=i686-pc-windows-msvc`.
- `CMAKE_MSVC_RUNTIME_LIBRARY` is derived from `VCPKG_CRT_LINKAGE`; `/MD` or
  `/MT` is stored in `VCPKG_CRT_FLAG`.
- Debug info uses `/Z7 /Brepro` (the file notes that clang-cl only supports
  `/Z7`), charset is `/utf-8` unless disabled.

### Compiler discovery

```cmake
find_program(CLANG-CL_EXECUTBALE NAMES "clang-cl" "clang-cl.exe"
             PATHS ENV LLVMInstallDir PATH_SUFFIXES "bin" NO_DEFAULT_PATH)
find_program(CLANG-CL_EXECUTBALE NAMES "clang-cl" "clang-cl.exe"
             PATHS ENV LLVMInstallDir PATH_SUFFIXES "bin")
```

The variable name is misspelled (`EXECUTBALE`), but CMake does not care. If no
clang-cl is found it emits `SEND_ERROR` rather than `FATAL_ERROR` (deliberate,
per the comment, because it is a toolchain file). The LLVM `bin` directory is
prepended to `CMAKE_PROGRAM_PATH`.

### Tools

| CMake variable | Value |
| --- | --- |
| `CMAKE_C_COMPILER`, `CMAKE_CXX_COMPILER` | clang-cl |
| `CMAKE_AR` | `llvm-lib.exe` |
| `CMAKE_LINKER` | `lld-link.exe` |
| `CMAKE_ASM_MASM_COMPILER` | `ml64.exe` |
| `CMAKE_RC_COMPILER` | `rc.exe` |
| `CMAKE_MT` | `mt.exe` |

### Flag sets

Separate `CMAKE_C_FLAGS*` and `CMAKE_CXX_FLAGS*` are defined for Debug, Release,
MinSizeRel and RelWithDebInfo:

- C++ adds `/EHsc /GR`.
- Debug: `/Od /Ob0 /GS /RTC1 /FC` plus the debug CRT and `_DEBUG`.
- Release: `/O2 /Oi`, release CRT, `lld-link` (and LTO if enabled), `/DNDEBUG`.
- MinSizeRel: `/O1 /Oi /Ob1 /GS-`.
- RelWithDebInfo: `/O2 /Oi /Ob1 /GS-` with debug info.
- Executable/shared/module linker flags are set to `/INCREMENTAL:NO /Brepro`,
  with `/DEBUG`, `/OPT:REF`, `/OPT:ICF` per configuration.
- Resource compiler flags include `-c65001` and the Windows defines.

### try_compile and policies

The toolchain appends the vcpkg variables its flags depend on to
`CMAKE_TRY_COMPILE_PLATFORM_VARIABLES` so `try_compile` projects see the same
settings, then sets CMP0137, CMP0128, CMP0126, CMP0117, CMP0092, CMP0091,
CMP0012 to `NEW` (guarded by `if(POLICY ...)`).

Finally it unsets its temporary variables so they do not leak into the project.

## Using these files

Normally you never invoke them yourself: choose a preset such as
`linux-release-clang` or `windows-release`, and the matching triplet chainloads
the right toolchain. To build a dependency set manually:

```sh
# Linux Clang dependencies, from the source/ directory
VCPKG_ROOT=/path/to/vcpkg vcpkg install \
  --triplet x64-linux-mixed-clang \
  --overlay-triplets=../triplets

# Windows ClangCL dependencies (from a developer shell with LLVMInstallDir set)
vcpkg install --triplet x64-windows-mixed-md-clang --overlay-triplets=../triplets
```

The Windows triplet is release-only and expects the Visual C++ environment to
be loaded (`VCPKG_LOAD_VCVARS_ENV ON`), so run it from a suitable shell.

## Caveats

- `linux-clang.cmake` hardcodes `/usr/bin/clang`; other Clang installs need the
  file edited or a `PATH`-based toolchain.
- `x64-win-llvm.cmake` references `toolchains/Platform/Clang-CL-*.cmake` files
  that are missing from the repository; keep `VCPKG_USE_COMPILER_FOR_LINKAGE`
  off unless you add them.
- The `CLANG-CL_EXECUTBALE` name is a typo, harmless in CMake but confusing when
  grepping.
- `x64-win-llvm.cmake` re-includes its triplet; the triplet's `PORT`-specific
  blocks cannot work in that pass because `PORT` is undefined.
