# 权利声明

这个仓库里装的是**别人的影像**和**我们整理的记录**，两者的权利必须分开看。请不要把本仓库的整体许可理解为对任何一张图片的重新授权。

## 三层分别是什么

| 层 | 内容 | 许可 |
| --- | --- | --- |
| 代码与脚本 | `workspace/tools/`、`workspace/core/` | MIT，见 `LICENSE` |
| 元数据与策展文字 | `workspace/content/photos/*.md`、`workspace/content/paintings/*.md`、`workspace/content/stories/` | CC0 1.0，鼓励自由复用 |
| 影像本身 | 四个世纪图片仓、源站原图 | **各自保留原许可，本项目不主张任何权利** |

每张图的作者、原始著录、许可证全文链接、源文件页、抓取时间与权利快照，逐条记在 `workspace/content/photos/<decade>/<id>.md` 或 `workspace/content/paintings/<decade>/<id>.md`；展示页每张卡片也都直接列出，仓根还有一份可下载的 **`RIGHTS-LEDGER.csv`**（每条 24 列，含对象页、许可链接、哈希与源页实测状态）。请以**源站该文件页**为最终依据——Wikimedia Commons 等平台明确不保证上传者填写的许可信息正确。

## 许可分六档，`rights_status` 说明「凭什么」

`tier` 说的是条款，`rights_status` 说的是**依据强度**。两者由 `workspace/tools/build_content_governance.py` 与 `audit_metadata.py` 校验：档位写「可商用」，就必须有 PD/CC0 依据，否则构建或审计直接失败。

| 档 | `rights_status` | 含义 | 商用 |
| --- | --- | --- | --- |
| L0 | `PD` | 公有领域（作者身后 50/70 年，或美国政府作品） | 可 |
| L0 | `CC0` | 权利人显式放弃权利（CC0 1.0） | 可 |
| L2 | `CC-BY-SA` | 署名 + 相同方式共享 | 可（衍生需同许可） |
| **LU** | `NKCR` | 来源声明 *No Known Copyright Restrictions* —— **这是尽职声明，不是许可** | **不可** |
| L3 | `INC` | CC BY-NC 等 | 不可，仅外链卡 |
| L4 | `INC` | 权利保留 / 未评估 | 不可，仅外链卡 |

面向读者时，站点用另一套更直白的「使用性质」标签（U1–U5），由构建脚本从 `tier` + `rights_status` 推出，写进每条记录：U1 自由商用、U2 商用需署名、U3 商用需署名+同许可、U4 仅非商用（学习研究）、U5 仅可外链。每张图的放大页都会显示它、必须遵守的义务，以及一行可复制的署名。

**LU 这一档是为「不知道」单独留的位置。** Flickr Commons 的大量影像在 Commons 元数据里 `Copyrighted` 仍为 `True`，只给了 `UsageTerms: No known copyright restrictions`。把它当成公有领域，是把「没查到权利人」说成「没有权利人」——这正是最常见的版权风险来源。所以这类素材：默认可作非商用展示、切到商用模式整体隐藏、商用前必须逐张复核。当前仓内 21 条记录属于此档；另有 2 条 L4 外链卡不发布原图。相关记录均已逐条查过 Commons 文件页的许可模板：**没有一条带 {{PD-*}}**，全部只有 `{{Flickr-no known copyright restrictions}}`，因此一条都没升级（见 `AUDIT.md` 的 U4 复核记录）。

## 每条记录必须能回答的六件事

`build_content_governance.py` 与 `audit_metadata.py` 会拒绝任何一条答不上来的记录：

1. **来源机构**（`source` / `source_short`）
2. **对象页**（`page_url` + `page_url_basis`：Commons 文件页 / 机构藏品页 / Smithsonian ARK）
3. **许可原文链接**（`license_url`）
4. **作者或机构**（`creator`）
5. **抓取时间与文件哈希**（`fetched_at` / `image_sha256`）
6. **核验日期与依据**（`evidence.reference_url` / `checked_at`）
7. **署名状态**（`creator_status`：`named` / `unknown`）——不详就写「作者不详（源站未著录）」，不写「佚名」

`archive/legacy-pipeline-logs/linkcheck.jsonl` 另外记录每个对象页的实测状态：最近一轮 404 条中 397 条实测可达、7 条被机构反爬拦截（403，可人工打开）、0 条失效。

## 本项目不做什么

- 不对公有领域或 CC0 影像添加任何新的使用限制；
- 不把 CC BY-SA 素材的衍生品偷偷改成其他许可；
- 不暗示任何馆藏机构、博物馆或 NASA 背书本项目，也不使用其商标；
- 不收录 CC BY-NC / NC-SA / NC-ND（L3）素材的图片文件；这类源只以**文字外链卡**形式出现在 `workspace/content/links/`，商用模式下自动隐藏；
- 不把「未发现权利限制」当作公有领域（见上表 LU）；
- 不抓取、不缓存权利保留或权利未评估（L4）的源站图像，包括故宫博物院数字文物库——其版权声明明确禁止商业用途、系统性摘录、机器人提取与创建相似数据库。

## 关于「老照片」

拍摄年代久远不等于进入公有领域。中国著作权法以 2021-06-01 为界，摄影作品的保护期须结合**首次发表时间**与权利主体逐张判断；署名权、修改权、保护作品完整权无期限限制。此外还需留意肖像权、隐私权、商标与人格权等非版权权利。仓内每条记录的 `license_snapshot` 就是为逐张复核留的证据链。

## 想用我们的数据

`workspace/content/` 下的元数据与策展文字是 CC0，可自由复制、改写、商用，无需署名（若能提一句「尘画」当然欢迎）。**但图片不行**：请按每条记录的 `license` 与 `license_url` 自行向源站确认；`RIGHTS-LEDGER.csv` 里已把每条的对象页与许可链接排好，照着核即可。

史实依据在 [PROVENANCE.md](PROVENANCE.md) 与站点「台账」页逐条列出。这份台账是给大家**用来复核我们**的——若发现某条陈述与源站不符，欢迎提 issue 或 PR 更正，不要直接改生成出来的台账文件。

权利人异议请见 [TAKEDOWN.md](TAKEDOWN.md)。
