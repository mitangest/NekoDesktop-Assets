# 外置资源 Schema 规范与自定义模型制作指南

本文档详细说明 **NekoDesktop-Assets（`v0.10.x`）** 中各配置文件的字段定义，以及如何向资源包中添加新的自定义 E-mote 角色、语音交互和静态/动态壁纸。

---

## 1. 根级 `names.json` 规范（v2 Schema）

`assets/names.json` 集中管理资源包版本防呆标记、全局动态壁纸时段切换表以及各大类的中文显示名称：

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

### 关键字段说明
- `version`：固定为 `2`。
- `assets_version`：资源包兼容系列号，格式必须为 `v<主版本>.<次版本>.x`（如 `"v0.10.x"`），对应 `NekoDesktop.exe` 的 `v0.10.*` 系列。
- `dynamic_schedule`：全局默认的分时段动态壁纸切换计划：
  - `transition_seconds`：跨时段自动切换时的平滑渐变秒数（手动在菜单切换背景时直接单帧瞬时完整更新桌面）。
  - `phases`：按 24 小时制 `"HH:MM"` 排列的时段数组；`"image"` 填写不带扩展名的文件名词干（如 `"A"`），引擎会自动在动态壁纸子目录中优先匹配 `A.bc7`，不存在时回退匹配 `A.png`。
  - **局部覆盖优先级**：单个动态壁纸目录下的 `config.json`（可选特例） > `categories.<大类>.dynamic_schedule` > 根级 `names.json["dynamic_schedule"]`。
- `categories.<大类ID>`：
  - `title`：侧边控制面板中显示的大类折叠标题。
  - `character_groups`：多服装角色分组目录名到中文名的映射（单层模型无需配置此项）。
  - `characters`：`<角色ID>/<变体ID>`（或单层 `<模型ID>`）到中文显示名的映射。
  - `backgrounds` / `dynamic_backgrounds`：静态背景文件名（可省略扩展名）与动态背景子目录名到中文显示名的映射。

---

## 2. 角色元数据 `meta.json` 与共享语音链接 `audio`

### 2.1 `meta.json`（可选，位于模型目录内）

```json
{
  "display_name": "日常便服",
  "cutoff_y": 1042.91,
  "order": 10,
  "hidden": false
}
```

- `cutoff_y`：半身立绘模型的底部裁剪基准 Y 坐标。开启面板“适配屏幕”时，`NekoDesktop.exe` 会利用该值将半身模型下沿精准贴合显示器底边，避免悬空穿帮。
- `display_name`：当 `names.json` 未配置该条目时使用的备选显示名称。
- `order`：同组菜单内的排序权重（默认 `0`，越小越靠前）。
- `hidden`：设为 `true` 时在侧边栏隐藏该模型。

### 2.2 角色共享语音链接文件 `audio`

当同一角色的多个服装变体共用同一套语音（例如 `characters/nekopara/chocola/audio/main/*.flac`）时，无需在每套服装目录下重复拷贝音频文件，只需在服装目录下放置一个无扩展名的纯文本文件 `audio`，内容为指向共享语音目录的相对路径（使用 `/` 分隔并以 LF 结尾）：

```text
../audio/main
```

若模型拥有独立语音，直接创建 `audio/` 文件夹并放入 `.flac` 文件即可。

---

## 3. 交互会话配置 `session.nks.json` 规范

每个模型目录下的 `session.nks.json` 定义视线高度、椭圆触摸热区、待机呼吸循环时间轴以及触摸触发的动作与语音：

```json
{
  "schema": "nekomote.session",
  "version": 1,
  "session": {
    "model": "my-avatar",
    "interaction": {
      "eye": -420.0,
      "regions": {
        "head": { "center": [0.0, -450.0], "radius": [160.0, 180.0] },
        "face": { "center": [0.0, -390.0], "radius": [120.0, 110.0] },
        "bust": { "center": [0.0, 0.0], "radius": [150.0, 90.0] }
      }
    },
    "idle_timeline": "差分用_waiting_loop",
    "talk_max": 5,
    "reactions": [
      {
        "label": "avatar/touch_head_01",
        "zones": ["head", "face"],
        "action": {
          "main_timeline": "喜ぶ00",
          "difference_slots": ["にっこり", "", "", "差分用_waiting_loop", "", ""],
          "variables": []
        },
        "recovery": {
          "main_timeline": "平常",
          "difference_slots": ["", "", "", "差分用_waiting_loop", "", ""],
          "variables": [
            { "label": "face_talk", "target": 0, "author_frames": 7.2, "easing": 0 }
          ]
        },
        "beats": [],
        "audio_path": "audio/h01.flac",
        "duration_ticks": 65,
        "recovery_ticks": 20
      }
    ]
  }
}
```

- `interaction.eye`：模型局部坐标系下的眼睛基准 Y 坐标，用于计算全局鼠标视线追踪角度。
- `interaction.regions`：命名触摸区域字典，每个区域由椭圆中心 `center: [x, y]` 与半轴 `radius: [rx, ry]` 定义。
- `idle_timeline`：常驻叠加的待机循环差分时间轴名称。
- `talk_max`：语音口型驱动参数 `face_talk` 的最大档位（引擎根据实时 FLAC 音频 RMS 包络自动映射）。
- `reactions`：点击对应 `zones` 时随机抽取的反应动作列表，支持中段节拍表情切换（`beats`）、配套 `.flac` 语音路径（`audio_path`）及结束后自动平滑复位（`recovery`）。

---

## 4. 导入新自定义模型与背景操作流程

使用主仓库 `win32-portable` 预设编译出的离线工具（位于 `build/win32-portable/bin/`），可快速完成新素材打包：

### 4.1 一键导入自定义 E-mote 模型

准备好 E-mote 编辑器或 `FreeMote`（`PsbDecompile`）导出的 `<model.json>`、`<model.resx.json>` 及贴图后执行：

```powershell
nekomote_import.exe path\to\model.json path\to\model.resx.json `
  --assets .\assets `
  --category custom --category-title "自制模型" `
  --character my_avatar --display-name "看板娘一号"
```

- 若同一自制角色包含多套服装，追加 `--character-title "看板娘" --variant maid --display-name "女仆装"` 即可自动生成「大类 → 角色 → 服装」三级折叠目录。
- 工具会自动打包 `model.nkm`、编码硬件 `.bc7` 图集、推导 `cutoff_y`、生成初始 `session.nks.json` 并将中文名写入 `assets/names.json`。

### 4.2 添加新的静态或动态背景

1. **转换为硬件 `.bc7` 纹理（推荐，亦支持直接放入 `.png`）**：
   ```powershell
   nekomote_bc7_convert.exe path\to\wallpaper.png .\assets\backgrounds\custom\my_wallpaper.bc7
   ```
2. **添加分时段动态背景**：
   在 `.\assets\backgrounds\<大类>\dynamic\<背景组ID>\` 下放入与 `dynamic_schedule` 对应的时段图片（默认 `A.bc7`、`B.bc7`、`C.bc7`）。
3. 在 `assets/names.json` 对应大类的 `"backgrounds"` 或 `"dynamic_backgrounds"` 中登记中文名称，重新启动 `NekoDesktop.exe` 即可在「背景选择」抽屉中选用。
