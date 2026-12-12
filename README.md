# CutFlow AI 智能视频剪辑套件 & Studio (`v0.4.0`)

> 面向创作者与 AI 助手的本地智能视频剪辑套件，用自然语言即可完成自动剪辑、配音字幕、画面包装与成片导出，并内置 CutFlow Studio 可视化时间轴工作台随时精修。

## 核心亮点

- 一句话自动成片：覆盖 Vlog、产品教程、口播解说与图文短视频，自动完成拼接、转场、滤镜与包装
- CutFlow Studio 可视化时间轴工作台：实时预览画面与轨道，支持在画面上直接标记修改意见并精准微调
- 口播整理与声画对齐：自动去除静音停顿与口癖，支持智能配音、字幕同步对齐与人声/配乐响度均衡
- 灵活导出与工程互通：支持一键输出成品视频与字幕，也可无缝衔接主流桌面剪辑工程继续深度精修

## 获取与下载

- **官方下载页 / 详情页**：https://r2-dist.hammersai.com/p/cutflow.html
- **授权购买**：https://hammersai.com/buy/CutFlow
- **使用文档**：https://r2-dist.hammersai.com/p/cutflow.html

### 国内云盘分流

- **baidu**：https://pan.baidu.com/s/1f1vgK7zV97Ec9FkpRi0jDg（提取码：`zyay`）
- **feishu**：https://my.feishu.cn/docx/F71CdtgFaom1FUx40CycVTDYnkg

## 更新日志 (`v0.4.0`)

v0.4.0 架构重磅升级 · 全新「Agent 侧主导接入」与本地固定 MCP 服务中心：1) CutFlow Studio 内置固定本地 Streamable HTTP MCP 服务端点（默认 http://127.0.0.1:17890/mcp，支持界面一键启停、实时调用计数与端口冲突自动分配），全面告别路径失效与版本升级重配烦恼；2) 彻底升级「CutFlow 授权与 AI 助手连接中心」，零改写第三方 AI 客户端私有配置文件，直接提供 Cursor / VS Code 官方一键安装协议、Claude Code / Codex 官方终端命令、通用 HTTP/STDIO 配置及面向小白的「复制给 AI 助手自接入指令」；3) 工具使用规范与场景工作流通过 MCP 协议实时下发（cutflow://guide/workflow），客户端永远同步最新能力，无需再手动拷贝维护 Skill 副本。

---
_Managed automatically by DistCraft Hub._
