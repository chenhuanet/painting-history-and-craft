# painting-history-and-craft

尘画（chenhua.net）绘画内容仓。记录绘画作品、绘画史与学习绘画内容，供 `paint.chenhua.net`（绘画史）与 `painting.chenhua.net`（学习绘画）构建使用。

## 职责

- `paintings/<decade>/<id>.md`：绘画作品记录，唯一事实源；权威展示页在世纪记录站（`pre19century` / `19century` / `20century`）。
- `history/`：章节、流派、艺术家、时期、展览、地域、路线。
- `craft/`：材料、技法、修复、观看、术语、阅读、对话。
- `stories/`：绘画故事（当前为 0，Phase 1 只建目录）。
- `i18n/`：本仓记录与故事的英文文案。
- `schema/`：本仓校验用 schema 副本；权威 schema 在 `repos/core/schema`。

## 边界

- 不生成页面、不写 CSS/JS/导航；页面由 `repos/core` 构建。
- 不复制记录详情到 `paint` / `painting`；两站只链接到世纪记录站。
- 图片文件在 `workspace/images/` 与世纪站，不在本仓存二进制。
- 记录 ID 全局唯一，不与其他内容仓重复。

## 迁移状态

Phase 0 骨架，尚未迁入内容。来源：`workspace/content/paintings/`（577 条）、`workspace/content/paint-history/`（15 个 Python 数据模块，Phase 1 转 Markdown）。
