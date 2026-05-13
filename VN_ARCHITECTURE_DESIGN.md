# 视觉小说项目架构设计

本文档基于当前 Godot 4.6 + Dialogic 插件项目状态整理，用于后续制作视觉小说时作为架构参考。目标是在不直接修改 Dialogic 插件源码的前提下，构建一套完整、可维护、可扩展的视觉小说系统。

## 1. 项目目标

使用 Dialogic 制作一款具备常见视觉小说功能的游戏，并在此基础上实现以下额外需求：

- 类似《千恋万花》的流程图系统。
- 存档可以移动、复制、删除。
- 历史记录可以跳转。
- 资源替换流程清晰，便于后期替换立绘、背景、CG、BGM、UI 等素材。
- 整体视觉风格参考《千恋万花》，但应形成项目自己的美术语言。

## 2. 当前插件能力判断

当前项目已启用 Dialogic 插件，Dialogic 适合承担视觉小说的核心播放层。

Dialogic 已提供的主要能力包括：

- 文本播放。
- 角色立绘。
- 背景切换。
- 音频与语音。
- 选择项。
- 条件分支。
- 变量系统。
- Label / Jump 跳转。
- 基础存读档。
- 历史记录。
- 已读记录。
- Visual Novel 默认 Layout / Style。
- Glossary 词条系统。

因此，推荐让 Dialogic 负责剧情执行和基础 VN 事件系统；项目自身负责标题菜单、存读档界面、流程图、资源管理、解锁系统、历史跳转增强、设置界面等外围系统。

## 3. 总体架构原则

核心原则：不要直接修改 `addons/dialogic` 插件本体。

原因：

- 插件升级时不容易覆盖自定义逻辑。
- 项目逻辑和第三方插件边界清晰。
- 出问题时方便判断是插件问题还是项目扩展问题。
- 后续替换 UI、资源、存档格式时更安全。

推荐将项目分为四层：

```text
Game Shell
标题、菜单、设置、鉴赏、流程图、存读档 UI

VN Runtime
VNGameManager
SaveSlotService
HistoryJumpService
RouteMapService
AssetRegistry
UnlockService
SettingsService

Dialogic Adapter
只通过 Dialogic API/信号交互，不直接改插件源码

Content/Data
时间线、角色、背景、CG、BGM、路线图、资源清单
```

## 4. 推荐目录结构

```text
res://Scenes/
  Main.tscn
  Title/
  VN/
  Menus/
  Flowchart/
  SaveLoad/
  Gallery/

res://Scripts/
  VNGameManager.gd
  DialogicBridge.gd
  SaveSlotService.gd
  HistoryJumpService.gd
  RouteMapService.gd
  AssetRegistry.gd
  UnlockService.gd
  SettingsService.gd

res://Data/
  asset_manifest.tres
  route_map.tres
  save_schema.gd
  unlock_flags.tres

res://Assets/
  Characters/
  Backgrounds/
  CG/
  UI/
  BGM/
  SE/
  Voice/
  Fonts/
  Placeholders/
```

如果后期更偏向文本数据管理，也可以将部分 `.tres` 改为 `.json`。但在 Godot 内部编辑体验上，`.tres` / `Resource` 类型更适合做可视化资源配置。

## 5. 核心系统职责

### 5.1 VNGameManager

负责游戏主流程调度。

职责：

- 新游戏。
- 继续游戏。
- 进入指定章节。
- 暂停 / 恢复 Dialogic。
- 切换标题、正文、菜单、流程图、存读档界面。
- 管理当前路线、章节、结局状态。

它不直接处理存档文件细节，也不直接管理资源路径，而是调用其他服务。

### 5.2 DialogicBridge

负责项目系统和 Dialogic 之间的适配。

职责：

- 封装 `Dialogic.start()`。
- 监听 Dialogic timeline、label、event、choice 等信号。
- 将 Dialogic 状态转换成项目可用的数据。
- 避免项目各处散落 Dialogic API 调用。

