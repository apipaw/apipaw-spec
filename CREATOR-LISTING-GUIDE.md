# 创作者上架实战手册（卖家自带模型 · 15% 版税分润）

> 文档版本：`1.0.0` ｜ 最后更新：2026-11-29 ｜ 状态：与生产网关实现对齐
>
> 适用对象：手里有权重、想放到 APIPaw 算力网络上变现的模型卖家。
> 配套规范：[`PAWMODEL.md`](PAWMODEL.md)（模型包清单）、[`POI-PROTOCOL.md`](POI-PROTOCOL.md)（推理证明）、
> [`PUBLIC-BETA-GUIDE.md`](PUBLIC-BETA-GUIDE.md)（公测边界）。

---

## 0. 前置条件

动手前先确认这四件事，缺一条后面都会被网关挡住：

| # | 条件 | 为什么 |
|---|---|---|
| 1 | 账户状态为 `active` | `pending` 账户调用推理入口直接 403 `account_not_active` |
| 2 | 账户已绑定收款钱包 | 版税按钱包归集，提现只能打到这个地址 |
| 3 | 手上有一份能被 Ollama 加载的权重（`.gguf`），或一个已发布的 Ollama tag | 节点跑的是本地推理引擎 |
| 4 | 机器显存 ≥ 你打算填的 `min_vram_gb` | 显存不够的节点接不到单，派单会被 `vram_shortage` 挡回 |

---

## 1. 两种托管模式

| 维度 | 模式 A：卖家自托管 `creator_only` | 模式 B：公开分发 `public_pull` |
|---|---|---|
| 权重在哪 | **只留在卖家自己的机器上**，平台拿不到，也不会派给别人 | 任何节点都可以拉取并提供该模型 |
| 谁能接单 | 只有**归属你本人**的节点（他人节点即使自称支持同名模型也一律排除） | 全网节点都能接 |
| 你的收益 | 算力费全部落在**你自己的节点**（节点分成 85%）＋ 你作为创作者的版税（版税池的 85%） | 算力费分给承接推理的节点，你只拿**版税池的 85%** |
| 权重 SHA-256 | 填 `self-hosted` 即可（权重不出本机，无需给摘要） | **必填** 64 位小写十六进制 |
| 隐私 | 权重零外泄；推理的 prompt / response 仍会落库（公测口径见 B7） | 权重公开可得，任何节点都可能在本地持有一份 |
| 适合 | **冷启动**：先把模型在自己的机器上跑起来，验证"有人下单 → 有分润" | 已有社区口碑，想让全网替你分发 |

**平台默认推荐：先用模式 A（自托管）**。自托管不依赖任何第三方节点的显存与信誉，
先把"有人买 → 有分润 → 能提现"这条闭环跑通，再决定要不要把同一个模型开成模式 B 放到全网。
（受控登记工具的托管模式默认值就是 `creator_only`。）

> 两个模式的版税率都是 **15%**，由平台受控，创作者不能自改。

---

## 2. 5 分钟上手

### 第 1 步：把本地 GGUF 导入 Ollama

**在哪操作**：装了 Ollama 的那台机器的终端（Windows PowerShell / Git Bash / Linux shell）。

```bash
ollama create my-model /path/to/weights.gguf
ollama list
```

* **怎么确认成功**：`ollama list` 里出现你起的名字；再 `ollama run my-model "你好"` 能正常回话。
* 名字只允许字母 / 数字 / `.` `_` `:` `/` `-`（与上架 model_id 同一套白名单），且不能含 `..`。

### 第 2 步：装 APIPaw-Agent 并绑定节点（把机器挂上算力网）

**在哪操作**：节点机器上（Windows 走预构建包，macOS / Linux 走一键脚本）。

```bash
# Windows：解压 APIPaw-Agent-v1.0.20-Windows.zip 后，先核对发行页的 SHA256SUMS.txt
#   双击 install.bat（国内用 install_cn.bat 走清华源）→ 双击 start.bat
# macOS / Linux：
curl -fsSL https://raw.githubusercontent.com/apipaw/apipaw-agent/main/install.sh | bash
```

1. 启动后浏览器会自动弹出本地面板 `http://127.0.0.1:52415/ui`；
2. 填入 **Node ID** 与 **Node Secret** → 点「绑 定 节 点」；
3. 在「本地 Ollama 模型管理」区块确认第 1 步的模型已列出，必要时点「设为当前接单模型」。

* **怎么确认成功**：面板节点状态为已连接（绿灯）；模型清单里能看到你的模型。
* v1.0.20 起，带凭证的"一键填入"链接**只预填不自动绑定**，需要你自己点「立即保存绑定」。

### 第 3 步：提交上架申请

准备 §3 的 **6 项信息**（可直接复制模板）。两条通道任选其一：

| 通道 | 操作 | 备注 |
|---|---|---|
| 创作者控制台 | Pocket 控制台 → 创作者工作台 → 提交上架申请 | 由运营登记后转 `active` |
| 受控运维通道 | `ops_ctl register-creator-model ...` | 默认**只读预览**，加 `--apply` 才写库 |

```bash
ops_ctl register-creator-model \
  --model-id my-model --display-name "我的模型" --description "一句话简介" \
  --creator-account <你的账户句柄> \
  --input-price 0.30 --output-price 0.45 --min-vram 8 \
  --hosting creator_only --source-ref self-hosted \
  --status active --apply
```

* **怎么确认成功**：
  * `GET /v1/models` 里能查到你的 `model_id`（只有 `active` 的模型才进公开目录）；
  * `ops_ctl creator-models`（只读）能看到该模型的 **托管模式 / 上架状态 / 在线合规节点数 / 累计调用 / 累计版税**。

---

## 3. 上架申请模板（6 项）

