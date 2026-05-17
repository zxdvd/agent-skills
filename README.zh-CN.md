# Agent Skills

这是一组用于 Codex 的 spec-driven workflow 技能。

## 技能列表

- `spec-explore`：澄清范围，判断是否需要 spec。
- `spec-propose`：编写 spec 文件。
- `spec-apply`：实现 ready 状态的 spec。
- `spec-review`：检查 spec 或已完成的工作。
- `spec-archive`：归档已完成的工作。

## 使用方式

显式调用需要的技能：

```text
Use $spec-explore to assess this change.
Use $spec-propose to write a spec for this request.
Use $spec-apply to implement specs/changes/2026-05-example-change.
```
