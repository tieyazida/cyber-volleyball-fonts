# 赛博排球 字体库

游戏内「设置 → 字体库」的在线字体来源。客户端只读这个仓库，通过 `index.json` 拿到字体清单，再从 `raw.githubusercontent.com` 下载字体文件。

## 怎么用

游戏里打开 `设置 → 字体库`，点右上角「在线字体库」，列表里点「下载」，下完点「应用」即可。字体存进 `user://fonts/`，换设备要重新下载。

## index.json 格式

```json
{
  "version": 1,
  "fonts": [
    {
      "id": "noto-sans-sc",
      "name": "Noto Sans SC",
      "file": "fonts/NotoSansSC-VF.ttf",
      "author": "Google",
      "license": "OFL 1.1",
      "desc": "无衬线黑体，默认字体。",
      "size": 17773244
    }
  ]
}
```

- `id` 唯一，客户端用它判断「装没装」。
- `file` 是仓库里的相对路径，必须是 `.ttf` / `.otf` / `.ttc`。
- `size` 只用来显示，写错不影响下载。
- 字体必须包含中文字形，否则客户端会拒绝应用（避免满屏方框）。

## 收录要求

1. 授权允许再分发（OFL / Apache / 商业授权写明允许嵌入）。
2. 至少覆盖常用汉字与中文标点 `，。：（）「」`。
3. 单个文件不要超过 64MB（客户端有上限）。
4. `license` 必须写清协议名，并在本 README 下方登记。

## 字体清单

| 字体 | 作者 | 协议 | 文件 |
| --- | --- | --- | --- |
| Noto Sans SC | Google | OFL 1.1 | `fonts/NotoSansSC-VF.ttf` |
| Noto Serif SC | Google | OFL 1.1 | `fonts/NotoSerifSC-VF.ttf` |

## 许可

字体文件版权归各自作者所有，按各自协议分发（Noto 系列为 SIL Open Font License 1.1）。本仓库的清单与文档使用 MIT。
