# 游戏内存定位与读写

本文记录 ootss-cmd 如何在 `sinking_star.exe` 进程中定位当前场景、识别受控角色、读写玩家坐标，以及游戏更新后的重新验证方法。
文中的 RVA、字段偏移、实体 ID 和坐标都是特定 Demo 或正式版构建的观测值，只作为版本证据。
生产代码只依赖运行时校验通过的代码特征和游戏自带的 Jai 反射元数据，不保证任何偏移在新版本继续有效。

## 实现入口

| 文件 | 作用 |
| --- | --- |
| `src/platform/windows/process.jai` | 查找进程和模块、解析内存中的 PE、封装 Windows 内存读写 |
| `src/game/memory.jai` | 定位当前场景管理器、筛选 `Guy`、读写和校验 XYZ |
| `src/game/position_reader.jai` | 校验签名、完整实体列表、所有 Guy 的身份和选择状态；读取受控整组及基准，供写入期间复核 |
| `src/game/position_selection.jai` | 按反射名称解析 `status_flags` / `ACTIVE`，按 XYZ 字典序选取基准实体 |
| `src/game/position_layout.jai` | 解析 Jai 反射元数据，验证五个 Vector3 字段并同步位置；读取场景名称 |
| `src/game/level.jai` | 独立读取当前场景资源名，区分 Overworld 与小关，供无名称命令使用 |
| `src/game/position_commands.jai` | 坐标、标记和 `switch` 命令；位移不发送方向键 |
| `src/game/position_markers.jai` | 在 `data/markers.json` 保存标记和 a–z 寄存器 |
| `src/game/noclip.jai`、`src/platform/windows/noclip.jai` | 拦截物理 WASD 并排队移动；排除注入按键，失焦时清除待执行移动 |
| `src/game/keymap.jai` | 读取实际键位，包括 `switch` 使用的 TakeOrDrop（默认 V） |
| `src/platform/windows/input.jai` | 发送并释放按键，检查焦点和中断 |

