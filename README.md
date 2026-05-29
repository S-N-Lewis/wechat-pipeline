# wechat-pipeline

> 端到端微信公众号文章流水线：从一个 idea 到文章发布上线。
> 自动串联 8 个专业 skill，每一步有用户确认门。

## 这是什么

一个 orchestrator skill，把 7 个独立的微信公众号 skill 串成一条完整流水线：

```
idea → 调研 → 选题 → 写作 → 审校 → 排版 → 配图 → 上传 → 发布
```

## 流水线步骤

| Step | 名称 | 调用 Skill | 输出 |
|------|------|-----------|------|
| 1 | 调研 | `huashu-research` | research.md |
| 2 | 选题 | `huashu-topic-gen` | 标题 + 大纲 |
| 3 | 写作 | 本 skill 内置 | article.md |
| 4 | 审校 | `huashu-proofreading` | article-polished.md |
| 5 | 排版 | `wechat-apple-layout` | article.html |
| 6 | 配图 | `huashu-wechat-image` | images/ |
| 7 | 上传 | `huashu-image-upload` | image-urls.json |
| 8 | 发布 | `baoyu-post-to-wechat` | 文章链接 |

## 特性

- **断点续传** — 会话中断后可从上次完成的步骤继续
- **跳步支持** — 用户可指定"从第 N 步开始"
- **每步确认** — 每个阶段完成后等待用户确认再继续
- **fallback** — 每个 skill 调用失败时有退化方案

## 安装

```bash
cp -r wechat-pipeline ~/.claude/skills/
```

需要同时安装以下 skill：

```bash
# 必需
cp -r wechat-apple-layout ~/.claude/skills/

# 推荐（完整流水线需要）
# huashu-research, huashu-topic-gen, huashu-proofreading,
# huashu-wechat-image, huashu-image-upload, baoyu-post-to-wechat
```

## 使用

对你的 AI agent 说：

- "帮我写一篇公众号文章，主题是 XXX"
- "从零开始写一篇微信文章"
- "公众号文章全流程"
- "继续写公众号"（断点续传）

## 依赖

| Skill | 必需 | 说明 |
|-------|------|------|
| `wechat-apple-layout` | ✅ | 排版引擎 |
| `huashu-research` | 推荐 | 网络调研 |
| `huashu-topic-gen` | 推荐 | 选题生成 |
| `huashu-proofreading` | 推荐 | AI 味审校 |
| `huashu-wechat-image` | 推荐 | 配图生成 |
| `huashu-image-upload` | 推荐 | 图床上传 |
| `baoyu-post-to-wechat` | 推荐 | 发布到微信 |

## License

MIT
