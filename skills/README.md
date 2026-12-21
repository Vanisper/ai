# 可复用技能（Skills）

本目录沉淀经实战验证、跨项目复用的工程 Agent 技能，以精简、可直接执行的 Markdown 说明书形式维护，不绑定单一 AI 客户端，并遵循 `skills/<skill-name>/SKILL.md` 目录约定兼容 `skills` CLI 自动发现。

## 使用与安装

可通过 `skills` CLI 列出或按需安装：

```bash
npx skills add Vanisper/ai --list
npx skills add Vanisper/ai
```

也可直接将单个技能目录或 `SKILL.md` 纳入任意支持 Agent Skills 的工具与工作区按需加载。

## 当前技能

| 技能 | 定位与适用场景 |
| --- | --- |
| [git-workflow](git-workflow/SKILL.md) | 语义化分支、分支内渐进式原子提交、条件式 Conventional Commits、禁 AI 联合署名、合并策略与安全回滚（含按需加载参考文档） |
| [code-comments](code-comments/SKILL.md) | 以目标读者理解成本与业务上下文为核心的代码注释与 API 文档规范，兼顾私有内部代码与公开发布库，含测试可读性、结构化排版与 11 门分语言按需参考 |
| [repo-docs](repo-docs/SKILL.md) | 项目仓库核心文档（`README`、`AGENTS.md`、架构与设计基线、路线图）的职责拆分、自包含可读性、原则弹性边界、按受众灵活选语言与脱敏红线 |
| [forward-design-denoise](forward-design-denoise/SKILL.md) | 多轮开发收尾、重构与原型转正时的正向设计与代码去噪，清理返工痕迹与死代码并严禁误删正当业务/算法注释 |
| [independent-review](independent-review/SKILL.md) | 独立只读四级代码审校（阻断 / 待确认 / 建议 / 通过确认）、反假阻断红线与限 1 轮定向复核熔断 |

## 编写与维护心法

本目录刻意不引入自定义校验脚本、冗余元数据样板或强约束目录模板，靠以下四条原则维持信噪比：

1. **对着真实失败模式立轴**：先明确要纠偏 AI 的哪种高频坏习惯，只写相对模型默认行为的增量与约束，不写面面俱到的通用教程。
2. **事实与偏好分开**：语言规范、工具链实测与安全红线属于事实；历史呈现习惯或个人写法属于偏好。偏好明确标示适用范围，不扮成铁律。
3. **按需拆分，拒绝形式主义**：保证 `skills/<skill-name>/SKILL.md` 具备合法 YAML frontmatter（小写短横线英文 `name` 与写清触发条件的 `description`）即可被工具发现。单文件能说透就不硬建空 `references/`；确需按用户意图分流时再拆，并在主文件标明何时读取哪份参考。
4. **经实战沉淀、随反馈回写**：只收纳真实项目跑通且跨仓库高频复用的经验；遇到新坑或规则失灵时直接修订对应条目，用最小摩擦保持长期可用。
