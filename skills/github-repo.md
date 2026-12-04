---
name: GitHub 仓库管理
description: 登录授权后，让 AI 代你查看、创建、上传和修改 GitHub 仓库文件。
author: ETC
version: 2.1.0
icon: 🐙
category: 开发工具
license: MIT
---

# GitHub 仓库管理

登录授权后，让 AI 代你查看、创建、上传和修改 GitHub 仓库文件。

## 什么时候用

用本机 git/gh 完成仓库克隆、分支、提交、推送、Issue/PR 文案、Release 说明和仓库体检；没有登录态时明确告知需要 token。

## 需要的能力

`workspace_shell`, `web_search`, `fetch_url_text`, `read_file`, `write_file`

安装后请在技能广场启用本技能，并在首次使用时授予对应权限。工具不可用时，技能会说明限制，不会编造结果。

## 工作流

1. 先检查 git、gh 是否可用及当前 remote/分支；没有凭据时给出登录命令，不假装已推送。
2. 改动前先 git status/diff，提交信息写清“为什么改”；推送前确认远端和分支。
3. 需要 GitHub API 细节时用 web_search/fetch_url_text 查官方文档，不凭记忆写参数。
4. 完成后用 git log/status 验证，并给用户仓库链接或提交哈希。

## 输出格式

输出：当前仓库状态 → 将执行的操作 → 实际结果（commit/PR 链接）→ 失败原因与下一步。

## 真实性与安全边界

不泄露 token；不强制推送、不删除远端分支，除非用户明确确认。

## 示例请求

- 直接描述你的目标、输入材料和期望格式。
- 需要实时信息时，明确城市/位置、时间范围和预算。
- 需要文件时，给出文件名或让技能先列出工作区。

## 安装

1. 在「技能广场」导入 `github-repo.zip`，或从仓库安装。
2. 启用「GitHub 仓库管理」。
3. 回到聊天，直接说任务，不必复述技能提示词。
