## 翻译 RPG Maker 游戏

**[下载 v0.5.0 工作台 · Windows x64](https://github.com/fkiliver/RPGMaker_LLM_Translator/releases/download/v0.5.0/RPGMaker-Workbench-v0.5.0-win-x64.exe)** · [所有文件与升级说明](https://github.com/fkiliver/RPGMaker_LLM_Translator/releases/tag/v0.5.0) · [常见问题](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki/常见问题)

第一次使用可以双击工作台，点 **打开示例**，选一条对白修改译文，再点 **导出 JSON**。这几步无需安装 Python 或启动模型。要让模型生成译文，请先[启动模型服务](https://github.com/fkiliver/RPGMaker_LLM_Translator#本地工作台)。

| 我想做什么 | 操作指南 |
| --- | --- |
| 从游戏导出日文，校对后载入 MTool | [MTool 导出、翻译与加载](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki/MTool部署流程) |
| 批量处理 JSON 或 CSV，定期写回并恢复进度 | [使用 main.exe 和 config.json](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki/MTool部署流程#命令行批处理) |
| 在 Translator++ 中翻译、排除资源路径并回注 | [启动本地服务和设置 ChatGPT 插件](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki/Translator--部署流程) |
| 从源码启动或使用本地 GGUF 文件 | [工作台源码启动](https://github.com/fkiliver/RPGMaker_LLM_Translator#手动启动) · [独立运行 Translator++ 后端](https://github.com/fkiliver/RPGMaker_LLM_Translator/blob/main/Translator%2B%2B/README.md) |

### 三个地址分别填在哪里

| 位置 | 默认地址 | 何时使用 |
| --- | --- | --- |
| 浏览器地址栏 | `http://127.0.0.1:1510/` | 打开工作台 |
| Translator++ 插件的 Target URL | `http://127.0.0.1:1500/v1/chat/completions` | 在工作台启动 Translator++ 服务后使用 |
| 工作台的模型设置或命令行的 `endpoint` | `http://127.0.0.1:8080/v1/chat/completions` | 按实际模型服务修改，两个工作流都需要 |

只处理 MTool 文件时无需启动 Translator++。工作台会另存 JSON，`main.exe` 会备份后写回任务文件。请先在副本上操作。

### 模型和术语

两个流程均可使用 GalTransl 或 Sakura 模型。先核对[提示模板与服务端模型 ID](https://github.com/fkiliver/RPGMaker_LLM_Translator#地址模型和词典)。工作台的 **术语表** 可与 [Unity 游戏翻译插件](https://github.com/fkiliver/SakuraTranslator/wiki) 共用 `glossary.json`。使用远程服务时，请确认可以将原文、相关术语和启用的上文发送给该服务。
