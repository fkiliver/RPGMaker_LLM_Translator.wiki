用 [MTool](https://afdian.com/a/AdventCirno) 导出日文原文，在翻译工作台里校对，再把译文载回 MTool。已拿到 `ManualTransFile.json` 可从第 2 步开始。要定期保存或处理多份文件，可跳到[命令行批处理](#命令行批处理)。

## 1. 从 MTool 导出原文

1. 备份游戏和存档，打开 MTool，拖入游戏主程序（通常为 `Game.exe`），等待游戏加载。
2. 切换到 **翻译** 页，点 **导出待翻译的原文**，在游戏目录查找 `ManualTransFile.json`。保留一份原始文件，后面用副本操作。

![MTool 翻译页，左上角是加载翻译文件和导出待翻译的原文](https://github.com/fkiliver/RPGMaker_LLM_Translator/assets/48873439/1c4205e7-03b3-47bf-91dd-640044d081ea)

图中是旧版 MTool。这里仅用到导出和加载两个按钮，翻译引擎在工作台里选。

## 2. 打开工作台并试译

Windows 64 位用户下载 [RPGMaker-Workbench-v0.6.1-win-x64.exe](https://github.com/fkiliver/RPGMaker_LLM_Translator/releases/download/v0.6.1/RPGMaker-Workbench-v0.6.1-win-x64.exe)，双击即可启动，无需安装 Python。保留启动窗口，浏览器没有自动打开时访问 `http://127.0.0.1:1510/`。其他系统可按 [README](https://github.com/fkiliver/RPGMaker_LLM_Translator#手动启动) 从源码运行。

![翻译工作台的 MTool 翻译页](https://raw.githubusercontent.com/fkiliver/RPGMaker_LLM_Translator/v0.6.1/docs/workbench.png)

还没准备好模型时，可以点 **打开示例**，试用搜索、编辑和导出。实际翻译需要另行启动兼容 Chat Completions 或 Responses 的[模型服务](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki#模型连接与预设)。

1. 点 **模型设置**，填写上游服务地址、模型 ID 和提示词模板。以本机 GalTransl v4 为例，假设服务监听 `8080`，别名为 `galtransl`，这三项依次填 `http://127.0.0.1:8080/v1/chat/completions`、`galtransl`，并选择 **GalTransl v4**。模型 ID 使用服务实际提供的值。点 **应用设置**。
2. 可选打开 **术语表**，粘贴 `{"魔法使い":"魔法师","綾乃":["绫乃","人名"]}`，选择 **按原文匹配** 并应用。要固定人名，可用[锁定译名](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki/剧情翻译与校对#锁定译名与选择上文)。需要下次复用时点 **导出词表**。
3. 点 **试译**，输入 `「綾乃は魔法使いです。」`，点 **开始试译**。确认返回中文并检查人名。使用远程服务时，原文、所选术语和启用的上文都会发往该服务。

## 3. 翻译、校对和加载

1. 在 **MTool 翻译** 页点 **选择文件** 或 **换文件**，导入 UTF-8 编码的 `ManualTransFile.json`。文件应以原文为键，如 `{"こんにちは":"","ありがとう":"谢谢"}`。已有非空且与原文不同的译文会保留。
2. 若游戏刚更新，先用 **复用旧译** 打开上一版译文，逐条确认候选。若需要模型联系前后对白，先在 **模型设置** 把历史条数调到 3，选择 **智能剧情**。具体示例见[剧情翻译与校对](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki/剧情翻译与校对)。
3. 点 **开始翻译**。结束后在 **文本预览** 查看 **待译** 和 **需复核**，核对人名、换行和 `\C[1]` 等控制符。可直接修改右栏，或点 **重译** 对比候选译文。常见资源路径应保留原文。

### 保存进度与回注

| 操作 | 文件 | 用途 |
| --- | --- | --- |
| 保存进度 | `*.progress.json` | 翻译中或手工校对时均可保存。下次用工作台打开，保留未译行和已确认的同文标记 |
| 校对报告 | `*.review.json` | 记录需复核的行及原因，供人工核对 |
| 导出 JSON | `*.translated.json` | 生成 MTool 可加载的原译文映射，保留导入文件 |

**暂停与续译。** 点 **停止翻译**，等已发出的请求完成，再点 **保存进度**。换文件、刷新或退出前也请保存。服务只在内存中保留最近的批量任务，手工修改不一定能恢复。进度文件不保存连接设置和词表，请分别备份。若只看到部分译文，请先导出副本，与完整原文核对。

**回到游戏。** 核对完待译项和警告后点 **导出 JSON**，回到 MTool 的 **翻译** 页，点 **加载翻译文件**，选择 `ManualTransFile.translated.json`。进游戏检查一段对白、菜单和技能说明。进度文件和校对报告不能直接加载到 MTool。

## 升级后重试待译项

从 v0.6.0 升级时，先备份进度、词表和任务文件，停止旧程序，再启动 v0.6.1。无需重新提取游戏文本。

1. 若旧词表里专门写了 `\N<駅長>`、`\V[3]` 等原样保留规则，可在词表副本里移除这些临时条目，保留正常的人名、地名和术语。**完整词表** 模式会随请求发送全部普通词条。一般建议使用 **按原文匹配**。
2. **工作台**　导入上次的 `*.progress.json` 或未完成的 MTool JSON，重新应用模型设置和词表。筛选 **待译**，先对一条译文为空的记录点 **重译 → 请求重译**，按[示例](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki/剧情翻译与校对#保护姓名框和变量)核对后点 **采用译文**。再点 **开始翻译** 处理其余待译项。
3. **命令行**　用新版 `main.exe` 在原工作目录重新运行任务。保留 `config.json` 和进度文件。若旧配置用了完整词表发送临时规则，可改用 `"dict_mode": "Partial"`。
4. 若旧译文已将姓名框内的日文改掉，批量续译会保留该条非空译文。请在 **需复核** 中手动校对或单句重译，再导出。

## 命令行批处理

命令行适合多份 JSON、CSV 或长时间任务。**它会写回任务文件。** 为每个游戏新建工作目录，放入 [main.exe](https://github.com/fkiliver/RPGMaker_LLM_Translator/releases/download/v0.6.1/main.exe)、`ManualTransFile.json` 的副本，并把以下内容另存为 UTF-8 的 `config.json`。两个 Windows EXE 均未签名，校验文件见 [v0.6.1 发布页](https://github.com/fkiliver/RPGMaker_LLM_Translator/releases/tag/v0.6.1)。

```json
{
  "task_list": ["ManualTransFile.json"],
  "endpoint": ["http://127.0.0.1:8080/v1/chat/completions"],
  "api_protocol": "chat_completions",
  "model": "galtransl",
  "model_type": "galtransl",
  "model_version": "4",
  "max_workers": 1,
  "batch_size": 1,
  "context_size": 3,
  "context_mode": "smart",
  "context_chars": 1024,
  "save_frequency": 100
}
```

在该目录打开 PowerShell，确认模型已启动、`endpoint` 和 `model` 与实际服务一致，再运行

```powershell
.\main.exe
```

- 程序从**当前工作目录**读取 `config.json`。多个文件可写进 `task_list`，路径相对该目录。命令行不会读取工作台的页面设置。
- 示例启用智能剧情，最多带入 3 句、原译合计 1024 字符。要关闭历史，把 `context_size` 改为 0。若上游使用 Responses，请把 `api_protocol` 改为 `responses` 并一起更换 `endpoint`。
- 示例每更新 100 条保存一次，收尾时也会保存。首次写回前生成 `ManualTransFile.json.mtool.bak`，已有备份不会覆盖。翻译期间不要用其他程序改写同一文件。
- 结束后把已更新的 `ManualTransFile.json` 载回 MTool。若有未完成项，处理报错后在同一目录重新运行。保留可能生成的 `.mtool-progress.json` 进度文件，它用于识别译文与原文相同的已处理条目。
- 从旧版升级时补填服务实际使用的 `model`，核对模板和地址。旧的 `last_processed` 不再决定从哪里继续。更多设置见 [MTool 命令行说明](https://github.com/fkiliver/RPGMaker_LLM_Translator#mtool-命令行)。

[返回 Wiki 首页](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki) · [Translator++ 部署流程](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki/Translator--部署流程)
