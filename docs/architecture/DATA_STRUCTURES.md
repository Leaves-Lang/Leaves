# 核心数据结构

本文件记录 `reference/lua-5.5.1/src/` 中的核心数据结构及其不变量。
迁移时**保持这些类型的既定角色**，不为了命名一致性重新设计。

## 1. 值表示

### `Value`（`lobject.h`）

所有 Lua 值的联合体：

```c
typedef union Value {
  struct GCObject *gc;   /* collectable objects */
  void *p;               /* light userdata */
  lua_CFunction f;       /* light C functions */
  lua_Integer i;         /* integer numbers */
  lua_Number n;          /* float numbers */
  lu_byte ub;            /* avoid warnings for uninitialized value */
} Value;
```

### `TValue`

```c
#define TValuefields  Value value_; lu_byte tt_
typedef struct TValue { TValuefields; } TValue;
```

Tag 位布局（`tt_`）：

- bits 0-3：实际类型（`LUA_T*`）。
- bits 4-5：variant（`makevariant(t,v)`）。
- bit 6：是否为可回收对象（`BIT_ISCOLLECTABLE`、`ctb(t)`）。

Variant 示例：`LUA_VNIL`、`LUA_VEMPTY`、`LUA_VABSTKEY`、`LUA_VNOTABLE`、
`LUA_VFALSE`/`LUA_VTRUE`、`LUA_VNUMINT`/`LUA_VNUMFLT`、
`LUA_VSHRSTR`/`LUA_VLNGSTR`、`LUA_VLCL`/`LUA_VLCF`/`LUA_VCCL`、
`LUA_VTABLE`、`LUA_VTHREAD`、`LUA_VUPVAL`、`LUA_VPROTO`。

不变量：

- 任何被程序操作的值要么不可回收，要么其 GC 对象具有匹配的 tag
  且未被标记为 dead（`checkliveness`）。
- 赋值统一通过 `setobj` 及其变体（`setobjs2s`、`setobj2s` 等）。

## 2. GC 对象

```c
#define CommonHeader  struct GCObject *next; lu_byte tt; lu_byte marked
typedef struct GCObject { CommonHeader; } GCObject;
```

- `GCUnion` 是所有可回收对象的联合体（`TString`、`Udata`、`Closure`、
  `Table`、`Proto`、`lua_State`、`UpVal`）。
- `gco2*` 宏在断言下把 `GCObject *` 转换为具体类型
  （`gco2ts`、`gco2cl`、`gco2t`、`gco2p`、`gco2th`、`gco2u`、`gco2upv`）。
- `obj2gco(v)` 把 Lua 对象转回 `GCObject *`。

GC 链表（`global_State`）：`allgc`、`finobj`、`tobefnz`、`fixedgc`、
`gray`、`grayagain`、`weak`、`ephemeron`、`allweak`，
以及分代年龄标记 `survival`、`old1`、`reallyold`、`firstold1`。

## 3. 字符串 `TString`

```c
typedef struct TString {
  CommonHeader;
  lu_byte extra;    /* reserved words for short strings; "has hash" for longs */
  ls_byte shrlen;   /* length for short strings, negative for long strings */
  unsigned int hash;
  union {
    size_t lnglen;         /* length for long strings */
    struct TString *hnext; /* linked list for hash table */
  } u;
  char *contents;   /* pointer to content in long strings */
  lua_Alloc falloc; /* deallocation function for external strings */
  void *ud;         /* user data for external strings */
} TString;
```

- 短字符串被驻留（interned），长字符串不驻留。
- 长字符串种类（存于 `shrlen`）：`LSTRREG`、`LSTRFIX`、`LSTRMEM`
  （外部字符串）。
- 访问宏：`getstr`、`getlngstr`、`getshrstr`、`tsslen`、`getlstr`。

## 4. 表 `Table` 与 `Node`

```c
typedef struct Table {
  CommonHeader;
  lu_byte flags;       /* 1<<p means tagmethod(p) is not present */
  lu_byte lsizenode;   /* log2 of number of slots of 'node' array */
  unsigned int asize;  /* number of slots in 'array' array */
  Value *array;        /* array part */
  Node *node;
  struct Table *metatable;
  GCObject *gclist;
} Table;
```

`Node` 是键值对 + 链接：

```c
typedef union Node {
  struct NodeKey {
    TValuefields;     /* fields for value */
    lu_byte key_tt;   /* key type */
    int next;         /* for chaining */
    Value key_val;    /* key value */
  } u;
  TValue i_val;       /* direct access to node's value as a proper TValue */
} Node;
```

- 数组部分 + 哈希部分；`sizenode(t) = 2^lsizenode`。
- 被删除的键标记为 `LUA_TDEADKEY`（保留原 gcvalue，供 `next` 遍历）。
- `lmod(s,size)` 用于 2 的幂取模。

## 5. 函数与闭包

### `Proto`

