# NekoDesktop-Assets（外置资源私有仓库）

本仓库为 **NekoDesktop**（Windows 11 + Vulkan 1.4 定制版动态壁纸）的**独立外置资源仓库**，集中管理全部角色模型、纹理图集、交互会话配置、压缩语音包与静态/分时段动态背景。

通过将大体积素材与主程序源码分仓托管：
- 修改引擎代码无需重传 `800 MB` 资源，新增或更新角色/背景也无需重新编译 `NekoMote.exe`；
- 本仓库直接位于实际运行目录 `D:\MFiles\NekoDesktop\assets`，本地增删资源实机验证无误后即可直接 `git push` 同步至云端。

---

## 1. 当前资源规模与 Git 存储说明

- **角色分组（8 组 / 共 195 套服装变体）**：
  - `chocola`（巧克力，36 套）、`vanilla`（香草，37 套）、`coconut`（椰子，32 套）、`azuki`（红豆，26 套）、`maple`（枫，24 套）、`cinnamon`（桂，24 套）、`fraise`（草莓，12 套）、`milk`（牛奶，4 套）
- **角色语音**：`270` 条 `.flac` 压缩语音（存放于各角色分组 `audio/` 下，各服装变体通过 `audio` 相对路径链接文件共享，避免重复占用空间）
- **背景图库**：`16` 张静态背景（`.png`）+ `35` 组分时段动态背景（`backgrounds/dynamic/`）
- **体积与 LFS 策略**：
  - 仓库总计约 **`800.55 MB`**，最大单文件仅 **`3.90 MB`**（远低于 GitHub 普通仓库单文件 `100 MB` 限制）。
  - **刻意不使用 Git LFS**（避免触发 GitHub 免费私有库每月仅 `1 GB` 的 LFS 流量配额限制），而是通过 `.gitattributes` 为 `.png` / `.flac` / `.nkm` 配置 `binary -delta`，禁用无意义的二次差分压缩以最大化推送与克隆速度。

---

## 2. 目录结构与文件规范

```text
assets/
├── icons/
│   └── toggle.png                          # 浮动控制按钮与系统托盘图标 (RGBA PNG)
│
├── characters/
│   ├── characters.json                     # 全局角色中文显示名称字典（可选）
│   └── <角色分组ID>/                        # chocola / vanilla / azuki / coconut / maple / cinnamon / milk / fraise
│       ├── audio/                          # 角色分组共享语音目录（如 main/*.flac）
│       └── <服装变体ID>/                    # 各套服装目录（目录名不可为 audio）
│           ├── model.nkm                   # 必需：二进制模型容器（网格、变形器与时间轴）
│           ├── session.nks.json            # 必需：交互会话配置（待机动作、视线、触摸区与语音反应）
│           ├── meta.json                   # 可选：中文显示名 display_name、底部基准 cutoff_y、排序 order、隐藏 hidden
│           ├── audio                       # 指向分组共享语音目录的相对路径文本链接（如 ../audio/main）
│           └── textures/                   # 模型引用的 RGBA PNG 图集纹理
│               └── 0.png
│
└── backgrounds/
    ├── background.json                     # 静态背景中文显示名称字典
    ├── *.png                               # 静态背景图
    └── dynamic/                            # 按系统时间自动切换的分时段动态背景
        ├── background.json                 # 动态背景组中文显示名称字典
        └── <动态背景组ID>/
            ├── meta.json                   # 时段配置（phases: [{ "start": "HH:MM", "file": "*.png" }]）
            └── *.png
```

### 元数据快速示例

- **角色变体 `meta.json`**：
  ```json
  {
    "display_name": "女仆装",
    "cutoff_y": 420.0,
    "order": 10,
    "hidden": false
  }
  ```
- **静态背景字典 `backgrounds/background.json`**：
  ```json
  {
    "bakery_front.png": "蛋糕店正门"
  }
  ```
- **动态背景时段 `backgrounds/dynamic/<组名>/meta.json`**：
  ```json
  {
    "phases": [
      { "start": "06:00", "file": "morning.png" },
      { "start": "16:30", "file": "sunset.png" },
      { "start": "19:00", "file": "night.png" }
    ]
  }
  ```

---

## 3. GitHub 私有仓库上传与日常同步指南

### 首次上传至 GitHub 私有仓库

1. 在 GitHub 网页端创建一个**空**的 **Private（私有）** 仓库（例如命名为 `NekoDesktop-Assets`，不要勾选初始化 `README` 或 `.gitignore`）。
2. 由于首次推送约 `800 MB` 数据，本仓库已预设 `http.postBuffer = 524288000`；在 `D:\MFiles\NekoDesktop\assets` 下直接执行：

```powershell
cd D:\MFiles\NekoDesktop\assets
git remote add origin https://github.com/<你的用户名>/<资源私有仓库名>.git
git push -u origin main
```

> [!TIP]
> 若使用代理或网络波动导致首次大体积 HTTPS 推送中断，建议优先配置 SSH 密钥并使用 SSH 地址（`git@github.com:<你的用户名>/<资源私有仓库名>.git`）进行推送，稳定性显著优于 HTTPS。

### 日常新增或更新资源后同步到云端

在 `D:\MFiles\NekoDesktop\assets` 中放入新背景或新角色、重启 `NekoMote.exe` 确认显示正常后：

```powershell
cd D:\MFiles\NekoDesktop\assets
git status
git add -A
git commit -m "feat: 新增背景与角色服装资源"
git push
```

### 在新电脑上一键部署运行环境

在新电脑将 `NekoMote.exe` 放入目标目录（如 `D:\MFiles\NekoDesktop\NekoMote.exe`）后，直接将本仓库克隆为同级 `assets` 文件夹即可一键启动（加 `--depth 1` 可仅拉取最新版本，节省下载体积）：

```powershell
git clone --depth 1 https://github.com/<你的用户名>/<资源私有仓库名>.git D:\MFiles\NekoDesktop\assets
```

后续在其他设备拉取最新资源只需在 `assets` 目录执行 `git pull`。

---

## 4. 版权与私有托管声明

本仓库内的角色立绘、模型网格、背景图像与角色语音素材版权均归各自原作品权利人所有，**严格仅限个人私有仓库备份与自用**，请勿将仓库设为 Public 或对外公开分发。
