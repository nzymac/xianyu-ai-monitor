# 移植说明（PORTING-NOTES）

**移植日期**：2026-12-01
**上游**：[shaxiu/XianyuAutoAgent](https://github.com/shaxiu/XianyuAutoAgent) @ `540bbc26cf02ee6348d997843942776a9be9460b`

## 改动清单

- 上游 LICENSE（GPL-3.0）原样保留；本仓库对外分发同样适用 GPL-3.0。
- `.env` / `.env.example` 未包含任何真实凭据；已在 PORTING-NOTES.md 写明凭据管理要求。
- 未做任何功能性改动，代码与上游 commit `540bbc26` 一致。

## 与需求文档的对应关系

本仓库对应《GitHub 仓库工具说明文档》中的第 2 项。

## 使用前必读

- 先在测试号上运行，确认频率与行为符合平台规则后再上主号。
- `.env` 务必加入 `.gitignore` 并 `chmod 600`；本仓库已确认未提交任何 `.env`。
- 注意：上游是「AI 自动回复/值守」定位，**不含**文档中提到的「按关键词盯盘 + 微信/TG/钉钉推送」监控能力，需要的话需自行补这部分。
- 所有下游 API Key 只写进 `.env`，不要提交到仓库。

---

完整审查结论见 [`SECURITY-REVIEW.md`](SECURITY-REVIEW.md)。
