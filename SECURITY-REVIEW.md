# 安全审查报告（SECURITY-REVIEW）

**审查对象**：`xianyu-ai-monitor` ← [shaxiu/XianyuAutoAgent](https://github.com/shaxiu/XianyuAutoAgent) @ `540bbc26cf02ee6348d997843942776a9be9460b`
**审查日期**：2026-12-01
**审查结论**：🟢 无恶意代码 / 🟠 平台协议与封号风险

## 审查范围

6 个 Python 文件（约 1700 行）、Dockerfile、docker-compose.yml、4 个提示词模板。

## 扫描方式

1. 全量文本模式匹配：硬编码密钥（AWS/GitHub/Slack/Google/Stripe/Telegram/OpenAI/私钥块/URL 内嵌凭据等 11 类规则）
2. 危险行为模式：`curl|bash`、`wget|sh`、`base64 -d|sh`、`eval/exec`、`os.system`、`shell=True`、`pyautogui`、证书校验关闭、反弹 shell、crontab/systemd 持久化、启动文件篡改
3. 外联域名提取与分类（数据外传端点、追踪广告、可疑 TLD、挖矿、CDN 分发）
4. 安装钩子核查：npm `pre/postinstall`、`setup.py` 自定义命令、Dockerfile 远程脚本、GitHub Actions 权限与 secrets 使用
5. 依赖清单核查：`requirements.txt` / `package.json` / `setup.py`
6. 人工复核命中的每个高危项（区分真实风险与模式误报）

## 发现

- 全部出网请求只指向 3 个域名：`h5api.m.goofish.com`、`passport.goofish.com`（闲鱼/淘宝官方）与 `dashscope.aliyuncs.com`（阿里百炼 LLM）。**未发现**任何外传数据到未知服务器、遥测上报、挖矿、后门或反弹 shell。
- 无 install hook / preinstall 钩子；`requirements.txt` 5 个依赖全部锁死版本（openai、websockets、loguru、python-dotenv、requests）。
- Dockerfile 为标准两阶段构建，无 `curl | bash` 一类远程脚本执行。
- README 中命中的 `https://mailto:...@qq.com` 属「URL 内含账号密码」规则的误报，非凭据泄露。
- 真实风险点：调用闲鱼内部 mtop 接口并**自行计算签名**（`utils/xianyu_utils.py`），属逆向调用，违反闲鱼/淘宝平台规则，存在风控与封号风险。
- 需用户自行提供账号 Cookie（写入 `.env`），凭据保管责任在使用者。
- 买家对话内容会发送至通义千问（阿里百炼）用于生成回复。

## 移植时已执行的动作

- 上游 LICENSE（GPL-3.0）原样保留；本仓库对外分发同样适用 GPL-3.0。
- `.env` / `.env.example` 未包含任何真实凭据；已在 PORTING-NOTES.md 写明凭据管理要求。
- 未做任何功能性改动，代码与上游 commit `540bbc26` 一致。

## 使用建议与残留风险

- 先在测试号上运行，确认频率与行为符合平台规则后再上主号。
- `.env` 务必加入 `.gitignore` 并 `chmod 600`；本仓库已确认未提交任何 `.env`。
- 注意：上游是「AI 自动回复/值守」定位，**不含**文档中提到的「按关键词盯盘 + 微信/TG/钉钉推送」监控能力，需要的话需自行补这部分。
- 所有下游 API Key 只写进 `.env`，不要提交到仓库。

---
*本报告由自动化扫描 + 人工复核生成；扫描脚本与原始结果留存于本地迁移工作目录。*
