# 编译数据库：CMake、GN、Make 与 Ninja

> 目的：解释 `compile_commands.json` 从哪里来，以及怎样在**不真正编译**的情况下得到它。

## 结论先行

`compile_commands.json` 是给 `clangd`、clang-tidy、IDE 等工具使用的 JSON 文件。每一项通常记录一个源文件的编译器、工作目录、宏、头文件路径、语言标准和输出对象文件。

| 工具 | 它的角色 | 不编译即可生成吗 | 推荐方式 |
| --- | --- | --- | --- |
| CMake | 构建系统生成器 | 可以 | 配置时加 `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON` |
| GN | 构建系统生成器 | 可以 | `gn gen` 时导出 |
| Ninja | 构建执行器 | 可以，但前提是已有 `build.ninja` | `ninja -t compdb` |
| Make | 构建执行器/规则语言 | 没有统一原生方式 | 由上游生成器导出；否则用 Bear 抓取或解析 dry-run |

核心区别是：**CMake 与 GN 掌握完整目标图和编译参数，能够主动写出数据库；Make 和 Ninja 通常只负责执行既有规则。**

## 1. CMake：在 configure/generate 阶段导出

```bash
cmake -S . -B build -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
# 或：cmake -S . -B build -G "Unix Makefiles" -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

此时会得到：

```text
build/compile_commands.json
```

不需要执行 `cmake --build build` 或 `ninja -C build`。CMake 在生成 Ninja/Makefile 构建规则时，已经掌握每个 translation unit 的完整编译命令，因此可以同步导出。

也可以在 `CMakeLists.txt`（通常由项目维护者决定）中写：

```cmake
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
```

### 适用范围与注意项

- 官方说明该选项适用于 **Ninja** 和 **Makefile** generators；其他生成器可能忽略它。
- 这是 CMake 的能力，不是后面的 Ninja 或 Make 自动生成的。
- 修改 `CMakeLists.txt`、toolchain、编译选项或目标后，重新运行 `cmake -S ... -B ...`，数据库就会刷新。
- 对 C++ Modules、Unity Build、由构建动作临时生成的源文件，要额外检查工具链和 CMake 版本支持。

## 2. GN：在 `gn gen` 阶段导出

一次性导出全项目：

```bash
gn gen out/Default --add-export-compile-commands='//*'
```

结果是：

```text
out/Default/compile_commands.json
```

这里的 `//*` 是 GN label pattern，表示从所有匹配目标可达的源文件中导出编译命令。若只想服务某个子系统，缩小范围通常更快：

```bash
gn gen out/Default --add-export-compile-commands='//apps/foo/*'
```

项目也可以在根目录 `.gn` 中规定默认导出范围：

```gn
export_compile_commands = [
  "//*",
]
```

这样以后只要：

```bash
gn gen out/Default
```

### 为什么这和 CMake 很像

GN 的 `gen` 同样会读取 `.gn`、`BUILD.gn`、`.gni`，计算目标依赖、toolchain 和每个 C/C++ 源文件的 flags，然后写出 `build.ninja`。因此它能在这个阶段生成编译数据库，并不依赖 Ninja 执行编译。

旧版常见命令：

```bash
gn gen out/Default --export-compile-commands
```

该参数现在已经被 GN 标记为 deprecated。新项目优先用 `--add-export-compile-commands`；项目级默认配置则使用 `.gn` 的 `export_compile_commands`。

## 3. Ninja：从现成 `build.ninja` 的规则导出

Ninja 本身不是 CMake/GN 那种“配置语言 + 构建图生成器”。它读取已经存在的 `build.ninja`，所以只能在构建文件已经生成后导出：

```bash
cd out/Default
ninja -t rules
ninja -t compdb cxx cc > compile_commands.json
```

`cxx`、`cc` 是编译 rule 名，需要以实际项目 `ninja -t rules` 的输出为准。若规则使用 response file，通常加 `-x`，让导出的命令展开 `@xxx.rsp`：

```bash
ninja -t compdb -x cxx cc > compile_commands.json
```

较新的 Ninja 还可以按 target 导出，而不是手动列出 rule：

```bash
ninja -t compdb-targets my_app > compile_commands.json
```

