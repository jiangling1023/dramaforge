## DramaForge 智能助手（2026-11-16）
- 工具调用格式：模型输出 `<tool_calls_begin>` / `<tool_calls_end>` 块，非标准 OpenAI tool_calls JSON
- chat.mjs 用正则解析两种格式，执行后把结果作为 system 消息追加
- 最多8轮工具调用循环，防止死循环
- toolCalls 记录存入 chat_messages.meta（JSON 字符串）

## DramaForge 云端部署（2026-11-17）
- 数据库路径通过 DATA_DIR 环境变量控制，默认 server/data/，云端设为 /data
- 配置文件：railway.toml（Railway）、fly.toml（Fly.io）
- 根目录 package.json 为 workspace，支持 concurrently 本地开发
- 部署文档见 dramaforge/DEPLOY.md
- 三种免费方案：Railway（$5/月免费额度）、Cloudflare Pages+Fly.io（全免费）、Oracle Cloud Free Tier（永久免费VPS）

## DramaForge 换机交接包（2026-11-18）
- 路径：`dramaforge-handover/`（或 `dramaforge-handover.tar.gz`）
- 核心文件：PROJECT-README.md（换机手册）、DEPLOY-HANDOVER.md（部署流程）、DramaForge-运维保障方案.md（运维方案）
- 线上 Git 仓库：`git@github.com:jiangling1023/dramaforge.git`（已推送最新代码）
- 关键命令：`node --disable-wasm-trap-handler` 是 Node22 部署必需
- 废弃文件：`deploy_cf_pages.py`（指向 dramaforge 旧项目）、`upload_cf.py`

## DramaForge v2 重构进度（2026-11-20）
- 实际代码仓库：`/home/jiangl1023/WorkBuddy/2026-11-16-07-39-42/dramaforge-web/`（不是 dramaforge/）
- 任务卡 16 张，已完成 15 张（U-016 联调收尾中）
- 交付日志：`.workbuddy/memory/2026-11-20.md`
- 评审报告：`deliverables/DramaForge-v2-代码评审报告-{后端|前端}.md`
- 关键修复（已落地，未 commit）：
  - 后端 bad() 签名对齐 §4.1 统一错误响应体（补 code 字段）
  - 前端 api.chat 加可选 expertId 第 5 参，ChatPanel 透传 activeExpert
  - web/package.json build 脚本追加 `git checkout HEAD -- dist/_redirects` 根治竞态清空
- 生产 Pages 项目：`dramaforge-app`

## DramaForge 部署（2026-11-22）
- 使用 Pages Functions 承载 API（不再依赖独立 Worker）
- _redirects 必须使用 `/api/*  /api/[[path]]  200`，不能转发到 workers.dev
- novel-to-drama 功能已集成：/api/novel/generate（需要 AI API Key）
