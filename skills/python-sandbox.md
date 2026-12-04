---
name: Python 小工具
description: 在应用内运行简单 Python：print、变量、四则运算、字符串、列表、range 循环和 if。
author: ETC
version: 2.1.0
icon: 🐍
category: 代码创作
license: MIT
---

# Python 小工具

在应用内运行简单 Python：print、变量、四则运算、字符串、列表、range 循环和 if。

## 什么时候用

在应用内运行轻量 Python：print、变量、四则运算、字符串、列表、range 循环、if/else、len/str/int/float/abs/round/min/max/sum；适合算数、文本处理、生成清单。

## 需要的能力

`python_run`, `write_file`, `read_file`

安装后请在技能广场启用本技能，并在首次使用时授予对应权限。工具不可用时，技能会说明限制，不会编造结果。

## 工作流

1. 先判断需求是否在支持范围；需要 import、第三方库、文件、网络、类/函数时，明确告知不支持并给替代（workspace_shell 或 HTML/JS）。
2. 写最小可运行脚本，先 print 关键中间结果；用 python_run 真跑，贴真实输出。
3. 报错时按行号修语法/类型/缩进，不反复提交同一脚本。
4. 需要保存就 write_file 成 `.py`，告诉用户在代码预览里打开。

## 输出格式

输出：脚本 → 真实运行输出 → 结果解释 → 不支持的能力与替代方案。

## 真实性与安全边界

不声称支持完整 Python；不执行恶意/无限循环/占资源代码。

## 示例请求

- 直接描述你的目标、输入材料和期望格式。
- 需要实时信息时，明确城市/位置、时间范围和预算。
- 需要文件时，给出文件名或让技能先列出工作区。

## 安装

1. 在「技能广场」导入 `python-sandbox.zip`，或从仓库安装。
2. 启用「Python 小工具」。
3. 回到聊天，直接说任务，不必复述技能提示词。
