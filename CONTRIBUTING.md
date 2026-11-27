# 贡献指南

每一条新增素材都是一次**人工权利核验**。请把它当成一次档案登记，而不是往图库里传图。

## 一条记录由一个 Markdown 文件组成

```text
workspace/content/photos/<decade>/<id>.md
workspace/content/paintings/<decade>/<id>.md
workspace/content/objects/<decade>/<id>.md
workspace/content/links/<decade>/<id>.md
```

`<id>` 用小写字母、数字与连字符，例如 `1936-migrant-mother`；文件名与 frontmatter 的 `id` 必须一致。

故事与专题另放：

```text
workspace/content/stories/photos/<id>.md
workspace/content/stories/paintings/<id>.md
```

## 新增一张图的步骤

1. 到**源站文件页**核对许可，不要只信搜索结果或机构级声明；记录许可证全文链接、作者、原始著录、抓取时间。
2. 判定档位：`L0` CC0 / 公有领域 / 政府作品；`L1` CC BY / PDM；`L2` CC BY-SA；`L3` CC BY-NC*；`L4` 权利保留或未评估。
3. **只有 L0 / L1 / L2 能带图片文件**；L3 / L4 只能做外链卡，不缓存原图。
4. 复制一条同 collection 的现有 Markdown 作模板，补齐 frontmatter；图片字段写世纪图片站的展示 URL（如 `https://19century.chenhua.net/photos/1900s/<id>-<sha8>.jpg`），不要提交图片二进制。
5. 按 [`workspace/content/schema/taxonomy.json`](workspace/content/schema/taxonomy.json) 填满分类：`kind` / `theme` + `topic` / `region` / `medium` / `period`。大类与细类必须匹配（例如「人间」只能配面孔、街巷、劳作）。
6. 填 `evidence`：一句能对照源站核验的核心史实陈述、依据类型、馆藏编号、源文件页链接、核验日期、状态。**这是台账的来源，不能留空，也不要写推测。**
7. 写正文：一段话说明这张图记录了什么、为什么值得收。可以生动，但不能编造人物身份、心理或未见于著录的情节。
8. 本地构建并审计：

   ```powershell
   Set-Location 'C:\Users\chenhua\Desktop\chenhua'
   $env:CHENHUA_REMOTE='1'; $env:CHENHUA_PUBLISH='1'; $env:PYTHONIOENCODING='utf-8'
   python workspace\tools\build_release.py
   python workspace\tools\audit_release.py
   ```

9. 提 PR，并在描述里贴出源站文件页链接与许可证据。

## 会被构建/审计挡掉的情况

`workspace/tools/audit_release.py`、`audit_metadata.py`、`build_content_governance.py` 会检查：

- 缺必填字段、`id` 与文件名不一致或重复；
- 许可命中黑名单（NC / ND / 权利保留 / 未评估）却带图片；
- `tier` 为 L3 / L4 却带本地图片或缓存图；
- 缺正文、链接不是合法 http(s)、缺抓取时间快照；
- 分类缺项、值不在词表内、`theme` 与 `topic` 错配、`period` 格式不对；
- `evidence` 台账缺字段、源文件页不是合法链接、核验日期格式不对；
- 缺 `audit` 字段、`human_review` 不是 `false`、`run_id` 无法关联到记录；
- 事件文本混入政治、选举、战争、人物争议类未复核内容。

## 内容审核口径

本站**没有人工审核**。审稿队列全部是 `ai_pre_review`，外部人工/专家审稿不在当前项目范围。页面不会把 AI 预审写成“已审”。

历史影像涉及战争、灾难、可识别人物与隐私时，描述保持克制、就史料论史料，不作评判、不作戏剧化渲染。当代政治、选举、人物争议类事件文本不进公开仓；涉敏素材先放私有待核验区。

## 权利分层

| 层 | 现役位置 | 许可 |
|---|---|---|
| 代码与脚本 | `workspace/tools/`、`workspace/core/` | MIT |
| 元数据与策展文字 | `workspace/content/` | CC0 1.0 |
| 影像本身 | 四个世纪图片仓 | 各自保留原许可，本项目不主张任何权利 |

逐图许可见 `workspace/content/paintings/*.md` 的 front matter、`RIGHTS-LEDGER.csv` 与站点详情页「出处」区。详见 [RIGHTS.md](RIGHTS.md) 与 [TAKEDOWN.md](TAKEDOWN.md)。

## DCO

提交需签署开发者原创声明，用带签名的 commit：

```bash
git commit -s -m "add: 1936 migrant mother"
```

这表示你确认所提交的内容由你创作，或你有权按本仓库的许可条款贡献它；**图片本体不适用此声明**，其权利仍归原权利人。

## 审核标准

维护者会看：许可证据是否充分、出处是否可点开核验、日期与地点是否有依据、`evidence` 的史实陈述能否在源站逐字对上、分类是否贴切、策展文字是否生动但克制、是否引入了新的权利风险。宁可少收一张，不可错收一张。