1. **模型 ID** — 全网唯一。只允许字母 / 数字 / `.` `_` `:` `/` `-`，长度 ≤ 128，**禁止 `..`**。
   > 若你还随模型发布 `PAWMODEL.md` 清单，注意清单里的 `model_id` 字符集更窄（仅小写字母 / 数字 / `-`），两套规则要同时满足。
2. **中文名 + 一句话简介** — 中文名用于展示（≤ 128 字符），简介说清这个模型擅长什么。
3. **输入 / 输出定价** — 美元 / 每 1K token。平台硬闸门：**输入 ≤ $2.00、输出 ≤ $5.00**，且单价必须 **> 0**（下限 $0.001）。
4. **显存要求（GB）** — 单节点承载该模型的最低显存，填真实值；填高了没人接单，填低了会 OOM。
5. **托管模式 + 权重来源 + 权重 SHA-256** — 模式 A 权重来源填 `self-hosted`；模式 B 填合法 Ollama tag 或 `.gguf` / `.safetensors` 外链，并给 **64 位小写十六进制** SHA-256。
6. **3 条验收测试提示词** — 用来验模型真实输出质量（平台抽检与人工复核都参考它）。

复制下面这段填空即可：

```text
1) 模型 ID：
2) 中文名：            一句话简介：
3) 输入单价（$/1K token）：      输出单价（$/1K token）：
4) 最低显存（GB）：
5) 托管模式：creator_only（自托管） | public_pull（公开分发）
   权重来源（模式 A 填 self-hosted；模式 B 填 Ollama tag 或 .gguf/.safetensors 外链）：
   权重 SHA-256（模式 B 必填，64 位小写十六进制；模式 A 填 self-hosted）：
6) 验收测试提示词：
   - 提示词 1：
   - 提示词 2：
   - 提示词 3：
```

---

## 4. 分润与合规边界

### 4.1 15% 三方分账公式

设本次推理的**算力费**为 `P_compute`
= 输入 token / 1000 × 输入单价 + 输出 token / 1000 × 输出单价。

```
版税池   P_royalty = P_compute × 15%
节点分成            = P_compute × 85%
创作者版税          = P_royalty × 85% = P_compute × 12.75%
平台                  = P_compute × 15% + P_royalty × 15% = P_compute × 17.25%
买家实付              = P_compute + P_royalty = P_compute × 1.15
```

守恒校验：`85% + 12.75% + 17.25% = 115%` = 买家实付。

**模式 A（自托管）**：算力费只发生在你自己的节点上 ⇒ 你的节点拿 `P_compute × 85%`，
再加上你作为创作者的版税 `P_compute × 12.75%`，合计 `P_compute × 97.75%`；平台仍拿 `17.25%`。

### 4.2 PoI 抽检对创作者模型的口径

* **5% 确定性抽检**（`SHA256(request_id) % 100 < 5`）：抽中后校验节点回执签名、
  请求 / 响应哈希一致性，以及 token 膨胀、低熵垃圾两道防欺诈守卫。
* **自托管的微调模型不会被拿通用基座模型比对内容风格** —— 免得把"和基座不一样"误判成欺诈。
* **但以下行为照样被拦**：伪造收据签名（`bad_signature`）、调包输出（`output_hash_mismatch`）、
  虚报 token（`token_inflation_fraud`）、低熵垃圾输出（`low_entropy_garbage`）。命中即扣节点信用分。

### 4.3 禁止行为

1. **禁止自买自卖**：同一账户或同一钱包既当买家又当创作者 ⇒ 版税归零。
   创作者那一份（版税池的 85%）**原路并入平台费**，买家实付**一分不变**（三方守恒仍成立）。
2. **只用免费体验金（`trial_faucet`）消费不产生可提现版税** —— 体验金产生的调用不计创作者分成。
3. **禁止提交高危可执行权重**：`.pkl` / `.pickle` / `.pt` / `.pth` / `.ckpt` / `.bin` 一律硬拒
   （pickle 家族可执行任意代码，`.bin` 是未受控的 torch checkpoint）。
   只允许 Ollama tag 或 `.gguf` / `.safetensors` 外链，且模式 B 必须给 SHA-256。

### 4.4 下架规则

* **连续 7 天没有在线合规节点**，或违反 §4.3 任一条，平台可把模型的 `listing_status` 改为 `delisted`。
  * "合规节点"口径：模式 A = 在线 ∧ 归属你本人 ∧ 上报了该模型；模式 B = 在线 ∧ 上报了该模型。
* 下架后：该模型**不再出现在公开模型目录**（`GET /v1/models` 只返回 `active`），
  推理入口**直接拒绝**（`model_not_listed`）；**历史账本与收据仍可审计，不会被删**。
* 恢复方式：重新补上合规节点并申请把状态迁回 `active`（状态迁移只改一列，且留审计痕迹）。

### 4.5 提现

* 走已有的提现通道（`POST /api/v1/creator/royalty/withdraw`），**可提现额 = 累计版税 − 已提现**。
* **打款地址必须是账户绑定的钱包**：填别的地址会被直接拒绝，不会被静默改写；
  留空则回落到绑定钱包。
* 结算当前是**落库结算**（提现记录落库为 `PENDING` 流水），暂不做链上转账。

---

## 相关文档

| 文档 | 内容 |
|---|---|
| [`PAWMODEL.md`](PAWMODEL.md) | 模型包清单字段与清单哈希锁 |
| [`POI-PROTOCOL.md`](POI-PROTOCOL.md) | 收据结构、5% 抽检算法、防欺诈守卫 |
| [`PUBLIC-BETA-GUIDE.md`](PUBLIC-BETA-GUIDE.md) | 公测期边界（额度、限流、数据落库） |

MIT 许可证，见 [`LICENSE`](LICENSE)。
