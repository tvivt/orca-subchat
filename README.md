# orca-subchat

用于在多个 Codex 对话间讨论方案、派发实现，并按需独立检查的 Skill。

主对话负责规划和派发，执行对话负责实现与自测；需要独立检查时，由检查对话编写并运行测试、复查结果。

将本仓库放入 Codex 的 `skills/orca-subchat` 目录，然后在主对话调用 `orca-subchat`。
