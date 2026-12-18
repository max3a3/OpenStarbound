# vcpkg triplets

A **vcpkg triplet** describes the target platform and linkage model for a
dependency build: CPU architecture, operating system, C runtime, and whether
libraries are built static or dynamic. vcpkg picks one triplet per build, and
every port is configured against it.

OpenStarbound keeps its triplets in `triplets/`. They are not copied into vcpkg;
instead the CMake presets add this directory as a vcpkg overlay:

```json
"VCPKG_OVERLAY_TRIPLETS": "${sourceParentDir}/triplets"
```

(from the hidden `base` configure preset in `source/CMakePresets.json`), and each
preset selects one with `VCPKG_TARGET_TRIPLET`. Because overlay triplets are
looked up by name first, these files replace any same-named stock vcpkg triplet.

## Selection

| CMake preset | `VCPKG_TARGET_TRIPLET` |
| --- | --- |
| `windows-release`, `windows-release-ci`, `windows-release-VS2022` | `x64-windows-mixed-md-clang` |
| `linux-release` | `x64-linux-mixed` |
| `linux-arm-release` | `arm64-linux-mixed` |
| `linux-release-clang` | `x64-linux-mixed-clang` |
| `linux-arm-release-clang` | `arm64-linux-mixed-clang` |
| `macos-release` | `x64-osx-mixed` |
| `macos-arm-release` | `arm64-osx-mixed` |

`x64-windows-mixed-md.cmake` is not selected by any preset. However,
`scripts/ci/windows/files_client.txt` still copies
`build\windows-release\vcpkg_installed\x64-windows-mixed-md\bin\SDL3.pdb`, a path
that does not match the `x64-windows-mixed-md-clang` triplet the Windows preset
actually uses. That looks like a stale reference.

You can also select a triplet outside the presets with
`-DVCPKG_TARGET_TRIPLET=<name>` (or vcpkg's `--triplet` on the command line),
as long as `VCPKG_OVERLAY_TRIPLETS` points at this directory.

## Common shape

Every file starts with the same three settings:

```cmake
set(VCPKG_TARGET_ARCHITECTURE x64|arm64)
set(VCPKG_CRT_LINKAGE dynamic)
set(VCPKG_LIBRARY_LINKAGE static)
```

So the C runtime is always dynamically linked, while libraries are static by
default. The "mixed" part of the names refers to the per-port exceptions that
flip `VCPKG_LIBRARY_LINKAGE` to `dynamic`:

- Most Linux/macOS files: `discord-` ports (the arm64 Linux triplets omit this
  exception).
- Windows: `jemalloc`, `sdl`, `discord-` ports.

The `md` suffix on the Windows names reflects the dynamic CRT (`/MD`); the
Windows toolchain also maps `VCPKG_CRT_LINKAGE` to `CMAKE_MSVC_RUNTIME_LIBRARY`.

## Per-port tuning

Most files contain an `opus` block:

```cmake
if(PORT MATCHES "opus")
  string(CONCAT VCPKG_CMAKE_CONFIGURE_OPTIONS
    "-DOPUS_INSTALL_PKG_CONFIG_MODULE=OFF"
    ...
  )
endif()
```

It disables opus' pkg-config/CMake config modules, enables the float API and
approximate math, turns off the stack protector, disables the non-thread-safe
pseudostack, uses `alloca`, and disables tests. x64 triplets additionally enable
SSE/AVX/SSE4.1, while ARM triplets enable NEON. One detail worth knowing is that
`string(CONCAT)` joins the pieces with no separator, producing one long option
string rather than a CMake list of options.

## The files

### `x64-linux-mixed.cmake`

- Architecture `x64`, system `Linux`, static libraries, dynamic CRT.
- `discord-` ports are shared libraries.
- opus gets x86 SIMD flags.
- Used by the `linux-release` preset (default GCC build).

### `arm64-linux-mixed.cmake`

- Architecture `arm64`, system `Linux`.
- No `discord-` exception.
- opus gets ARM NEON flags.
- Used by `linux-arm-release`.

### `x64-linux-mixed-clang.cmake`

- Same as `x64-linux-mixed`, plus:
  ```cmake
  set(VCPKG_CHAINLOAD_TOOLCHAIN_FILE ${CMAKE_CURRENT_LIST_DIR}/../toolchains/linux-clang.cmake)
  ```
- That chainload swaps the compiler to Clang; see [toolchains.md](./toolchains.md).
- Used by `linux-release-clang`.

### `arm64-linux-mixed-clang.cmake`

- Same as `arm64-linux-mixed`, plus the same chainload of
  `toolchains/linux-clang.cmake`.
- Used by `linux-arm-release-clang`.

### `x64-osx-mixed.cmake`

- Architecture `x64`, system `Darwin`, `VCPKG_OSX_ARCHITECTURES x86_64`.
- `discord-` ports are shared libraries.
- opus gets x86 SIMD flags.
- Used by `macos-release`.

### `arm64-osx-mixed.cmake`

- Architecture `arm64`, system `Darwin`, `VCPKG_OSX_ARCHITECTURES arm64`.
- `discord-` ports are shared libraries.
- opus gets ARM NEON flags.
- Used by `macos-arm-release`.

### `x64-windows-mixed-md.cmake`

- Architecture `x64`, native Windows (no `VCPKG_CMAKE_SYSTEM_NAME`).
- `jemalloc`, `sdl` and `discord-` are shared libraries.
- opus gets x86 SIMD flags.
- Not referenced by any current preset.

### `x64-windows-mixed-md-clang.cmake`

The most involved file, used by all Windows presets.

- Architecture `x64`, dynamic CRT, static libraries, release-only builds
  (`VCPKG_BUILD_TYPE release`).
- Chainloads `toolchains/x64-win-llvm.cmake` and sets
  `VCPKG_LOAD_VCVARS_ENV ON`.
- Forces the `ClangCL` platform toolset when `VCPKG_PLATFORM_TOOLSET` is defined,
  and passes `LLVMInstallDir`, `LLVMToolsVersion`, `LLVM_PATH` and `VCPKG_ROOT`
  through to the port environment.
- Disables the architecture check and dumpbin checks:
  `VCPKG_POLICY_SKIP_ARCHITECTURE_CHECK`,
  `VCPKG_POLICY_SKIP_DUMPBIN_CHECKS`.
- `jemalloc`, `sdl` and `discord-` are shared libraries.
- opus gets x86 SIMD flags.
- A large guarded block (only when the vcpkg port variables and `CMD` are
  defined) locates `clang-cl` from `LLVM_PATH`, `LLVMInstallDir`, or
  `%ProgramFiles%\LLVM\bin`, prepends it to `PATH`, and fails with a clear error
  if no LLVM installation is found.
- Finally appends `-DCMAKE_POLICY_DEFAULT_CMP0012=NEW` (and CMP0056, 0091, 0092,
  0117, 0126, 0128, 0137) to `VCPKG_CMAKE_CONFIGURE_OPTIONS` so ports configure
  with modern CMake policy behaviour.

## Related documentation

- [toolchains.md](./toolchains.md) for the chainloaded compiler files.
- [github.md](./github.md) for the CI jobs that consume these presets.
- [cmake.md](./cmake.md) for the project's own CMake modules.
