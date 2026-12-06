# CONTRIBUTING - 通用贡献指南

> 适用范围：SUT-DTS 组织下所有代码仓库
>
> 最后更新：2026-12-06

---

## 快速总结（Summary）

- **不要直接推到 `main` 分支**，采用 Fork + PR 模式贡献代码。
- **原子化提交**，一次提交只做一件事，禁止将跨模块修改混合在一次提交内。
- **代码必须经过硬件验证**，没上电验证过的代码允许提 Draft PR 做早期编译与代码评审，但合入 main 前必须完成上电验证。
- **合并后删除分支**，禁止长期遗留分支。
- **4 空格缩进**，不要用 Tab。

## 1. 开工之前（Before You Start）……

### 先在 Issues 中查重

> 动手写第一行代码之前，先确认没有人在做同样的工作吧！

- 检查 [Issues](../../issues) 或在其中搜索
- 拿不准就直接开 Issue 问，毕竟问一句的成本远低于白写 500 行

### 开启一个 Issue

> 告诉其它人你正在做某件事……

除了 typo 和纯文档修正，**所有代码改动都要先有 Issue**。

Issue 里需要包含：

- 要解决什么问题
- “我要加个模块”（✕）“现在的 XX 在 XX 情况下会 XX”（✓）
- 打算改哪些文件
- 现在有没有硬件可以验证

没有 Issue 的 PR 会被要求补一个，因为三个月后没人记得你为什么这么改。

## 2. 工作流（Workflow）

### Fork 与同步上游

> 先将组织的仓库 Fork 到你自己的账号下吧！

```bash
# Fork 完毕后，通过 SSH 克隆仓库与追加上游地址
git clone git@github.com:<username>/<repo-name>.git
cd <repo-name>
git remote add upstream git@github.com:SUT-DTS/<repo-name>.git

# 每次开工前，先同步上游
git fetch upstream
git checkout main
git merge upstream/main

```

**不要在 GitHub 网页端 “Sync fork” 之后就忘了本地！** 本地 `main` 落后会导致你的 PR 出现莫名其妙的冲突。

### 分支命名

> 准备开工，先按照你的工作内容，创建一个合适的分支（branch）吧！

```
<类型>/<模块>-<简述>

```

```bash
# 新建分支
git checkout -b feat/chassis-mecanum

# 推送到分支
git push -u origin feat/chassis-mecanum

```

| 示例 | 说明 |
|---|---|
| `feat/zx_pid` | 新增 PID 模块 |
| `feat/chassis-mecanum` | 麦轮底盘 |
| `fix/dji-motor-type-check` | 修电机类型校验 |
| `docs/integration-clion` | 补充文档 |
| `refactor/f4-can-filter` | 重构过滤器配置 |

请认真对待取名，**不要用** `test`、`dev`、`my-branch`、`新建分支` 这种名字。三个月后没人知道那是什么……

### 提交信息

> 使用规范的提交信息，来加速 review 吧！

