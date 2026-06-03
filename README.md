# one-hour-industry

`one-hour-industry` 是一个用于快速商业分析和行业投资初筛的 Codex Skill。它会把一个行业、赛道、加盟项目或轻创业项目收窄到可判断边界，优先使用中文公开资料做证据调研，最后只输出一份可离线打开的单文件 HTML 仪表盘。

## 适用场景

- “1小时了解一个行业”
- “帮我看这个项目能不能做”
- “分析一个加盟/创业/副业项目”
- “判断现在是不是进入这个赛道的好时机”
- “输出一份本地 HTML 商业分析报告”

## 默认产物

只输出本地单文件 HTML：

`行业投资初筛-[项目或赛道]-YYYYMMDD.html`

不再生成云文档、Markdown 或多格式产物。

## 核心结构

1. 整体评估：能不能做
2. 市场与时机：现在是不是好时候
3. 项目模型：钱从哪里来
4. 为什么值得做：胜率来自哪里
5. 落地执行：怎么验证
6. 风险控制
7. 信息源

## 目录结构

```text
venture-project-analyzer/
  SKILL.md
  README.md
  agents/openai.yaml
  assets/dashboard-template.html
  references/industry-framework.md
  references/report-schema.md
```