它只会包含构建 `my_app` 所需的编译命令。

### Ninja 的边界

- `ninja -t compdb` 不会编译，但它必须先有 `build.ninja`。
- 在 GN 项目里优先让 GN 导出，在 CMake 项目里优先让 CMake 导出；两者保留了生成器对目标、路径和特殊规则的完整语义。
- 直接 `ninja -t compdb` 很适合原生手写 `build.ninja` 的项目，或临时排查。

## 4. Make：没有统一的原生编译数据库协议

GNU Make 只规定如何解释 Makefile 和执行 recipe；各项目的 Makefile 可以把编译命令写成任意 shell 逻辑。因此 Make 本身没有等价于 `gn gen --add-export-compile-commands` 的通用开关。

### 最佳路径：从产生 Makefile 的上游工具导出

若项目实际是 CMake 生成 Unix Makefiles：

```bash
cmake -S . -B build -G "Unix Makefiles" -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

不要再通过 `make` 反推；CMake 的结果更完整、生成更快。

### 原生 Makefile：Bear 拦截真实编译

```bash
bear -- make -j"$(nproc)"
```

Bear 会观察实际执行的编译器进程，然后在当前目录写出 `compile_commands.json`。

缺点是它只看到了**实际执行**的命令：如果增量构建不需要重新编译任何 `.cc/.c`，数据库会不全。通常需要干净构建，或用 append 模式补齐：

```bash
make clean
bear -- make -j"$(nproc)"
```

### 不真正编译：解析 Make 的 dry-run 输出

Bear 4.2+ 可从 dry-run 文本生成数据库：

```bash
make -nw | bear parse-sh > /dev/null
```

其中 `-n` 表示只打印 recipe，不执行；`-w` 会输出递归 Make 的目录切换信息，有助于正确解析相对路径。`bear parse-sh` 默认仍写入当前目录的 `compile_commands.json`。

这种方式很有用，但可靠性略低于真正拦截：复杂 shell 逻辑、未打印的命令、动态生成的规则可能造成遗漏。

## 5. 常见工作流

### CMake + Ninja

```bash
cmake -S . -B out/Debug -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
ln -sfn out/Debug/compile_commands.json compile_commands.json
```

### GN + Ninja

```bash
gn gen out/Debug --add-export-compile-commands='//*'
ln -sfn out/Debug/compile_commands.json compile_commands.json
ninja -C out/Debug
```

### 原生 Ninja

```bash
ninja -C out -t rules
ninja -C out -t compdb -x cxx cc > out/compile_commands.json
```

### 原生 Make

```bash
# 选择其一：最准确，但会运行构建
bear -- make -j"$(nproc)"

# 选择其一：不运行构建，但依赖 dry-run 文本可正确解析
make -nw | bear parse-sh
```

## 6. 如何让 clangd 找到它

最常见的约定是把数据库软链接到源码根目录：

```bash
ln -sfn out/Debug/compile_commands.json ./compile_commands.json
```

或者启动 clangd 时指定目录：

```bash
clangd --compile-commands-dir=out/Debug
```

每次切换 Debug/Release、交叉编译 toolchain、target CPU 或 sanitizer 配置，都应重新生成或切换对应的数据库；因为这些变化会直接改变 `-D`、`-I`、`--sysroot` 和编译器路径。

## 7. 一句话选择

```text
CMake 项目 → CMAKE_EXPORT_COMPILE_COMMANDS=ON
GN 项目    → gn gen ... --add-export-compile-commands='//*'
原生 Ninja → ninja -t compdb / compdb-targets
原生 Make  → 优先 Bear；若不能编译，make -nw | bear parse-sh
```

## 参考资料

- [CMake：CMAKE_EXPORT_COMPILE_COMMANDS](https://cmake.org/cmake/help/latest/variable/CMAKE_EXPORT_COMPILE_COMMANDS.html)
- [GN Reference：export_compile_commands](https://gn.googlesource.com/gn/%2B/HEAD/docs/reference.md)
- [Ninja Manual：compdb 与 compdb-targets](https://github.com/ninja-build/ninja-build.github.io/blob/master/manual.html)
- [Bear：为不支持原生导出的构建系统生成编译数据库](https://github.com/rizsotto/bear)
