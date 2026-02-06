# zxing-cpp 构建 CI 配置

这个仓库包含用于自动构建 zxing-cpp 库和示例的 GitHub Actions 配置文件。

## CI 文件说明

### 1. `build-zxing-examples.yml` (推荐使用)

**简单快速的构建配置**，专注于构建所有示例程序。

- **触发方式**: 推送代码或手动触发
- **构建内容**:
  - 所有示例程序 (examples)
  - ZXing 核心库
  - 相关依赖文件
- **输出产物**:
  - `zxing-cpp-windows-complete`: 完整包（可执行文件、库、头文件）
  - `zxing-cpp-examples-only`: 仅示例程序的可执行文件

### 2. `build-zxing-cpp.yml`

**完整的多配置构建**，支持不同的构建类型和选项。

包含两个构建任务:

- **build-windows-msvc**: 单次构建，生成 Release 版本
- **build-windows-msvc-matrix**: 矩阵构建，生成多种配置组合
  - 构建类型: Release / Debug
  - 库类型: Static / Shared

## 使用方法

### 方法一：手动触发构建

1. 进入仓库的 **Actions** 标签页
2. 选择要运行的 workflow
3. 点击 **Run workflow** 按钮
4. 等待构建完成
5. 在构建完成后，点击构建记录，在 **Artifacts** 部分下载产物

### 方法二：自动触发

推送代码到 `master` 或 `main` 分支会自动触发构建。

## 下载构建产物

构建完成后，产物会以 ZIP 压缩包形式提供下载：

1. 进入 Actions 标签页
2. 点击完成的 workflow 运行记录
3. 滚动到页面底部的 **Artifacts** 部分
4. 点击要下载的产物名称

## 自定义配置

### 修改 zxing-cpp 版本

编辑 workflow 文件中的 `ZXING_VERSION` 环境变量：

```yaml
env:
  ZXING_VERSION: master  # 改为特定标签，如 v2.2.1
```

### 修改构建选项

在 `Configure CMake` 步骤中修改 CMake 参数：

```yaml
- name: Configure CMake
  run: >
    cmake -S . -B build
    -DCMAKE_BUILD_TYPE=Release
    -DBUILD_SHARED_LIBS=OFF        # OFF=静态库, ON=动态库
    -DZXING_EXAMPLES=ON            # ON=构建示例, OFF=不构建
    -DZXING_BLACKBOX_TESTS=OFF     # ON=构建黑盒测试
    -DZXING_UNIT_TESTS=OFF         # ON=构建单元测试
```

## 常见问题

### Q: 为什么需要最新的 MSVC？

zxing-cpp 的最新版本使用了现代 C++ 特性，需要支持 C++20 的编译器。`windows-latest` runner 提供最新版本的 MSVC。

### Q: 构建需要多长时间？

通常 5-10 分钟，取决于 GitHub Actions 的队列情况和构建配置。

### Q: 产物保留多久？

默认保留 30 天。可以在 workflow 文件中修改 `retention-days` 参数。

### Q: 如何只构建特定的示例？

需要修改 CMakeLists.txt 或在 workflow 中添加自定义的构建步骤，选择性地构建特定目标。

## 产物内容说明

### zxing-cpp-windows-complete

```text
zxing-cpp-release/
├── bin/          # 所有可执行文件和 DLL
├── lib/          # 静态库/导入库
├── include/      # 头文件
└── README.txt    # 说明文件
```

### zxing-cpp-examples-only

仅包含 `bin/` 目录下的 `.exe` 文件。

## 技术支持

- zxing-cpp 官方仓库: <https://github.com/zxing-cpp/zxing-cpp>
- zxing-cpp 文档: <https://github.com/zxing-cpp/zxing-cpp/blob/master/README.md>
- GitHub Actions 文档: <https://docs.github.com/en/actions>

## 许可证

zxing-cpp 使用 Apache License 2.0。详见 zxing-cpp 仓库的 LICENSE 文件。
