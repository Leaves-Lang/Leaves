# Leaves 命名规范

## 1. 已确认的命名决策

来源：`AGENTS.md` 第 4 节与用户指令。

| 类别             | 规则                          | 示例                          |
| ---------------- | ----------------------------- | ----------------------------- |
| 项目名称         | Leaves                        | -                             |
| 解释器           | `leaves`（Windows 上 `leaves.exe`） | `leaves script.leaf`     |
| 字节码编译器     | `leavesc`（Windows 上 `leavesc.exe`） | `leavesc file.leaf`     |
| 脚本扩展名       | `.leaf`                       | `hello.leaf`                  |
| 字节码扩展名     | `.leafc`                      | `hello.leafc`                 |
| 公开 C API 前缀  | `lv_`                         | `lv_pushnil`                  |
| 辅助库前缀       | `lvL_`                        | `lvL_checkstring`             |
| 原生模块入口前缀 | `lvopen_`                     | `lvopen_mymodule`             |
| 公开宏前缀       | `LV_`                         | `LV_VERSION`                  |
| 构建选项前缀     | `LEAVES_`                     | `LEAVES_BUILD_SHARED`         |
| 环境变量         | `LEAVES_PATH`、`LEAVES_CPATH`、`LEAVES_INIT` | -          |
| 内部函数         | 保留 Lua 子系统缩写风格        | `luaV_execute`、`luaD_call`    |

“内部函数保留 Lua 子系统缩写风格”意味着：内部函数的 `lua<字母>_`
形式（如 `luaV_`、`luaD_`、`luaH_`、`luaM_`、`luaS_`、`luaT_`、`luaG_`、
`luaC_`、`luaK_`、`luaX_`、`luaY_`、`luaO_`、`luaF_`、`luaE_`、`luaU_`、
`luaZ_`）不作为本轮重命名对象。

## 2. 当前 Lua 基线命名（供迁移对照）

- C 源文件：`l<模块>.c`；内部头文件：`l<模块>.h`。
- 公共头文件不带前缀：`lua.h`、`lauxlib.h`、`lualib.h`、`luaconf.h`、`lua.hpp`。
- 公开 API：`lua_*`（核心）、`luaL_*`（辅助）。
- 公开宏：`LUA_*`；内部宏：`LUAI_*`。
- 静态函数：小写普通名字（如 `stack_init`、`l_str2int`）。

参考源码实测的函数前缀出现次数（含声明、调用与注释，
仅作为规模指示）：

| 前缀   | 次数 | 前缀   | 次数 |
| ------ | ---- | ------ | ---- |
| `lua_` | 4914 | `luaH_` | 134 |
| `luaL_` | 859 | `luaK_` | 298 |
| `luaV_` | 152 | `luaM_` | 123 |
| `luaD_` | 146 | `luaO_` | 81  |
| `luaC_` | 144 | `luaS_` | 79  |
| `luaG_` | 93  | `luaT_` | 73  |
| `luaX_` | 68  | `luaF_` | 58  |
| `luaZ_` | 48  | `luaE_` | 45  |
| `luaY_` | 22  | `luaU_` | 9   |

不存在 `luaA_` 前缀。

## 3. 文件命名

- 公共头文件位于 `include/leaves/`，文件名以 `leaves` 开头
  （`leaves.h`、`leavesaux.h`、`leavesconf.h`、`leaveslib.h`、`leavesver.h`）。
- 内部源文件使用小写 `snake_case`，按子系统目录组织：
  `src/<subsystem>/<name>.c|.h`。
- 内部 include 使用限定路径：
  `#include "core/object.h"`、`#include "memory/gc.h"`、
  `#include "vm/vm.h"`。

### 头文件重名风险

内部头文件名不得与标准头文件冲突，例如：
`string.h`、`limits.h`、`stdlib.h`、`math.h`、`stdio.h`、`ctype.h`、
`time.h`、`assert.h`、`stdint.h`、`stddef.h`、`stdbool.h`、`threads.h`。

因此 `core/string` 相关头文件使用 `lv_string.h`，
`core/limits` 相关头文件使用 `lv_limits.h`。
未来若为标准库建立头文件，`math.h`、`string.h`、`io.h`、`os.h`、
`table.h` 等名字必须避免。

## 4. 命名规则

- 与周围代码保持同一套方案；同一文件中不混用两套方案。
- 新内部辅助函数先声明为 `static`；只有跨模块确实需要时才进入模块头文件。
- 常量宏全部大写；不使用小写宏表示常量。
- 重命名属于迁移：所有使用点、文档、测试在同一变更中更新。
- 禁止无约束的全局文本替换；每个重命名必须有显式映射
  （见 `docs/migration/SYMBOL_MAPPING.md`）。
- 公开符号重命名需要 ABI 决策记录。

## 5. 提议（尚未批准）

- 公共类型 `lua_State` 是否命名为 `lv_State`。
- 版本宏方案（`LUA_VERSION` 系列如何映射）。
- 错误消息与版本字符串中的产品名替换方式。
- 头文件守卫宏的命名方案。
- `luaopen_*` 的具体库名映射（例如 `lvopen_base`）。

上述事项在获批准前保持 Lua 原名。
