# 符号映射

本文件记录 Lua 5.5.1 符号到 Leaves 符号的映射。
只有“已确认”的条目可以执行；其余一律保持原名。

## 1. 已确认的映射

来源：`AGENTS.md` 第 4 节与用户指令。

| Lua 类别            | Leaves            | 说明                         | 状态   |
| ------------------- | ----------------- | ---------------------------- | ------ |
| `lua_*` 公开函数    | `lv_*`            | 核心 C API                   | 已确认 |
| `luaL_*` 辅助函数   | `lvL_*`           | 辅助库                       | 已确认 |
| `luaopen_*`         | `lvopen_*`        | 原生模块入口                 | 已确认 |
| `LUA_*` 公开宏      | `LV_*`            | 公开宏前缀                   | 已确认 |
| `LUA_*` 构建选项    | `LEAVES_*`        | 构建配置                     | 已确认 |
| `LUA_PATH`          | `LEAVES_PATH`     | 环境变量                     | 已确认 |
| `LUA_CPATH`         | `LEAVES_CPATH`    | 环境变量                     | 已确认 |
| `LUA_INIT`          | `LEAVES_INIT`     | 环境变量                     | 已确认 |
| `.lua`              | `.leaf`           | 脚本扩展名                   | 已确认 |
| `.luac`             | `.leafc`          | 字节码扩展名                 | 已确认 |
| 内部函数 `luaV_` 等 | 保持不变          | 保留 Lua 子系统缩写风格      | 已确认 |

## 2. 各子系统缩写（保持不变）

`luaV_`（VM）、`luaD_`（执行/调用）、`luaH_`（表）、`luaM_`（内存）、
`luaS_`（字符串）、`luaT_`（元方法）、`luaG_`（调试/错误）、
`luaC_`（GC）、`luaK_`（代码生成）、`luaX_`（词法）、`luaY_`（语法）、
`luaZ_`（流）、`luaO_`（对象）、`luaF_`（函数）、`luaE_`（状态）、
`luaU_`（undump）。

## 3. 保持不变的类型（角色保留）

`TValue`、`Value`、`GCObject`、`TString`、`Table`、`Node`、`Closure`、
`Proto`、`UpVal`、`CallInfo`、`StkId`、`global_State`。

这些类型的内部字段不应为了命名一致性而重命名或重排；
任何布局修改都属于高风险变更（见 `docs/architecture/DATA_STRUCTURES.md`）。

## 4. 提议（尚未批准）

| Lua 符号                     | 建议的 Leaves 符号           | 备注                     |
| ---------------------------- | ---------------------------- | ------------------------ |
| `lua_State`                  | `lv_State`                   | 公共状态类型             |
| `LUA_VERSION` 系列           | `LV_VERSION` 系列            | 版本宏                   |
| `LUA_COPYRIGHT`/`LUA_AUTHORS` | 对应 `LV_` 宏                | 版权文本需保留 Lua 声明  |
| `LUA_SIGNATURE`              | `LV_SIGNATURE`               | 取值待定                 |
| `LUA_REGISTRYINDEX`          | `LV_REGISTRYINDEX`           | 伪索引                   |
| `LUA_T*` 类型常量            | `LV_T*`                      | 随公开宏前缀一起执行     |
| 头文件守卫 `lua_h`           | `leaves_h`                   | 随头文件重命名           |
| 错误消息中的 "Lua"           | "Leaves"                     | 需与版本/版权文本区分    |
| `luaopen_base` 等            | `lvopen_base` 等             | 具体库名待定             |

未批准前，这些符号保持 Lua 原名。

## 5. 执行规则

- 按子系统逐个迁移，每个子系统维护显式映射表。
- 禁止无约束的全局文本替换（不使用“一键 sed”）。
- 每个映射项在同一变更中更新：声明、定义、调用方、构建文件、
  文档与测试。
- 映射必须区分：公开 API、内部 API、公开宏、内部宏、头文件守卫、
  环境变量、原生模块入口、诊断消息、许可证文本。
- 许可证与版权文本中的 Lua 声明必须保留，不得因重命名而删除。

## 6. 当前进度

已迁移符号：0。
下一步：在 Phase 05（身份迁移）之前完成映射表的评审。
