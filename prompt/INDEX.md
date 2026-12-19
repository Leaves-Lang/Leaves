# Leaves 提示词索引

本文件用于快速选择适合当前任务的提示词。

不要一次性加载整个提示词库。

## 1. 项目管理

| Prompt | Mode | Purpose |
|---|---|---|
| [00-initialize](project/00-initialize.md) | INSPECT | 初始化工程检查 |
| [01-understand](project/01-understand.md) | READ_ONLY | 理解整个项目 |
| [02-assess](project/02-assess.md) | INSPECT | 评估工程现状 |
| [03-plan](project/03-plan.md) | PLAN | 制订开发计划 |
| [04-next](project/04-next.md) | IMPLEMENT | 推进下一个任务 |
| [05-resume](project/05-resume.md) | INSPECT | 恢复开发上下文 |
| [06-status](project/06-status.md) | INSPECT | 查询项目状态 |
| [07-handoff](project/07-handoff.md) | PLAN | 保存会话交接信息 |

## 2. 通用模板

| Prompt | Mode | Purpose |
|---|---|---|
| [TASK](templates/TASK.md) | Variable | 通用任务模板 |
| [RESEARCH](templates/RESEARCH.md) | READ_ONLY | 技术调研模板 |
| [IMPLEMENTATION](templates/IMPLEMENTATION.md) | IMPLEMENT | 实施任务模板 |
| [REVIEW](templates/REVIEW.md) | REVIEW | 独立审查模板 |

## 3. 工作流

| Prompt | Purpose |
|---|---|
| [bootstrap](workflows/bootstrap.md) | 工程冷启动与基础验收 |
| [autonomous](workflows/autonomous.md) | 受控自主开发 |

## 4. 常见使用场景

### 第一次打开项目

    @prompt/project/01-understand.md

    请阅读并执行该提示词。
    当前只需要理解项目，不要修改文件。

### 检查工程环境

    @prompt/project/00-initialize.md

    请检查当前开发环境和工程初始化状态。

### 检查项目完成情况

    @prompt/project/02-assess.md

    请根据实际仓库内容评估项目进度。

### 制订下一阶段计划

    @prompt/project/03-plan.md

    请制订当前阶段剩余任务的开发计划。

### 继续开发

    @prompt/project/04-next.md

    请完成一个满足前置条件的下一步任务。

### 新会话恢复

    @prompt/project/05-resume.md

    请恢复项目上下文，暂时不要修改代码。

### 查询进度

    @prompt/project/06-status.md

    请简要报告当前项目状态。

### 结束当前会话

    @prompt/project/07-handoff.md

    请整理本次开发结果并保存交接信息。

### 首次工程验收

    @prompt/workflows/bootstrap.md

    请执行工程冷启动检查和已授权的基础验证。

### 自主开发

    @prompt/workflows/autonomous.md

    请执行最多两个已批准的低风险任务。

## 5. Agent 选择

| Task | Primary Agent |
|---|---|
| Project coordination | leaves-architect |
| Source research | leaves-researcher |
| General implementation | leaves-engineer |
| Runtime implementation | leaves-runtime |
| Compiler implementation | leaves-compiler |
| Verification | leaves-tester |
| Performance analysis | leaves-optimizer |
| Independent review | leaves-reviewer |

Project-level prompts should normally be executed through
leaves-architect.

The architect delegates specialized work when appropriate.

## 6. 推荐开发顺序

```text
Understand
    |
    v
Assess
    |
    v
Plan
    |
    v
Research
    |
    v
Implement
    |
    v
Verify
    |
    v
Review
    |
    v
Update progress
    |
    v
Next task or handoff
```

## 7. 注意事项

- 未执行的测试不能标记为通过。
- 未验证的功能不能标记为完成。
- 不要同时执行多个作用范围重叠的实施提示词。
- 不要使用自主开发模式处理未经批准的重大架构变更。
- 不要将提示词中的示例视为仓库当前事实。