建议所有项目系统都通过 `DialogicBridge` 与 Dialogic 交互，而不是到处直接调用 Dialogic。

### 5.3 SaveSlotService

负责存档槽管理。

Dialogic 的默认存档目录是：

```text
user://dialogic/saves/
```

每个存档槽本质上是一个文件夹，因此非常适合实现移动、复制、删除等功能。

建议提供接口：

```text
list_slots()
get_slot_meta(slot_id)
save_to_slot(slot_id)
load_slot(slot_id)
copy_slot(from_slot, to_slot)
move_slot(from_slot, to_slot)
delete_slot(slot_id)
rename_slot(slot_id, new_name)
export_slot(slot_id, target_path)
import_slot(source_path)
```

Dialogic 已有以下基础能力可以复用：

- `get_slot_names()`
- `get_slot_info()`
- `set_slot_info()`
- `get_slot_thumbnail()`
- `delete_slot()`
- `save()`
- `load()`

项目侧主要补齐复制、移动、重命名、导入、导出和 UI 元信息。

### 5.4 HistoryJumpService

Dialogic 自带历史记录显示，但默认并不等于完整回滚系统。

如果要实现“历史记录可以跳转”，建议为历史记录额外保存跳转锚点。

每条历史记录建议包含：

```text
text
speaker
timeline_path
event_index
label
route_flags_snapshot
variables_snapshot
timestamp
is_safe_jump_point
```

跳转分两种：

- 轻量跳转：跳到指定 timeline + label / event index。
- 完整回滚：读取当时保存的小型状态快照。

推荐先实现“安全锚点跳转”，即只允许跳到章节开头、选择前、场景开始等稳定位置。这样可以避免背景、立绘、BGM、变量状态错乱。

### 5.5 RouteMapService

负责类似《千恋万花》的流程图系统。

流程图不要完全依赖自动扫描 Dialogic 时间线生成。推荐半自动方案：剧情作者维护路线图数据，运行时根据 Dialogic 信号更新节点状态。

节点类型建议：

```text
chapter
choice
route
ending
scene
```

节点字段建议：

```text
id
title
timeline_path
label
event_index_optional
parents
children
route
thumbnail
unlock_condition
visited_flag
```

运行时可监听：

- `Dialogic.Jump.passed_label`
- `Dialogic.Jump.switched_timeline`
- `Dialogic.event_handled`
- 选择项结果

流程图 UI 建议：

- 已读节点高亮。
- 未读节点半透明。
- 未解锁路线隐藏或显示为问号。
- 不同角色路线使用不同颜色。
- 关键选择节点可展开显示选项。
- 点击已解锁节点可以回放或跳转。

### 5.6 AssetRegistry

负责资源替换。

建议不要让剧情和系统到处硬编码资源路径，而是建立逻辑 ID 到实际资源路径的映射。

示例：

```text
bg_shrine_day -> res://Assets/Backgrounds/shrine_day.png
char_main_smile -> res://Assets/Characters/Main/smile.png
bgm_daily_01 -> res://Assets/BGM/daily_01.ogg
ui_textbox_default -> res://Assets/UI/Skins/textbox_default.tres
```

资源替换时只需要：

- 修改 manifest。
- 或保持同路径替换文件。
- 或切换资源包配置。

同时建议准备占位资源：

```text
res://Assets/Placeholders/
```

缺资源时自动 fallback 到占位资源，避免游戏运行中直接报错或黑屏。

### 5.7 UnlockService

负责全局解锁状态。

可管理：

- 已读文本。
- 已通关结局。
- 已解锁 CG。
- 已解锁 BGM。
- 已解锁流程图节点。
- 已解锁角色路线。

这类数据应进入全局存档，而不是普通剧情存档槽。Dialogic Save 提供了 global info 能力，可以作为基础。

### 5.8 SettingsService

负责设置项。

建议管理：

