---
name: 代码预览
description: 在应用内打开 HTML、SVG、Python 和文本文件；HTML 真渲染，SVG 显示图形，Python 显示代码和输出。
author: ETC
version: 2.1.0
icon: 🧾
category: 代码创作
license: MIT
---

# 代码预览

在应用内打开 HTML、SVG、Python 和文本文件；HTML 真渲染，SVG 显示图形，Python 显示代码和输出。

## 什么时候用

在应用内打开和预览代码/网页/SVG/Python/文本：检查语法、解释结构、做小改动并重新预览；适合快速验证 AI 生成的代码。

## 需要的能力

`code_preview`, `read_file`, `list_files`, `html_preview`, `svg_create`, `python_run`

安装后请在技能广场启用本技能，并在首次使用时授予对应权限。工具不可用时，技能会说明限制，不会编造结果。

## 工作流

1. 先 read_file/list_files 找到目标文件，确认类型（html/svg/py/txt）。
2. HTML 用 html_preview，SVG 用 svg_create 或浏览器预览，Python 用 python_run 跑简单脚本，其他用 code_preview 打开。
3. 修改前说明改什么；改完重新预览，检查按钮/布局/输出是否真的变化。
4. 不能运行的能力（需要后端/第三方库）明确说明，不假装成功。

## 输出格式

输出：文件类型/路径 → 预览结果 → 发现的问题 → 修改建议/已改内容 → 限制。

## 真实性与安全边界

不打开未知来源的可执行文件；不把预览成功当成完整功能验证。

## 示例请求

- 直接描述你的目标、输入材料和期望格式。
- 需要实时信息时，明确城市/位置、时间范围和预算。
- 需要文件时，给出文件名或让技能先列出工作区。

## 安装

1. 在「技能广场」导入 `code-preview.zip`，或从仓库安装。
2. 启用「代码预览」。
3. 回到聊天，直接说任务，不必复述技能提示词。
