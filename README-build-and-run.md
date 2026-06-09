# Building Julia (Debug Mode)

## Prerequisites

Build tools: `make`, `gcc`/`g++` (>= 7.1), `gfortran`, `python3`, `perl`, `cmake` (>= 3.4.3), `wget`/`curl`, `m4`, `awk`, `patch`

Install on Debian/Ubuntu:
```sh
sudo apt-get install build-essential libatomic1 python gfortran perl wget m4 cmake pkg-config curl
```

## Configuration

Create `Make.user` in the Julia source root:

```makefile
# Debug build — for studying/debugging the source code
FORCE_ASSERTIONS=1          # Enable assertions in Julia's C/C++ code
LLVM_ASSERTIONS=1           # Enable assertions in LLVM
LLVM_DEBUG=Symbols          # LLVM debug symbols (RelWithDebInfo)
CMAKE_GENERATOR=Ninja       # Faster LLVM build with Ninja
```

## Build

```sh
make -j$(nproc) debug
```

This builds Julia with `-O0 -ggdb2` (no optimization, full debug info) and produces the `julia-debug` binary.

## Run

```sh
./usr/bin/julia-debug
```

## Debug with GDB

```sh
gdb --args ./usr/bin/julia-debug
```

## Debug in VS Code

The `.vscode/` directory contains ready-to-use configurations:

### Launch (F5)

| Configuration | Description |
|---|---|
| **(gdb) Julia debug** | Launch `julia-debug` under GDB — set breakpoints and press F5 |
| **(gdb) Julia debug - run script** | Debug the current `.jl` file via `julia-debug` |

### Build (Ctrl+Shift+B)

- **Build Julia (debug)** — runs `make -j$(nproc) debug`
- **Build Julia (release)** — runs `make -j$(nproc)`

### IntelliSense

The `.vscode/c_cpp_properties.json` configures include paths for Julia's C/C++ source, LLVM headers, and sets `JL_DEBUG_BUILD` for accurate code navigation.

## Build outputs

| Artifact | Path |
|---|---|
| Executable | `usr/bin/julia-debug` |
| System image | `usr/lib/julia/sys-debug.so` |
| Internal library | `usr/lib/libjulia-internal-debug.so` |
| Codegen library | `usr/lib/libjulia-codegen-debug.so` |
| LLVM library | `usr/lib/libLLVM-18jl.so` |

## Release build

```sh
make -j$(nproc)             # default: release only
make -j$(nproc) all         # both debug + release
```
