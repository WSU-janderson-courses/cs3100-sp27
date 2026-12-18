# VS Code, CMake, and C++ in WSL or Linux

This guide uses **GCC (`g++`)**, **CMake**, and **GDB** inside Ubuntu. In WSL, VS Code's window runs on Windows while its project tools run in Ubuntu. This is the closest VS Code match to the GCC/WSL workflow used in CS 3100 class demonstrations.

The Ubuntu package and project steps also apply to a regular Ubuntu/Linux desktop; skip the WSL installation and connection steps there.

## 1. Set up WSL and VS Code

**On Windows:** Install [Visual Studio Code](https://code.visualstudio.com/download). In its Extensions view (`Ctrl+Shift+X`), install Microsoft's **WSL** extension (`ms-vscode-remote.remote-wsl`). You do not need a separate Linux GUI copy of VS Code inside WSL.

If WSL is already installed, open Ubuntu and continue. If it is not installed, open **PowerShell as Administrator** and run:

```powershell
wsl --install
```

Follow the prompts, restart if instructed, and launch Ubuntu once to finish setup and create your Linux user account. See [Microsoft's WSL installation instructions](https://learn.microsoft.com/en-us/windows/wsl/install) if installation differs on your Windows version.

**On a regular Linux desktop:** Install VS Code for Linux; the WSL extension and Windows installation steps do not apply.

## 2. Install the compiler, CMake, debugger, and build tools in Ubuntu

In the **Ubuntu terminal**, run:

```bash
sudo apt update
sudo apt install build-essential cmake gdb ninja-build
```

`build-essential` supplies `g++` and Make; `ninja-build` provides another build program CMake Tools can use. Confirm the tools are installed **in Ubuntu**:

```bash
g++ --version
cmake --version
gdb --version
ninja --version
```

Installing GCC only on Windows does not install it in Ubuntu, and vice versa.

## 3. Open the project through WSL

Keep repositories in your Linux home directory, for example `~/repos/`, so builds use Linux paths and tools. In the Ubuntu terminal:

```bash
cd ~/repos/my-project
code .
```

Replace `my-project` with a real project folder containing `CMakeLists.txt`. The new VS Code window should show **WSL: Ubuntu** or your distro name in its remote status area. Its integrated terminal should have a Linux prompt; `which g++` should normally show `/usr/bin/g++`.

If `code` is not found, verify that the Windows VS Code installation added its launcher to PATH. You can also open Windows VS Code, run **WSL: Connect to WSL** from the Command Palette, and then **File → Open Folder** to select the Linux project folder.

On a regular Linux desktop, open the project folder in your local VS Code window; `code .` works there if the VS Code launcher is on PATH.

## 4. Install the C++ extensions in the right environment

In the **WSL-connected VS Code window**, open Extensions (`Ctrl+Shift+X`) and install:

- **C/C++** (`ms-vscode.cpptools`)
- **CMake Tools** (`ms-vscode.cmake-tools`)

If either extension says it is installed **Locally** but offers **Install in WSL: Ubuntu**, install it in WSL. In regular Linux VS Code, install both locally. If asked whether CMake Tools should provide IntelliSense configuration, allow it.

## 5. Configure the CMake project

1. Open the folder containing the project's top-level `CMakeLists.txt` (not just a `.cpp` file).
2. Press `Ctrl+Shift+P` and run **CMake: Configure**.
3. If prompted to choose a **kit**, select a Linux GCC kit whose C++ compiler is `/usr/bin/g++`. If no kit appears, run **CMake: Scan for Kits** and then **CMake: Select a Kit**.
4. Choose **Debug** using **CMake: Select Variant** if the project uses kits and variants. If the repository provides `CMakePresets.json`, select its intended Debug **configure preset** and **build preset** instead.

Configuration should report Linux compiler paths such as `/usr/bin/c++` or `/usr/bin/g++`, rather than `cl.exe` or a Windows drive path.

## 6. Build and debug

1. Run **CMake: Build** (`F7`). Read the CMake/Build output if there are errors.
2. If there is more than one executable, select the desired program under **Launch** in the CMake Tools sidebar, or run **CMake: Set Launch/Debug Target**.
3. Put a breakpoint on a source line by clicking the editor margin.
4. Run **CMake: Debug** from the Command Palette. VS Code should start GDB inside Ubuntu and stop at the breakpoint. Use the CMake Tools **Launch** control to run the program without the debugger.

For a basic CMake executable, you usually do not need to write `tasks.json` or `launch.json`. Programs requiring arguments, input files, or a particular working directory may need additional launch configuration.

## Quick test project

In Ubuntu, make a small project:

```bash
mkdir -p ~/repos/hello-cmake
cd ~/repos/hello-cmake
```

Create the two files below, then run `code .` in that directory.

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

Configure, build, select the `hello` launch target, and debug. The program should print `30` after continuing from the breakpoint.

## If something fails

| Symptom | Check |
| --- | --- |
| VS Code shows a local Windows window | Reopen the project with `code .` from Ubuntu; confirm the remote status says **WSL**. |
| CMake Tools or C/C++ is installed but inactive | Install the extension **in WSL**, not only locally on Windows. |
| `g++`, `cmake`, or `gdb` is missing | Run the Ubuntu `apt` installation above and check versions in the VS Code **WSL terminal**. |
| A Windows compiler appears in the CMake configuration | Check the WSL connection and Linux folder, select a Linux GCC kit, then run **CMake: Delete Cache and Reconfigure**. |
| Breakpoints do not bind | Build the **Debug** variant/preset, rebuild, and run **CMake: Debug** on the intended executable target. |
| `code .` is not found | Check VS Code's Windows PATH installation or use **WSL: Connect to WSL** from Windows VS Code. |

## References

- [VS Code: developing in WSL](https://code.visualstudio.com/docs/remote/wsl)
- [VS Code: C++ in WSL](https://code.visualstudio.com/docs/cpp/config-wsl)
- [VS Code: CMake Tools on Linux](https://code.visualstudio.com/docs/cpp/cmake-linux)
- [Microsoft: install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)
- [Microsoft CMake Tools: launching and debugging](https://github.com/microsoft/vscode-cmake-tools/blob/main/docs/debug-launch.md)