提交（commit）信息须采用 [约定式提交（Conventional Commits）](https://www.conventionalcommits.org/)：

```
<类型>(<模块>): <描述>

```

| 类型 | 用途 | 示例 |
|---|---|---|
| `feat` | 新功能、新模块 | `feat(zx_pid): 新增通用 PID 控制器` |
| `fix` | bug 修复 | `fix(dji_motor): 校验电机类型与 CAN 帧的匹配` |
| `docs` | 文档 | `docs: 补充 CMake 格式约定` |
| `refactor` | 不改变行为的重构 | `refactor(f4_can): 拆分过滤器配置逻辑` |
| `perf` | 性能优化 | `perf(chassis): 消除循环内的浮点除法` |
| `test` | 测试相关 | `test(unitree): 增加协议解析用例` |
| `chore` | 杂务 | `chore: 更新 .gitignore 白名单` |
| `ci` | 流水线、自动化 | `ci: 镜像同步改为每天一次` |

注意注意：

- **描述使用祈使句**，“新增”而不是“新增了”，结尾不加句号。
- **`<模块>` 用模块目录名**，而不是文件名。
- **一次提交只做一件事**。若是改了三处不相关的，则拆成三个提交。

### 提交 PR

> PR 信息也要写清呢……

PR 标题沿用提交规范，描述至少回答四个问题：

```markdown
## 做了什么
<!-- 一句话概括，即 PR 标题 -->

## 为什么
<!-- 对应哪个 Issue，解决什么问题。写 “Fixes #12” -->

## 怎么验证的
<!-- 编译？上电？测试了什么现象？没有硬件就写“仅编译验证”（并交 Draft PR） -->

## 影响范围
<!-- 改了哪些模块，会不会影响别人的代码 -->

```

**单次 PR 里不要夹带无关改动。** 顺手改的格式、顺手删的注释，先 `git stash` 后再单独开 PR。混在一起会让 review 变成考古……

## 3. PR 检查清单（Checklist）

> 在提交、合并 PR 前，需要注意……

### 作者自查

- [ ] **0 error 0 warning** 编译通过
- [ ] 只改了这个 PR 声明要改的东西
- [ ] 新模块有可复制运行的 example
- [ ] 依赖声明清楚，需要哪些 HAL 外设、哪些同级模块
- [ ] 有上电验证记录，或明确标注“仅编译验证”
- [ ] 没有提交构建产物、IDE 配置、密钥
- [ ] 分支是从最新 `main` 拉出来的

### Reviewer 检查

- [ ] 分层没有越界
- [ ] 命名符合规范
- [ ] 错误码是负数枚举，无错回 0
- [ ] 指针参数做了非空检查
- [ ] 中断里没有阻塞调用
- [ ] 注释完备

**代码可以写得不好，但不能不规范。** 不符合规范的直接 Close，写得笨但符合规范的，可以合并之后再慢慢优化。

## 4. 评审规则（Review Rules）

> 开着的 PR 没人理，是最伤人的事……

### 谁可以合并？

| 改动情况 | 要求 |
|---|---|
| `.c` / `.h` / `.cpp` | **至少 1 人 approve，且不能是自己** |
| 纯文档、typo、注释 | 免 Review，但仍需由有合并权限的 maintainer 执行合并 |
| 已部署的 CI / 分支保护 / 密钥 | **必须 2 人**，且其中一人是 maintainer |

### 响应时限……

**48 小时内给出第一次回应（Comment）。** 无需 48 小时内合并，但要求 48 小时内回复一句“我看过了”或者“我这周没空，找 XX”。

### 谁是 Reviewer？

- 模块原作者
- 任一 maintainer
- 同一层级的其他成员（交叉评审）

## 5. 模块完成定义（DoD）

一个模块要算“完成（done）”，必须同时满足以下五条，**尤其是第 4、5 条**：

1. **0 error 0 warning** 编译通过。
2. **有 example**，复制粘贴就能跑，不是伪代码。
3. **有依赖声明**：需要哪些外设、哪些同级模块、哪些第三方库。
4. **有上电验证记录**：日期 + 现象 + 谁测的，写在 `docs/README.md` 里。
5. **参数默认值写入文档**，尤其是 PID 系数、限幅、滤波器截止频率。

## 6. 分支生命周期（Branch Lifecycle）

> 分支不是存档。要留证据，留 PR 记录和 commit，不要留一个永远不合的分支……

- **分支存活不超过 30 天。**
- 超过 30 天未合并，必须在 Issue 里说明卡在哪，否则 maintainer 有权直接关闭 PR 并删除分支。
- **PR 合并后立刻于本地和远端删除分支**。

```bash
git push origin --delete <分支名>
git branch -d <分支名>

```

## 7. 不要做的事（Don'ts）

| ❌ 不要 | 为什么 |
|---|---|
| 直接 push 到 `main` | 权限拒绝，别浪费时间试了 |
| 提交 `build/`、`.idea/`、`*.o` 等环境/编译产物 | 污染历史，且每个人环境不同 |
| 提交密钥、token、私钥 | 进了 git 历史就删不干净，只能吊销重发 |
| 在 cnb 镜像仓库提交 | 镜像只读，任何本地提交都会导致历史分叉 |
| 重复造轮子 | 先查 Issue，杜绝重复造轮子 |
| 一个 PR 混多个改动 | review 会变成考古，容易漏问题 |

## 8. 代码规范

适用于组织内所有 **C / C++** 仓库。其他语言的项目可参照其精神自行约定，但要在项目 README 里写清。

本节只讲与语言无关的通用约定；C 语言特有的类型命名规则见各项目仓库的 README。

### No Warning

**提交的代码不允许有任何警告。** 即带`-Wall`编译通过。

### 变量命名规范

简明扼要，全小写，单词之间用下划线分隔。按作用域加前缀：

| 类别 | 前缀 | 示例 |
|---|---|---|
| 局部变量 | 无 | `current_index`、`buffer_size` |
| 全局变量 | `g_` | `g_system_state`、`g_active_connections` |
| 静态变量 | `s_` | `s_instance_count`、`s_last_error_code` |
| 只读变量 | `c_` | `c_max_retry_count`、`c_device_id` |
| 易变变量 | `v_` | `v_u8_transfer_complete`、`v_tick_count` |
| 指针变量 | `p_` | `p_data` |

- 特例：循环控制变量可以直接用 `i`、`j`、`k`。
- 对数据长度敏感的场景，可以叠加类型前缀：`s_u8_index`（静态 8 位无符号 `u8`）、`g_u32_tick`（全局 32 位无符号 `u32`）。

#### 惯用命名约定

| 变量名 | 含义 |
|---|---|
| `ret` | 函数返回值（Return value） |
| `err` | 错误码（Error code） |
| `tmp` | 临时变量（Temporary） |
| `cnt` | 计数器（Counter） |
| `len` | 长度（Length） |
| `pos` | 当前位置（Position） |
| `nr` | 数量（Number of...），例如 `nr_files` |
| `val` | 数值（Value） |

### 函数规范

函数命名通常采用 `模块名_` 的格式。

**公共接口函数（Public Functions）**：必须带有明确的模块前缀，且首字母必须大写。

```c
Tcp_connection_open();
String_copy();
Flash_memory_erase();

```

**私有/静态函数（Private/Static Functions）**：加下划线前缀，且必须 `static`。

```c
static void _calculate_checksum(void);

```

**其他规范**：

- **指针检查**：所有函数参数指针必须作非空检查。
- 错误码：如果函数有运行错误的分支（如传入空指针）必须返回错误码。

### 结构体、联合体与枚举（Typedefs）

#### 结构体（Structs）：数据的组织者

在 C 语言中结构体有两个名字：**结构体标签 (Tag)** 和 **typedef 类型名** 。

* **标签名 (Tag)：** 建议以 `_s` 或 `_struct` 结尾。
* **类型名 (Typedef)：** 必须以 `_t` 结尾。
* **成员名：** 建议全小写，单词间用下划线。

**规范示例：**

```c
/* 推荐做法：标签与类型分离 */
typedef struct sensor_data_s {
    uint32_t timestamp;      // 成员名：简短且小写
    float    temperature;
    float    humidity;
} sensor_data_t; 

```

#### 联合体（Unions）：空间的魔术师

联合体常用于**协议解析**或 **寄存器映射** 。因为它的成员共用同一块内存，命名必须体现这种“多面性”。

* **标签名 (Tag)：** 建议以 `_u` 结尾。
* **命名习惯：** 联合体通常嵌套在结构体内部，作为匿名成员或具名成员。

**规范示例（STM32 寄存器风格）：**

```c
typedef union {
    uint32_t word;           // 以字（32位）方式访问
    struct {                 // 内部嵌套匿名结构体访问位域
        uint32_t bit0 : 1;
        uint32_t bit1 : 1;
        uint32_t res  : 30;
    } bits;
} ctrl_reg_u;

```

#### 枚举（Enums）：状态的定义者

枚举是最容易写乱的部分。**核心原则：枚举值必须带上前缀，且全大写。**

* **标签名 (Tag)：** 建议以 `_e` 结尾。
* **枚举值 (Values)：** `模块前缀_状态名_大写`。

**规范示例：**

```c
typedef enum sys_status_e {
    SYS_STATUS_IDLE = 0,    // 必须带 SYS_STATUS_ 前缀，防止冲突
    SYS_STATUS_BUSY,
    SYS_STATUS_ERROR,
    SYS_STATUS_MAX          // 习惯性放一个 MAX，用于边界检查
} sys_status_t;

```

**为什么一定要前缀？**
如果你直接定义 `IDLE`，那么其他模块定义 `UART_IDLE` 时就会冲突。C 语言的枚举值是**全局可见**的，**没有命名空间保护**！

### 错误码

- 必须由 `enum` 封装。
- 无错误的错误码必须为 `0`。
- 错误码必须为负数。

```c
typedef enum dji_motor_err_e {
    DJI_MOTOR_NO_ERR          = 0,     // 无异常
    DJI_MOTOR_ERR_NULL_PTR    = -1,    // 输入参数为 NULL
    DJI_MOTOR_ERR_INVALID_LEN = -2,    // 数据长度无效
} dji_motor_err_t;

```

### 注释规范

- 每个函数体内要有必要的注释。
- 每个 `struct` / `enum` / `union` 前必须有注释。
- **结构体内的每一项必须有注释**。
- 重要结构体前可以有一些额外的注释：

```c
/*
    * C620电调
    * id：范围为1~8对应电机ID1~8
    * id：范围为1~8对应CAN标识符0x201~0x208
    * error_code：ERR6 无意义
    * C610电调
    * id：范围为1~8对应电机ID1~8
    * id：范围为1~8对应CAN标识符0x201~0x208
    * error_code：ERR1、ERR5 无意义
    * 6020电机
    * id：范围为5~11对应电机ID1~7
    * id：范围为5~11对应CAN标识符0x205~0x20B
    * error_code：无意义，协议中未定义任何错误码
*/

// 电机数据结构体
typedef struct dji_motor_data_s {
    dji_motor_type_t type;      // 电机类型
    uint32_t id;                // 电机ID (1 ~ 11)
    int16_t  target_current;    // 目标转矩电流（对于6020电机，该值可能为电压）
    uint16_t mechanical_angle;  // 转子机械角度 (0 ~ 8191，对应 0~360°)
    int16_t  speed_rpm;         // 转子转速 (单位：rpm，支持正反转)
    int16_t  torque_current;    // 实际转矩电流 (支持正负扭矩)
    uint8_t  temperature_c;     // 电机温度 (单位：℃)
    dji_motor_receive_err_t error_code; // 电机错误码
} dji_motor_data_t;

```

- 函数声明前用统一格式：

```c
/*
    * @brief 初始化电机数据结构体
    * @param id: 输入参数，电机 ID，范围 1~11
    * @param type: 输入参数，电机类型，必须为 dji_motor_type_t 枚举值之一
    * @param p_motor_data: 输出参数，初始化后的结构体指针
    * @return 初始化结果，0 表示成功，非 0 表示失败
*/
dji_motor_err_t Dji_motor_data_Init(const uint32_t id, const dji_motor_type_t type, dji_motor_data_t *p_motor_data);

```

- **注释说明“为什么”，不只是“是什么”**。
- 用 **4 空格缩进**而不是 Tab 对齐，可读性也是规范的一部分。

### 语言特有规则

| 规则 | 位置 |
|---|---|
| 结构体标签 `_s`、typedef `_t` | 项目 README |
| 联合体 `_u`、枚举值 `MODULE_STATE_` 前缀 | 项目 README |
| 函数指针 typedef `_cb`、变量 `pfn_` | 项目 README |
| 预编译指令限制 | 项目 README |
| 分层架构约束（谁能 include 谁） | 项目 README |
| 如何把库接入新工程 | 项目 `docs/integration.md` |

## 9. 文档撰写规范

为确保内容的一致性与专业性，所有 Markdown 文档需遵循以下规范。

### 标题与层级

- **层级结构**：由**一级标题**开始，依次递减。层级不应超过**四级**。若内容过多，建议拆分为多篇文档。

### 格式与排版

1. **空行规则**：
    * **代码块**和**列表**前后各保留一个空行。
    * **文件结尾**保留一个空行。
    * 禁止在文件任何位置出现连续两个空行。
    * **段落**之间保留一个空行。
2. **文本样式**：
    * **强调**：使用 `** **`。
    * *次强调*：使用 `_ _`。
    * `行内代码`：使用 `` ` ` ``。
    * 引用：使用 `>`。
    * 书名/文章名：使用 `**_ _**`。
3. **空格使用**：
    * `` ` ` `` 和 `$ $` 前后**各空一格**（中文标点前后除外）。
    * 中西文字符间、中文与数字间需添加空格。
4. **标点符号**：
    * 中文语境下使用全角标点（如全角括号、冒号）。
    * 严禁省略段尾句号。
    * 正确使用顿号、逗号、分号和句号，杜绝“一逗到底”。

### 媒体与资源

1. **图片规范**：
    * 存储目录：`/images/`。
    * 引入方式：**绝对路径**。
    * 命名规则：描述性命名，连字符分隔。
        * 截图：**PNG** 格式，三位数字命名（如 `001-memory-layout.png`）。
        * 拍照：**JPEG** 格式，三位数字命名（如 `001-keyboard-layout.jpg`）。
2. **引用致谢**：每篇文档结尾须注明引用内容的出处。

## 10. 遇到问题

- **流程问题**（不知道怎么提 PR、分支混乱）→ 直接发起 Issue，不要私聊
- **权限问题**（没有仓库权限、reviewer 找不到）→ 找 maintainer
- **规范本身有问题**（某条规则不合理）→ **提 PR 改这份文档**，不需要直接私聊某人

## 附：Maintainer 名单

| 角色 | 姓名 | 负责范围 |
|---|---|---|
| Maintainer | | |
| Maintainer | | |
| Reviewer | | |

> 任何时刻**至少保留 2 名有合并权限的人**。每年换届时，新 maintainer 必须在上任第一周内被加入这个表格，并实际完成一次合并操作。