包含：`numparams`、`flag`（`PF_VAHID`、`PF_VATAB`、`PF_FIXED`）、
`maxstacksize`、各数组大小、`linedefined`/`lastlinedefined`、
`k`（常量）、`code`（指令）、`p`（子原型）、`upvalues`（`Upvaldesc`）、
`lineinfo`/`abslineinfo`、`locvars`、`source`、`gclist`。

### `Closure`

```c
typedef union Closure { CClosure c; LClosure l; } Closure;
```

- `CClosure`：`lua_CFunction f` + upvalue 数组。
- `LClosure`：`Proto *p` + `UpVal *upvals[]`。

### `UpVal`

```c
typedef struct UpVal {
  CommonHeader;
  union { TValue *p; ptrdiff_t offset; } v;  /* stack point or own value */
  union {
    struct { struct UpVal *next; struct UpVal **previous; } open;
    TValue value;
  } u;
} UpVal;
```

- 打开状态指向栈；关闭状态持有自己的值。
- 栈重定位期间使用 `offset` 字段。

## 6. 栈与调用

### `StackValue` / `StkId`

```c
typedef union StackValue {
  TValue val;
  struct { TValuefields; unsigned short delta; } tbclist;
} StackValue;
typedef StackValue *StkId;
```

`tbclist.delta` 维护 to-be-closed 变量链表。

### `StkIdRel`

```c
typedef union { StkId p; ptrdiff_t offset; } StkIdRel;
```

栈重分配期间，指针必须转换为 offset，之后转换回来。

### `CallInfo`

字段：`func`、`top`、`previous`/`next`、
`u.l`（`savedpc`、`trap`、`nextraargs`）、
`u.c`（`k`、`old_errfunc`、`ctx`）、`u2`（`funcidx`/`nyield`/`nres`）、
`callstatus`。

`callstatus` 位域：

- bits 0-7：期望返回值数量 + 1（`CIST_NRESULTS`）。
- bits 8-11：调用元方法计数（`CIST_CCMT`）。
- bits 12-14：恢复状态（`CIST_RECST`）。
- 高位：`CIST_C`、`CIST_FRESH`、`CIST_CLSRET`、`CIST_TBC`、`CIST_OAH`、
  `CIST_HOOKED`、`CIST_YPCALL`、`CIST_TAIL`、`CIST_HOOKYIELD`、`CIST_FIN`。

### `lua_State`

线程状态：`CommonHeader`、`allowhook`、`status`、`top`、`l_G`、`ci`、
`stack_last`、`stack`、`openupval`、`tbclist`、`gclist`、`twups`、`errorJmp`、
`base_ci`、`hook`、`errfunc`、`nCcalls`、`oldpc`、`nci`、`basehookcount`、
`hookcount`、`hookmask`、`transferinfo`。

`nCcalls` 低 16 位是 C 栈递归调用数，高 16 位是不可 yield 的调用数
（`getCcalls`、`incnny`、`decnny`、`yieldable`）。

### `global_State`

共享状态：分配器（`frealloc`、`ud`）、内存核算（`GCtotalbytes`、`GCdebt`、
`GCmarked`、`GCmajorminor`）、字符串表、注册表、随机种子、GC 参数与状态、
各 GC 链表、分代指针、`twups`、`panic`、`memerrmsg`、元方法名数组、
各类型元表、字符串缓存、警告回调、主线程 `mainth`。

## 7. 指令编码

- `typedef l_uint32 Instruction;`（32 位无符号）。
- 低 7 位为 opcode（`SIZE_OP = 7`，`POS_OP = 0`）。
- 格式（`enum OpMode`）：`iABC`、`ivABC`、`iABx`、`iAsBx`、`iAx`、`isJ`。

| 格式   | 布局 |
| ------ | ---- |
| `iABC`  | `C(8) B(8) k(1) A(8) Op(7)` |
| `ivABC` | `vC(10) vB(6) k(1) A(8) Op(7)` |
| `iABx`  | `Bx(17) A(8) Op(7)` |
| `iAsBx` | `sBx(17) A(8) Op(7)` |
| `iAx`   | `Ax(25) Op(7)` |
| `isJ`   | `sJ(25) Op(7)` |

- 有符号参数使用 excess-K 表示。
- `OpCode` 枚举共 85 条指令（`OP_EXTRAARG` 为最后一条，`NUM_OPCODES = 85`）。
- `luaP_opmodes[]` 记录每条指令的模式与属性位。

## 8. 关键不变量

- Tag 位编码（类型、variant、可回收位）不得随意改变。
- 栈重分配期间 `StkIdRel` 必须在指针与 offset 之间正确转换。
- 写入可回收对象引用时必须使用正确的 GC 屏障。
- 任何可能触发 GC 的分配之前，正在构造的对象必须可达（锚定）。
- `L->top` 在 GC 可以运行的每个点都必须是准确的。
- `CallInfo` 与 `L->top`/`L->ci` 必须一致。
- 短字符串驻留保证同一内容只有一个对象。
- `TValue` 不拥有对象；所有权属于 GC。

以上任何结构布局的修改都属于高风险变更：
必须同时评估 ABI、字节码格式、GC 与性能影响，并记录在
`docs/progress/DECISIONS.md`。
