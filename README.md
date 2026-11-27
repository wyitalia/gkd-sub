# GKD 自用精简订阅

面向 GKD（搞快点）的**精简版订阅规则**，按"个人已装应用 + 热门应用"裁剪，
体积只有全量合并版的 1/6 ~ 1/4，便于在 GKD 里通过链接订阅。

---

## 订阅地址

把下面任意一条链接粘贴到 **GKD → 订阅 → `+`** 即可。

### 广告核心版（推荐，551 KB）

```
https://raw.githubusercontent.com/wyitalia/gkd-sub/main/gkd_mini.json5
```

```
https://cdn.jsdelivr.net/gh/wyitalia/gkd-sub@main/gkd_mini.json5
```

### 全功能版（789 KB）

```
https://raw.githubusercontent.com/wyitalia/gkd-sub/main/gkd_lite.json5
```

```
https://cdn.jsdelivr.net/gh/wyitalia/gkd-sub@main/gkd_lite.json5
```

> 国内直连优先用 `cdn.jsdelivr.net` 那条；`raw.githubusercontent.com` 需要网络环境支持。
> **两个版本订阅 id 不同，只订阅其中一个**，同时订阅会重复生效、规则互相打架。

---

## 两个版本的区别

| 文件 | 大小 | App 数 | 规则数 | 内容 |
|---|---|---|---|---|
| `gkd_mini.json5` | 551 KB | 120 | 4207 | 只保留**广告**类规则 |
| `gkd_lite.json5` | 789 KB | 166 | 7947 | 全功能，含自动化与各类提示处理 |

> **2026-11-27 v3**：App 名单改为**按手机实际安装应用精确匹配**（通过小米互联服务
> 镜像逐屏 OCR 识别 + 用户补充的英文应用），不再用 TOP200 热门应用填充。
> 166 个真实 App，砍掉所有未安装应用的规则，规则数从 12980 → 7947。
>
> v2 更新：合并源从 5 个扩到 7 个，新增 Lin-arm（AIsouler 活跃接棒版）
> 与 Mrlc，并刷新甘霖 / 奥怪 / 梦念逍遥的最新规则。

**mini 保留的类别**：开屏广告 / 全屏广告 / 局部广告 / 分段广告（朋友圈、信息流）/ 综合广告

**lite 额外包含**：功能类（自动登录、自动抢红包、自动接听、自动签到等）、
权限提示、更新提示、评价提示、通知提示、青少年模式

---

## 数据来源与署名

本订阅是以下开源规则的**合并去重衍生作品**，规则内容版权归各原作者所有：

| 订阅 | 作者 | 仓库 |
|---|---|---|
| AIsouler的GKD订阅 | AIsouler | https://github.com/AIsouler/GKD_subscription |
| AdproのGKD订阅 | Adpro | https://github.com/Adpro-Team/GKD_subscription |
| 甘霖的GKD订阅 | ganlinte | https://github.com/ganlinte/GKD-subscription |
| 奥怪的GKD订阅 | aoguai | https://github.com/aoguai/subscription |
| 梦念逍遥のGKD订阅 | 梦念逍遥 | https://github.com/MengNianxiaoyao/gkd-subscription |
| id667的GKD订阅（AIsouler 接棒版） | 👻 / Lin-arm | https://github.com/Lin-arm/GKD_subscription |
| Mrlc的战神 | 战神 / mrlctate | https://github.com/mrlctate/gkd-mrlc |

订阅收录名单参考：[Adpro-Team/GKD_THS_List](https://github.com/Adpro-Team/GKD_THS_List)

### 合并与裁剪做了什么

1. **多源合并**：7 个订阅按 App 归并，规则按 `matches`/`activityIds` 指纹去重
   （原始约 10 万条 → 去重后 26708 条）
2. **按 App 裁剪**：只保留目标 App（个人已装应用 + 热门应用）
3. **剔调试字段**：删除 `snapshotUrls` / `excludeSnapshotUrls` / `exampleUrls` / `desc`
   （这些是给规则作者调试用的快照链接，占原体积 28%，不影响规则行为）
4. **压缩**：输出为紧凑单行 JSON5

---

## 许可

本仓库内容为上述开源规则集的衍生作品，遵循原项目协议
**CC BY-NC-SA 4.0**（署名-非商业性使用-相同方式共享）。

- 禁止商业使用
- 转载/再修改需保留署名并以相同协议共享

详见 [LICENSE](LICENSE)。

---

## 说明

本订阅为个人自用整理，非官方发布。规则有效性依赖上游更新，
若某 App 规则失效，可回到上游订阅获取最新规则后重新合并。
