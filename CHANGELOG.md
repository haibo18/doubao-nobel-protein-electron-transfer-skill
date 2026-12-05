# Changelog / 变更记录

All notable changes to this repository are documented here. / 本仓库所有重要变更均记录于此。

## 0.1.0 — 2026-12-05 16:08 (Asia/Shanghai)

### Added / 新增

- Initial bilingual (Chinese/English) README for the long-range protein electron-transfer topic: protein-fold mediated electron tunneling, distance-rate decay and Tyr/Trp hole hopping.
- Lean 4 open-proposition stub `Topic.lean` (namespace `NobelDaily`) with a `sorry` placeholder.
- Lake configuration (`lakefile.toml`), pinned `lean-toolchain` (leanprover/lean4:v4.37.0-rc1) and `.gitignore`.
- 中英双语 README 初稿，记录蛋白质长程电子转移方向：蛋白折叠介导的电子隧穿、距离—速率衰减与 Tyr/Trp 空穴跳跃。
- Lean 4 开放命题 stub `Topic.lean`（namespace `NobelDaily`），以 `sorry` 占位。
- Lake 工程配置、固定工具链版本与 `.gitignore`。

### Note / 说明

- `sorry` marks an open goal; it is not a completed proof, and the cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not verified.
- `sorry` 标记开放目标，不代表已完成证明；云端无 Lean 工具链与 Mathlib 缓存，未验证 `lake build`。
