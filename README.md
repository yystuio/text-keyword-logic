# text-keyword-logic

Kimi / AI Agent 技能：将一段文字按原句顺序提炼为 **2–5 字主题标签**，再做逻辑归类或完整思维链梳理。

## 功能模式

- **A 标准两步**：逐句标签表 → 逻辑主线与归类树（默认）
- **B 纯逐句对应**：一句话一个标签概括，带原文定位，不合并不跳句
- **C 完整思维链**：带阈值与方向的因果推演链、闭环流程图与跨段暗线
- **D 示例对齐**：用户给出标签示例时自动模仿粒度与抽象层级
- **E 练习模式**：用户先写标签，AI 点评漏词、粒度与逻辑断点

内置外部政策/实操追问防幻觉规则（核对官方正式现行版、区分原文与补充规则与估算）。

## 安装

将本仓库放到你的 Agent 技能目录下（保持目录名 `text-keyword-logic`，且 `SKILL.md` 位于其内层根目录），例如 Kimi Work 托管技能目录：

```bash
git clone https://github.com/yystuio/text-keyword-logic.git text-keyword-logic
```

或将本仓库中的 `SKILL.md` 复制到 `<skills-root>/text-keyword-logic/SKILL.md`。重启会话或开启新对话后生效，也可在对话中通过 `/text-keyword-logic` 激活。
