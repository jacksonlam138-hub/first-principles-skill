# First Principles Skill for Claude Code

从终极目标出发，逐层分解并推导所需的能力、模型和技术栈的分析工具。适用于产品规划、技术架构、系统设计和能力评估。

## 安装方法

### 全局安装（推荐所有项目可用）

```bash
mkdir -p ~/.claude/skills/first-principles
cp skills/SKILL.md ~/.claude/skills/first-principles/
```

### 项目级安装（仅当前项目可用）

```bash
mkdir -p .claude/skills/first-principles
cp skills/SKILL.md .claude/skills/first-principles/
```

安装后**重启 Claude Code** 即可使用。

## 使用方式

```
/first-principles [目标描述]
```

例如：
```
/first-principles 帮助开发者提高编程效率，减少重复劳动
```

## 功能特点

- 从终极目标出发进行系统分解
- 两层分解结构（核心问题 → 子能力）
- 模型分类体系（评分、预测、推荐、风险、分析、决策）
- 差距分析与优先级排序
- 适用于产品规划、技术架构、系统设计和能力评估

## 作者

lamchung