参考项目 [SinkingStarHero](https://github.com/wudi-7mi/sinkingstarhero) 位于本地 `.refs/sinkingstarhero`（不入库）：`src/sinking_star_light_trainer.py` 提供实体列表、类型信息和旧版本偏移，`tools/level_probe.py` 提供场景探查方法。
参考 trainer 通过 hook 捕获玩家；本项目改为遍历当前场景的实体列表，读取坐标不注入代码、不安装游戏内 hook。

## 地址链

方括号表示从目标进程读取指针，不是在辅助程序中直接解引用：

```text
sinking_star.exe 的实际模块基址 B
  → 扫描已加载 PE 的 .text，匹配唯一的代码特征
  → 解码 RIP 相对引用，得到当前场景管理器的全局指针槽 S
  → manager = read_u64(S)
  → count   = read_u64(manager + 0x370)
  → objects = read_u64(manager + 0x378)
  → 逐个读取 objects[i]，校验所属场景及 Guy 类型
  → 按反射发现的 status_flags / ACTIVE 筛出当前受控集合
  → 每个受控 entity + 0 / +4 / +8：三个 float32，依次为 X / Y / Z
  → 按 X、Y、Z 顺序比较，选择最小的实体作为位置基准
```

### 代码特征

```text
4C 8B 35 ?? ?? ?? ?? 49 83 BE A8 0D 00 00 02
```

```asm
mov r14, [rip + disp32]
cmp qword ptr [r14 + 0xda8], 2
```

设匹配位置相对模块基址的偏移为 `r`：

```text
disp    = little_endian_signed_int32(code[r + 3 : r + 7])
S       = B + r + 7 + disp
manager = read_u64(S)
```

- `disp32` 是有符号数，`7` 是第一条指令的长度。
- 特征必须只有一个匹配，计算出的指针槽必须完整位于模块内。
- ASLR 会改变 B，不能保存一次运行的绝对地址供下次使用。

### 游戏更新检查

可复用提示词见 [game-update-prompt.md](game-update-prompt.md)。以后在本项目中发送“按 `docs/game-update-prompt.md` 检查并修复本次游戏更新兼容性”即可。它要求先做只读诊断和离线检查，不自动执行游戏内写操作。

```sh
jai -quiet scripts/inspect_game_layout.jai -import_dir ../modules
jai -quiet scripts/check_game_layout.jai -import_dir ../modules - "实际游戏目录/sinking_star.exe"
```

第一条读取当前场景、受控玩家及其位置字段、相机匹配配置和姿态、迷雾开关的指令/元数据/上传位置。第二条把 EXE 作为数据映射到检查进程，并验证相机签名和篡改拒绝行为，不运行游戏代码。配合 EXE 的 SHA-256 区分版本；没有通过的能力不能用旧地址强制启用。

### 正式版更新兼容（2026-10-10）

本次 EXE SHA-256：`E9D70E5D8E3A66126770F530450978A192C32F598A2CC482E797878499E88744`，文件大小 `12252160`，映像大小 `0x112a000`，`.text` RVA `0x1000`、大小 `6619510`。玩家位置与 noclip 保持有效，相机和迷雾的旧指令证据失效。

相机更新函数将场景基址寄存器从 `rbx` 改成 `r15`，正常跟随分支的列表读取位置和写入指令长度也随之变化；结构字段未变。增加 `retail-r15` 配置，并保留 Demo、`retail-rbx`。每种配置仍交叉验证模式分支、列表、冻结跳转、渲染参数和当前场景引用，保存完整字节用于会话内复核，拒绝歧义。

| 项目 | 当前版本只读验证结果 |
| --- | --- |
| 当前场景指针槽 RVA | `0xB57548` |
| 相机模式 RVA | `0xB58998` |
| 相机 position / orientation / projection | `0x3D98` / `0x3DB0` / `0x3DC0` |
| 相机列表 | `0x538` |
| 玩家位置写入字段 | `0x00` / `0xA0` / `0x1D0` / `0x348` / `0x330` |
| 迷雾匹配指令开头 RVA | `0x420FF7`，单字节开关在 `+11` |
| Fog_Voxelization_Params 类型 RVA | `0x6AF980` |
| 迷雾上传指令 RVA | `0x422229` |

迷雾结构仍是 `0x1E0` 字节，`fog_of_war_enabled` 是偏移 `0x184` 的 4 字节整数。本次只是元数据位置、上传距离以及邻近临时栈槽从 `0x120` 到 `0x110` 改变。现在按类型名搜索 `.rdata` 元数据、在赋值附近搜索唯一的上传证据；临时栈槽需对齐且有界，结构字段、上传起点和大小仍严格校验。活动会话保存全部实际指令字节，连允许跨版本变化的字节在会话中改变也会拒绝写入。

上述表格用于审计，不是需要手工填入的地址配置。新版的现场验证仅做了读取，显示迷雾开关为 `1`；`unfog` / `fog` 和自由相机的实际效果留给用户手动验证。未来若仅地址变化，可由现有发现逻辑适配；若寄存器、指令形态、分支或结构语义改变，仍需维护相应配置。

### 正式版兼容（2026-10-09）

正式版 SHA-256 为 `D63CD79580DB594E59FAF0DF316D6733A86F3B172BC0A182335762388F0D4F8C`，映像大小 `0x1137000`，`.text` RVA `0x1000`、大小 `6675878`。Demo 的旧特征在此版本没有匹配，因此原先所有依赖当前场景的命令一起失败。

新增正式版特征，仍从有符号 RIP 位移计算槽地址，不硬编码槽 RVA：

```text
4C 8B 2D ?? ?? ?? ?? 49 8D 95 98 3D 00 00
4D 8D 85 B0 3D 00 00 31 C9 E8 ?? ?? ?? ??
```

```asm
mov r13, [rip + disp32]
lea rdx, [r13 + 0x3d98] ; camera position
lea r8,  [r13 + 0x3db0] ; camera orientation
xor ecx, ecx
call native_view_update
```

此构建唯一匹配位于 `0x8B0B9`，指向槽 `0xB645F8`。场景切换代码在 `0x34E69A/0x34E721` 从小关槽 `0xB64600` 读取后写入 `0xB645F8`；返回大地图的路径在 `0x34EBB2` 从 `0xB64608` 读取并写入同一槽。`0x802328` 是另一条可在菜单场景与游戏场景间切换的显示路径，不能据相同场景名称取代当前游戏场景根。

生产定位器检查 Demo 和正式版两种特征的总匹配数，拒绝多匹配、截断和模块外目标；缓存完整匹配字节，包括 RIP 位移与 call 位移，每次使用前复核。没有匹配时报告 current-scene signature 错误，避免把独立场景读取误报成玩家字段错误。

只读生产接口在 `skipping_stones` 读到 `(22, 38, 0)`，在用户切换到 `compactor_v2` 后读到 `(0, 10, 0)`。实体列表 `+0x370/+0x378`、owner `+0xF0`、ID `+0x100`、类型 `+0x108` 仍通过检查；五个位置字段的正式版反射结果为 `0x00/0xA0/0x1D0/0x348/0x330`，其中后三项与 Demo 不同，现有按名称反射的 writer 无须硬编码这些新偏移。

相机采用独立的正式版指令匹配，交叉核对以下证据：

| 证据 | 此构建观测 |
| --- | --- |
| 模式分支 | `0x269562`：0 进入跟随循环，1 执行原生调试相机输入，2 跳过姿态写入 |
| 模式槽 | `0xB65820`，必须位于可写且不可执行的 PE 段 |
| 跟随相机数组 | `manager + 0x538/0x540`，从跟随分支和数组元素读取指令分别解码 |
| position / orientation / projection | `0x3D98/0x3DB0/0x3DC0`，由更新、渲染和当前场景引用交叉校验 |
| 渲染参数 | `0x26BA86` 起的位置、旋转、FOV、near、far 读取 |
| 冻结分支 | `0x269D03`，位于 `0x269CF4/0x269CFB` 的原生位置写入之后 |

相机会话还验证 `Camera_Control` 类型及 owner、场景、相机列表和姿态；活动会话复核保存的六段代码，不仅验证入口。正式版的相机快照和五个位置字段已通过真实进程只读检查，用户随后确认正式版 freecam 生效。真实游戏中的角色移动和标记写入未在这次检查中执行；写入保护与组移动通过隔离内存回归验证。

字幕生成器对正式版资源的 `--check` 通过：974 个关卡中 237 个有引用，共 519 条映射，另有 96 个未确认归属的字幕 ID。无需重新生成 `data/subtitles.json`；默认字幕查询的故障来自场景入口。

```powershell
# 只读运行中游戏；可加独立的 - --discover 扫描候选及其代码引用
jai -quiet scripts/inspect_game_layout.jai -import_dir ../modules
# 隔离 PE 夹具；可在独立的 - 后传入 Demo/正式版 exe，按数据映射而不执行
jai -quiet scripts/check_game_layout.jai -import_dir ../modules - '实际路径/sinking_star.exe'
```

新增回归覆盖正负 RIP 位移、跨版本多匹配、越界、截断、缓存字节变化，以及两版本完整代码的相机解析和渲染字段冲突。606 项检查通过；原有位置回归 167897 项通过，不发送输入、不修改真实游戏内存。

### 玩家实体校验

| 位置 | 类型 / 要求 |
| --- | --- |
| `manager + 0x370` | u64 对象数，必须在 1–20000 之间 |
| `manager + 0x378` | u64 对象指针数组，完整可读 |
| `entity + 0xF0` | u64 所属管理器，必须等于当前 manager |
| `entity + 0x100` | u32 实体 ID，用于区分连续采样中的玩家身份 |
| `entity + 0x108` | u64 类型描述符指针，必须位于可执行模块内 |
| `type + 0x00` | u32 kind，必须为 7 |
| `type + 0x08` | u32 实体大小，至少 `0x110` |
| `type + 0x10` | u64 名称长度，必须为 3 |
| `type + 0x18` | u64 名称指针，位于模块内，内容精确为 `Guy` |
| `entity + 0x00/04/08` | float32 XYZ，有限，绝对值不超过 1000000 |

- 当前场景可以包含多个 `Guy`，每次按反射验证的 `Status_Flags.ACTIVE` 确定受控集合；未选中的 Guy 不参与位置基准和写入。
- 没有有效受控实体、越界、读取字节不足、场景切换和未知布局都返回错误。三个合理的浮点数不能作为找到玩家的依据。
- 游戏会保留先前场景的 manager 和 `Guy`，其中的坐标同样合理。调查时曾通过扫描可写模块数据找到多个候选 manager，最终靠反汇编引用确定当前场景的全局指针，因此不能选第一个符合类型的对象或第一个合理的根指针。

### 历史观测值

| 项目 | 值 |
| --- | --- |
| Demo 构建 | r62164，Steam public-testing |
| `sinking_star.exe` SHA-256（2026-09-13） | `FF806DCB5D6E72FC8D5911AA13EC339D23B3D85B242AF5762F389DC93E15D726` |
| 特征 RVA | `0x1B937B` |
| 槽 RVA | `0xA49CF0` |
| 只读探查结果 | `promesst1_streamlined` 中读到 `(15, 15, 0)` |

用 SHA-256 比较游戏文件是否变化；运行时仍须校验代码特征和实体元数据。

### 不再沿用的旧地址

- 旧方案的 `sinking_star.exe + 0x009AF218` 在当时安装的游戏中读到空指针，已移除。
- 参考 trainer 的 manager 槽 RVA 为 `0x009ACB50`，与本地 Demo 不同。只有旧版本 `0x2AF0CC` 处的 19 字节精确匹配下列特征时，代码才允许兼容这个旧槽：

  ```text
  80 7C 24 60 00 75 51 80 7C 24 76 00 74 4A 45 84 F6 74 2C
  ```

- 这段 gate 特征在本地 Demo 中位于 `0x2BF73C`，说明版本不同；把所有地址平移相同距离并不能修复。
- 参考代码的 pick 特征 `49 8D 8C 24 88 03 00 00 EB 3D` 在本地 Demo 中不存在。代码和字段布局都可能改变。

## 位置字段

2026-09-13 在同一 Demo 上，从游戏自带的 Jai 类型元数据读到以下字段。样本 `Guy` 类型 RVA 为 `0x5F20A8`，大小 `0x650`。
生产代码按字段名和类型逐层解析，表中偏移只作版本证据：

| 完整成员路径 | 相对 Guy 的样本偏移 | 写入值 |
| --- | --- | --- |
| `entity.undoable_data.position` | `0x00` | 目标 XYZ |
| `entity.undoable_data.visual_position` | `0xA0` | 目标 XYZ |
| `entity.output_position` | `0x1D8` | 目标 XYZ |
| `pre_move_position` | `0x350` | 目标 XYZ |
| `velocity` | `0x338` | `(0, 0, 0)` |

### Jai 类型元数据布局

- 类型头前 32 字节为四个 u32：kind、ID、size、padding；随后是名称的 u64 count/data。
- 结构体成员数组的 count/data 位于类型描述符 `+0x40/+0x48`。成员步长 64 字节：名称 count/data 在 `+0/+8`，类型指针在 `+16`，有符号字段偏移在 `+24`，flags 在 `+32`；flags 带常量位（`& 1`）的成员拒绝写入。
- 枚举类型：internal_type 位于 `+32`，names 的 count/data 位于 `+40/+48`，values 的 count/data 位于 `+56/+64`（s64），enum status_flags 位于 `+72`，enum_type_flags 位于 `+74`。

### 字段校验规则

- 五个字段必须使用同一份 `Vector3` 元数据，大小均为 12；其 x/y/z 必须是 kind=1、大小 4 的浮点成员，偏移依次为 0/4/8。
- 每一层检查字段完整落在父结构体内、成员名称唯一、类型和名称数据位于模块内。
- 最终字段不得互相重叠，也不得覆盖识别玩家用的 owner、实体 ID 或类型指针。
- 只写这五个字段，不修改变换矩阵、网格缓存或其他数值相等的浮点数。
- 反射通过和读回成功只证明字段位置正确，不等于完整验证了游戏内的瞬移画面、碰撞缓存和下一次移动。

## 受控角色的选择

### 选择状态的来源

`position_selection.jai` 按 `Guy.entity.undoable_data.status_flags` 的成员名称逐层发现偏移，要求：

- `Status_Flags` 是完整的 enum，底层为 unsigned 16-bit integer；
- 名称数组中恰好一个 `ACTIVE`，其值是能放入 u16 的正单比特；
- 本地 Demo 的 `Status_Flags` 是普通 enum（`enum_type_flags = 0`），因此不要求它带 enum_flags 标记。

实际 `ACTIVE = 4` 与字段偏移 `0x5C` 只是观测证据，不作为未知版本的硬编码回退。

2026-09-14 通过枚举元数据确认的名称和值：

| 完整字段 / 枚举 | 样本偏移及类型 | 观察 |
| --- | --- | --- |
| `entity.undoable_data.status_flags` / `Status_Flags` | `0x5C`，u16 | `DEAD=1`、`FALLING=2`、`ACTIVE=4`、`ON_EXIT=16`、`TRANSMUTING=32` |
| `entity.undoable_data.entity_flags` / `Entity_Flags` | `0x28`，u64 | 包含 `MIRRORED=65536`；镜像标记本身不等于当前受控 |
| `skill_flags` / `Skill_Flags` | `0x348`，u32 | 包含 `TRADER=2048` 等；技能相同不能证明属于同一控制组 |
| `turn_order_id` | `0x368`，4 字节 `Pid` | 同组副本共享该 ID；只是额外线索，未证明足以单独定义控制组 |

`Entity.entity_manager` 指向 `Entity_Manager`，但此构建的 manager 类型没有成员反射记录（`TYPE_INFO_NONE`），无法按字段名发现 manager 的选择列表。

### 命令语义

- 每次请求重新识别当前受控角色及其所有同时受控的镜像副本，排除未选中的角色。
- `show position` 取该集合内实际实体 `(x, y, z)` 的字典序最小值：先比 X，再比 Y，再比 Z；坐标完全相同时按实体 ID 决定。不分别取各轴最小值拼成虚拟点。
- `set position` 用“目标坐标减去锚点坐标”作为整组统一位移，`move` 用参数作为整组位移，二者保持组内相对位置。`mark`、`back` / `tp` 和 noclip 复用相同语义。
- 没有 ACTIVE 实体时返回错误，不回退到第一个 Guy。

### 只读样本

以下样本均在上述 SHA-256 的 Demo 中采集。只读脚本 `.build/inspect_control_state.py` 只申请查询和读取权限，不注入按键、不写游戏内存；证据保存在本地 `.build/control_state_*.json`。

| 场景 | 观察 | 结论 |
| --- | --- | --- |
| `heroes1_15` | 两个 Guy：ID `1048594` 在 `(2, 1, 0)`，`status_flags=4`；ID `1048608` 在 `(6, 1, 0)`，`status_flags=0` | `ACTIVE` 可区分选择状态 |
| `mirror_12` | 用户确认三个角色同时受控。三个 Guy 全部 `status_flags=4`，只有 ID `1072693267` 带 `MIRRORED`；`turn_order_id` 都是 `1048631`，`skill_flags` 都是 `2`（SINGLE_PUSH） | 按 `MIRRORED` 筛选会漏掉两个受控实体；锚点为 `(4, 2, 0)`，ID `1072693298` |
| `quadrants_follow_up` | `thief` 与 `thief_alt` 通过 C 分别切换，不同时控制。两个 Guy 技能都是 `4`（PULL），`MIRRORED` 均未置位；ID `50331737` 在 `(8, 17, 0)` 为 0，ID `59768875` 在 `(8, 19, 0)` 为 ACTIVE，各自 `turn_order_id` 不同 | 技能相同不等于同组；锚点应为 `(8, 19, 0)`，不能把未选中实体加入集合 |
| `quadrants_follow_up`（按 C） | 用户按一次 C 且角色不移动：ID `59768875` 的 ACTIVE 从 4 变 0，ID `50331737` 从 0 变 4；场景、ID 和坐标不变 | C 切换只改变 `status_flags`，选择读取不能依赖对象列表变化 |

尚未验证：数字键切换、镜像产生 / 移除的动态过程，以及真实游戏内的整组坐标写入。

### 编辑器不做的事

编辑器没有 Check 按钮、静止移动标记，也不在录制 / 播放时采样玩家位置：多角色和原地改变机关的动作无法仅凭坐标变化判断是否有效，由玩家自行选择并删除时间线记录。
读取本身开销很小（同一 Demo 上 1000 次有缓存读取平均约 0.018 ms），不是取消该功能的原因。

## 读写流程

1. 通过游戏窗口取得 PID，枚举 `sinking_star.exe` 模块，取得本次运行的基址和大小。查询只申请 `PROCESS_QUERY_LIMITED_INFORMATION | PROCESS_VM_READ`，`ReadProcessMemory` 必须报告完整读取。
2. 只有明确的坐标修改才追加 `PROCESS_VM_WRITE | PROCESS_VM_OPERATION`。位置命令使用 `game_write_position_to(..., instant = true)`，每次创建新的 reader，重新解析当前 manager、完整对象列表、所有 Guy 的选择状态及受控集合。
3. `set position` 用目标减去锚点，`move` 直接用给定偏移，为每个受控实体计算目的地；用 float64 检查范围后转为 float32，保持组内相对位置。单轴 X/Y 的零偏移不写内存、不切换焦点。
4. 第一笔写入前解析所有受控实体的全部五个字段，检查目的地与原值完整可读、有限且在允许范围。拒绝未知、损坏、越界、彼此重叠、覆盖身份或选择状态的字段，以及实体之间的内存重叠；重复的实体指针去重。
5. 对每个受控实体依次清零 `velocity`，再同步 `pre_move_position`、`position`、`visual_position`、`output_position`。每次 `WriteProcessMemory` 只写该字段的 12 字节；字段之间复核签名、完整实体列表、所有 Guy 的 owner、类型、实体 ID 和选择状态，最后读回每个目标的全部字段。按整组身份判断，不因平移中途空间锚点暂时改变而停止。不覆盖整个 Guy 结构。
6. 发生部分写入、控制组切换或读回失败时停止。`changed` 表示可能已经改变游戏，错误信息不声称没有修改，也不自动回写旧值。这是逐字段、逐实体写入，不是原子事务。底层保留的逻辑坐标测试路径同样按受控整组处理，但不替代正式命令的 instant 路径。

### 命令与写入的关系

- `set position`、各形式 `move`、`move_xy`、`back` / `tp` 只同步上述字段，不补发任何方向键；旧的“原生移动后纠正一格”逻辑已移除。
- 控制台位移等待 Enter / 修饰键释放并交回游戏焦点；quick input 关闭后只允许向提交时的同一游戏 HWND / PID 执行。
- `noclip` 消费物理 WASD，每次通过相同 writer 请求一格位移，不发送替代方向键、不阻塞等待按键周期。持续按住按 `NOCLIP_REPEAT_DELAY`（150 ms）重复，这不是已验证的游戏最低间隔。只按进程生命周期缓存签名 locator，使用前复核代码字节；玩家地址不跨写入复用。失焦、游戏切换、保存确认或失败会清除待移动队列，注入事件不会触发移动。
- 保存确认期间拒绝坐标修改。写入后暂停编辑器录制和播放，保留解法、执行边界和未保存修改；手动对齐后可继续播放、跳转和录制。

### 共享 reader

- `Game_Position_Reader` 核对定位指令的完整字节、当前 manager、对象数量及完整指针数组；列表改变时重新解析所有有效 `Guy`。同一列表也会重新读取所有 Guy 的 owner、类型、实体 ID 和 `status_flags`，对 ACTIVE 实体读取 XYZ，再复核完整列表和所有身份，拒绝混合切换前后的控制组。
- 选择变化只比较反射发现的 `ACTIVE` 位；`ON_EXIT` 等非选择位的逐帧变化不改变受控组。首次只读采样遇到两次读取不一致时最多重取三次完整快照；字段写入之间仍只检查一次，发生真实选择或身份变化立即停止，不自动重写或回滚。
- `selection_version` 记录选择或身份变化，因此 C / 数字键切换不依赖对象列表变化，也不需要辅助程序捕获按键。
- `allow_resolve = false` 时不打开进程、不扫描代码、不分配内存、不重新搜索实体，只在一次写入内核对原控制集合，变化时立即失败。
- `game_position_sample_same_group` 允许空间锚点在分批平移中改变，但不授权下一次写入复用原实体地址。

## 当前场景名与 switch

- 当前 manager 的 `+0x00/+0x08` 是 Jai 字符串的 count/data，已观察到 `overworld`、`promesst1_streamlined`、`intro` 和 `quadrants_follow_up`。
- `src/game/level.jai` 的 `game_read_scene` / `game_read_scene_from` 通过同一代码特征定位 manager，独立读取名称，不读取 Guy、选择状态或 XYZ。名称限制为 1–128 字节的资源名（字母、数字、下划线、连字符和点），完整读取后再次核对签名、manager 指针、字符串头及内容；场景或名称改变时返回错误，不保留上次关卡供失败时使用。
- 2026-09-14 用只申请 QUERY_LIMITED_INFORMATION / VM_READ 的生产接口（`position_tests.exe --read-level`）在同一 Demo 中读到 `quadrants_follow_up`。
- `show level` 显示场景名并区分 Overworld。无名称的 `show subtitles`、`play`、`do`、`edit` 通过 `game_resolve_level_name` 使用已进入的小关；Overworld、菜单和非关卡场景不能作为默认小关。显式名称不调用场景读取。
- `switch <level_name>` 从 `data/level_catelog.json` 读取包中提取的完整入口 XYZ，保留同坐标的不同关卡名，不用改名的解法或 custom input 替换目录名称。同名多入口会拒绝执行。先验证名称、坐标、当前场景为 `overworld` 和 `User.keymap` 中的 `TakeOrDrop` 绑定，再瞬移；写入期间逐字段核对场景签名、manager、名称和受控角色组，写后核对场景、玩家和坐标，最后发送并释放 TakeOrDrop（默认 V）。在小关内拒绝该命令；普通位置命令不发送这个键。单脚本生成和数据格式见 [关卡目录](level-catelog.md)。
- `switch` 先完成游戏激活并等待 100 ms，再写入位置；写入后再等待 100 ms 供原生入口检测更新。等待期间保留焦点、Esc 和物理输入取消检查。完整实体列表与受控组校验只用于位置写入阶段；V 前直接确认同一场景和传送目标的 owner、Guy 类型、实体 ID 与 XYZ，不再采样 `ACTIVE` 或要求整张实体列表与上一帧一致。真实坐标变化会报告目标与实际 XYZ，不放宽坐标容差。别名（例如 `go = switch;`）使用相同路径。
- `jai -quiet scripts/check_position_switch.jai -import_dir ../modules` 用隔离内存检查：原生标志、无关实体和列表重分配不拦截 V；目标实体身份、场景或落点变化仍拒绝按键；取消与按下后的释放正常工作。`scripts/inspect_game_layout.jai -import_dir ../modules - --positions` 提供真实游戏的只读采样诊断。

## 关卡数据

`data/levels.package`、`.entities`、`.level_manifest` 和 `.level_set` 的格式，以及离线制作自定义关卡的方法，见 [custom_levels.md](custom_levels.md)。与本文相关的两点：

- 可执行文件保留了编辑器与控制台：反射选项名 `open_editor`、`open_console`、`editor_level`、`cheats`、`no_sound`、`no_steam`、`running_packaged` 等成簇出现，还有 `level`、`switch`、`Restart`、`Playtest` 等控制台命令名。参考 trainer 使用 `-open_console` 启动参数；打包版能否真正打开编辑器尚未验证。
- 参考 trainer 的运行时刷对象通过注入代码调用游戏的 create / init / register / apply_diff 函数（旧版 RVA）。本项目不采用代码注入。

## 游戏更新后的排查流程

1. **记录实际版本。** 找到正在运行的可执行文件，记录路径、大小、时间和 SHA-256。历史路径是 `E:/SteamLibrary/steamapps/common/Order of the Sinking Star Demo/sinking_star.exe`，不能假定未来仍然如此。

   ```powershell
   Get-Process -Name sinking_star | Select-Object Id, Path
   Get-FileHash -LiteralPath '实际游戏路径/sinking_star.exe' -Algorithm SHA256
   ```

2. **区分环境错误和版本错误。** 未启动、尚未加载关卡、进程权限不足和特征未匹配是不同问题。Windows error 5 是访问被拒绝，不证明偏移失效。
3. **先只读复现。** 记录模块范围、代码段 RVA、特征匹配数、解码出的槽、manager、对象数、`Guy` 数量及坐标，不要输出整块进程内存。
4. **检查旧特征是否还能定位。** 读取已加载 PE 的 `.text`，验证 PE32+ / x64、段大小和边界。也可以离线扫描 exe，但磁盘文件偏移不等于 RVA，必须按节表转换。
5. **特征失效时定位引用。** 对照 `.refs/sinkingstarhero` 的代码、字符串、类型名与原指令。用 `scripts/inspect_game_layout.jai - --discover` 只读探查，或用 `objdump -d -Mintel` 反汇编（本机为 `C:/msys64/ucrt64/bin/objdump.exe`）。新增脚本与回归检查统一放在 `scripts/`，使用 Jai。
6. **候选只是候选。** 必要时只读扫描可写模块段中的合理 manager 指针，逐一验证对象列表、`Guy` 类型和 owner；进入 / 退出多个场景再采样，确定哪个根随当前场景变化，并反向检查该全局变量的代码引用。不能把扫描得到的第一个候选放进写入路径。
7. **重新验证字段。** 特征找到不代表 `0x370/0x378`、`0xF0`、`0x108` 或 XYZ 仍有效。比较已知位置和移动前后的样本，检查类型元数据和邻接字段。
8. **选择有边界的定位方式。** 新特征应包含稳定操作码，把 RIP 位移等易变字节设为通配符，并验证唯一性和目标范围。证据不足时返回“不支持此版本”，不加入只凭版本名或裸 RVA 的写入回退。
9. **同步代码、测试和本文。** 区分新的历史观测值和算法要求；记录游戏文件 hash、证据及不再成立的偏移。旧版本支持只在其指令证据匹配时生效。

## 验证

`tests/` 目录在本项目被 Git 忽略；若当前 checkout 缺失，需建立同等的隔离夹具，不依赖旧的 `.build` 产物。
常规测试不写真实游戏内存、不发送真实游戏输入、不查看截图。

```powershell
jai -quiet tests/position_first.jai
.\.build\position_tests.exe               # 进程内 PE / 实体夹具
.\.build\position_tests.exe --read-level  # 只读取正在运行游戏的场景名
.\.build\position_tests.exe --read-game   # 只读取真实游戏的玩家和场景，需要有可读玩家
```

| 测试 | 覆盖 |
| --- | --- |
| `tests/position.jai` | 唯一 / 缺失 / 重复特征、有符号 RIP 位移、旧版本回退、场景切换、多玩家、无效坐标、相对移动边界、只读句柄写入失败 |
| `tests/position_layout.jai` | 完整 Guy / 反射夹具：五个字段精确写入、其他字节保持原样，重叠 / 常量 / 越界 / 不兼容类型在写入前失败 |
| `tests/position_reader.jai` | 冷启动、禁用重新定位的验证路径、连续坐标变化、同数量列表替换、场景切换、多 Guy、签名字节变化 |
| `tests/position_selection.jai` | 同列表内选择变化、独立 thief 变体、多个 ACTIVE、副本指针去重、XYZ 字典序及实体 ID 平局、整组平移、未选角色逐字节不变、末尾副本损坏或越界时全组拒绝、部分写入后 `changed = true` 且不回滚 |
| `tests/position_storage.jai` | 标记迁移、schema、官方入口查找和改绑的 TakeOrDrop，使用隔离 JSON |
| `tests/level.jai` | 场景读取独立于多 Guy、无效坐标和实体列表；背景场景、过渡时根指针 / 名称头 / 内容改变、无效名称、唯一特征和只读权限 |
| `tests/current_level_commands.jai` | 默认 `edit` / `play` / `do`、Overworld 拒绝、显式名称独立性、相同坐标下的不同关卡记录；保存测试使用 `.build/current_level_save` 的独立数据 |
| `tests/editor_features.jai`（经 `tests/controls_first.jai`） | 固定中心线、链接开关两种拖动语义、禁用游戏输入后选定新起点、已执行格删除、五档速度；使用模拟按键 |
| noclip 回归 | 四方向、点击 / 持键节奏、队列、取消和注入事件过滤 |

`--read-game` 在同一 Demo 的 `overworld` 读到 `(81, 62, 0)`，五个位置字段反射通过，1000 次有缓存的复核读取全部有效。这不等同于游戏内碰撞和后续原生移动已经验收。

`.build/` 下的 Python 探查脚本（`position_probe.py`、`inspect_position_state.py`、`inspect_control_state.py`）和证据 JSON 都是调查时的临时产物，不是生产代码或测试的依赖。

需要构建 GUI 时，优化构建输出到 `bin/`，避免替换仍在运行的根目录程序；打包时用 `data/` 覆盖 `bin/data/` 的 JSON（解法、自定义输入、关卡目录、字幕），不复制 `markers.json` 和 `*.sav`（标记与 Zork 存档属于各安装），已有的 `config.rc` 保留：

```powershell
jai -quiet first.jai -optimized -import_dir modules
```

## 自由摄像机与时间控制

### 时间倍率与 Q 视图（2026-10-10）

2026-10-15 检查的正式版 SHA-256 为 `363B991982202911830E5A50D3056648F920E491A745512784F7FA5E8D51F122`，`.text` RVA `0x1000`、大小 `6679830`。只读验证 `scripts/inspect_speed.jai` 发现基础倍率 RVA `0x8000e0`，原生按住快慢键倍率 `0x8000d8`，模拟 dt `0x802018`，累计时钟 `0x802020`。这些是本次观测值，不是代码里的固定地址。历史版本 `E9D70E5D8E3A66126770F530450978A192C32F598A2CC482E797878499E88744` 对应地址依次为 `0x7f20e0`、`0x7f20d8`、`0x7f4010`、`0x7f4018`。

`speed_memory.jai` 从连续的两次 `mulsd`、转换 float32、写 dt、累加并写回时钟的完整指令链解码地址，再核对另一处将两个 double 初始化为 `[1, 1]` 的指令。新版本在 float32 转换和 dt 写入之间增加了 30 字节暂停分支，因此同时识别旧的 48 字节链和新的 78 字节链，保留完整分支证据；任一模式内或跨模式存在多个匹配都拒绝。`scripts/inspect_speed_code.jai` 可只读导出 `.text` 辅助复核。地址必须位于可写且不可执行的模块数据段。后续读写核对保存的完整代码证据，只写基础倍率的 8 字节；原生快慢键逻辑保持有效。原生倍率每帧切换为 0.25 / 1 / 4，基础倍率在已检查的路径没有额外 clamp；公开 `speed` 命令仍限制为 0–4，内部临时控制允许最高 16×。

查询只申请读权限。修改会话保存原值和自己最后写入的值；正常清理恢复原值，外部已改变倍率时不覆盖对方的值。代码变动或读写失败时保留恢复状态并报错。未在本次开发中写入真实游戏时间或执行截图；隔离内存的恢复路径已测试，游戏内效果由用户手动验收。

编辑器也持有独立的临时倍率会话：播放档位乘以原基础倍率，正向拖动/滚轮和 `jump` 使用绝对 Rabbit 4×。`jump` 的目标在当前位置之前时，先发重置键再从头重放；反向拖动仍使用原撤销计时。暂停、完成、失焦、拖动松开或滚轮停止时恢复原值。右上角在播放/拖动/跳转期间显示最近一次验证的实际游戏倍率，停止后恢复所选档位。独立发送和普通编辑器播放通过只读会话采样基础倍率，使用累积的基准时间驱动按键和等待；倍率变化保留已走过的等待进度。无法验证倍率或基础倍率为零时停止正向播放并释放按键。

用户手动按 Q 后只读采样：位置约 `[79.968,68.990,80]`、四元数 `[-0.5,0.5,0.5,0.5]`、FOV/near/far `[0.478175,8,200]`、native mode `0`。`Camera_Control.orthoness` 位于 `0x378`，当前实体均为 0；`fov_expansion` 位于 `0x37c`，均为 1。原生非零 orthoness 路径会平移相机并缩窄 FOV（当前函数 RVA `0x2c1d20`），不适合在固定高度 80 直接替代为正交投影。

```powershell
jai -quiet scripts/inspect_speed.jai -import_dir ../modules
jai -quiet scripts/check_speed.jai -import_dir ../modules
```

第一个命令只读真实进程；第二个只操作隔离内存，验证时间控制、快捷键、自定义倍率和恢复失败。`scripts/inspect_render_controls.jai` 是只读调查工具，可输出 Q 视图及反射字段。

`show camera` 使用已验证的 camera layout 只读查询。`set camera` 在既有 freecam 会话内直接写入绝对 float32 XYZ，保留小数；没有通过 delta 相减再相加来换算绝对位置。

`lock` 保留已验证的冻结相机会话，清除待移动状态、释放鼠标捕获并停止消费新的移动键；已消费按键的 keyup 仍按原状态处理。`unlock` 恢复原 freecam 模式的控制。两条命令在提交和执行时均要求 freecam 已开启，不能隐式创建相机会话。锁定期间继续检查原场景、相机实体和姿态，失焦或身份变化时沿既有清理流程恢复跟随。快速输入提交导致的短暂焦点过渡（控制台隐藏、游戏窗口尚在激活）不再立即结束会话：存在待处理的快速提交时，会话保持到其激活期限；其余短暂失焦允许 0.5 秒宽限，超过后才沿既有清理流程停止。`freecam -topdown` 使用同一进程、同一场景的受控组锚点，将相机 X/Y 置于其上方，保留高度并保证至少 10 个世界单位的间距；水平朝向沿用进入时的视角并吸附到最近的 90°，pan 与 topdown 的 WASD 平移按屏幕方向换算为最近的网格轴（Q/E 仍沿世界 Z）。

noclip 和 `move -view` 从当前相机四元数的屏幕右方向导出地面坐标轴，选取最近的一对正交网格轴，保持整数步长及受控组间距。写入前复核相机代码、实体身份、方向和玩家所属场景；期间场景检查沿用整组写入的逐字段验证。无法读取相机时拒绝视角相对移动，显式世界坐标命令保持独立。相机角度恰在两条网格轴之间时优先选择 X 为右轴，不宣称复现游戏内部所有转向阈值。`scripts/check_camera_controls.jai`、`scripts/check_camera.jai` 和 `scripts/check_position_switch.jai` 使用隔离状态及合成内存验证这些行为。

`-topdown` 使用四元数 `[-0.5, 0.5, 0.5, 0.5]`，将相机局部 +X 映射到世界 -Z、屏幕右侧映射到 +X、屏幕上方映射到 +Y。该姿态在原生相机冻结并稳定后应用，退出仍恢复原视图。它不改变投影类型。

2026-10-16 游戏更新（正式版 SHA-256 `0B78355D928DED4F3703F6FF454F8D75AD69A45212F9765709E84418CC79D2C9`）把跟随分支的列表装载前移了 10 字节、更换了分支前的序言指令，并移除了原先是证据的 mode / position 引用。`camera_layout.jai` 新增 `retail-r15-2026-10` 配置：列表装载位于 `normal+65`、分支序言为新的 23 字节签名、以 `normal+55` 的摄像机列表引用替代旧的 `normal+65` 引用；旧的正式版配置保留为回退。此构建模块大小 `0x112e000`、`.text` 6625206 字节；探索迷雾指令位于 RVA `0x42290b`（单字节开关仍在 `+11`）、类型元数据在 `0x6b1078`、上传指令在 `0x423b22`（`upload_disp=0x5e0`，`0x5e0+0x184=0x764` 与标志栈位移一致）。该版本把标志存储的栈位移改成 `0x764`，它只有 4 字节对齐，而旧匹配器错误地要求 dword 存储 8 字节对齐，使唯一匹配被当成缺失。`fog_instruction_matches` 现将 dword 存储放宽为 4 字节对齐、指针槽仍要求 8 字节对齐，`mirror == stack + 8` 与上传位移一致性校验保持不变；`scripts/inspect_fog.jai` 增加标志存储候选与上传匹配输出，供下次更新对照。2026-10-16 版本上 `check_fog.jai` 32 项、`check_camera_controls.jai` 273 项回归通过，生产只读复检读到 `enabled=1`。

2026-10-17 游戏更新（正式版 SHA-256 `04EC997FB6C34BD205D55AEF9F46CC7F59ED7C84AE5186BB443CAA269E0BCF26`，文件 `12270080` 字节，映像 `0x112e000`，`.text` 6626182 字节）把跟随分支的场景基址寄存器从 `r15` 换成 `r12`：SIB 编码使相关指令各长一字节，模式分支入口位于 RVA `0x261262`，列表装载从 `normal+65` 移到 `normal+69`，冻结写入窗口从 `frozen-17` 移到 `frozen-19`；模式分支结构、`normal-23` 的 23 字节序言、渲染参数与活动场景引用保持原形。`camera_layout.jai` 新增 `retail-r12-2026-10-17` 配置并优先尝试，`retail-r15-2026-10` 及更早配置保留为回退；每种配置仍交叉验证模式分支、列表、冻结跳转、渲染参数和当前场景引用，保存完整字节并拒绝歧义。只读复检：manager 槽 RVA `0xB5B600`、相机 position / orientation / projection `0x3D98` / `0x3DB0` / `0x3DC0`、相机列表 `0x538`、模式槽 RVA `0xB5C990`；场景与五个位置字段 `0x00` / `0xA0` / `0x1D0` / `0x348` / `0x330`、探索迷雾（指令 RVA `0x422cdb`、类型元数据 `0x6b1090`、上传 RVA `0x423ef2`）和时间倍率（倍率 RVA `0x7f4050`、dt `0x7f6020`、时钟 `0x7f6028`）保持有效。离线检查 410 项、`check_camera_controls.jai` 273 项、`check_fog.jai` 32 项、`check_speed.jai` 79 项全部通过；普通与优化构建均编译成功。只读采样时原生相机模式曾读到 2、随后回到 0；开启 freecam 需要模式 0，若提示原生相机模式已被占用，先退出游戏内当前相机视图。freecam 的实际画面由用户手动验收。

2026-10-17 晚更新（正式版 SHA-256 `0AE10A513DAE25286FE93D0DB4FA8A2DF9A473BC07E1734E12BC1AD30166DB1C`，文件 `12327936` 字节，映像 `0x113c000`，`.text` 6684054 字节）：跟随分支的场景基址寄存器从 `r12` 换成 `r13`，无 SIB 编码使相关指令各短一字节，模式分支入口位于 RVA `0x26a10d`，gate 33 字节、`normal` 序言 19 字节、列表装载仍在 `normal+69`、冻结写入窗口回到 `frozen-17`；模式分支结构、`normal-23` 的 23 字节序言、渲染参数与活动场景引用保持原形。`camera_layout.jai` 改为只保留 `retail-r13-2026-10-17b` 一份配置：demo 与旧正式版配置（rbx、r15、r15-2026-10、r12）一并删除，项目自本次起只支持最新版本；配置交叉验证模式分支、列表、冻结跳转、渲染参数和当前场景引用，保存完整字节并拒绝歧义。时间倍率的 78 字节暂停门链未变（RVA `0x262430`），但 1x 默认值初始化副本改用对齐 `movaps` 存储（RVA `0x3558bc`，源 `0x140769b70`、目标 native `0x140802020`）；`speed_memory.jai` 改为只接受对齐 `movaps` 存储并要求唯一匹配（不再保留旧 `movups` 回退），`check_speed.jai` 改为“拒绝旧 movups 初始化形式”与“拒绝重复初始化证据”检查，`inspect_speed_code.jai` 增加初始化形式候选输出，供下次更新对照。指令解码所得：活动场景引用槽 RVA `0xB69600`、相机 position / orientation / projection `0x3D98` / `0x3DB0` / `0x3DC0`、相机列表 `0x538`、模式槽 RVA `0xB6A808`；场景与五个位置字段 `0x00` / `0xA0` / `0x1D0` / `0x348` / `0x330`、探索迷雾（指令 RVA `0x430d6b`、类型元数据 `0x6bf090`、上传 RVA `0x431f94`）保持有效；时间倍率地址：倍率 `0x802028`、原生 `0x802020`、dt `0x804018`、时钟 `0x804020`。

### 2026-10-31 构建兼容（2026-11-09 验证）

正式版 EXE SHA-256 为 `D802098B7CB85EADFC733B88D1554042FAD950C572E916FEBEA3F669A474A549`，文件 `12323328` 字节，映像 `0x113b000`，`.text` RVA `0x1000`、大小 `6674614` 字节。修复前，生产接口与离线 EXE 检查均明确拒绝旧相机配置；当前场景、受控玩家及五个位置字段、探索迷雾和基础时间倍率的只读检查仍通过。

相机更新基址由 `r13` 改为 `r12`，SIB 编码使模式 gate 从 33 字节变为 34 字节、正常分支开头从 19 字节变为 20 字节、冻结位置写入从 17 字节变为 19 字节。列表循环改用 `r15` 索引，并把相机实体装入 `rbx`；列表装载位于 `normal+70`。渲染参数及活动场景引用的指令形态保持不变。生产配置直接替换为 `retail-r12-2026-10-31`，不保留旧相机回退。

| 证据 | 本次构建观测 |
| --- | --- |
| 活动场景指针槽 RVA | `0xB68618`，引用位于 `0x8F914` |
| 模式 gate / 模式槽 RVA | `0x269E11` / `0xB69810` |
| 正常分支 / 列表装载 RVA | `0x26A35B` / `0x26A3A1` |
| 冻结写入 / 冻结分支 RVA | `0x26A5B4` / `0x26A5C7` |
| 渲染参数证据 RVA | `0x26C787` |
| 相机 position / orientation / projection | `0x3D98` / `0x3DB0` / `0x3DC0` |
| 相机列表 count / data | `0x538` / `0x540` |
| 五个玩家位置字段 | `0x00` / `0xA0` / `0x1D0` / `0x348` / `0x330` |
| 探索迷雾指令 / 类型 / 上传 RVA | `0x42EA1B` / `0x6BD088` / `0x42FC32` |
| 时间倍率 / 原生倍率 / dt / 时钟 RVA | `0x801028` / `0x801020` / `0x803070` / `0x803078` |

六段相机证据现在保存 `34/43/29/37/78/28` 字节，其中正常分支窗口包含前方 23 字节序言，列表窗口包含索引递增、第二次 count 比较与分支；这些用于发现和字段交叉验证的字节也全部参加会话复核。模式槽仍须位于可写、不可执行的模块数据段。新增隔离 PE 夹具覆盖最新指令、字段冲突、重复 gate、截断、代码范围外分支、不可写模式槽，以及每个保存字节的变化。`inspect_game_layout.jai` 额外打印四元数、FOV/near/far、相机数和六段证据的 RVA/长度，命令用法不变。

在 `magic_tower` 的只读复检中，相机模式为 `0`、相机列表包含两个已验证的 `Camera_Control`，四元数和投影 `[0.645772, 0.2, 200]` 通过校验；基础、原生及组合时间倍率均为 `1x`。此关的字幕未命中现有映射，是独立的数据问题，不影响相机验证。`check_speed.jai` 原有测试在拒绝旧初始化形式后复用了失败返回的布局；现于恢复夹具后重新解析，再验证速度写入所有权，运行时速度代码未改动。

`check_game_layout.jai` 连同当前 EXE 共 721 项、`check_camera_controls.jai` 273 项、`check_position_switch.jai` 142 项、`check_fog.jai` 32 项、`check_speed.jai` 82 项均通过，普通与优化构建成功。全项目格式检查仍报告 `src/game/commands.jai`、`src/ui/console.jai` 和 `scripts/qiekn/find_all_no_solution_levels.jai` 的既有格式问题，本次修改文件未被报告；未改动这些无关文件。没有自动写真实游戏内存或发送输入，重启助手后的 `freecam`、`freecam -topdown`、`freecam off` 实际效果与视角恢复由用户手动验收。

### 2026-11-11 构建兼容

正式版 EXE SHA-256 为 `978B302FD0952E4EA8D869553AEC875D9C635278A7D0F8CDB752F5A797A370AA`，文件 `12370944` 字节，映像 `0x1147000`，`.text` RVA `0x1000`、大小 `6721766` 字节。修复前相机配置与时间倍率两项失效；当前场景、受控玩家及五个位置字段、探索迷雾的只读检查仍然通过。

相机更新基址寄存器从 `r12` 换回 `r13`，无 SIB 编码使模式 gate 从 34 字节回到 33 字节、正常分支开头从 20 字节回到 19 字节、冻结位置写入从 19 字节回到 17 字节，模式槽与冻结写入的相对位置随之前移一字节；列表循环仍用 `r15` 索引、把 `Camera_Control` 装入 `rbx`，列表装载窗口位于 `normal+54`（27 字节，含 `inc r15`、第二次 count 比较、`jge` 与两次装载）。渲染参数与活动场景引用的指令形态未变。生产配置直接替换为 `retail-r13-2026-11-11`，不保留旧相机回退。

| 证据 | 本次构建观测 |
| --- | --- |
| 活动场景指针槽 RVA | `0xB744D0`，引用位于 `0x99CA9` |
| 模式 gate / 模式槽 RVA | `0x27263C` / `0xB75848` |
| 正常分支 / 列表装载 RVA | `0x272B7A` / `0x272BB0` |
| 冻结写入 / 冻结分支 RVA | `0x272DD3` / `0x272DE4` |
| 渲染参数证据 RVA | `0x274FB9`（渲染读取位于 `0x274FE8`） |
| 相机 position / orientation / projection | `0x3D98` / `0x3DB0` / `0x3DC0` |
| 相机列表 count / data | `0x538` / `0x540` |
| 五个玩家位置字段 | `0x00` / `0xA0` / `0x1D0` / `0x348` / `0x330` |
| 探索迷雾指令 / 类型 / 上传 RVA | `0x439D8B` / `0x6C9100` / `0x43AFB4` |

六段相机证据保存 `33/42/27/34/78/28` 字节；`normal-23` 的 23 字节序言与 19 字节正常分支开头合并成一段 42 字节窗口。字段交叉验证相应改为 `gate+3` 取 position、`normal+8` 取列表、`write_at+4` 取冻结位置写入目标、`list_at+4`（`list_at = normal+69`）取列表数据指针。

新增 `scripts/inspect_camera_code.jai`（只读）：一次输出 r13 模式 gate 的候选、解码出的 position/mode/normal/frozen RVA、两个分支与渲染窗口的字节，以及渲染与活动场景引用的匹配位置，供下次更新直接对照。只读复检在 `end1` 读到相机 mode `0`、3 个已验证的 `Camera_Control`、四元数 `[-0.411,0.413,0.573,0.576]` 与投影 `[0.611,0.2,200]`，全部通过校验。

`check_game_layout.jai` 连同当前 EXE 共 707 项、`check_camera.jai` 83 项、`check_camera_controls.jai` 272 项、`check_fog.jai` 32 项、`check_speed.jai` 72 项、`check_position_switch.jai` 142 项、`check_hud.jai` 100 项均通过，优化构建成功。根目录调试构建因正在运行的 `ootss-cmd.exe` 被占用而链接失败（LNK1104），未结束该进程；重启助手后再做一次调试构建即可。本次未写入真实游戏内存、未发送输入，`freecam`、`freecam -topdown`、`freecam off` 与视角恢复需手动验收。

#### 同版本的时间倍率修复

`speed` 与编辑器倍率在同一版本一起失效，报错为 “time multiplier evidence is missing or ambiguous”。78 字节暂停门链本身没有变化（RVA `0x26A5A0`，`gap = 30`），失效的是独立初始化证据：1x 默认值副本又改回未对齐 `movups`（`0F 11`）存储，位置在 RVA `0x341315`（`movaps` 装载 `0F 28 05` → `0F 11 05` 存储 → `lea r12,[rsp+0x2B0]`）。生产代码上一轮只接受对齐 `movaps`（`0F 29`），因此唯一初始化证据匹配失败。

`speed_memory.jai` 改为只接受 `movups` 形式（仍要求唯一匹配，不保留 `movaps` 回退）；`check_speed.jai` 的对应检查改为“拒绝旧 `movaps` 初始化形式”。指令解码所得：倍率 RVA `0x80D090`、原生倍率 `0x80D088`、模拟 dt `0x80F058`、累计时钟 `0x80F060`、初始化源 `0x774330`（store 目标 `0x80D088` 只有 8 字节对齐，因此必须是 `movups`）。只读复检读到基础、原生及组合倍率均为 `1x`。

这提醒：`inspect_speed.jai` 与 `inspect_game_layout.jai` 覆盖的是不同能力，只读诊断必须逐项运行，不能用其中一项通过推断其他项正常。

全局 HUD 使用独立只读 `Game_Position_Reader` 显示当前关卡及玩家坐标，复用受控组锚点规则，不向编辑器录制加入连续位置采样。场景读取可复用已验证的指令定位信息，仍重新读取 manager、名称和选择状态。参见 [自由摄像机与 HUD 文档](camera.md)、`scripts/check_camera.jai` 与 `scripts/check_hud.jai`。

地图拍摄功能已移除：相机接管任务、截图、拼接、瓦片工具及相关命令不再提供。自由摄像机的姿态、绝对坐标、输入及视图恢复检查保留在 `scripts/check_camera.jai`；相机布局、锁定控制、HUD、时间倍率与时停仍独立维护。

移除后的检查：`check_camera.jai` 83 项、`check_camera_controls.jai` 272 项、`check_game_layout.jai` 连同当前 EXE 721 项、`check_speed.jai` 72 项、`check_time_stop.jai` 149 项、`check_hud.jai` 100 项、`check_solutions.jai` 599 项、`check_position_switch.jai` 142 项、`check_fog.jai` 32 项均通过；普通与优化构建成功。

### 2027-01-02 更新兼容

本次验证的正式版 EXE SHA-256 为 `7D7B2FCF7F8001771252D6D928BE591018A360FA80374DA7046F0504543A613E`，映像大小 `0x1155000`，`.text` RVA `0x1000`、大小 `6775782` 字节。更新后相机布局与速度暂停门签名均失效；`noclip` 使用相机四元数换算屏幕方向，因此也被相机布局校验阻止。修复前的只读现场检查仍能读取 `jenga_assorted`、受控玩家 `[12,11,0]` 和五个位置字段 `[0,160,464,840,816]`。

相机更新改用 `rsi` 保存场景 manager、`rbx` 保存列表索引、`r15` 保存摄像机实体。模式 gate 为 33 字节，列表装载位于 `normal+68`，列表循环证据起于 `normal+52`；冻结位置写入窗口为 `frozen-15`。生产配置替换为 `retail-rsi-2027-01-02`，仍交叉验证两次列表 count、位置写入、渲染参数、活动场景引用与可写模式槽，保留六段完整证据 `33/42/27/32/78/28` 字节。模式 gate / 正常分支 / 冻结分支 RVA 分别为 `0x27A507` / `0x27AA3C` / `0x27ACCB`，活动场景槽为 `0xB82658`，模式槽为 `0xB83788`；相机位置、四元数、投影和列表字段仍为 `0x3D98` / `0x3DB0` / `0x3DC0` / `0x538`。这份修复同时恢复 `freecam`、`noclip` 和 `move -view` 的布局发现。

速度更新在两个 `mulsd` 后通过 `xmm1` 和两次条件跳转选择暂停时的 dt，暂停门从 30 字节变为 27 字节，完整更新链为 75 字节。新增完整指令匹配，保留独立的 1x 初始化、倍率邻接关系、时钟读写一致性和歧义检查。更新链 RVA 为 `0x270840`，基础倍率 / 原生倍率 / dt / 时钟 RVA 分别为 `0x81B0E8` / `0x81B0E0` / `0x81D0E0` / `0x81D0E8`；初始化证据位于 `0x368730`，仍采用对齐 `movaps`。这些地址仅记录观测值，运行时继续从代码解码。

`check_game_layout.jai` 增加对传入 EXE 的独立时间链、数据段与 1x 默认值检查，连同当前 EXE 共 710 项通过；`check_speed.jai` 176 项、`check_camera.jai` 83 项、`check_camera_controls.jai` 272 项、`check_position_switch.jai` 142 项、`check_time_stop.jai` 149 项均通过。新增速度夹具覆盖暂停判断、寄存器、跳转变化、截断、重复及混合签名、每个证据字节的修改、up/down 与原值恢复。当前编译器的 `NewArray` 参数名为 `initialize`，同步修正了 Simp 中一处旧参数名以完成普通及优化构建。

修复后的真实进程只读复核在 `overworld` 成功：受控玩家 `[81,108,-18]`，相机模式 `0`、12 个已验证摄像机、位置 `[79.969955,99.430725,3.396504]`、投影 `[0.610865,0.2,400]`，四元数与六段证据均通过校验；基础、原生及组合速度均为 `1x`。检查没有写入真实游戏内存或发送输入，`freecam`、`freecam -topdown`、`freecam disable`、`speed up/down/reset` 和 `noclip` 的实际操作与视角恢复仍需在游戏内复测。
