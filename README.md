# learn_cpp_primer / 学习 《C++ Primer》

使用 **CMake** 管理构建，推荐在 **VSCode** 中学习演练，也支持 Visual Studio、CLion。

## 源文件约定

- 练习源文件按章节放在 `01` / `02` / …  各自的子目录下。
- **每个源文件都是一个独立的、包含 `main` 函数的练习程序**，每个 `.cpp` 在所属章节的 `CMakeLists.txt` 中显式登记为一个可执行目标。
- 源文件名需在整个仓库中**唯一**，建议使用「章节号 + 主题」命名（如 `1.2iostream.cpp`），文件名中不要包含空格。
- 推荐使用 `.cpp` 扩展名。

> 在程序返回前添加 `system("pause");` 可防止 Windows 下终端瞬间关闭。

## CMakeLists.txt 说明

仓库采用「顶层入口 + 每章节子配置」的两层 CMake 结构：

- 顶层 [CMakeLists.txt](CMakeLists.txt) 只承担项目级设置：C++17、统一输出目录 `build/bin/`、把 `include/` 头目录与跨编译器编译选项集中到一个 INTERFACE 库 `learn_cpp_primer_options` 中，最后用 `add_subdirectory` 串起各章节目录（`01`~`09`、`12`、`13`）。
- 每个章节目录下的 `CMakeLists.txt`（如 [01/CMakeLists.txt](01/CMakeLists.txt)）对该章节内的每个 `.cpp` 显式 `add_executable`，并通过 `target_link_libraries(<name> PRIVATE learn_cpp_primer_options)` 继承公共设置。

**新增练习时**，在所属章节的 `CMakeLists.txt` 中追加两行：

```cmake
add_executable(<净化目标名> <源文件名>)
target_link_libraries(<净化目标名> PRIVATE learn_cpp_primer_options)
```

> 说明：目标名采用「源文件去扩展名 + 非字母数字字符替换为下划线」的规则（Visual Studio 生成器对含点号的目标名处理有误）。例如 `1.2iostream.cpp` 对应的可执行文件为 `1_2iostream.exe`，所有章节的可执行文件统一输出到 `build/bin/` 目录下。

也可以只构建单个章节：

```bash
cmake -B build -S 01        # 只构建第 1 章
cmake --build build
```

## 在 VSCode 中使用（推荐）

依赖两个扩展：**CMake Tools**（构建/目标管理）与 **C/C++**（调试器）。仓库已带 [.vscode/](.vscode/)（tasks/launch/settings），开箱即用。

1. 先按下一节选好**工具链（kit / generator）**——这是 Windows 上最容易踩坑的一步。
2. `Ctrl+Shift+P` → `CMake: Configure` 完成配置。
3. CMake 插件面板，Project Status 模块下，将「启动」与「调试」配置的启动目标设置为需要调试的目标，点击运行 / 调试或按 F5。
4. 断点拦不住、程序一闪而过？九成是**调试器与工具链没配对**，见 [docs/工具链与调试器配对.md](docs/工具链与调试器配对.md)。

## 工具链选择（Windows / macOS）

CMake 有两个正交的旋钮：生成器（`-G`，决定构建调度方式）和编译器（产 exe 与调试信息）。**铁律：编译器产出的调试信息格式，决定你必须用哪个调试器**——MSVC 产 `.pdb`（配 VS 调试器 `cppvsdbg`），GCC 产 DWARF（配 `gdb`），两者不可互换。

### Windows：两条主路线

