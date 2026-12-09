# SHADOW-H3 Prompt Studio

ComfyUI 左侧栏 MiniMax H3 视频提示词与参考资产编辑插件。

## 功能

- TXT、Markdown、JSON 提示词导入与分段编辑。
- 多剧本管理、硬盘保存及含素材的完整备份。
- 三列图片、视频、音频缩略图与弹窗预览。
- OpenAI 兼容 API 和本地 Ollama 中英文翻译。
- 默认保护所有语言的 `<d>[Language]…</d>` 对话，设置中可开启对话翻译。
- 本地模型推荐、下载进度、续传与选择调用。

## 安装

将本仓库克隆到 `ComfyUI/custom_nodes/SHADOW-ComfyUI-H3-Prompt-Studio`，重启 ComfyUI 并刷新页面，从左侧栏打开 **SHADOW-H3 工作室**。

使用本地模型需先安装 [Ollama](https://ollama.com/download)。插件启动独立本地服务 `127.0.0.1:11439`，模型保存在相对目录 `ComfyUI/models/SHADOW-H3-LLM/`。推荐量化 Qwen3 8B、14B、30B、32B；请为 ComfyUI 运行预留显存。

在 **设置 · LLM / 本地模型** 中配置接口完整地址、模型及 API Key，或下载并选择本地模型。API Key 仅保留在浏览器当前会话，不包含在剧本备份中。API 翻译将当前段文字发送到所配置服务。

点击 **保存到硬盘** 写入插件 `saved_projects/` 目录，包含提示词与素材。该目录、模型、缓存和日志不上传到仓库。卸载或更新插件前请备份剧本。

翻译日志通过 ComfyUI CMD 输出，Ollama 详细日志位于模型目录的 `ollama.log`。服务端功能更新后需要重启 ComfyUI。
