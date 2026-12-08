# Claude Code / Codex / Gemini 国内稳定接入指南（含桌面端免配置方案）

面向经常遇到 **Claude 封号、周/月额度刷爆、地区受限、没有外币卡** 的开发者与日常办公用户，整理一套拿来就能用的接入配置和备份方案。

---

## 一、三步接入（适合 Claude Code / Codex / Cursor / 任意兼容工具）

如果你已经在用命令行或代码编辑器，只需要把接口地址和密钥换成中转站，就能在原工具里直接切换 Claude、GPT/Codex、Gemini、DeepSeek，作为官方直连账号的稳定备份。

### 1. 注册并拿到 API Key
- 官网入口：[cscxigua.com](https://cscxigua.com)
- 实时报价与模型清单：[cscxigua.com/workbench.html#api/prices](https://cscxigua.com/workbench.html#api/prices)
- 费用透明：按量扣费，**¥6.8 = $1 额度**，余额不过期，每笔调用可在用量页查询。
- 额度卡密共 5 档：$1（¥6.8）/ $5（¥34）/ $10（¥68）/ $20（¥136）/ $50（¥340）。下单后加客服微信或 QQ 报订单号付款获取卡密，在余额页兑换即可（无需外币卡；暂不支持在线直接支付）。

### 2. 当前在售主力模型（2026-12-08 核实）

| 系列 | 模型 ID | 说明 |
| --- | --- | --- |
| **Claude** | `claude-fable-5-2`、`claude-opus-5-5`、`claude-sonnet-5-5` | 约 3.5 折 |
| **GPT / Codex** | `gpt-6.2-astra`、`gpt-6.2-sol` | 约 0.95 折 |
| **Gemini** | `gemini-4-carbon`、`gemini-4-neon`、`gemini-4-hydrogen` | 2–4 折 |
| **DeepSeek** | `deepseek-v4.1-flash` | 非高峰 5 折（09:00–12:00 / 14:00–18:00 为 2x 时段） |
| **生图** | `gpt-image-2.6-sunburst`、`gpt-image-2.6-flare` | 按张计费：1K ¥0.25 / 2K ¥0.35 / 4K ¥0.50 |

### 3. 修改环境变量（以 Claude Code / OpenAI 兼容工具为例）

**Claude Code（macOS / Linux）**：
```bash
export ANTHROPIC_BASE_URL="https://api.cscxigua.com"
export ANTHROPIC_AUTH_TOKEN="你的_API_KEY"
claude
```

**OpenAI / Codex 兼容工具**：
```bash
export OPENAI_BASE_URL="https://api.cscxigua.com/v1"
export OPENAI_API_KEY="你的_API_KEY"
```

---

## 二、不想折腾命令行？直接用免费桌面客户端「水果Bot」

如果你不想配环境变量、也不想在多个网页之间来回切换，可以直接装桌面端 **水果Bot**（支持 macOS Apple 芯片与 Windows）：

- **免费下载安装注册**：[cscxigua.com/download.html](https://cscxigua.com/download.html)
- **无需先充值**：登录后点左侧「连接自己的模型 → 添加模型」，直接接你已有的 DeepSeek / OpenAI / Claude / Gemini / 千问 / 混元 / Kimi / GLM / 豆包 / Grok 或自定义中转，也可以直接登录已购官方订阅（Google / ChatGPT / Claude Code）。
- **新用户试用**：注册即送 **¥1 商城试用额度（仅限 GPT-6.2 Sol 对话）**，先拿手上的日常工作（整理文件、写通知、改文案、修图）跑通再决定。

---

## 三、官方会员月度代充参考（客服人工办理）

需要官方直连会员的也可以走人工月度代充（与 API 余额分开）：
- **Claude（已通过实名验证）**：Pro ¥282 / Max ¥1134 / Ultra ¥1994
- **Claude（免实名验证）**：Pro ¥276 / Max ¥1380 / Ultra ¥2415

---

## 常见问题

**Q：已经能直连官方账号，还有必要配中转吗？**  
建议留一个 ¥6.8 的小额档当应急备份。官方遇到临时封号、KYC 卡住或周额度打满时，切一下 `BASE_URL` 就能接着干活，不中断项目进度。

**Q：有没有隐藏扣费？**  
没有。按实际调用量扣费，价格页公开，每笔请求在后台用量页都能对账。
