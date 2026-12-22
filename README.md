# 霓虹湾 Neon Bay

仿 GTA6 方向的 3D 写实风体素都市沙盒（Godot 4.3 / GDScript，Windows x64 绿色单文件 exe）。

当前最新游戏版本：**v0.3.0** —— 南滩区 · 战斗 AI + 体素坍塌破坏。

## 启动器（NeonBayLauncher v1.0.0）

类 PCL2 的独立启动器（约 93 MB，不包含游戏本体）：

- 下载：https://aka.doubaocdn.com/s/sYl22ZGZbG （豆包 CDN 签名链接，约 7 天有效；过期可重新上传后更新此处）
- 使用说明：https://aka.doubaocdn.com/s/sQF8cImWqd
- SHA256：`df3e34ed98b2febe472f0542d1df67f1a5970d4c45fd6e04296a38ae37b70ed9`

功能：版本管理（多版本列表 / 导入本地 exe / 删除 / 设为当前）、在线清单下载（显示进度、速度，可暂停断点续传、取消，完成后 SHA256 校验）、公告、一键启动、设置（本地昵称、游戏目录、官方源/自定义清单源、启动后自动关闭）。

### 版本清单 manifest.json

- 官方地址（启动器默认，失败自动回退镜像）：
  - https://raw.githubusercontent.com/Mingbei67/NeonBay/main/manifest.json
  - https://cdn.jsdelivr.net/gh/Mingbei67/NeonBay@main/manifest.json

格式：

```json
{
  "schema": 1,
  "name": "霓虹湾 Neon Bay",
  "latest": "0.3.0",
  "homepage": "https://github.com/Mingbei67/NeonBay",
  "announce": "公告文字",
  "versions": [
    {
      "id": "0.3.0",
      "title": "v0.3 南滩区 · 战斗 AI + 坍塌破坏",
      "date": "2026-12-23",
      "size": 277256256,
      "sha256": "f2923b32…",
      "urls": ["https://可直接下载 exe 的地址"],
      "notes": ["更新日志…"]
    }
  ]
}
```

### 自建镜像

1. Fork 本仓库或把 `manifest.json` 和游戏 exe 放到自己的服务器 / 支持直链的对象存储；
2. 修改 `versions[].urls` 为你的 exe 直链（支持 HTTP Range 断点续传最佳），保持 `sha256` / `size` 正确；
3. 启动器 → 设置 → 下载源选「自定义清单地址」，填入你的 manifest.json 地址 → 应用并刷新。

> 注意：当前清单中的下载地址托管在豆包 CDN（aka.doubaocdn.com），属于带有效期的签名链接（约 7 天）。过期后只需更新本仓库 `manifest.json` 里的 `urls`，不需要重发启动器。启动器内置了一份离线清单作为最后的兜底。

## 游戏版本

| 版本 | 内容 |
| --- | --- |
| v0.3.0 | 战斗 AI（走位/点射/掩体探头）+ 体素坍塌物理碎块 + 枪口火光/后坐 |
| v0.2.2 | 持枪瞄准/开火动作与枪口火光 + 建筑立面立体化（阳台/檐口/店招灯箱） |
| v0.2.1 | 画质与角色增强（沙丘地形、浪花、棕榈树、遮阳伞、救生员塔、法线贴图等） |
| v0.2.0 | 写实化画质版（写实人物模型、写实跑车、PBR 材质、HDRI 夜空、夜间海面） |
| v0.1.0 | 南滩区初版（收债任务、通缉系统、体素破坏、驾驶、大地图 M） |
