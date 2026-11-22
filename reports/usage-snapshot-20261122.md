# dsh-g-memory 使用快照 — 2026-11-22

版本 0.15.2（本地 link 安装，与 npm `latest` 一致）。数据窗口：本地事件日志 2026-09-22 起（56 天），
逐日切片 2026-11-15 至 2026-11-22；npm 下载 2026-11-10 至 2026-11-22；GitHub traffic 2026-11-08 至 2026-11-21
（GitHub 只保留最近 14 天）。

## 结论

- 本地运行健康：近 8 天 0 错误，gate 通过率 91%，每天真实注入 7–29 次，卡片平均每天 ~4 张。
- npm 下载是典型的"发布即峰值"：11-17 首发 378 → 11-21 30，五天衰减，无二次增长。
- GitHub 侧曝光极低（窗口内 views 12 次、7 个独立访客），clone 主要不是从 README 页面来的。
- 交付渠道已于 11-17 从 Release zip 切到 npm，0.15.1 / 0.15.2 不再挂 zip（见文末注记）。

## 本地运行（按天，Asia/Shanghai）

| 日期 | armed | pass | skip | hint | gate 通过 | 注入 | 平均字符 | 错误 | live-index | 卡片写入 |
|---|---|---|---|---|---|---|---|---|---|---|
| 11-15 | 6 | 86 | 9 | 2 | 1/3 | 3 | 634 | 0 | 19 | 1 |
| 11-16 | 2 | 1 | 0 | 0 | 0/0 | 1 | 1560 | 0 | 1 | 0 |
| 11-17 | 48 | 196 | 7 | 4 | 5/9 | 8 | 1546 | 0 | 21 | 2 |
| 11-18 | 111 | 478 | 16 | 26 | 21/47 | 29 | 1670 | 0 | 49 | 9 |
| 11-19 | 43 | 202 | 6 | 4 | 11/15 | 9 | 1909 | 0 | 22 | 4 |
| 11-20 | 65 | 452 | 52 | 7 | 19/26 | 19 | 2244 | 0 | 18 | 1 |
| 11-21 | 59 | 251 | 43 | 10 | 19/29 | 15 | 2338 | 0 | 27 | 5 |
| 11-22（至 23:15） | 12 | 253 | 24 | 0 | 6/6 | 7 | 2408 | 0 | 12 | 2 |

累计 56 天：40,890 事件 / 247 会话 / 3,695 armed / gate 通过率 91%（25,516 pass，1,991 skip，467 hint）/
注入 942 次（平均 1,303 字符）/ 错误 15 次（全部在 11-15 之前）。判定层来源：chat 2,411、fallback 144、rules 49。

运行时状态（2026-11-22 23:15）：

- embedding 端点 `127.0.0.1:11439` OK，768 维；rerank 11436 / vlm 11440 / 标题代理 11450 均 200。
- embedding 空闲 120s 释放、按需冷启动（当日实测冷启动 6.0s）。
- 索引 `index.ndjson.zstd` 62 MB，卡片 396 张，live-index 持续增量更新。
- `selfcheck` 通过；`plugincheck` 通过（memory_recall / memory_note / memory_forget / memory_read 四个定义被 registry 接受）。
- `dsh-autostart.log` 中无 dsh-g-memory 报错行（最近 4 天每天 1.3k–2.2k 行，均为本地服务复用检查）。

## npm 下载（按天，UTC 日）

| 日期 | 下载 |
|---|---|
| 11-17 | 378 |
| 11-18 | 139 |
| 11-19 | 54 |
| 11-20 | 42 |
| 11-21 | 30 |
| 11-22 | 0（当日未结算） |

近 7 天 643，近 30 天 643——全部来自 11-17 首发之后。版本发布：0.0.0-stage / 0.15.0 11-17 23:31/23:33，
0.15.1 11-18 00:17，0.15.2 11-18 20:09（北京时间）。

## GitHub

| 日期 | clone | 独立 clone | views |
|---|---|---|---|
| 11-15 | 7 | 3 | 0 |
| 11-16 | 0 | 0 | 0 |
| 11-17 | 35 | 14 | 4 |
| 11-18 | 49 | 24 | 0 |
| 11-19 | 28 | 16 | 0 |
| 11-20 | 1 | 1 | 0 |
| 11-21 | 1 | 1 | 3 |

窗口总计 clone 162 次 / 73 独立；views 12 次 / 7 独立。star 2（Gladess1102、Hikari0418），fork 0，issue 0。
Release 资产下载：0.15.0 zip 2 次、0.14.3 zip 1 次；0.15.1 / 0.15.2 无资产（见下）。

## 注记：0.15.1 起不再挂 zip

0.15.1（11-17）npm 首发后，安装渠道切到 `npm install -g dsh-g-memory` / `dsh plugin add`，
Release 只作为发布触发器：`.github/workflows/publish.yml` 校验 tag 与 package.json 一致后用 OIDC 发布到 npm。
手动 zip 原来的用途是"release 页下载计数 = 唯一非 clone 的使用信号"，这个信号现在由 npm 按天下载量取代。
副作用：README "Where the artefacts live" 一节当时仍写着 "every tag has a source archive attached"，与实际不符；已于 2026-11-23 同步为「0.15.1 起只发 npm 与插件管理器、不挂附件」。

## 复跑

```bash
node bin/dsh-g-memory.mjs stats --export
node bin/dsh-g-memory.mjs selfcheck
node bin/dsh-g-memory.mjs plugincheck
curl -s 'https://api.npmjs.org/downloads/range/2026-11-10:2026-11-22/dsh-g-memory'
gh api repos/Gladess1102/dsh-g-memory/traffic/clones
```
