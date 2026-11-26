# NekoDesktop-Assets（v0.10.x 外置资源私有仓库）

本仓库为 **NekoDesktop v0.10.x 系列**（Windows 11 + Vulkan 1.4 定制版动态壁纸）的**独立外置资源仓库**，按大类（如 `nekopara` 及后续自定义模型分类）集中管理角色模型、硬件 `BC7` 块压缩图集、交互会话配置、压缩语音包与静态/分时段动态背景。

> [!IMPORTANT]
> **版本绑定与映射规范**：
> - 外置资源包版本号采用 **`v<主版本>.<次版本>.x`** 形式（如 `v0.10.x`、`v1.0.x`、`v1.2.x`），当前本资源库 `names.json` 声明 `"assets_version": "v0.10.x"`；
> - 主程序版本号前两段与资源包版本对应，末段用于小改动或错误修复：例如 `v0.10.0`、`v0.10.1`、`v0.10.99` 的 `NekoMote.exe` 均可直接使用 `v0.10.x` 资源包，而 `v1.0.0`、`v1.0.11` 则对应 `v1.0.x` 资源包；若前两段版本不匹配，`NekoMote.exe` 启动时会明确告警拦截，防止误用错版资源。

---

## 1. 当前资源规模与存储特性（v0.10.x）

- **内置大类 `nekopara`**：
  - **角色（8 组 / 共 195 套服装变体）**：`chocola`（36 套）、`vanilla`（37 套）、`coconut`（32 套）、`azuki`（26 套）、`maple`（24 套）、`cinnamon`（24 套）、`fraise`（12 套）、`milk`（4 套）
  - **共享语音**：`270` 条 `.flac` 压缩语音（存放于各角色分组 `audio/` 下，服装目录通过 `audio` 相对路径文本链接共享）
  - **背景图库**：`16` 张静态背景（`.bc7`）+ `35` 组分时段动态背景（`backgrounds/nekopara/dynamic/`）
- **硬件 `BC7` 块压缩（`NKBC7` 容器）**：
  - 全部 323 张角色图集与背景贴图均已转换为 4×4 紧凑裁剪 + Alpha 占用网格预烘焙 + `zlib` 封装的 `.bc7` 硬件块压缩纹理（`VK_FORMAT_BC7_UNORM_BLOCK`，同时也向下兼容放入 `.png`）。
  - 仓库总磁盘体积由 `800.55 MB` 降至约 **`538 MB`**（贴图部分 `764.9 MB -> 501.9 MB`），GPU 纹理总显存与采样带宽占用下降 **`81.2%`**（`6962 MB -> 1311 MB`）。
  - 单文件均远低于 GitHub `100 MB` 限制，无需启用 Git LFS，配合 `.gitattributes` `binary -delta` 实现高速推送与克隆。

---

## 2. 目录结构与大类配置规范（v2 Schema）

```text
assets/
├── names.json                              # 根级中文名、动态壁纸统一时间表与版本配置（assets_version: "v0.10.x"）
├── icons/
│   └── toggle.png                          # 浮动控制按钮与系统托盘图标 (RGBA PNG)
│
├── characters/
│   └── <大类ID>/                            # 如 nekopara，或后续新增的 custom / 其他作品大类
│       ├── names.json                      # 可选：大类独立局部名称与时段配置（方便模块化拖入新包）
│       ├── <角色ID>/                        # 多服装角色目录（如 chocola / vanilla）
│       │   ├── audio/                      # 角色共享语音目录（*.flac）
│       │   └── <服装变体ID>/                # 具体服装目录
│       │       ├── model.nkm               # 必需：二进制模型容器
│       │       ├── session.nks.json        # 必需：交互会话配置
│       │       ├── meta.json               # 可选：cutoff_y、display_name、order、hidden
│       │       ├── audio                   # 指向 ../audio/main 的相对路径文本链接
│       │       └── textures/
│       │           └── 0.bc7               # 硬件 BC7 压缩图集（亦兼容 0.png）
│       │
│       └── <单套模型ID>/                    # 亦支持无多套服装的单层自制模型直接放在大类目录下！
│           ├── model.nkm
│           ├── session.nks.json
│           ├── meta.json
│           └── textures/0.bc7
│
└── backgrounds/
    └── <大类ID>/                            # 如 nekopara，支持与任意大类的角色跨分类自由混搭
        ├── *.bc7                           # 静态背景（亦兼容 *.png）
        └── dynamic/
            └── <动态背景组ID>/              # 切换时间统一由 names.json["dynamic_schedule"] 控制，目录内仅存图片
                ├── A.bc7
                ├── B.bc7
                └── C.bc7
```

### `assets/names.json` 配置示例

```json
{
  "version": 2,
  "assets_version": "v0.10.x",
  "dynamic_schedule": {
    "transition_seconds": 1.8,
    "phases": [
      { "image": "A", "start": "06:00" },
      { "image": "B", "start": "16:00" },
      { "image": "C", "start": "18:00" }
    ]
  },
  "categories": {
    "nekopara": {
      "title": "nekopara",
      "character_groups": {
        "chocola": "巧克力",
        "vanilla": "香草"
      },
      "characters": {
        "chocola/maid": "女仆·原版",
        "vanilla/pajama": "睡衣·原版"
      },
      "backgrounds": {
        "BG_07A": "八景岛水族馆广场"
      },
      "dynamic_backgrounds": {
        "BG_01": "La Soleil 初版正门"
      }
    },
    "custom": {
      "title": "自制模型",
      "characters": {
        "my_avatar": "看板娘一号"
      }
    }
  }
}
```

---

## 3. 新建自定义 E-mote 模型一键导入指南

使用编译产物中的 `nekomote_import.exe` 可将 E-mote 编辑器或 `FreeMote`（`PsbDecompile`）导出的 `<model.json>` + `<model.resx.json>` 一键编译为 `.nkm` + `.bc7` + 自动推导 `cutoff_y` + 初始 `session.nks.json` 并自动注册进 `assets/names.json`：

```powershell
nekomote_import.exe path\to\model.json path\to\model.resx.json `
  --assets D:\MFiles\NekoDesktop\assets `
  --category custom --category-title "自制模型" `
  --character my_avatar --display-name "看板娘一号"
```

（若同一个自制角色包含多套服装，追加 `--character-title "看板娘" --variant maid --display-name "女仆装"` 即可自动生成三级折叠结构。）

---

## 4. 版权与私有托管声明

本仓库内的官方游戏角色立绘、模型网格、背景图像与角色语音素材版权均归各自原作品权利人所有，**严格仅限个人私有仓库备份与自用**，请勿设为 Public 或对外公开分发。
