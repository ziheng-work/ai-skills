# 我的 AI Skills

我在日常学习和求职中反复用到的 3 个 Claude Skills。每个 Skill 都把一件重复的事拆成**输入 → 步骤 → 输出 → 验收标准**，并附测试用例，用来检验大模型是否按要求完成。

| Skill | 用途 | 关键设计 |
| --- | --- | --- |
| [xhs-writing-style](xhs-writing-style/SKILL.md) | 用我自己的语气写小红书攻略、配文、评论回复 | 从我发过的笔记里总结结构和用词；缺信息就追问，不编数字 |
| [jd-resume-match](jd-resume-match/SKILL.md) | 对照 JD 和简历判断能不能投、缺什么、怎么打招呼 | 硬条件一票否决；每个“已匹配”必须引用简历原文；匹配度可复算 |
| [prd-one-pager](prd-one-pager/SKILL.md) | 把一个小工具整理成一页纸 PRD | 每个功能都要有可检验的验收标准；没有实测就标“预估” |

## 目录结构

```
<skill-name>/
├── SKILL.md            # 给模型的说明：何时使用、步骤、输出格式、验收标准
└── evals/
    ├── cases.md        # 测试用例：输入 + 必须满足的检查点
    └── example-output.md  # 示例输出（部分 Skill 有）
```

## 设计原则

1. **先问再写**：信息不全时让模型追问，而不是自己编数字或经历。
2. **验收标准写进 Skill**：模型输出后按清单自查，人也能按同一清单验收。
3. **用例覆盖边界情况**：正常情况、硬条件不满足、信息缺失、含敏感信息各一条。

## 怎么用

- **Claude（网页 / App）**：把某个 Skill 文件夹打包成 zip，在设置的 Skills 里上传。
- **Claude Code**：把文件夹放到 `~/.claude/skills/` 下。

## 相关作品

- [录单助手](https://github.com/ziheng-work/ludan-assistant-case)：飞书多维表格 AI 录单插件，每单约 90 秒 → 约 10 秒
- [JD 匹配度分析器](https://ziheng-work.github.io/jd-match/)：jd-resume-match 的网页版，规则引擎在浏览器本地运行

曾子恒 · 关注 AI 产品与 Agent 应用
