# TODO

- 2027 年度通告与申请书模板发布后复核 `references/policy-2026.md`。
  - 为什么：提纲、篇幅、研究属性、生成式人工智能条款每年可能调整。
  - 下一步：对照新通告逐条核对，必要时改名为 `policy-2027.md` 并同步路由与 manifest。
  - 验证：`bash scripts/verify.sh`；重跑 `tests/fixtures/D-policy.md`。
- 用用例 O、P 及受影响的 C、H、K 跑带 skill 回归，输出存 `tests/regression/with-skill-2026-12-08-v0.3.0/`。为什么：v0.3.0 新增与改写的规则尚无回归输出。验证：输出满足各用例“期望表现”。