- 文字速度。
- 自动播放速度。
- 已读快进策略。
- 未读快进是否允许。
- BGM 音量。
- SE 音量。
- Voice 音量。
- 窗口 / 全屏。
- 分辨率。
- 语言。
- 字体。
- UI 透明度。

设置项应为全局配置，不绑定单个存档。

## 6. 视觉小说常见功能规划

建议功能列表：

- 标题菜单。
- 新游戏。
- 继续游戏。
- 存档。
- 读档。
- 自动播放。
- 快进。
- 已读快进。
- 历史记录。
- 历史跳转。
- 设置界面。
- 流程图。
- CG 鉴赏。
- BGM 鉴赏。
- 结局列表。
- 章节回放。
- 语音重播。
- 文本隐藏。
- 截图缩略图存档。
- 自动存档。
- 快速存档 / 快速读档。

Dialogic 可以承担正文播放的大部分能力；菜单、流程图、鉴赏、存档管理建议项目自制。

## 7. 存档系统设计

### 7.1 存档数据结构

每个存档槽建议包含：

```text
state.txt
info.txt
thumbnail.png
extra_meta.txt / extra_meta.json / extra_meta.tres
```

其中：

- `state.txt`：Dialogic 状态。
- `info.txt`：Dialogic slot info。
- `thumbnail.png`：截图。
- `extra_meta`：项目自定义信息。

自定义信息建议包括：

```text
slot_id
display_name
chapter_title
route_name
timeline_path
label
play_time
real_save_time
text_preview
is_auto_save
is_quick_save
version
```

### 7.2 复制、移动、删除

复制和移动都应以 slot 文件夹为单位。

注意事项：

- 复制时需要生成新的 slot id。
- 移动时需要检查目标 slot 是否已存在。
- 删除前 UI 应二次确认。
- 如果当前 latest slot 被删除，需要同步更新 latest slot。
- 如果启用加密，导入导出必须使用相同加密设置。

## 8. 历史跳转设计

历史跳转最大的风险是状态不一致。

例如，玩家点击历史中的某一句台词，如果只是跳回那一句文本，可能会出现：

- 背景没有恢复。
- 立绘状态不对。
- BGM 不对。
- 变量不对。
- 后续分支状态不对。

因此建议：

1. 普通文本历史只用于阅读和语音重播。
2. 章节开始、选择前、关键场景开始记录安全锚点。
3. 历史界面只对安全锚点显示跳转按钮。
4. 如需精确回滚，再为关键点保存完整状态快照。

第一阶段推荐实现“安全锚点跳转”，成本低且稳定。

## 9. 流程图设计

流程图应作为独立系统，而不是 Dialogic 编辑器功能的延伸。

### 9.1 数据驱动

使用 `route_map.tres` 或 `route_map.json` 维护路线结构。

示例：

```text
common_01
  -> choice_01
    -> route_a_01
    -> route_b_01
    -> route_c_01
```

每个节点绑定 Dialogic timeline + label。

### 9.2 解锁规则

节点状态：

```text
locked
unvisited
visited
completed
```

流程图点击行为：

- locked：不可点击。
- unvisited：可显示但不可跳转，或只显示提示。
- visited：可跳转 / 回放。
- completed：可跳转 / 回放 / 查看分支。

### 9.3 视觉风格

参考《千恋万花》的流程图气质：

- 分支清晰。
- 角色路线分色。
- 节点像章节卡片或绘马。
- 背景可使用和纸、淡纹理、神社/樱花元素。
- UI 要轻，不遮挡信息。

## 10. 样式自定义方案

Dialogic 的样式可以自己调整，而且可调整程度很高。

Dialogic 默认 Visual Novel Style 是分层结构，主要包括：

- 背景层。
- 立绘层。
- 输入层。
- 文本框层。
- 词条弹窗层。
- 选项层。
- 文本输入层。
- 历史层。

可以分别调整：

- 文本框底图。
- 文本框透明度。
- 角色名框样式。
- 字体。
- 字号。
- 字色。
- 描边 / 阴影。
- 选项按钮普通状态。
- 选项按钮 hover 状态。
- 选项按钮 focus 状态。
- 历史记录条目。
- 历史记录背景。
- 立绘位置。
- 背景显示方式。

