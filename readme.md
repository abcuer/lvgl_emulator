# LVGL 模拟器（基于Vscode + msys2 + CMake + SDL2）
## 运行指令: ``` ./bin/main.exe ```
## 配置流程
### 0. VSCode插件
- C/C++
- C/C++ Extension Pack
- C/C++ Theme
- CMake
- CMake Tools
### 1. 安装[MSYS2](https://www.msys2.org)
### 2. 添加环境变量
- 系统变量 / 用户变量 均可
![alt text](image.png)
### 3. 打开```ucrt64.exe``` 输入命令
-  ```pacman -Syu```
- ```pacman -S mingw-w64-ucrt-x86_64-toolchain```
- ```pacman -S mingw-w64-ucrt-x86_64-cmake```
- ```pacman -S mingw-w64-ucrt-x86_64-arm-none-eabi-gcc```
- ```pacman -S mingw-w64-ucrt-x86_64-SDL2```
### 4. 下载[SDL2-2.32.10](https://github.com/libsdl-org/SDL/releases)
### 5. 复制文件到路径: ```..\MSYS2\ucrt64\x86_64-w64-mingw32\bin```
- ```x86_64-w64-mingw32\bin\SDL2.dll```
- ```x86_64-w64-mingw32\bin\sdl2-config```
- ```cmake\sdl2-config.cmake```