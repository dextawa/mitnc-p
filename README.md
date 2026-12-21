# MITNC-P-1.0 — MIT + Perpetual No-Anthropic License

[![License](https://img.shields.io/badge/License-MITNC--P--1.0-crimson.svg)](./MITNC-P-1.0.txt)

**MIT + Perpetual No-Anthropic License (`MITNC-P-1.0`)** is a source-available license inspired by [MITNC-1.0](https://github.com/the-shop/mitnc) (*MIT + NO CLAUDE*), extended with an explicit **Permitted Relicensing & Perpetual Anti-Laundering Flow-Down** mechanism.

> 中文用户可查看下方中文说明及 [中文参考译文](./LICENSE.zh-CN.md)（条款以英文文本 [MITNC-P-1.0.txt](./MITNC-P-1.0.txt) 为准）。

---

## Why MITNC-P?

Standard permissive licenses (such as MIT) allow downstream forks and derivative works to change licenses freely without carrying obligations forward. Even when an exclusion is appended, downstream relicensing can create ambiguity or "license laundering" risks across multiple generations of forks, wrappers, datasets, or trained weights.

**MITNC-P-1.0** solves this with a **"Permissive Core + Sticky/Viral Exclusion"** design:

| Feature | MIT | MITNC-1.0 | **MITNC-P-1.0** |
| :--- | :---: | :---: | :---: |
| Free commercial & non-commercial use for everyone else | ✅ | ✅ | ✅ |
| Excludes Anthropic, PBC, affiliates, crawlers & training pipelines | ❌ | ✅ | ✅ |
| Excludes **Anthropic executives in any capacity** (including personal) & **prohibits them from adopting/using this license itself** | ❌ | ❌ | ✅ |
| Allows non-excluded devs to use **ZDR / confirmed non-training Claude** to read or modify the project | ✅ | ❌ | ✅ |
| Explicitly allows relicensing derivatives (e.g., Apache-2.0, BSD, proprietary) | ✅ | Unspecified | ✅ |
| Requires relicensed works to preserve the No-Anthropic exclusion | ❌ | Brief flow-down | ✅ Explicit & mandatory |
| Requires **recursive/perpetual propagation** across *all* future generations | ❌ | Implicit | ✅ Explicit & anti-laundering |
| Non-compliant relicensing is **void ab initio** & immediate termination on intentional laundering | ❌ | Partial | ✅ Explicit |

---

## How to Use

1. Copy [MITNC-P-1.0.txt](./MITNC-P-1.0.txt) into the root of your repository as `LICENSE`.
2. Replace `[YEAR]` and `[COPYRIGHT HOLDER]` with your year and name/organization.
3. *(Optional)* Add an SPDX header in source files:
   ```text
   SPDX-License-Identifier: LicenseRef-MITNC-P-1.0
   ```
4. *(Optional)* Add a badge to your `README.md`:
   ```markdown
   [![License: MITNC-P-1.0](https://img.shields.io/badge/License-MITNC--P--1.0-crimson.svg)](https://github.com/dextawa/mitnc-p/blob/main/MITNC-P-1.0.txt)
   ```

---

## Important Notes

- **Source-Available, not OSI-Approved Open Source**: Under Open Source Definition #5 (*No Discrimination Against Persons or Groups*), any license excluding a specific organization is classified as **source-available** rather than OSI-certified open source.
- **License Compatibility**:
  - **Compatible for relicensing (with Sections 2 & 3 attached)**: MIT, BSD, ISC, Apache-2.0, custom source-available, and proprietary/commercial licenses.
  - **Incompatible**: Strict copyleft licenses that prohibit "further restrictions" (such as GPLv2 / GPLv3 / AGPLv3) conflict with adding a party-based exclusion.
- **Not Legal Advice**: This license text is provided as-is for community use and does not constitute formal legal advice. Consult qualified IP counsel for high-stakes commercial or enforcement scenarios.

---

## 中文简介

**MITNC-P-1.0（MIT + 永续禁 Anthropic 许可协议）** 参考自 MITNC-1.0，在其基础上专门补强了**“允许变更协议 + 永续递归传导（防协议洗白）”**机制：

1. **允许变更协议**：衍生项目可以自由换用其他宽松协议（如 Apache-2.0、BSD）或商业闭源协议，不强制要求整体 Copyleft；
2. **强制保留禁令**：变更后的协议必须保留同等或更严格的禁止 Anthropic 条款（第 3 条）；
3. **永续递归传导**：变更后的协议还必须继续包含同等传导条款（第 2 条），无论经过多少代 Fork、修改、组合、数据集/权重衍生或再次变更协议，禁止 Anthropic 的约束永不失效；
4. **禁止 Anthropic 高管使用本协议及作品**：Anthropic 及其关联方的高管、联合创始人、董事、副总裁等**无论以职务身份还是个人身份**均被列为被排除方，既不得享有采用本协议的作品授权，也**不得采用、复制或使用本协议文本本身**来为任何项目授权（第 3(a)(ii) 与 3(c) 条）；
5. **允许 ZDR / 不用于训练的 Claude 辅助读写**：普通（非被排除方）开发者可使用已开启**零数据留存（ZDR）**，或经条款/隐私设置明确确认**聊天记录与上下文不会被用于训练**的 Claude 模型/工具（含 API、Claude Code、Bedrock、Vertex AI 等）来读取或修改项目代码，但不会因此向 Anthropic 授予任何独立留存或训练权利（第 3(d)(ii) 条）；
6. **防洗白与自始无效**：任何试图剥离或削弱禁令的再授权在冲突部分自始无效；非故意违约有 30 天补救期，蓄意洗白则立即终止授权。

### 使用方法

1. 将 [MITNC-P-1.0.txt](./MITNC-P-1.0.txt) 复制到你的项目根目录并重命名为 `LICENSE`；
2. 将文本开头的 `[YEAR]` 和 `[COPYRIGHT HOLDER]` 替换为你的年份和版权持有人名称；
3. 可在源码顶部添加：`SPDX-License-Identifier: LicenseRef-MITNC-P-1.0`。

### 注意事项

- **协议属性**：因包含针对特定组织的排他条款，按 OSI 开源定义（OSD 第 5 条），本协议属于 **Source-Available（源码可用协议）** 而非 OSI 认证开源协议。
- **兼容性**：下游可顺利变更为「MIT / BSD / Apache-2.0 / 闭源商业协议 + 本协议第 2、3 条」，但无法直接与禁止附加额外限制的纯 GPLv2 / GPLv3 / AGPLv3 合并。
- **非法律意见**：本协议文本按“原样”提供，不构成正式法律意见。
