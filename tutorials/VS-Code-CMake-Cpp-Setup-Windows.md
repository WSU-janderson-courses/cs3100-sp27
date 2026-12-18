# VS Code, CMake, and C++ on Windows

This guide builds and debugs a **native Windows** CMake project in VS Code. It uses **MSVC** as the installation example. If you already have a working Windows GCC toolchain, you can use it instead; see [Using an existing GCC installation](#using-an-existing-gcc-installation).

> **For CS 3100:** The class demonstrations use GCC in WSL. MSVC may give different warnings and error messages, and a program that relies on compiler-specific behavior may behave differently. If matching the class environment matters, use the separate [WSL/Linux guide](VS%20Code%20CMake%20C%2B%2B%20Setup%20-%20WSL%20and%20Linux.md).

## 1. Install VS Code and its extensions

1. Install [Visual Studio Code for Windows](https://code.visualstudio.com/download).
2. Open **Extensions** (`Ctrl+Shift+X`) and install these Microsoft extensions:
   - **C/C++** (`ms-vscode.cpptools`): IntelliSense and C++ debugging.
   - **CMake Tools** (`ms-vscode.cmake-tools`): CMake configuration, building, and launching.

You do **not** need the full Visual Studio IDE to use VS Code.

## 2. Check whether you already have a C++ compiler

Open **PowerShell**. To check for GCC's C++ compiler, run:

```powershell
g++ --version
where.exe g++
```

If those commands succeed, note the path. This must be a **Windows** GCC installation (for example, MSYS2/MinGW-w64) for this guide. GCC installed in Ubuntu/WSL belongs to the other guide. `g++` is a better check than `gcc`, because it specifically verifies the C++ compiler.

MSVC's `cl.exe` often does **not** work in ordinary PowerShell, even when MSVC is installed. Search the Start menu for **Developer Command Prompt for Visual Studio**, open it, and run:

```bat
cl
```

Seeing the Microsoft C/C++ compiler version and a message about missing source files means MSVC is available. If the shortcut is missing or `cl` is not recognized there, install or modify the C++ build tools as described next.

If both compilers are installed, choose **one** for the project in VS Code. The steps below assume MSVC.

## 3. Install MSVC if needed

1. Download **Build Tools for Visual Studio** from [Microsoft's Visual Studio downloads page](https://visualstudio.microsoft.com/downloads/) (under *Tools for Visual Studio*). If you already have Visual Studio, you can instead open **Visual Studio Installer** and modify its installation.
2. Select the **Desktop development with C++** workload. Keep its MSVC x64/x86 build tools and Windows SDK components selected.
3. When installation finishes, open a **new** Developer Command Prompt and run `cl` again.

If you already have working Windows GCC, you can skip MSVC installation. VS Code's CMake Tools will need to detect and select that GCC kit instead.

## 4. Check for or install CMake

In a **new** PowerShell window, run:

```powershell
cmake --version
```

If it prints a version, you can continue. Otherwise download the Windows x64 installer from [cmake.org/download](https://cmake.org/download/). During installation, choose the option to **add CMake to PATH**. Close and reopen PowerShell and VS Code, then check `cmake --version` again.

> Some Visual Studio installations include CMake. You do not need a second copy if `cmake --version` already works in the environment you will use.

## 5. Open and configure a project

1. In VS Code, choose **File → Open Folder** and select the folder containing the project's top-level `CMakeLists.txt`. Do not open only a `.cpp` file.
2. Open the Command Palette (`Ctrl+Shift+P`) and run **CMake: Configure**.
3. If prompted for a **kit**, select a Windows **Visual Studio/MSVC x64** kit. If using Windows GCC, select its **GCC** kit instead. If CMake Tools asks whether it should provide IntelliSense configuration to C/C++, allow it.
4. Select **Debug** as the CMake build variant using **CMake: Select Variant**, if the project uses kits and variants. If the project supplies `CMakePresets.json`, select its intended **configure preset** and **build preset** instead. The options displayed depend on how the project is configured.

CMake Tools might automatically configure when you open the folder. You can still run **CMake: Configure** when you change the selected kit or preset.

## 6. Build and debug

1. Run **CMake: Build** from the Command Palette (or press `F7`). Inspect the **Output** panel's CMake/Build output if it fails.
2. If the project has multiple executables, choose the program under the **Launch** entry in the CMake Tools sidebar, or run **CMake: Set Launch/Debug Target**. This must be an executable created by `add_executable(...)`.
3. Click in the margin next to a source line to set a breakpoint.
4. Run **CMake: Debug** from the Command Palette. VS Code should stop at the breakpoint, where you can inspect variables and step through the program. Use the CMake Tools **Launch** control to run without the debugger.

For an ordinary CMake executable, CMake Tools can debug without a custom `.vscode/launch.json` or `.vscode/tasks.json`. If the program needs command-line arguments, input files, or a special working directory, configure those separately.

## Quick test project

Create a folder named `hello-cmake` with these two files and open **the folder** in VS Code.

**`CMakeLists.txt`**

```cmake
cmake_minimum_required(VERSION 3.20...3.28)
project(HelloCMake LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(hello main.cpp)
```

**`main.cpp`**

```cpp
#include <iostream>

int main() {
    int x = 10;
    int y = 20; // Set a breakpoint here.
    std::cout << x + y << '\n';
    return 0;
}
```

Run **CMake: Configure**, **CMake: Build**, select the `hello` launch target, then **CMake: Debug**. The program should print `30` when it runs to completion.

## Using an existing GCC installation

If `g++ --version` works in Windows PowerShell, you may use that compiler rather than installing MSVC. For debugging, make sure the *same Windows toolchain* also has a usable debugger (`gdb --version`) and any build program required by its CMake generator (for example, Ninja). Select the GCC kit and a Debug variant in CMake Tools. See VS Code's [MinGW-w64 setup guide](https://code.visualstudio.com/docs/cpp/config-mingw) if you need to install a full Windows GCC toolchain.

An existing `g++` executable does not by itself guarantee that its debugger, build tool, and environment are set up correctly. Avoid switching an existing CMake build directory between MSVC and GCC: choose **CMake: Delete Cache and Reconfigure**, or use separate build directories.

## If something fails

| Symptom | Check |
| --- | --- |
| `cmake` is not recognized | Reopen the terminal after installation; check the installer’s PATH choice and run `cmake --version`. |
| `cl` is not recognized | Run it in a **Developer Command Prompt**, then verify the C++ workload in Visual Studio Installer. |
| No kit is listed | Run **CMake: Scan for Kits**; verify the compiler installation, then run **CMake: Select a Kit**. |
| Wrong compiler or incompatible cached configuration | Select the intended kit and run **CMake: Delete Cache and Reconfigure**. |
| Breakpoints do not bind or variables are hard to inspect | Verify that the active variant/preset builds **Debug**, then rebuild and start **CMake: Debug**. |
| The wrong program starts | Change the **Launch/Debug Target** to the intended executable. |

## References

- [VS Code: CMake quick start](https://code.visualstudio.com/docs/cpp/cmake-quickstart)
- [VS Code: configure C++ with MSVC](https://code.visualstudio.com/docs/cpp/config-msvc)
- [Microsoft: install C++ support](https://learn.microsoft.com/en-us/cpp/build/vscpp-step-0-installation)
- [Microsoft CMake Tools: launching and debugging](https://github.com/microsoft/vscode-cmake-tools/blob/main/docs/debug-launch.md)
- [CMake downloads](https://cmake.org/download/)
