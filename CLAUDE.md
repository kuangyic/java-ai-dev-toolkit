# Java AI Dev Toolkit

这是一个面向 Java 后端开发者的 Claude Code 命令集，将日常开发中高频、重复的工程判断沉淀为可复用的 AI 工作流。

## 项目目标

用 Claude Code slash commands 替代手动脑力消耗：
- 代码提交前的自查
- Spring Boot 升级前的影响评估
- PR 描述的规范化生成

## 可用命令

| 命令 | 说明 |
|------|------|
| `/java-review` | Java 代码深度自查，提交 PR 前使用 |
| `/spring-upgrade-check` | 评估 Spring Boot 2.x → 3.x 升级影响范围 |
| `/gen-pr-desc` | 根据当前改动生成规范的 PR 描述 |

## 使用方式

1. 将 `.claude/commands/` 目录复制到你的项目根目录下
2. 在项目中打开 Claude Code
3. 直接输入对应命令即可

## 开发约定

- 每个命令文件聚焦单一职责，不超过 150 行
- 规则来源于真实工程经验，不写教科书条款
- 输出格式统一：问题列表 + 严重程度 + 修改建议
