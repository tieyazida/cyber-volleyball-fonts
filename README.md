# 赛博排球 字体库

游戏内「设置 → 字体库 → 在线字体库」的字体来源。客户端只读这个仓库：先拉 `index.json` 拿清单，再从 `raw.githubusercontent.com` 下载字体文件，存进 `user://fonts/`。

## 目录

- [收录字体](#收录字体)
- [怎么用](#怎么用)
- [index.json 格式](#indexjson-格式)
- [新增字体的流程](#新增字体的流程)
- [收录要求](#收录要求)
- [许可](#许可)

## 收录字体

12 款，全部可免费分发、覆盖项目全部中文用字。

| 字体 | 风格 | 作者 | 协议 | 大小 |
| --- | --- | --- | --- | --- |
| 霞鹜文楷 LXGW WenKai | 楷体 | LXGW | OFL 1.1 | 24.7 MB |
| 霞鹜文楷 Medium | 楷体（加粗） | LXGW | OFL 1.1 | 24.6 MB |
| 霞鹜新晰黑 LXGW Neo XiHei | 黑体（窄） | LXGW | IPA Font License 1.0 | 7.1 MB |
| 得意黑 Smiley Sans | 标题（倾斜） | atelier anchor | OFL 1.1 | 2.5 MB |
| 思源宋体 Noto Serif SC | 宋体 | Google | OFL 1.1 | 24.0 MB |
| 马善政毛笔楷书 Ma Shan Zheng | 毛笔 | Google | OFL 1.1 | 5.6 MB |
| 龙藏体 Long Cang | 手写（细） | Google | OFL 1.1 | 4.9 MB |
| 志莽行书 Zhi Mang Xing | 行书 | Google | OFL 1.1 | 3.9 MB |
| 刘建毛草 Liu Jian Mao Cao | 草书 | Google | OFL 1.1 | 4.7 MB |
| 站酷快乐体 ZCOOL KuaiLe | 圆润 | 站酷 | OFL 1.1 | 1.4 MB |
| 站酷小薇 ZCOOL XiaoWei | 细宋 | 站酷 | OFL 1.1 | 6.0 MB |
| 站酷庆科黄油体 ZCOOL QingKe HuangYou | 粗圆黑 | 站酷 | OFL 1.1 | 7.9 MB |

几款手写 / 草书体（刘建毛草、志莽行书、龙藏）辨识度低，只适合当标题装饰，别指望拿它读长文本。

## 怎么用

游戏里 `设置 → 字体库 → 在线字体库`，列表里点「下载」，下完点「返回本地」，在本地列表点「应用」。字体存进 `user://fonts/`，换设备要重新下载。

内置只有一款黑体（`Noto Sans SC`），其余字体全部走这里按需下载 —— 中文字体一款 5~25MB，全塞进安装包不值得。

## index.json 格式

```json
{
  "version": 2,
  "updated": "2026-12-18",
  "fonts": [
    {
      "id": "lxgw-wenkai",
      "name": "霞鹜文楷",
      "name_en": "LXGW WenKai",
      "file": "fonts/LXGWWenKai-Regular.ttf",
      "author": "LXGW",
      "license": "OFL 1.1",
      "category": "kai",
      "desc": "楷体风格，笔画带手写味，长文本读起来最舒服。",
      "size": 25928940
    }
  ]
}
```

| 字段 | 必需 | 说明 |
| --- | --- | --- |
| `id` | 是 | 唯一。客户端用它判断「装没装」，**改 id 等于让所有人重下** |
| `name` | 是 | 列表里显示的名字，中文优先 |
| `name_en` | 否 | 英文名，给非中文界面用 |
| `file` | 是 | 仓库内相对路径，必须是 `.ttf` / `.otf` / `.ttc` |
| `author` | 否 | 列表副标题里显示 |
| `license` | 是 | 协议名，必须写清 |
| `category` | 否 | `hei` / `song` / `kai` / `hand` / `display`，留给以后做筛选 |
| `desc` | 否 | 一句话介绍，点条目时展开 |
| `size` | 否 | 只用来显示，写错不影响下载 |

客户端会拒绝**不含中文字形**的字体（应用前逐个查 `has_char()`），所以清单里放纯英文字体会下载成功但应用失败。

## 新增字体的流程

1. 确认授权允许再分发（OFL / Apache / IPA / 商业授权写明可嵌入）。
2. 字体文件放 `fonts/`，文件名用英文 + 驼峰，不要带空格。
3. 在 `index.json` 的 `fonts` 数组里加一条，`version` +1，`updated` 改成当天。
4. 用 `tools/font_candidate_probe.tscn` 体检：把字体丢进 `user://font_candidates/`，跑一遍看有没有缺字。
5. push 到 `main`。客户端下次打开「在线字体库」就能看到（客户端有缓存，切一次页刷新）。

## 收录要求

1. 授权允许再分发；**付费字体一律不收**（比如 Zpix 最像素是要付费授权的）。
2. 至少覆盖项目用到的全部中文字与中文标点（`，。：；、！？（）「」【】｜—…·★`）。
3. 单个文件 ≤ 64MB（客户端有上限）。
4. 清单里 `license` 必须如实填写，并在 [许可](#许可) 登记。

## 许可

字体文件版权归各自作者所有，按各自协议分发：

- **SIL Open Font License 1.1**：霞鹜文楷（两款）、得意黑、思源宋体、马善政毛笔楷书、龙藏体、志莽行书、刘建毛草、站酷三款。全文见 [OFL.txt](OFL.txt)。
- **IPA Font License 1.0**：霞鹜新晰黑。全文见 [IPA_Font_License.txt](IPA_Font_License.txt)。

本仓库的 `index.json`、README 与工具脚本使用 MIT。
