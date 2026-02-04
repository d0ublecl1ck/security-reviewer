# security-reviewer (Codex Skill)

安全审计与整改技能：针对处理用户输入、鉴权/授权、敏感数据、文件/网络访问的代码，按 OWASP 风险模型找问题并给出可落地修复建议。

## 适用场景

- 新增 API/表单/Webhook 等外部入口
- 涉及登录、权限、管理员操作、支付/资金、PII 等敏感资产
- 存在 URL fetch、文件上传、命令执行、解析器/反序列化等高风险点

## 快速使用

- `Use $security-reviewer to audit changes for OWASP risks (secrets, injection, SSRF) and propose concrete fixes.`

## 文件结构

- `SKILL.md`：威胁建模 + 审计流程 + 输出格式
- `references/security-reviewer.md`：更完整清单、命令与修复模式
- `agents/openai.yaml`：UI 元数据（可选）

## 安装

- 放置到：`~/.codex/skills/security-reviewer/`
- 必要时重启 Codex

