## Setup msys2

1. Download https://repo.msys2.org/distrib/x86_64/msys2-x86_64-20230127.exe (link from https://www.msys2.org/wiki/MSYS2-installation/)
2. Install it (Next->Next->Next...). After the install it'll open msys2 CLI.
3. Do `pacman -S mingw-w64-x86_64-toolchain mingw-w64-x86_64-cmake mingw-w64-x86_64-glm mingw-w64-x86_64-SDL2 mingw-w64-x86_64-SDL2_image mingw-w64-x86_64-enet mingw-w64-x86_64-freetype mingw-w64-x86_64-glew mingw-w64-x86_64-openal` in the CLI.

## Setup IDE

### Qt Creator
We're gonna use Qt Creator for now.

4. Download Qt Creator for you platform: https://download.qt.io/official_releases/qtcreator/9.0/9.0.2/
5. Open the Preferences => Kits => Compilers. Manually add MinGW 64 C and C++ compilers. C compiler is C:\msys64\mingw64\bin\gcc.exe and C++ compiler is C:\msys64\mingw64\bin\g++.exe.

![image](https://user-images.githubusercontent.com/374839/222977897-df040912-8d2b-4078-9357-b16d1b900b03.png)

6. Setup CMake in Preferences => Kits => CMake.

![image](https://user-images.githubusercontent.com/374839/222978001-d646b8c6-dae3-4e51-abe4-49206743c0de.png)

7. Setup the debugger (optional)

![image](https://user-images.githubusercontent.com/374839/222978029-dfd5af5d-c57f-44b1-b664-13f6e666fc58.png)

## Get the game sources

https://github.com/WiredForWar/machines/tree/kaffeine/dev-reverted-gfx

### Git
### ZIP

## Get the game assets

https://lordovervolt.com/machines

## Build the project

### Build in Qt Creator

In Qt Creator:
File => Open file or project => (browse to the cloned repository) => CMakeLists.txt.

Then check the MSYS2 kit and uncheck all the others (if any). Click "Configure Project". 

![image](https://user-images.githubusercontent.com/374839/222980974-5a1e6628-b7eb-4de9-9baf-80358183539b.png)

After the initial configuration, open the Current Configuration tab and set:
- `BUILD_WITH_ALURE` to `OFF`
- `DEV_BUILD` also to `OFF`
- `CMAKE_INSTALL_PREFIX` to the machines installation directory.

Enable `install` target in the Build Steps below (open `Details` to do it).

![image](https://user-images.githubusercontent.com/374839/222981465-e4dba0da-5e60-4f3e-9954-6e04f98d00ba.png)

Set the executable working directory to the machines install directory.

![image](https://user-images.githubusercontent.com/374839/222981487-ccfcae1c-c897-407e-b7ac-dbf0d25c8b32.png)
