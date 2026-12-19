# 迁移路线图

本路线图来自迁移技能参考（`migration-phases.md`），并按当前仓库实际情况更新状态。
阶段是规划边界，不是推迟测试的许可：构建验证、回归测试与可移植性检查
贯穿整个开发过程。

| 阶段     | 名称             | 状态         | 说明 |
| -------- | ---------------- | ------------ | ---- |
| Phase 00 | 基础设施         | 进行中       | 目录骨架、技能、文档已建立；工具链待补齐 |
| Phase 01 | 参考基线         | 前期调查完成 | 参考源码已就位并确认 5.5.1；参考构建因缺 Clang 未执行 |
| Phase 02 | 构建基础设施     | 未开始       | CMake、Ninja、Clang、Presets |
| Phase 03 | 测试             | 未开始       | CTest、冒烟、回归、差分、API 测试 |
| Phase 04 | 源文件重定位     | 未开始       | 按 `docs/migration/FILE_MAPPING.md` |
| Phase 05 | 身份迁移         | 未开始       | API、宏、工具名、品牌 |
| Phase 06 | 文件格式         | 未开始       | `.leaf`、`.leafc`、模块路径、字节码标识 |
| Phase 07 | C23 基础         | 未开始       | 清理兼容代码、现代 C 特性 |
| Phase 08 | 核心对象         | 未开始       | 类型、状态、字符串、表、函数、元方法 |
| Phase 09 | 内存管理         | 未开始       | 分配器、尺寸计算、GC、生命周期、栈重定位 |
| Phase 10 | 编译器           | 未开始       | 词法、语法、代码生成、指令、序列化 |
| Phase 11 | 虚拟机           | 未开始       | 执行、算术、调用、栈、协程、错误 |
| Phase 12 | 标准库           | 未开始       | base/coroutine/debug/io/math/os/package/string/table/utf8 |
| Phase 13 | 平台验证         | 未开始       | Windows UTF-8、DLL、Linux、macOS |
| Phase 14 | 性能             | 未开始       | 基准、剖析、热路径、LTO/PGO、代码尺寸 |
| Phase 15 | 发布准备         | 未开始       | 回归、文档、许可证、API 评审、安装验证 |

## 阶段验收要点

- **Phase 00**：目录、技能、文档、初始结构、Git 配置就绪。
- **Phase 01**：参考源码版本与完整性确认；参考构建成功；编译器配置
  与基线行为记录。
- **Phase 02**：CMake + Ninja + Clang 可用；Debug/Release 配置；
  Windows/Linux/macOS 初始配置。
- **Phase 03**：CTest 运行冒烟、语言回归、差分测试；C API 测试与
  基准框架就绪。
- **Phase 04**：源文件全部重定位，行为不变，构建通过。
- **Phase 05**：公开/内部符号、配置宏、库导出、工具名、品牌完成重命名，
  许可证保留。
- **Phase 06**：`.leaf`/`.leafc`、模块路径、环境变量、字节码标识、
  原生模块加载更新。
- **Phase 07-12**：逐子系统 C23 现代化，每步保持可构建、可测试。
- **Phase 13**：三平台构建与平台特性测试。
- **Phase 14**：有测量数据支撑的性能结论。
- **Phase 15**：完整回归、文档、许可证与安装验证。

## 当前阻塞

- LLVM Clang 未安装在当前 Windows 环境（见 `docs/progress/KNOWN_ISSUES.md`）。
- CMake/Ninja 不在 PATH（可从 Visual Studio 安装目录调用）。
- Linux/macOS 环境当前不可用。

一个阶段只有在验收条件满足，或剩余限制被明确记录后才能标记完成。
