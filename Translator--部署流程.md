用 [Translator++](https://dreamsavior.net/) 提取和回注游戏文本，用工作台启动本地服务，处理批量翻译、术语、换行和控制符。若手上已有 `ManualTransFile.json`，可以直接用 [MTool 翻译工作台](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki/MTool部署流程)。

**从旧版升级**　使用 v0.6.0 工作台的用户请先停止服务，关闭旧工作台，在 v0.6.1 重新应用模型设置和词表，再启动服务。插件的地址和模板保持不变。若还在用 `proxy.py`，请停用旧代理，跳过导入 `form.jsv` 的步骤，按下表填写插件地址和消息模板。

## 1. 启动模型和工作台

1. 准备好 Translator++ 工程并备份，另行启动兼容 Chat Completions 或 Responses 的[模型服务](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki#模型连接与预设)。模型、Translator++ 和 ChatGPT 插件需自行准备。
2. Windows 64 位用户双击 [翻译工作台 v0.6.1](https://github.com/fkiliver/RPGMaker_LLM_Translator/releases/download/v0.6.1/RPGMaker-Workbench-v0.6.1-win-x64.exe)，无需安装 Python。保留启动窗口，在浏览器中打开 `http://127.0.0.1:1510/`。
3. 点 **模型设置**，填入上游服务地址和实际模型 ID，选择对应提示词模板。例如本机服务使用 `http://127.0.0.1:8080/v1/chat/completions`，模型别名为 `galtransl`，模板选 **GalTransl v4**。点 **应用设置**。如有术语表，在启动服务前导入。
4. 点 **试译 → 开始试译**，确认模型能返回中文。这一步仅检查上游。再切换到 **Translator++**，点 **启动服务**。等页面显示 **服务运行中**，点 **复制地址**。

| 地址 | 在哪里使用 |
| --- | --- |
| `http://127.0.0.1:1510/` | 浏览器中的工作台 |
| `http://127.0.0.1:1500/v1/chat/completions` | Translator++ 插件的 Target URL |
| `http://127.0.0.1:8080/v1/chat/completions` | 工作台的上游服务地址示例，按实际模型填写 |

若上游使用 Responses，工作台里的上游协议选 **Responses**，服务地址改为对应的 `/v1/responses`。下方插件连接的本地服务仍用 `/v1/chat/completions`。

修改模型设置或术语后，请在工作台点 **停止服务** 再点 **启动服务**。退出工作台进程也会停止它启动的服务。若已单独运行 `api.py`，请勿在同一端口重复启动。

## 2. 配置 ChatGPT 插件

在 Translator++ 的插件管理中安装并启用 **ChatGPT for Translator++**。

![启用 ChatGPT for Translator++ 插件](https://github.com/user-attachments/assets/b77fc7e6-cb04-4efc-8488-203ac74224ac)

在 **Translator & Language → OpenAI ChatGPT** 中核对以下三项。

| 字段 | 填写内容 |
| --- | --- |
| Target URL | `http://127.0.0.1:1500/v1/chat/completions` |
| System Message Template | 清空所有内容 |
| Body Message Template | 只填 `${SOURCE_TEXT}`，不要加引号或提示词 |

![Body Message Template 中只填原文变量](https://raw.githubusercontent.com/fkiliver/RPGMaker_LLM_Translator/v0.6.1/Translator%2B%2B/pic/2.png)

如果游戏使用自定义转义序列，先检查插件的控制符设置。可参考[配置示例](https://github.com/fkiliver/RPGMaker_LLM_Translator/blob/v0.6.1/Translator%2B%2B/README.md)，再针对该游戏调整。

![Translator++ 自定义控制符示例](https://raw.githubusercontent.com/fkiliver/RPGMaker_LLM_Translator/v0.6.1/Translator%2B%2B/pic/1.png)

## 3. 先试一小批

1. 在 Translator++ 选几行普通对白，再选一行带换行或 `\C[1]` 的台词。把 **Max row per concurrent requests** 先设为较小值，执行一次翻译。工作台中的 **每批句数** 只影响 MTool。
2. 对照原文逐行确认译文位置、换行和控制符。确认插件能正常返回结果后，再扩大批量。
3. 若连接失败，在浏览器打开 `http://127.0.0.1:1500/health`。返回 `"status":"ok"` 表示本地服务正在运行。这个检查不会调用模型，还需通过插件完成试译。

| 现象 | 先检查 |
| --- | --- |
| 工作台能试译，插件连不上 | 确认服务已启动，Target URL 使用 1500 端口并包含完整路径 |
| HTTP 422 | 核对两项消息模板，服务要求最后一条 user 消息包含 JSON 编码的字符串数组 |
| HTTP 502 或出现报错行号 | 检查上游模型、超时和输出上限。缩小批次，单独检查报错行的控制符与换行 |

### 检查控制符

Translator++ 后端一直会给识别出的控制符编号，包括只含数字参数的 `\C[2]`。v0.6.1 的[姓名框保护修复](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki/剧情翻译与校对#保护姓名框和变量)主要影响工作台的 MTool 翻译及命令行。Translator++ 无需增加模板指令或临时词条。

先在工程副本里选一条 `\N<駅長>\V[3]番線に電車が来ます。` 这样的对白。核对译文以 `\N<駅長>\V[3]` 开头，标签和变量各保留一次。若结果报错，检查插件是否在发送前拆开了控制符，再单独重试该行。

### 角色名与前后文

- 在 **术语表** 导入[示例词表](https://raw.githubusercontent.com/fkiliver/RPGMaker_LLM_Translator/v0.6.1/docs/examples/story-terms.json)，按游戏改好专名，点 **应用设置**。启用智能剧情并将历史条数设为正数时，同一次插件请求内的字段和对白会按顺序处理。每次请求都有独立历史，跨请求的人名一致性可用[锁定译名](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki/剧情翻译与校对#锁定译名与选择上文)维持。
- `<SG説明:自由行動の説明です>` 只翻译冒号后的内容。反引号模板、插值和函数参数内的 `>` 不会提前结束 SG 字段。若 SG 标签嵌套或未闭合，会拒绝本批并提示出错行号。检查原文是否被插件拆断，再用小批量重试。

## 4. 区分对白和游戏内部路径

同一句文本可能同时用作对白和脚本标识符。右键一行打开 **Row Properties**，查看 **Context**。例如 `CommonEvents/1/name` 是公共事件名称，修改前需要确认用途。

![Row Properties 中查看公共事件名称的上下文路径](https://raw.githubusercontent.com/fkiliver/RPGMaker_LLM_Translator/v0.6.1/Translator%2B%2B/pic/3.png)

若采用项目配套脚本，先在工程副本试跑。脚本会改写黄绿标签和逐路径译文，两个脚本中的正则排除规则需要保持一致。

1. 打开[标记脚本](https://github.com/fkiliver/RPGMaker_LLM_Translator/blob/v0.6.1/Translator%2B%2B/根据路径添加黄绿标签.js)，检查规则是否适合当前游戏。选中文件，右键 **With XX Selected → Run Automation → For Each Row**，运行脚本。
2. 黄色表示所有路径都需保留原文，翻译时排除这些行。绿色表示仅部分路径需保留原文，先核对需要翻译的语境。沿用项目原工作流时，也排除 Translator++ 标记的红色和蓝色行。
3. 完成翻译和校对后，对同一批文件运行[回填脚本](https://github.com/fkiliver/RPGMaker_LLM_Translator/blob/v0.6.1/Translator%2B%2B/绿色标签添加路径翻译.js)。绿色行中命中规则的路径会使用原文，其他路径沿用行译文。
4. 检查同文多处引用的结果，把译文回注到游戏副本。进游戏检查对白、选项、事件触发和技能说明，确认资源加载正常。

[独立运行、GGUF 模式和控制符设置](https://github.com/fkiliver/RPGMaker_LLM_Translator/blob/v0.6.1/Translator%2B%2B/README.md) · [v0.6.1 发布说明](https://github.com/fkiliver/RPGMaker_LLM_Translator/releases/tag/v0.6.1) · [返回 Wiki 首页](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki)
