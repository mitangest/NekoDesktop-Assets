# NekoDesktop-Assets（v0.10.x 外置资源仓库）

本仓库是 **[NekoDesktop](https://github.com/mitangest/NekoDesktop.git)**（面向 Windows 11 现代新设备的 Vulkan 1.4 Core + DirectComposition 原生轻量 2D 动态壁纸与桌宠引擎）的**独立外置资源仓库**，按大类（如 `nekopara` 及后续自定义模型分类）集中管理角色模型、硬件 `BC7` 块压缩图集、交互会话配置、FLAC 压缩语音包与静态/分时段动态背景。

- **主程序开源仓库**：https://github.com/mitangest/NekoDesktop.git
- **外置资源仓库（本仓库）**：https://github.com/mitangest/NekoDesktop-Assets.git

> [!IMPORTANT]
> **主程序与资源包版本映射规范**：
> - 外置资源包版本号采用 **`v<主版本>.<次版本>.x`** 形式（如 `v0.10.x`、`v1.0.x`、`v1.2.x`），当前本仓库 `names.json` 声明 `"assets_version": "v0.10.x"`；
> - 主程序 `NekoDesktop.exe` 版本号前两段与资源包对应，末段用于程序小改动或错误修复：例如 **`v0.10.0`、`v0.10.1`、`v0.10.99`** 的 `NekoDesktop.exe` 均可直接使用本 `v0.10.x` 资源包，而 `v1.0.0`、`v1.0.11` 则对应 `v1.0.x` 资源包；若前两段不匹配，`NekoDesktop.exe` 启动时会自动拦截提示，防止误用错版资源。

---

## 1. 快速克隆部署与日常同步

将本仓库直接克隆为 `NekoDesktop.exe` 同级的 **`assets`** 文件夹，双击 `NekoDesktop.exe` 即可自动识别并以纯本地便携模式启动：

```powershell
# 在存放 NekoDesktop.exe 的目录下执行：
git clone --depth 1 https://github.com/mitangest/NekoDesktop-Assets.git assets
```

部署完成后的标准目录结构：

```text
NekoDesktop/
├── NekoDesktop.exe           # 主程序可执行文件（来自 NekoDesktop 主仓库）
├── assets/                   # 本仓库克隆目录 (NekoDesktop-Assets)
└── config/                   # 首次保存设置后自动生成的本地配置目录
```

后续拉取最新资源更新：

```powershell
cd .\assets
git pull
```

---

## 2. 当前资源规模与存储特性（v0.10.x）

- **内置大类 `nekopara`**：
  - **角色（8 组 / 共 195 套服装变体）**：`chocola`（36 套）、`vanilla`（37 套）、`coconut`（32 套）、`azuki`（26 套）、`maple`（24 套）、`cinnamon`（24 套）、`fraise`（12 套）、`milk`（4 套）
  - **共享语音**：`270` 条 `.flac` 压缩语音（存放于各角色分组 `audio/` 下，服装目录通过 `audio` 相对路径文本链接共享，运行期按需内存解码）
  - **背景图库**：`16` 张静态背景（`.bc7`）+ `35` 组分时段动态背景（`backgrounds/nekopara/dynamic/`）
- **硬件 `BC7` 块压缩（`NKBC7` 容器）**：
  - 全部 323 张角色图集与背景贴图均已转换为 4×4 紧凑裁剪 + Alpha 占用网格预烘焙 + `zlib` 封装的 `.bc7` 硬件块压缩纹理（`VK_FORMAT_BC7_UNORM_BLOCK`，同时向下兼容直接放入 `.png`）。
  - 仓库总磁盘体积由 `800.55 MB` 压缩至约 **`538 MB`**，GPU 纹理总显存与采样带宽占用下降 **`81.2%`**（`6962 MB -> 1311 MB`）。
  - 单文件均远低于 GitHub `100 MB` 限制，无需安装 Git LFS，配合 `.gitattributes` `binary -delta` 实现高速克隆与拉取。

---

## 3. 目录结构总览（v2 Schema）

```text
assets/
├── names.json                              # 根级中文名、动态壁纸统一切换时间表与版本配置 (v0.10.x)
├── docs/                                   # 资源包 Schema 规范与自定义模型制作导入文档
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
│       │       ├── session.nks.json        # 必需：交互会话与触摸反应配置
│       │       ├── meta.json               # 可选：cutoff_y、display_name、order、hidden
│       │       ├── audio                   # 指向 ../audio/main 的相对路径文本链接
│       │       └── textures/
│       │           └── 0.bc7               # 硬件 BC7 压缩图集（亦兼容 0.png）
│       │
│       └── <单套模型ID>/                    # 亦支持无多套服装的单层自制模型直接放在大类目录下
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

---

## 4. 资源文档导航

如需新增自制 E-mote 模型、扩充静态/动态壁纸或编写触摸语音交互配置，请查阅本仓库 `docs/` 文档：

| 文档路径 | 说明 |
| :--- | :--- |
| [docs/README.md](docs/README.md) | 资源仓库文档索引与快速查阅说明 |
| [docs/custom-assets-guide.md](docs/custom-assets-guide.md) | `names.json` / `session.nks.json` / `meta.json` 完整规范与自定义模型导入教程 |

---

## 5. 致谢与版权声明

- **思路致谢**：`NekoDesktop` 引擎的设计思路借鉴自 **[Chocola-X (Chocola)](https://github.com/Chocola-X)** 的 Linux 动态桌面开源项目 **[NekoMote](https://github.com/Chocola-X/NekoMote.git)**，特此致谢。
- **素材版权声明**：本仓库所含官方游戏作品的角色立绘、模型网格、背景图像与角色语音素材版权均归各自原作品权利人与发行方所有，**仅供个人非商业学习、技术研究与桌面自用交流**，严禁用于任何商业用途。
