---
name: learning-recorder
description: Summarize knowledge and key takeaways from the current conversation into a structured learning document. Use this whenever the user mentions 总结、学习笔记、记录知识点、今天学了什么、帮我整理、学习文档、复习笔记、knowledge summary、study notes、summarize learning、record what I learned, or any request to capture educational content from the conversation for later review. Even if the user just says "记录一下" or "帮我总结" without specifying further details, trigger this skill.
---

# Learning Recorder

When invoked, review the current conversation and produce a structured Markdown learning document that captures all educational value from the discussion.

## Workflow

1. **Scan the conversation** — read back through the full conversation history to identify:
   - Key concepts, principles, and knowledge points discussed
   - Code snippets and their purpose/context
   - Terminal commands used and their effect
   - Pitfalls, gotchas, or mistakes encountered and how to avoid them
   - Useful reference links or resources mentioned
   - Design decisions, trade-offs, and rationale

2. **Ask the user** for a brief topic/title if they haven't provided one already. A short question like "这次学习的主题是什么？" is enough.

3. **Generate the document** using the template below. Fill every section that has relevant content; if a section has nothing to report, remove it entirely rather than writing "无" or "N/A".

4. **Save the file** to `.opencode/learnings/<YYYY-MM-DD>-<topic-slug>.md` in the current project root. Create the `.opencode/learnings/` directory if it doesn't exist. Use the date of the conversation (today), and derive the topic slug from the user's answer to step 2 (lowercase, hyphens for spaces, keep ASCII only). If unsure about the slug, ask.

## Document Template

Use this exact structure, adapted to the actual content:

```markdown
# [主题标题]

> 日期: YYYY-MM-DD | 标签: tag1, tag2, tag3

## 核心概念

- **概念一**: 简要解释...
- **概念二**: 简要解释...

## 关键知识点

1. 知识点说明...
2. 知识点说明...

## 代码片段

```language
# 上下文：这段代码的作用
code here...
```

## 常用命令

| 命令 | 说明 |
|------|------|
| `command` | 这个命令做了什么 |

## 踩坑记录

- **问题**: 描述遇到的问题
  - **原因**: 为什么发生
  - **解决**: 如何解决

## 参考链接

- [标题](URL) — 简要说明

## 思考与心得

- 心得或反思...
```

## Important Notes

- The output language should match the conversation language. If the conversation is in Chinese, write the document in Chinese with English technical terms where appropriate.
- Code blocks must include the language label for syntax highlighting.
- Be thorough but concise — each item should be understandable months later when the context is forgotten.
- Tag the document with 2-4 relevant keywords to help with future searching.
- If the conversation spans multiple distinct topics, consider whether to write one combined document or suggest splitting into separate files.
