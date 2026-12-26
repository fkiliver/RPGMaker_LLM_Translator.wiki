用 [MTool](https://afdian.com/a/AdventCirno) 导出日文原文，在翻译工作台里校对，再把译文载回 MTool。已拿到 `ManualTransFile.json` 可从第 2 步开始。要定期保存或处理多份文件，可跳到[命令行批处理](#命令行批处理)。

## 1. 从 MTool 导出原文

1. 备份游戏和存档，打开 MTool，拖入游戏主程序（通常为 `Game.exe`），等待游戏加载。
2. 切换到 **翻译** 页，点 **导出待翻译的原文**，在游戏目录查找 `ManualTransFile.json`。保留一份原始文件，后面用副本操作。

![MTool 翻译页，左上角是加载翻译文件和导出待翻译的原文](https://github.com/fkiliver/RPGMaker_LLM_Translator/assets/48873439/1c4205e7-03b3-47bf-91dd-640044d081ea)

图中是旧版 MTool。这里仅用到导出和加载两个按钮，翻译引擎在工作台里选。

## 2. 打开工作台并试译

Windows 64 位用户下载 [RPGMaker-Workbench-v0.5.0-win-x64.exe](https://github.com/fkiliver/RPGMaker_LLM_Translator/releases/download/v0.5.0/RPGMaker-Workbench-v0.5.0-win-x64.exe)，双击即可启动，无需安装 Python。保留启动窗口，浏览器没有自动打开时访问 `http://127.0.0.1:1510/`。其他系统可按 [README](https://github.com/fkiliver/RPGMaker_LLM_Translator#手动启动) 从源码运行。

![翻译工作台的 MTool 翻译页](https://raw.githubusercontent.com/fkiliver/RPGMaker_LLM_Translator/main/docs/workbench.png)

还没准备好模型时，可以点 **打开示例**，试用搜索、编辑和导出。实际翻译需要另行启动兼容 Chat Completions 的模型服务。

1. 点 **模型设置**，填写上游服务地址、模型 ID 和提示词模板。以本机 GalTransl v4 为例，假设服务监听 `8080`，别名为 `galtransl`，这三项依次填 `http://127.0.0.1:8080/v1/chat/completions`、`galtransl`，并选择 **GalTransl v4**。模型 ID 使用服务实际提供的值。点 **应用设置**。
2. 可选打开 **术语表**，粘贴 `{"魔法使い":"魔法师","綾乃":["绫乃","人名"]}`，选择 **按原文匹配** 并应用。需要下次复用时点 **导出词表**。
3. 点 **试译**，输入 `「綾乃は魔法使いです。」`，点 **开始试译**。确认返回中文并检查人名。使用远程服务时，原文、所选术语和启用的上文都会发往该服务。

## 3. 翻译、校对和加载

1. 在 **MTool 翻译** 页点 **选择文件** 或 **换文件**，导入 UTF-8 编码的 `ManualTransFile.json`。文件应以原文为键，如 `{"こんにちは":"","ありがとう":"谢谢"}`。已有非空且与原文不同的译文会保留。
2. 点 **开始翻译**。结束后查看失败条数，在 **文本预览** 中按 **待译** 筛选，核对人名、换行以及 `\C[1]` 等控制符。常见资源路径会跳过，应保留原样。
3. 在右栏修正译文，点 **导出 JSON**。工作台会下载 `ManualTransFile.translated.json`，原文件保持不变。
4. 回到 MTool 的 **翻译** 页，点 **加载翻译文件**，选择刚下载的 JSON。进游戏检查一段对白、菜单和技能说明。

**中途暂停时先导出。** 点 **停止翻译**，等已发送的请求结束，再点 **导出 JSON**。下次导入这份文件即可继续。工作台只在内存中保留最近一次任务，手工编辑、术语和设置可能随刷新丢失。若页面提示只有部分译文，请与原件核对后再加载。

## 命令行批处理

命令行适合多份 JSON、CSV 或长时间任务。**它会写回任务文件。** 为每个游戏新建工作目录，放入 [main.exe](https://github.com/fkiliver/RPGMaker_LLM_Translator/releases/download/v0.5.0/main.exe)、`ManualTransFile.json` 的副本，并把以下内容另存为 UTF-8 的 `config.json`。两个 Windows EXE 均未签名，校验文件见 [v0.5.0 发布页](https://github.com/fkiliver/RPGMaker_LLM_Translator/releases/tag/v0.5.0)。

```json
{
  "task_list": ["ManualTransFile.json"],
  "endpoint": ["http://127.0.0.1:8080/v1/chat/completions"],
  "model": "galtransl",
  "model_type": "galtransl",
  "model_version": "4",
  "max_workers": 1,
  "batch_size": 1,
  "save_frequency": 100
}
```

在该目录打开 PowerShell，确认模型已启动、`endpoint` 和 `model` 与实际服务一致，再运行

```powershell
.\main.exe
```

- 程序从**当前工作目录**读取 `config.json`。多个文件可写进 `task_list`，路径相对该目录。命令行不会读取工作台的页面设置。
- 示例每更新 100 条保存一次，收尾时也会保存。首次写回前生成 `ManualTransFile.json.mtool.bak`，已有备份不会覆盖。翻译期间不要用其他程序改写同一文件。
- 结束后把已更新的 `ManualTransFile.json` 载回 MTool。若有未完成项，处理报错后在同一目录重新运行。保留可能生成的 `.mtool-progress.json` 进度文件，它用于识别译文与原文相同的已处理条目。
- 从旧版升级时补填服务实际使用的 `model`，核对模板和地址。旧的 `last_processed` 不再决定从哪里继续。更多设置见 [MTool 命令行说明](https://github.com/fkiliver/RPGMaker_LLM_Translator#mtool-命令行)。

[返回 Wiki 首页](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki) · [Translator++ 部署流程](https://github.com/fkiliver/RPGMaker_LLM_Translator/wiki/Translator--部署流程)