### 10.1 推荐做法

不要直接改 Dialogic 默认样式文件。

推荐流程：

1. 复制 Dialogic 默认 Visual Novel Style。
2. 复制需要修改的 layout layer scene。
3. 将复制后的资源放到项目自己的目录。
4. 在自定义 Dialogic Style 中引用复制后的 scene。
5. 后续只维护项目自己的样式。

建议目录：

```text
res://Scenes/VN/Layout/
res://Assets/UI/Skins/
res://Assets/UI/Textures/
res://Assets/Fonts/
```

### 10.2 样式修改深度

轻量修改：

- 换字体。
- 改颜色。
- 改透明度。
- 替换文本框图片。
- 替换按钮图片。

中等修改：

- 修改 `.tres` Theme。
- 修改 StyleBox。
- 调整文本框、选项、历史记录节点布局。

深度修改：

- 自定义 Dialogic layout scene。
- 自定义历史层逻辑。
- 自定义选项层动效。
- 自定义文本框动画。
- 自定义语音重播、历史跳转按钮。

对于本项目，推荐采用“中等修改 + 部分深度修改”：

- 正文 UI 基于 Dialogic 自定义样式。
- 存档界面自制。
- 流程图界面自制。
- 标题界面自制。
- 设置界面自制。
- 历史记录在 Dialogic 历史层基础上扩展。

## 11. 美术方向建议

整体参考《千恋万花》，但不直接复制。

建议方向：

- 和风。
- 纸纹。
- 淡金色线条。
- 樱花、神社、木纹等元素。
- 清爽、柔和、明亮。
- 文本框不要过重，避免压住画面。
- 按钮应有细腻 hover / focus 反馈。
- 流程图可以使用卷轴、绘马、枝条感设计。

界面重点：

- 标题界面突出作品名和主视觉。
- 正文界面保持沉浸。
- 存档界面重视缩略图和章节信息。
- 流程图界面重视可读性。
- 历史界面重视快速回看和跳转。

## 12. 当前项目风险

当前 `project.godot` 中登记了：

```text
res://assets/Timelines/1-1-1.dtl
```

但当前项目目录中没有 `assets` 目录，也没有搜到对应 `.dtl` 文件。

这意味着 Dialogic 时间线资源路径可能已经失效。正式进入实现前，建议优先处理：

- 恢复或创建 `assets/Timelines/`。
- 确认 `1-1-1.dtl` 是否应存在。
- 或清理 `project.godot` 中失效的 Dialogic timeline 配置。
- 统一资源目录大小写，例如使用 `Assets/` 还是 `assets/`。

## 13. 推荐实施顺序

1. 修复资源目录和 Dialogic 时间线路径。
2. 建立项目目录结构。
3. 创建 `VNGameManager` 和 `DialogicBridge`。
4. 建立资源 manifest 和占位资源 fallback。
5. 制作基础标题界面和正文入口。
6. 复制并自定义 Dialogic VN Style。
7. 实现 SaveSlotService。
8. 制作存读档 UI。
9. 实现 HistoryJumpService 的安全锚点。
10. 建立 RouteMapService 和流程图数据。
11. 制作流程图 UI。
12. 实现设置、鉴赏、解锁系统。
13. 统一美术风格和动效。

## 14. 结论

Dialogic 适合作为视觉小说播放核心，但项目不应完全依赖插件编辑器完成所有系统。

推荐方案是：

- Dialogic 负责剧情执行。
- 项目侧负责游戏壳、存档管理、流程图、资源替换、历史跳转增强、设置和鉴赏。
- UI 样式可以深度自定义，但应复制到项目目录后修改。
- 不直接修改 `addons/dialogic`，以降低后续维护和升级风险。

这种架构能同时满足视觉小说常规功能、资源替换需求，以及类似《千恋万花》的流程图和整体体验目标。
