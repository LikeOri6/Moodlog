# NOTICE / 第三方组件与权利声明

本文件说明「情绪记录（MoodLog）」项目中使用的第三方字体、第三方量表文本、外部服务名称及其他权利事项。

除本文件、源文件头部或随附许可证另有说明外，本项目原创源代码和文档按其根目录 `LICENSE` 文件中的 MITNC-1.0（MIT + No Claude） 授权。**下列第三方内容不属于 MITNC-1.0(MIT +No Claude ) 授权范围，仍适用其各自的权利声明和许可证。**

---

## 关于作者与文档说明

本项目的作者为 LikeOri6。由于作者患有双相情感障碍，没有太多精力亲自编写文档，因此本项目的文档（包括 `README.md` 及本文件）均由 AI 完成。文档内容可能存在不准确、过时或与源代码不一致的地方；如遇冲突，请以源代码和实际运行结果为准。欢迎指出文档中的问题。

---

## 1. 字体

项目使用以下字体子集，相关字体文件均按 **SIL Open Font License 1.1（OFL-1.1）** 分发。OFL 全文位于：

- `源代码/fonts/OFL.txt`

| 项目内字体名 | 文件 | 来源 / 版权 | 说明 |
| --- | --- | --- | --- |
| **MoodLog Serif** | `serif400.woff2`、`serif600.woff2` | 基于 Source Serif 4；© 2014-2021 Adobe Systems Incorporated，原声明含 `Reserved Font Name 'Source'` | 为按项目实际用字裁剪的修改子集。因原字体含保留字体名，修改版已按 OFL-1.1 要求更名为 `MoodLog Serif`，与 Adobe 无关联，也不代表 Adobe 认可 |
| **Hanken Grotesk** | `sans400.woff2`、`sans500.woff2`、`sans600.woff2`、`sans700.woff2` | Copyright 2021 The Hanken Grotesk Project Authors | 按项目实际用字裁剪的 OFL-1.1 字体子集 |
| **Noto Serif SC** | `cjk600.woff2` | © 2017-2024 Adobe | 按项目实际用字裁剪的 OFL-1.1 字体子集 |

说明：

1. 上述字体文件继续整体适用 OFL-1.1，不因随附于本项目而改按 MITNC-1.0（MIT + No Claude） 分发。
2. 字体不得单独出售；随软件一并嵌入、分发或再分发时，应保留原版权声明和 OFL-1.1 全文。
3. `MoodLog Serif` 是为满足 OFL-1.1 保留字体名要求而使用的修改版名称，不代表本项目对该字体享有原始著作权。

---

## 2. PHQ-9 与 GAD-7 量表

项目在自评量表功能和相应导出材料中包含 PHQ-9、GAD-7 的题目、选项及相关说明。相关权利归原权利人所有：

- **PHQ-9**：© Pfizer Inc. All rights reserved. Developed by Drs. Robert L. Spitzer, Janet B.W. Williams, Kurt Kroenke and colleagues, with an educational grant from Pfizer Inc.
- **GAD-7**：© Pfizer Inc. All rights reserved. Developed by Drs. Robert L. Spitzer, Janet B.W. Williams, Kurt Kroenke and colleagues, with an educational grant from Pfizer Inc.
- 权利人公开声明：**No permission required to reproduce, translate, display or distribute.**
- 来源：`phqscreeners.com`

说明：

1. PHQ-9、GAD-7 的题目、选项和原始量表文本属于第三方内容，**不在本项目 MIT 授权范围内**。
2. 本项目与 Pfizer 及原作者没有关联，也不代表其认可或背书。
3. 项目界面和导出材料中的量表分数仅作自评参考，不等于医学诊断，也不替代专业医疗意见。
4. 如二次分发者修改量表文字、翻译、制作衍生版本或用于其他场景，应自行确认并遵守原权利人的授权条件。

---

## 3. DeepSeek 接口

项目提供可选的 AI 总结功能，通过用户自行配置的 API 密钥直接请求 DeepSeek 官方接口：

- 接口地址：`https://api.deepseek.com/chat/completions`
- 模型：`deepseek-chat`
- 项目不捆绑 DeepSeek 的 SDK、服务端代码或共享 API 密钥。

说明：

1. **DeepSeek** 名称及相关商标归其权利人所有；本项目仅在描述接口兼容性时使用该名称，不表示与 DeepSeek 存在合作、授权或背书关系。
2. AI 总结功能的使用还受 DeepSeek 届时有效的服务条款、隐私政策、计费规则和内容政策约束。
3. 只有用户在界面中主动发起并确认 AI 总结后，所选时间段的记录才由用户设备直接发送至 DeepSeek；默认统计、备份、导出和本地记录功能不依赖该接口。
4. 本项目作者不运营 AI 总结的云端服务，也不通过该功能收集或保存用户的 API 密钥和记录内容。

---

## 4. 其他内容

- **界面 SVG 图标**：项目界面中的简单 SVG 图标为项目代码的一部分，除另有说明外适用 MITNC-1.0（MIT + No Claude）。
- **第三方库 / SDK**：当前分发包未包含第三方 JavaScript 框架、统计 SDK 或广告 SDK。若后续引入，请在本文件及隐私说明中同步补充。

---

## 5. 修改记录

- 2026-12-19：将基于 Source Serif 4 的裁剪字体内部名称及界面引用更名为 `MoodLog Serif`，以符合 SIL OFL 1.1 的保留字体名要求；更新 `OFL.txt` 中的修改说明；新增本 NOTICE。
- 2026-12-19：新增根目录 MITNC-1.0（MIT + No Claude）；明确应用图标为项目作者使用 AI 工具生成并纳入 MIT 授权范围。
- 2026-12-19：移除 Android 壳（`应用/`）和自用字体工具（`一些自用工具/`）目录，删除本文件与 README 中对应的路径引用，并清理 `.gitignore` 中的相关规则。