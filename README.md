# deepseek_feiwu_v1 技能市场

这是 deepseek_feiwu_v1（包名 `com.shuochen`）的公开技能仓库。任何人都可以提交自己的技能，审核合并后，App 的「技能 → 技能市场」里会直接出现，点一下即可安装。

## 目录结构

```
index.json                 技能索引（App 读取这个文件）
skills/<技能id>.md          技能正文（Markdown + 可选 YAML 头）
```

## 技能文件格式

```markdown
---
name: 代码审查
description: 按严重程度审查代码改动
author: 你的名字
version: 1.0.0
icon: 🔍
---

你是一名严格的代码审查员。收到代码后，请：
1. 先列出会导致崩溃、数据损坏或安全问题的高危缺陷；
2. 再列出逻辑错误和边界条件；
3. 最后给可执行的修改建议，并标注文件与行号。
```

- `name` 必填；`description`、`author`、`version`、`icon` 可选。
- 正文就是启用技能后追加给模型的系统提示词。
- 不要写 API Key、密码、手机号等隐私信息。

## 提交方式

1. Fork 本仓库；
2. 在 `skills/` 下新增 `你的技能id.md`；
3. 在 `index.json` 的 `skills` 数组里加一条，`path` 指向该文件；
4. 提交 Pull Request，说明技能用途。

也可以不经过市场，直接在 App 里点「＋ 自定义」，输入：

- 本地文件：`/storage/emulated/0/Download/my-skill.md`
- GitHub 文件：`github:ETQWFD/deepseek-feiwu-v1-skills/skills/code-review.md`

## 许可

提交即表示同意以 MIT 许可在本仓库及 App 内分发。
