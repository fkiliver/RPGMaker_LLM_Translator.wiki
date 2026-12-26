## 翻译 RPG Maker 游戏

**[下载 v0.6.1 工作台 · Windows x64](https://github.com/fkiliver/RPGMaker_LLM_Translator/releases/download/v0.6.1/RPGMaker-Workbench-v0.6.1-win-x64.exe)** · [版本说明](https://github.com/fkiliver/RPGMaker_LLM_Translator/releases/tag/v0.6.1) · [校验文件](https://github.com/fkiliver/RPGMaker_LLM_Translator/releases/download/v0.6.1/SHA256SUMS.txt) · [常见问题](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki/常见问题)

**v0.6.1 修复了带日文参数的控制符。** 工作台与 MTool 命令行会自动保护 `\N<駅長>\V[3]` 这类组合。若旧版因控制符不匹配而留下空白译文，可[升级后重试待译项](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki/MTool部署流程#升级后重试待译项)。已有译文会保留。

先确认游戏使用的引擎。DLsite 上的 RPG Maker 游戏可以用 MTool 或 Translator++ 提取日文和加载译文。Unity 游戏可参阅 [SakuraTranslator v0.5.1](https://github.com/fkiliver/SakuraTranslator/releases/tag/v0.5.1) 和 [Unity 部署指南](https://github.com/fkiliver/SakuraTranslator/wiki)。请备份游戏目录和存档，先在副本中试几段对白、选项和技能说明。

**想先看效果？** 双击工作台，点 **打开示例**，改一条译文，再点 **导出 JSON**。这些操作无需 Python 和模型。让模型生成译文时，请另外准备可用的模型服务。

| 手头的任务 | 操作指南 |
| --- | --- |
| 从游戏导出 `ManualTransFile.json`，校对后载回游戏 | [MTool 逐步图解](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki/MTool部署流程) |
| 游戏更新后沿用旧译、固定角色名、挑选上文 | [剧情翻译与校对，含可下载示例](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki/剧情翻译与校对) |
| 一次处理多份 JSON 或 CSV，定期写回 | [命令行批处理](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki/MTool部署流程#命令行批处理) |
| 在 Translator++ 中按路径排除脚本、翻译并回注 | [本地服务与 ChatGPT 插件](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki/Translator--部署流程) |
| macOS、Linux 或需要直接加载 GGUF | [下载源码包](https://github.com/fkiliver/RPGMaker_LLM_Translator/releases/download/v0.6.1/RPGMaker_LLM_Translator-v0.6.1.zip) · [源码启动](https://github.com/fkiliver/RPGMaker_LLM_Translator#手动启动) · [独立运行 Translator++ 后端](https://github.com/fkiliver/RPGMaker_LLM_Translator/blob/v0.6.1/Translator%2B%2B/README.md) |

## 三个地址分别填在哪里

| 位置 | 地址示例 | 用途 |
| --- | --- | --- |
| 浏览器地址栏 | `http://127.0.0.1:1510/` | 打开工作台 |
| Translator++ 插件的 Target URL | `http://127.0.0.1:1500/v1/chat/completions` | 在工作台启动 Translator++ 服务后使用 |
| 工作台的模型设置或命令行的 `endpoint` | `http://127.0.0.1:8080/v1/chat/completions` | 请求模型。端口和路径以实际服务为准 |

只处理 MTool 文件时无需启动 Translator++。工作台会另存 JSON，命令行工具 `main.exe` 会备份后写回任务文件。

## 模型连接与预设

1. 在 **模型设置** 选择上游协议。默认用 **Chat Completions**。服务明确支持 **Responses** 时可选它，核对完整地址，如 `http://127.0.0.1:8080/v1/responses`。两种协议都需要非流式文本输出。切换上游协议后，Translator++ 插件的 Target URL 保持不变。
2. 点 **读取模型列表** 或手填服务提供的模型 ID。再按模型选择 GalTransl 或 Sakura [提示词模板](https://github.com/fkiliver/RPGMaker_LLM_Translator#地址模型和词典)，点 **应用设置**。模板决定如何组织词表和上文，切换模板不会切换服务端已加载的模型。
3. 需要和 Unity 助手共用连接时，展开 **与 SakuraTranslator 共用模型预设**，导出或导入 `model-profile.json`。预设保存标准路径、协议、模型 ID 和模板。自定义路径或带查询参数的地址需手填。导入时先核对地址，导入后重新填写所需密钥并应用。词表请在 **术语表** 中单独导入。

读取模型列表会向所填服务发送查询和已填的密钥。翻译时，正文、相关术语和启用的上文也会发往该服务。使用远程模型前请确认服务地址和数据处理方式。