| 路线 | 需要的软件 | 推荐生成器 | VSCode 调试配置 |
|---|---|---|---|
| **MSVC** | Visual Studio（或仅 Build Tools） | `Visual Studio 18 2026`（多配置，产物在 `build/bin/Debug/`） | launch.json 用 `cppvsdbg` |
| **MinGW-w64 (GCC)** | [MSYS2](https://www.msys2.org/) 装 `ucrt64` 环境后 `pacman -S mingw-w64-ucrt-x86_64-toolchain`，并把 `C:\msys64\ucrt64\bin` 加入 PATH | `MinGW Makefiles` 或 `Ninja`（单配置，产物在 `build/bin/`） | launch.json 用 `cppdbg` + `"MIMode": "gdb"` |

在 CMake 中选择的方式：

- **命令行**：`cmake -G "MinGW Makefiles" -B build -S .` 或 `cmake -G "Visual Studio 18 2026" -B build -S .`；单配置生成器下可再加 `-DCMAKE_BUILD_TYPE=Debug`。编译器不满足时可显式指定 `-DCMAKE_CXX_COMPILER=g++`。
- **VSCode（CMake Tools）**：`Ctrl+Shift+P` → `CMake: Scan for Kits` → `CMake: Select a Kit` 图形化选择；或在 [.vscode/settings.json](.vscode/settings.json) 固定 `"cmake.generator": "MinGW Makefiles"`。**注意**：两者都不设时 CMake Tools 默认挑机器上最新的 Visual Studio 生成器（产 PDB），若 launch.json 用的是 gdb 就会断点失效。
- **换生成器前必须删除 `build/` 目录**（缓存里写死了生成器，原地切换会报错）。

> 名词避坑：「MinGW」有三层含义——已停更的 mingw.org 项目、活跃的 MinGW-w64 上游项目、MSYS2 里的老环境房间 `mingw64`。日常泛指"Windows 上的 GCC"，新装直接用 MSYS2 的 **ucrt64** 环境即可。详见笔记。

### macOS：无需纠结，系统即默认

- 装好 Command Line Tools（`xcode-select --install`）即有 **Apple Clang + lldb**，这是 Mac 上的默认路线；生成器用 `Unix Makefiles` 或 `Ninja`（`brew install ninja`）。
- Apple Clang 通常使用 DWARF 调试信息（不是 MSVC 的 PDB），调试器可用 **LLDB**。本仓库 [.vscode/launch.json](.vscode/launch.json) 同时提供 `cppdbg` 和 CodeLLDB 配置：使用 C/C++ 扩展的配置时，`"osx": { "MIMode": "lldb" }` 指定 LLDB；若要用 CodeLLDB，先安装该扩展，再在 F5 配置列表中选择 **`(CodeLLDB) CMake Debug`**。`cppdbg` 在 macOS 上不能把程序输出放到集成终端；需要集成终端时使用 CodeLLDB 配置。
- 进阶可选：`brew install llvm`（上游 LLVM，比 Apple Clang 更新）、`brew install gcc`（用于对照 GNU 编译器扩展和行为；仍使用 macOS 系统环境，不会因此获得 glibc）。Homebrew GCC 命令通常带版本后缀，如 `g++-<版本号>`。

## 在 Visual Studio 中使用

1. 打开 Visual Studio → 「打开本地文件夹」→ 选择本仓库根目录。
2. VS 会自动识别 CMake 项目并完成配置（首次可能需要稍等）。
3. 在上方工具栏选择要运行的「启动项」（即某个源文件对应的目标），按 F5 调试 / Ctrl+F5 运行。
4. 可在 `CMakeSettings.json`（菜单 项目 → CMake 设置）中切换 Debug/Release 及生成器。

## 在 CLion 中使用

1. 「Open」→ 选择本仓库根目录，CLion 会自动识别 `CMakeLists.txt`。
2. Settings → Build Tools → CMake 中选择工具链（MinGW/MSVC/WSL 等）后自动完成配置。
3. 右上角选择要运行的源文件目标，点击运行 / 调试按钮即可。

## 也可以在终端手动构建

```bash
cmake -B build -S .
cmake --build build
# 运行某个练习（Windows，Visual Studio 生成器·多配置）
./build/bin/Debug/1_2iostream.exe
# 运行某个练习（Windows MinGW/Ninja·单配置、macOS/Linux）
./build/bin/1_2iostream.exe        # mac/Linux 无 .exe 后缀
```
