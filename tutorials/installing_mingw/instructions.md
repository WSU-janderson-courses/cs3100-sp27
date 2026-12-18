# C++ Environment Setup

## Installing MSYS2 for mingw and g++

1. Download and install [MSYS2](https://github.com/msys2/msys2-installer/releases/download/2023-07-18/msys2-x86_64-20230718.exe). You can install into any folder, I just use the default which is `C:\msys64`. If you change this directory make a note of it for later. 

2. When installation is done, run MSYS2. It can be found in the start menu.  a
![MSYS start menu](screenshots/startMenuMSYS.png) 

    An MSYS console window should open.

3. Run the command  ``` pacman -S --needed base-devel mingw-w64-x86_64-toolchain ``` (to paste into the window use **SHIFT-INSERT** instead of **CTRL-V**)

4. There will be a list of packages ![pacman mingw packages](screenshots/msysPacman.png) 
    
    We only need 
   - `mingw-w64-x86_64-gcc`
   - `mingw-w64-x86_64-gdb`
   - `mingw-w64-x86_64-make`

    You can type the numbers for them where it asks for a selection. In my case, I entered `3, 9, 15`. This step will take some time as around 600 MB are downloaded

5. Open **MSYS2 MinGW x64** and run `g++ -v`, `gdb -v`, and `make -v` to check if they were installed properly.

6. So we can use these executables from anywhere, we'll add their directory to the system path. In the start menu, search `path` and an option to edit system environment variables should appear. 
![env start menu](screenshots/startMenuPath.png) 

7. In the window that opens choose the option at the bottom right called `Environment Variables...` 

8. Under `System variables` scroll down to a variable called `Path` and double click it.

9. In the new window titled `Edit environment variable` select `New` and enter the path for the g++, gdb, and make executables. If you installed them to the default path, paste `C:\msys64\mingw64\bin`. If you chose another directory, paste in wherever your `msys64\mingw64\bin` directory is.

10. One last thing, in your file browser go to your `msys64\mingw64\bin` folder and locate `mingw32-make.exe`, create a copy named `make.exe`
    
## Setting up VS Code
1. If you don't have it, install [VS Code](https://code.visualstudio.com/)[^1]

2. Make an empty folder somewhere on your computer, like on your desktop, called something such as `vscode_test`.

3. If you chose the option to open a folder from the context menu, right click the folder and choose `Open with Code`. Otherwise, open VS Code and chose `File->Open Folder...` and browse to your empty folder.

4. On the left, select the Extensions tab: 

    ![Extensions icon](screenshots/extensions.png) 
    
    (or press **CTRL-SHIFT-X**).

5. Search `ms-vscode.cpptools`, and install the **C/C++** extension.

6. Search `ms-vscode.makefile-tools` and install the **Makefile Tools** extension.

7. Copy the `main.cpp` and `Makefile` files into the folder you have open in VS Code. You should see the **Makefile Tools** extension icon:  
![Makefile Tools Icon](screenshots/makefileToolsExt.png)
    
    If this icon doesn't appear, you may have to close the folder with `File->Close Folder`, exit VS Code and reopen your folder in VS Code.

## Test make build and debug
1. Open `Makefile`. You can look over the contents, and we will touch on the makefile a bit in class, but the important part for now is on line 2. When we build our project, the value of `EXECUTABLE` will be the name of the executable the compiler outputs. You can name it whatever you want, as long as you know what it is named.

2. Navigate to the **Makefile Tools** extension tab. Click the *build* button near the top.

    ![Build button](screenshots/build.png) (Apparently this is representative for *build*)

    The terminal should say something like: 
    ```
    * Executing task: "make.exe"

    * Terminal will be reused by tasks, press any key to close it. 
    ```
3. Click the *debug* button. 

    ![Debug button](screenshots/debug.png) (Now a bug I can understand for *debug*)

    You'll probably get an error saying `Cannot 'debug' because launch target not set`. At the top of VS Code the path to your executable should appear, click it and the program will run. If your executable doesn't appear and your code doesn't run, in **Makefile Tools** move the cursor to `Launch target` and click the pencil icon. Now you should be able to run the code.

4. If your terminal switched to `DEBUG CONSOLE` switch to `TERMINAL`. There should be a long command that was executed and on the next line `Hello world!` appears. When running your code from now on, you only need to click *debug*. But if you just want to make sure some code compiles you can click *build* to see if there are errors without running the program.

Congratulations! You have successfully setup VS Code to build and debug C++ using mingw and g++!

---

[^1]: I recommend choosing the options to `Add "Open with Code" action to Windows Explorer` for both `file context menu` and `directory context menu`. These options allow you to right-click on a file or folder and choose `Open with Code`. To have VS Code work with our code we need to have VS Code open a folder.
