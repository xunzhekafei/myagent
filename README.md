# myagent · AI 面试练习室

一个从零构建的 Python Agent 运行时，以及基于它实现的 **AI 技术岗模拟面试应用**。
支持浏览器中的文字面试，也保留终端交互模式。面试围绕候选人背景和项目经历展开，结束后生成四维评分、逐题证据与改进建议。

核心运行时按 [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) s01→s17 逐章实现，包含工具调用、hooks、记忆、上下文压缩、任务系统、团队协作和工作流编排。
模型通过 Anthropic Python SDK 调用，默认连接 DeepSeek 的 Anthropic 兼容端点（`PROVIDER=kimi` 可切到 Kimi）。

## 导航

- [主要功能](#主要功能)
- [快速开始](#快速开始)
- [跑一场模拟面试](#跑一场模拟面试)
- [架构与目录](#架构与目录)
- [完整项目结构](#完整项目结构)
- [核心 Agent 循环](#核心-agent-循环)
- [数据与会话](#数据与会话)
- [开发与测试](#开发与测试)
- [配置与常见问题](#配置与常见问题)
- [语音转文字](#语音转文字可选默认关闭)
- [文档与许可](#文档与许可)

## 主要功能

| 能力 | 当前实现 |
| --- | --- |
| 面试设置 | 姓名、目标岗位、个人背景与练习重点；面试轮数可选 10 / 15 / 20 / 30 / 50 |
| 面试对话 | 流式回复、Markdown 展示、多行回答；通过技能约束一次一题与追问节奏 |
| 跨项目对比 | 每轮维护一份结构化笔记（项目、角色声明、已问维度、待问点），两个项目都深挖过后主动对比候选人的角色差异。可用 `INTERVIEW_MEMORY=off` 关闭 |
| 追问深度阶梯 | 按本轮回答质量决定下一步：深入一层 / 同层换角度 / 换主题。层数上限随压力档位变化（温和 2 / 标准 3 / 压力 4 层） |
| 压力档位 | 创建面试时选 `温和` / `标准` / `压力`（CLI 用 `/pressure`）。差别只在**追问的进攻性和给不给台阶**，规则见技能 |
| 轮数计划 | 20 轮以内按比例分配项目深挖 / 技术基础 / 系统设计 / 行为协作；长轮次同比例放大。系统提示每轮带当前进度和剩余配额，到总数后强制进入反问 |
| 面试评分 | 技术正确性、深度与原理、工程与场景思考、表达与结构；逐题证据与建议。**总分按权重加权**（30% / 30% / 25% / 15%，口径见 `agent_core/interview_spec.py`）。**每条证据必须是候选人逐字原话**——机器校验，改写/概括会触发重试，重试耗尽则标记未通过。报告**逐题流式返回**，不用等两分钟才看到第一题。**误触、重复题目、问候、主动跳过和反问环节不计分**，单独列在报告的「未计分轮次」里 |
| 成长画像 | 跨场次聚合已生成报告的面试：总分趋势、各维度变化、岗位对比、反复出现的短板。纯聚合，不调用模型 |
| 弱点追踪 | 把各场短板聚合成主题（指标口径、架构与故障等），记录首次/最近出现、次数、是否改善；按 1/3/7/14 天给出复习建议 |
| Web 场次管理 | 独立场次、完整问答保存、历史记录、报告 JSON 下载。**立即结束**：保留记录直接出报告，或删除这一场（无需先答完） |
| 运行恢复 | 取消、重试、提交去重、断线后恢复快照、服务重启后保留未完成记录 |
| 题库检索 | 内置 11073 道 AI、前端、后端、Android、iOS、DevOps、数据工程、PHP、Node、算法与产品岗位题，支持中英文关键词、类别、岗位和阶段筛选 |
| CLI 运行时 | 32 个主工具、hooks、任务图、记忆、上下文压缩、cron、子代理、团队、MCP 与 workflow |
| 语音转文字 | **可选、默认关闭**（要另装依赖，占 4 GB 左右磁盘）。本地 faster-whisper，录音 → 转写 → 确认后按文字提交。纯语音会话用浏览器 TTS 朗读回复；后端 TTS 与实时转写尚未接入 |
| 纯语音会话 | 创建时选「纯语音」：不显示文字输入框，说话后自动转写提交；面试官回复用浏览器 TTS 朗读，读完自动开始下一轮，点麦克风可打断。ASR 沿用本地 faster-whisper，没有新增模型 |

Web 版面向**本地单用户**，使用单后端进程与单工作线程队列；评分 workflow 内部仍可并行处理子任务。
Web 对话仅开放 `search_questions` 和 `load_skill`，评分与存档由后端管理。CLI 保留完整运行时能力。

## 快速开始

以下命令以 Windows PowerShell 为例，在项目根目录执行。使用虚拟环境中的 Python，无需手动激活环境。

### 1. 环境准备

- Python 3.10+。
- Web 前端构建使用 Node.js，建议使用 22.12+ 的 22.x 或 24.x；仅运行 CLI 不需要 Node.js。
- 开始模型对话需要有效的 DeepSeek API Key（或设 `PROVIDER=kimi` 后使用 Kimi Key）。

```powershell
python -m venv .venv
```

已有 `.venv` 时可跳过创建。

### 2. 安装并启动 Web 版

安装后端依赖：

```powershell
# 评审/生产环境用锁文件；想要最新版时再换 requirements-web.txt
.\.venv\Scripts\python.exe -m pip install -r requirements-lock.txt
# 只装 Web 运行依赖（不含 pytest 等开发工具）时用：
# .\.venv\Scripts\python.exe -m pip install -r requirements-web-lock.txt
```

安装前端依赖并构建页面：

```powershell
cd frontend
npm ci
npm run build
cd ..
```

在同一终端启动（推荐）：

```powershell
.\start.ps1 -ApiKey "你的 DeepSeek 密钥"
```

`start.ps1` 会自动选择 Python（优先 `.venv`，否则系统 Python）、检查运行依赖、
检查前端产物是否过期（过期会自动 build）、设置密钥，然后启动并打开浏览器。

也可以先设环境变量再启动：

```powershell
$env:ANTHROPIC_API_KEY = "你的 DeepSeek 密钥"
.\start.ps1
```

常用参数：`-Port 8001`、`-Reload`（开发热重载）、`-NoBrowser`、`-CheckOnly`（只检查不启动）。

打开 [面试练习室](http://127.0.0.1:8000)。停止服务使用 Ctrl+C。

后续启动只需 `.\start.ps1 -ApiKey ...`。前端源代码修改后脚本会自动重新 build。
如果 PowerShell 阻止执行启动脚本，可直接运行等效命令（有 `.venv` 时用 `.venv\Scripts\python.exe`）：

```powershell
python -m uvicorn backend.app:app --host 127.0.0.1 --port 8000
```

没有密钥也能启动 Web 服务并查看已有记录，但不能开始模型对话。修改密钥后需重启后端。

### Docker（可选）

```bash
cp .env.example .env
# 编辑 .env，至少填入 ANTHROPIC_API_KEY；公网部署还要改 WEB_ALLOWED_HOSTS
docker compose up --build
```

打开 `http://127.0.0.1:8000`。`.env.example` 默认 `APP_ENV=prod`，会关闭
`/docs`、`/redoc` 和 `/openapi.json`；本地想调试 Swagger 时设 `APP_ENV=dev`。
数据保存在宿主机的 `./.web-data/`，删除容器不会丢。

### 3. 终端模式

仅使用 CLI 时安装基础依赖即可；已安装 Web 依赖则无需重复安装：

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:ANTHROPIC_API_KEY = "你的 DeepSeek 密钥"
.\.venv\Scripts\python.exe agent.py
```

也支持单次提问：

```powershell
.\.venv\Scripts\python.exe agent.py "请用工具计算 123 + 456"
```

| CLI 命令 | 用途 |
| --- | --- |
| `/user 名字` | 设置候选人 |
| `/clear` 或 `/new` | 清空当前对话，保留长期记忆 |
| `/goal 完成条件` | 设置目标并自动推进 |
| `/goal` / `/goal clear` | 查看 / 清除目标 |
| `/pressure 档位` | 设置面试压力档位（`温和` / `标准` / `压力`，不带参数则查看当前） |
| `exit` / `quit` | 退出并保存会话 |

> 想要**说话代替打字**？那是一个默认关闭的可选功能，要额外占 4 GB 左右磁盘、并且转写需要人工过一遍。
> 装不装、怎么关，见 [语音转文字](#语音转文字可选默认关闭)。

## 跑一场模拟面试

### Web 流程

1. 填写姓名、目标岗位、**面试压力档位**及背景，进入面试室，点击「开始面试」。
2. 按问题提交回答。Enter 换行，Ctrl / Command + Enter 发送。
3. 需要中断时点击「停止本轮」；失败或取消后可以重试，已提交的回答不会重复插入。
4. 点击「结束并生成报告」，或提交精确文本「结束面试」「不面了」。至少回答一次才能评分。
5. 查看综合评分、四维得分和逐题复盘；在侧栏恢复历史场次，也可以下载报告 JSON。

评分使用**当前场次已经形成的问答**。结束时尚未回答的最后一个问题不送去评分；明确回答「不会 / 跳过」仍属于问答记录。
中断的面试官回复保留供查看，不进入后续上下文与评分。评分结果由模型生成。

长面试（30/50 轮）的报告默认解析**全部**问答：CLI 从存档重建时不再只取最后 80 条消息，
文本记录按「面试官/候选人」边界切分，不会再只解析最后 8 段，也不会把一个回答拆到两段。

### CLI 流程

```text
你 > /clear
你 > /user 你的名字
你 > /pressure 压力        ← 可选：温和 / 标准（默认）/ 压力
你 > 开始面试
（回答面试官的问题）
你 > 结束面试
（生成评分报告并存档）
```

CLI 启动会恢复最近一次对话，开始新场面试前建议先 `/clear`。
面试规则见 [mock-interviewer 技能](skills/mock-interviewer/SKILL.md)，评分由 `interview-report` workflow 完成。

### 压力档位

一场面试的压力强度，创建时选。**差别只在追问的进攻性和给不给台阶，不在礼貌**——
全程保持专业。完整规则见 [mock-interviewer 技能](skills/mock-interviewer/SKILL.md)。

| 档位 | 行为 |
| --- | --- |
| 温和 | 不主动加压。答得含糊就换个问法再问一次；卡住时给方向性提示（不给答案）；追问最多 1 轮 |
| **标准**（默认） | 对数字、结论、模糊词当场质疑（「这个 95% 是在什么数据上测的？」）；不主动给台阶；追问最多 2 轮 |
| 压力 | 连珠追问不给喘息、直接点破空话、质疑方案前提、用短暂沉默施压；追问最多 3 轮 |

> **压力加在问题上，不加在人身上。** 不评价人格、不贬低、不涉及与岗位无关的个人特征。
> 压力面测的是临场反应，不是羞辱；候选人不适时立刻降回「标准」。

不管哪一档，**面试中始终不给正面反馈**——表扬在压力面里反而最伤人。

### 题库

题库共 **11073 道题**，十八个来源（20 个仓库/数据集；都只导入题目、不含答案——对模拟面试反而好，不泄题）：

| 来源 | 文件 | 题数 | 方向 | 许可 |
| ---- | ---- | ---- | ---- | ---- |
| [haizlin/fe-interview](https://github.com/haizlin/fe-interview) | `fe_questions.json` | 5469 | 前端（按日期归档，带分类标签） | MIT |
| [InterviewForge_GenDS](https://huggingface.co/datasets/Davichick/InterviewForge_GenDS) | `ai_questions.json` | 1647 | AI（英文，带难度/阶段标注） | MIT |
| [guocong-bincai/ai-interview-guide](https://github.com/guocong-bincai/ai-interview-guide) | `zh_questions.json` | 640 | AI（26 个细分考点） | MIT |
| [lf2021/Front-End-Interview](https://github.com/lf2021/Front-End-Interview) | `fe_questions.json` | 374 | 前端（含手撕代码题） | MIT |
| [lengyue1024/BAT_interviews](https://github.com/lengyue1024/BAT_interviews) | `zh_questions.json` `fe_questions.json` | 280 | 机器学习 / Python / 前端 | MIT |
| [FEGuideTeam/FEGuide](https://github.com/FEGuideTeam/FEGuide) | `fe_questions.json` | 245 | 前端 | MIT |
| [bcefghj/ai-agent-interview-guide](https://github.com/bcefghj/ai-agent-interview-guide) | `zh_questions.json` | 181 | AI Agent 开发 | MIT |
| [bcefghj/learn-nanobot](https://github.com/bcefghj/learn-nanobot) | `zh_questions.json` | 134 | AI Agent（10 个板块） | MIT |
| [aceliuchanghong/FAQ_Of_LLM_Interview](https://github.com/aceliuchanghong/FAQ_Of_LLM_Interview) | `zh_questions.json` | 20 | 大模型算法 | MIT |
| [yongxinz/backend-interview](https://github.com/yongxinz/backend-interview) | `backend_questions.json` | 492 | 后端（Go / MySQL / Redis / 网络 / 系统编程等） | MIT |
| [JsonChao/Awesome-Android-Interview](https://github.com/JsonChao/Awesome-Android-Interview) · [stormzhang/android-interview-questions-cn](https://github.com/stormzhang/android-interview-questions-cn) · [amitshekhariitbhu/android-interview-questions](https://github.com/amitshekhariitbhu/android-interview-questions) | `android_questions.json` | 812 | Android（含 Java 基础） | Apache-2.0 |
| [dashvlas/awesome-ios-interview](https://github.com/dashvlas/awesome-ios-interview) | `ios_questions.json` | 100 | iOS | MIT |
| [chassing/linux-sysadmin-interview-questions](https://github.com/chassing/linux-sysadmin-interview-questions) | `devops_questions.json` | 159 | DevOps / SRE | Unlicense |
| [landedjobs/ai-pm-interview-prep](https://github.com/landedjobs/ai-pm-interview-prep) | `product_questions.json` | 87 | 产品经理（AI 产品） | MIT |
| [SepidehHosseinian/MLOPs-Interview-Questions](https://github.com/SepidehHosseinian/MLOPs-Interview-Questions) | `data_engineering_questions.json` | 36 | 数据工程 / MLOps | CC0-1.0 |
| [colinlet/PHP-Interview-QA](https://github.com/colinlet/PHP-Interview-QA) | `php_questions.json` | 145 | PHP 后端 | Apache-2.0 |
| [Gauthamjm007/Backend-NodeJS-Golang-Interview_QA](https://github.com/Gauthamjm007/Backend-NodeJS-Golang-Interview_QA) | `node_questions.json` | 119 | Node / Go 后端 | MIT |
| [YaxeZhang/Just-Code](https://github.com/YaxeZhang/Just-Code) | `algorithm_questions.json` | 133 | 字节跳动（后端 / 客户端 / 前端 / 算法 / 测试） | MIT |

```bash
# 导入英文题库（huggingface.co 直连不通时用 hf-mirror 镜像）
curl -L -o /tmp/interview_forge.csv \
  https://hf-mirror.com/datasets/Davichick/InterviewForge_GenDS/resolve/main/interview_forge_v3_complete.csv
python interview/import_dataset.py /tmp/interview_forge.csv

# 导入中文与前端题库（浅克隆八个 MIT 仓库并抽取；简历/招聘/个人面经等求职向目录已排除）
python interview/import_github_bank.py
```

`search_questions(query, category, level, role, stage, limit)`：支持中英文关键词、
类别/岗位/阶段过滤。**面试时务必带 `role`**——前端题库有 6000 多道，不传岗位过滤会把 AI 题淹没。

三处容易踩的坑（工具在检索落空时会把该字段的**实际取值**回给模型，便于自纠）：

- `level` **只有英文题库有**（`Level 1/2/3`），中文题库全是空的，传了就一道都搜不到
- 关键词要跟题库语言一致：中文词匹配不到英文题，反之亦然
- **`category` 和 `role` 是绑定的**：`Python` 只挂在 `AI 应用开发` 下、`机器学习` 只挂在
  `大模型算法工程师` 下，跨岗位取会落空

`role` 取值：`AI 应用开发`（AI 岗主力）、`AI/ML Engineer`、`Data Scientist`、`Data Analyst`、
`AI Agent 开发`、`大模型算法工程师`、`前端工程师`、`后端开发工程师`、`Android 工程师`、
`iOS 工程师`、`DevOps 工程师`、`数据工程师`、`PHP 工程师`、`Node.js 工程师`、`算法工程师`、`产品经理`。
`stage="Stage 3"` 可筛出行为面/团队协作类
题目（导入时按信号词标注）。英文题检索到后由面试官翻译/改写成中文提问。

> 注：`role`、`category`、`stage` 只作为**过滤器**，不参与相关性打分——否则 query 里
> 出现「前端」二字会让该岗位下每一道题都命中（实测 5380 条全中，修掉后 280 条）。

## 架构与目录

```text
React + TypeScript 页面
    │ HTTP：创建场次、读取历史、获取报告
    │ WebSocket：提交回答、接收回复与进度、取消与重试
    ▼
FastAPI 接口（backend/app.py）
    ▼
面试服务（backend/service.py）── SQLite 场次快照与事件日志
    ▼
Agent 适配层（backend/agent_adapter.py）
    ├── agent_loop：流式对话 + 面试工具白名单
    └── interview-report：解析问答 → 逐题评分 → 汇总报告

CLI：agent.py → chat_loop → ask → agent_loop
语音转文字：录音 → 本地 faster-whisper → 文字填入输入框 → 确认后走 answer（不经 WebSocket）；
纯语音会话：录音 → 转写 → 自动提交，面试官回复用浏览器 TTS 朗读（后端 TTS 未做）
```

`agent.py` 的主循环手动处理模型请求、工具调用和结果回传，使用 SDK 的 `messages.stream()` 接收增量文本。
Web 通过事件回调接收输出；CLI 继续打印到终端。Web 隔离模式不接入 CLI 的全局 hooks、记忆、cron、团队和会话状态。

### 完整项目结构

```text
myagent/
├─ agent.py                     # 兼容入口：主循环、hooks、Goal、CLI 启动
├─ agent_core/                  # 共享配置（根目录保留同名兼容入口）
│  ├─ settings.py               # 环境变量解析
│  ├─ providers.py              # DeepSeek / Kimi 提供商配置
│  ├─ logging_setup.py          # JSON 日志与 request_id
│  ├─ cron_utils.py             # cron 表达式匹配
│  └─ interview_spec.py         # 评分维度、权重、版本
├─ runtime/                     # Agent 运行时能力
│  ├─ workflow.py               # Workflow journal、并发、注册表
│  ├─ mcp.py                    # MCP server 与工具接入
│  ├─ skills.py                 # 技能加载与 system prompt
│  ├─ compaction.py             # 上下文压缩管线
│  ├─ tasks.py                  # 持久化任务图
│  ├─ cron.py                   # 定时任务模型与队列
│  ├─ memory.py                 # 跨会话记忆
│  ├─ session.py                # 会话存档
│  ├─ team.py                   # MessageBus 与团队协议
│  ├─ teammate.py               # 队友 WORK/IDLE 运行时
│  ├─ workspace.py              # 文件、bash、后台任务、todo、技能工具
│  ├─ commands.py               # CLI 命令注册表与会话命令
│  ├─ tools.py                  # 各模块工具的统一注册表
│  └─ errors.py                 # 通用错误类型
├─ interview/                   # 面试领域
│  ├─ bank.py                   # 题库加载与检索
│  ├─ scoring.py                # 证据校验、逐题评分、报告 workflow
│  ├─ records.py                # 面试报告存档
│  ├─ data/                     # 11073 道题（JSON）+ 来源说明
│  └─ import_*.py               # 题库导入脚本
├─ backend/                     # FastAPI 服务
│  ├─ app.py                    # 路由、鉴权、静态页面
│  ├─ service.py                # 场次执行队列与回合状态
│  ├─ sessions.py               # SQLite 快照与事件日志
│  ├─ agent_adapter.py          # Web 会话与 Agent 运行时的适配层
│  ├─ interview_memory.py       # 结构化面试笔记
│  ├─ profile.py                # 跨场次成长画像
│  ├─ report_export.py          # Markdown / PDF 报告导出
│  ├─ auth.py                   # 评审登录与签名 cookie
│  ├─ ratelimit.py              # 限流
│  ├─ metrics.py                # Prometheus 指标
│  ├─ speech.py                 # ASR / TTS 协议
│  └─ whisper_asr.py            # 本地 faster-whisper
├─ frontend/                    # React + TypeScript + Vite
│  ├─ src/App.tsx               # 面试设置、历史场次、对话与恢复
│  ├─ src/components/           # 报告、对话等页面组件
│  ├─ src/api.ts / types.ts     # HTTP / WebSocket 入口与类型
│  ├─ src/style.css             # 响应式样式
│  └─ package.json              # 前端构建配置
├─ evals/                       # 面试官评测集与校准脚本
├─ skills/                      # 面试官、代码审查、API 使用技能
├─ tests/                       # 离线测试、Web 测试、E2E
├─ tools/                       # 备份、压测、依赖锁等维护脚本
├─ deploy/                      # systemd 备份 timer
├─ documents/                   # 运行时、Web 协议、部署与进度文档
├─ .github/workflows/           # CI（Linux / Windows）
├─ requirements*.txt            # 基础 / Web / 语音 / 开发依赖
├─ Dockerfile
├─ docker-compose.yml
├─ start-web.ps1 / start.ps1    # 本地启动脚本
└─ .env.example
```

运行产物（已 gitignore）：`.memory/`、`.sessions/`、`.tasks/`、`.interviews/`、`.runtime/`、`.transcripts/`。

### 核心 Agent 循环

```mermaid
flowchart TB
    subgraph INPUT["面试数据输入"]
        MSG["session.messages<br/>历史问答（Web: SQLite / CLI: .sessions）"]
        CONTEXT["候选人资料 + 轮数计划 + 面试技能"]
        NOTES["结构化面试笔记<br/>项目 / 角色声明 / 待问点<br/>（每轮后台更新）"]
        BANK["题库<br/>interview/data/*.json"]
        ANSWER["候选人回答<br/>WebSocket answer / CLI 输入"]
    end

    subgraph LOOP["Agent Loop"]
        ASSEMBLE["select_history + 组装 system prompt<br/>技能 / 笔记 / 档案 / 配额"]
        PREP["ContextCompactor.prepare<br/>超限时裁剪 / 摘要"]
        MODEL["模型流式推理<br/>messages.stream()"]
        DECIDE{"有 tool_use？"}
        TOOL["工具调用<br/>search_questions / load_skill"]
        RESULT["tool_result 回填"]
        FINAL["生成本轮问题<br/>一次只问一个问句"]
    end

    subgraph OUTPUT["输出与回写"]
        STREAM["流式事件 reply.delta<br/>前端展示"]
        STORE["写回 session.messages<br/>SQLite 快照 / 事件"]
    end

    subgraph REPORT["结束面试"]
        REPORT_MODULE["报告生成模块<br/>逐题评分 + 证据校验 + 汇总<br/>JSON / SQLite / Markdown / PDF"]
    end

    ANSWER --> MSG
    MSG --> ASSEMBLE
    CONTEXT --> ASSEMBLE
    NOTES --> ASSEMBLE
    ASSEMBLE --> PREP

    PREP --> MODEL
    MODEL --> DECIDE
    DECIDE -- 是 --> TOOL
    BANK --> TOOL
    TOOL --> RESULT
    RESULT --> PREP
    DECIDE -- 否 --> FINAL

    FINAL --> STREAM
    FINAL --> STORE
    STORE -.-> NOTES
    STORE -->|未结束，等待下一轮| ANSWER
    STORE -->|点击结束面试| REPORT_MODULE
```

实线是 Web 面试主链路，虚线是面试笔记的后台回写。报告模块内部仍然包含「逐题评分 → evidence 校验 → 代码聚合 → 导出」，这里合并成一个节点，避免主图过大。

| 数据 | 读入 / 产生 | 写出 / 去向 |
| --- | --- | --- |
| `session.messages` | 每轮回答后进入 `select_history` | 问题与回答写回 SQLite 快照和事件日志 |
| 候选人资料、轮数计划 | 每轮组装 system prompt | 只影响本轮提示，不单独落盘 |
| 结构化面试笔记 | 组装前注入「项目 / 角色 / 待问点」 | 回答后后台更新，下一轮再读入 |
| 技能与题库 | 技能进 system prompt，题库由 `search_questions` 检索 | 题库不写回，只作为工具结果 |
| `.transcripts/` | CLI 报告缺少显式记录时用于重建问答 | 上下文压缩/裁剪时归档 |
| 报告生成模块 | 结束面试后读取 `session.messages`，逐题评分并汇总 | Web 存 SQLite，并导出 Markdown/PDF；CLI 存 `.interviews/` |

| 路径 | 职责 |
| --- | --- |
| `agent.py` | Agent 核心、工具、hooks、CLI 与运行时入口；面试领域通过 `interview/` 复用 |
| `agent_core/` | 共享配置：`settings.py`、`providers.py`、`logging_setup.py`、`cron_utils.py`、`interview_spec.py`；根目录保留同名兼容入口 |
| `runtime/workflow.py` | Workflow journal、并发原语、注册表与 JSON Schema 校验 |
| `runtime/mcp.py` | MCP 模拟 server、工具注册、权限策略与工具池组装 |
| `runtime/skills.py` | 技能扫描、按需加载与 system prompt 组装 |
| `runtime/compaction.py` | 工具结果预算、归档裁剪、micro compact 与摘要压缩 |
| `runtime/tasks.py` | 持久化任务图、依赖校验与 task 工具 |
| `runtime/cron.py` | Cron 任务模型、持久化、队列与工具 |
| `runtime/memory.py` | 跨会话记忆：索引、召回、提取与整理 |
| `runtime/session.py` | 会话存档的序列化保存、恢复与清理 |
| `runtime/team.py` | 团队文件收件箱、MessageBus 与关机/审批协议 |
| `runtime/teammate.py` | 持久队友运行时：WORK/IDLE 循环与任务认领 |
| `runtime/workspace.py` | 文件、bash、后台任务、todo 与技能工具 |
| `runtime/commands.py` | CLI 命令注册表与会话命令 |
| `runtime/tools.py` | 工具注册表：聚合各模块工具 |
| `runtime/errors.py` | 运行时通用错误类型 |
| `interview/bank.py` | 题库加载与检索 |
| `interview/scoring.py` | 证据校验、问答切分、评分报告 workflow |
| `interview/records.py` | 面试记录存档与历史列表 |
| `interview/errors.py` | 兼容入口：转出 `runtime.errors.WorkflowInputError` |
| `frontend/src/App.tsx` | 面试设置、历史场次、对话与连接恢复 |
| `frontend/src/components/ReportView.tsx` | 评分报告展示与下载 |
| `frontend/src/api.ts` / `types.ts` | HTTP / WebSocket 入口与数据类型 |
| `frontend/src/style.css` | 响应式页面样式 |
| `backend/app.py` | FastAPI 路由、校验和静态页面托管 |
| `backend/service.py` | 执行队列、轮次状态、取消、重试和去重 |
| `backend/sessions.py` | SQLite 存储与递增事件日志 |
| `backend/agent_adapter.py` | 连接现有 Agent，整理当前场次的上下文和评分记录 |
| `backend/speech.py` | ASR / TTS 协议与转写结果类型（零依赖） |
| `backend/whisper_asr.py` | 本地 faster-whisper 实现（依赖可选，懒加载） |
| `requirements-speech.txt` | 语音依赖（可选，不装不影响 Web 面试） |
| `skills/` | 面试官、代码审查与接口使用技能 |
| `interview/` | 题库、导入脚本、评分与存档模块 |
| `runtime/` | Workflow、MCP、技能、压缩、Task/Cron、记忆、会话、团队、工作区工具、CLI 命令与工具注册表 |
| `tests/` | 离线测试与真实 API 冒烟测试 |
| `requirements*.txt` | 基础、Web、开发测试依赖 |
| `start-web.ps1` | 本地 Web 启动脚本 |
| `documents/` | 运行时详解、Web 协议、进度与实现记录 |

完整的 hooks、权限三道闸门、压缩管线、任务系统和工作流说明见 [Agent 运行时详解](documents/AGENT_RUNTIME.md)。
HTTP 路由、WebSocket 事件、提交格式与取消机制见 [Web 前端说明](documents/WEB_FRONTEND.md)。

## 数据与会话

| 数据 | Web | CLI |
| --- | --- | --- |
| 对话与候选人 | `.web-data/interviews.sqlite3` 中的独立场次 | `.sessions/latest.json` 保存最近对话；`/user` 设置候选人 |
| 面试报告 | 存入当前 SQLite 场次 | `.interviews/<候选人>/` |
| 评分中间结果 | `.web-data/<session_id>/report.journal.jsonl` | `.runtime/` |
| 模型上下文 | 最近约 60000 字符的已完成消息，完整问答另行保存 | 四步上下文压缩，阈值由 `CONTEXT_CHAR_LIMIT` 控制 |
| 长期记忆 | 当前不启用 CLI 记忆 | `.memory/` |

两种模式的数据独立，目前不自动迁移或合并历史。
Web 评分会分批解析全部已形成的问答，不读取 CLI 的公共压缩存档。

WebSocket 连接时发送最新场次快照，包括部分生成文本；刷新或重连不会重复拼接旧回复。
断线不会取消后台工作，服务重启会将未完成轮次标记为中断并允许重试。

取消为协作式：页面立即停止接收旧轮次结果，后端在流式增量、工具和评分调用边界检查信号。
正在等待的网络调用可能仍需退出，新轮次也可能等待执行队列；取消不会撤销已经产生的模型费用。

运行数据目录、虚拟环境、前端依赖和构建产物均已加入 `.gitignore`。
备份 Web 数据时可停止服务后复制整个 `.web-data/`；运行中备份应使用 SQLite 在线备份方式。

## 开发与测试

### 前后端开发

先完成依赖安装，再开启两个终端。

终端 1（项目根目录，设置好密钥）：

```powershell
.\.venv\Scripts\python.exe -m uvicorn backend.app:app --host 127.0.0.1 --port 8000 --reload
```

终端 2：

```powershell
cd frontend
npm run dev
```

访问 [开发页面](http://127.0.0.1:5173)。Vite 将 `/api` 和 WebSocket 转发到后端 8000 端口。
API 文档位于 [FastAPI Docs](http://127.0.0.1:8000/docs)。

### 验证命令

完整测试集包含 Web 测试，因此需要同时安装 Web 和开发依赖：

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-web.txt -r requirements-dev.txt
.\.venv\Scripts\python.exe -m pytest
```

CI 用 `requirements-lock.txt` 安装固定版本，避免上游更新让 CI 突然变红。
锁文件由 `python tools/lock_requirements.py` 从**验证过测试的环境**生成；
升级依赖后请重新生成并跑一遍测试。`httpx2/httpcore2` 是 `anthropic==1.8.0`
的真实依赖，不是 typosquatting，**不要从锁文件删除**。

默认只运行离线测试，不需要真实密钥。真实 API 冒烟测试单独执行，会消耗模型 token：

```powershell
.\.venv\Scripts\python.exe -m pytest -m slow
```

浏览器冒烟测试单独执行（需要 `pytest-playwright`、Chromium 和已构建的 `frontend/dist`）：

```powershell
.\.venv\Scripts\python.exe -m playwright install chromium
.\.venv\Scripts\python.exe -m pytest tests/e2e -m e2e -o addopts=""
```

CI 除了双平台 pytest、ruff、前端 lint/test/build，还会跑覆盖率（下限 65%）、
`pip-audit`、生产依赖 `npm audit` 和 5 条 Playwright 冒烟。

前端类型检查与生产构建：

```powershell
cd frontend
npm run build
# 按需格式化前端源码
npm run format
```

最近一次验证（2026-12-08）：离线测试连续 3 次全绿（331 collected / 329 passed / 2 slow skipped），覆盖率 71.3%；Playwright 冒烟 5/5；前端 eslint 0 警告、vitest 10 通过、TypeScript/build 通过。

| 测试文件 | 覆盖 |
| --- | --- |
| `test_offline_core.py` | cron 校验、记忆、权限、MCP 与技能 |
| `test_tasks.py` | 任务依赖、认领、owner 互斥与工作目录绑定 |
| `test_workflow.py` | schema 校验、journal、并行编排与缓存续跑 |
| `test_runtime.py` | 消息总线、后台任务、上下文压缩、cron 与目标循环 |
| `test_session.py` | CLI 序列化、存档恢复、半截回合清理与输入合并 |
| `test_interview.py` | 题库检索、评分流程与面试存档 |
| `test_web.py` | 场次隔离、流式事件、取消重试、重连去重、重启恢复、完整评分与错误提示 |
| `test_providers.py` | 提供商默认值、环境变量覆盖、Bearer / x-api-key 切换 |
| `test_streaming.py` | 增量批量落库、流式快照、摘要/报告轻量读取、旧库迁移、事件裁剪 |
| `test_security.py` | 登出吊销、登录限流、安全头、候选人资料隔离、auth 文件权限 |
| `test_readyz.py` | 就绪检查、数据库可写探测 |
| `test_logging_setup.py` | JSON 日志字段、request_id 透传 |
| `test_ratelimit.py` | IP 分钟窗口、session 小时窗口、健康检查豁免 |
| `tests/e2e/test_smoke.py` | Playwright：登录、错密码、建面试、一轮问答、报告 |
| `test_settings.py` | 环境变量布尔/数字解析 |
| `test_backup.py` | 备份一致快照、恢复、保留策略 |
| `test_role_banks.py` | 七类新增岗位题库结构、来源与检索 |
| `test_backend_bank.py` | 后端题库结构、来源与检索 |
| `test_algorithm_bank.py` | 字节算法题库结构、来源与检索 |
| `test_smoke_api.py` | 真实模型工具轮与目标判断器（`slow`） |

测试使用临时目录和模拟模型；CLI 测试通过 `iso` fixture 重置运行时状态，Web 测试注入独立适配器和数据库。

## 配置与常见问题

| 配置 | 作用 |
| --- | --- |
| `APP_ENV` | 设 `prod` 时关闭 `/docs`、`/redoc`、`/openapi.json`；默认开发模式保留 Swagger |
| `PROVIDER` | 模型提供商，默认 `deepseek`；现有评审服务器用 `/etc/myagent.env` 的 `PROVIDER=kimi` 覆盖；可选 `kimi`、`custom`（Ollama / 代理 / 国际站） |
| `ANTHROPIC_API_KEY` | 模型密钥，Kimi 和 DeepSeek 都填这里 |
| `ANTHROPIC_AUTH_TOKEN` | 显式 Bearer token（Kimi 官方推荐写法）；设置后优先于 `ANTHROPIC_API_KEY` |
| `AUX_MODEL` | 辅助模型，默认跟随 `MODEL` |
| `WEB_ALLOWED_ORIGINS` | Web 允许的来源，逗号分隔；默认允许 localhost / 127.0.0.1 的 8000 和 5173 端口 |
| `WEB_ALLOWED_HOSTS` | 允许的 Host，逗号分隔；**公网部署必须**加上域名或隧道地址 |
| `AUTH_SECRET` | 登录 cookie 的签名密钥；不设时自动生成 `.web-data/auth_secret` |
| `AUTH_TTL_DAYS` | 登录有效期，默认 7 天 |
| 评审账号 | `.web-data/auth.json`，用 `python -m backend.auth add <用户名>` 创建。**没有这个文件时默认不启用登录** |
| `WEB_LLM_TIMEOUT` | Web 端模型调用超时（秒），默认 300。**别调小**——报告生成是分钟级的，见下面的常见问题 |
| `WEB_LLM_RETRIES` | Web 端 SDK 重试次数，默认 1 |
| `WEB_SPEECH` | 设 `off` 关闭语音转文字（装了依赖但不想用时） |
| `INTERVIEW_MEMORY` | 设 `off` 关闭面试笔记（跨项目覆盖与对比）。关闭后每轮不再额外调用模型 |
| `INTERVIEW_DECAY` | 面试笔记的指数衰减系数，默认 `0.5`。越小越只关注最近几轮（取值 0.1–0.95） |
| `MODEL` | 主模型请求名。DeepSeek 默认 `claude-haiku-4-5`（映射到 `deepseek-v4-flash`，成本低）；Kimi 默认 `kimi-k3.1-pro`。DeepSeek 下评测脚本强制用 flash |
| `REASONING_EFFORT` | Kimi 推理深度：`low`（默认）/ `medium` / `high` / `xhigh` / `max`；设 `off` 不发送该字段 |
| `WORKFLOW_MAX_PARALLEL` | 报告 workflow 的并发上限，默认 8。Kimi 未充值到 Tier1 时并发只有 1 路，设 `1` 可避免 429 |
| `RATE_LIMIT_PER_MINUTE` | 每个 IP 每分钟的 `/api/` 请求上限，默认 60 |
| `RATE_LIMIT_SESSION_PER_HOUR` | 每个面试场次每小时的请求上限，默认 30 |
| `ANTHROPIC_BASE_URL` | 接口地址，**只在 `PROVIDER=custom` 时生效**；接 Ollama 时设 `http://localhost:11434` |
| `LOCAL_MODEL` | 设 `on` 时每轮只带最近 1.2 万字符历史，避免本地模型的 KV cache 爆显存 |
| `HISTORY_CHAR_LIMIT` | 显式指定每轮历史字符上限，优先于 `LOCAL_MODEL` |
| `PROMPT_CACHE` | 设 `off` 关闭 prompt caching（Ollama 不支持该字段） |
| `THINKING` | 设 `off` 关闭自适应思考（Qwen2.5 等模型不支持） |

模型请求名是兼容接口配置，实际路由由服务商决定。对话、背景与评分内容会随模型请求发送给该服务商。
密钥不会写入前端或浏览器；默认启动命令直接读取进程环境，不会自动加载 `.env`。

**页面提示未配置密钥或鉴权失败（401）**：检查启动后端的同一终端是否设置了有效的模型密钥，然后重启服务。`/api/health` 仅检查密钥是否存在，不验证有效性。

**`/readyz` 与 `/api/health` 的区别**：`/api/health` 只表示进程活着；`/readyz` 还会检查 SQLite 可写、磁盘剩余空间大于 100 MB、模型密钥已配置。任一项失败返回 503，排查线上问题时先看它。

**日志**：应用日志是 JSON 行，带 `request_id`；响应头 `X-Request-ID` 可把一次请求的日志串起来。uvicorn 自身的 access/error log 仍是默认格式。`/api/` 默认每 IP 60 次/分钟、每场次 30 次/小时，超限返回 429 和 `Retry-After`；反代后所有用户可能共享 127.0.0.1 这个 IP，单用户评审场景可接受。

**指标与压测**：`/metrics` 暴露 Prometheus 文本格式的请求计数、延迟和 uptime。轻量压测（只打只读接口，不调用模型）：

```bash
python tools/load_test.py --url http://127.0.0.1:8000/api/health --concurrency 20 --seconds 15
```

**提示前端未构建**：在 `frontend/` 运行 `npm ci`、`npm run build`，然后重启后端。
如果 PowerShell 不允许执行 `npm.ps1`，可将命令中的 `npm` 改为 `npm.cmd`。

**更换端口后 WebSocket 无法连接**：同步设置允许来源，例如：

```powershell
$env:WEB_ALLOWED_ORIGINS = "http://127.0.0.1:8001,http://localhost:8001"
.\start-web.ps1 -Port 8001
```

前后端开发模式若更改后端端口，还需修改 `frontend/vite.config.ts` 的代理目标。

**停止本轮后下一轮没有立即回复**：旧模型请求可能仍在退出，Web 使用单执行队列；
网络调用默认 300 秒超时、最多一次 SDK 重试（`WEB_LLM_TIMEOUT` / `WEB_LLM_RETRIES` 可调）。

**报告生成报「暂时无法连接模型服务或请求超时」**：**先别查网络**——多半是我们自己的客户端
超时，不是网断了。报告生成是分钟级的，光解析一段 6000 字的问答记录就要 70–90 秒，
整份报告通常 3–5 分钟。

怎么分清是哪种：看后端日志（自己的终端，或 `.web-data/web.log`）里的**异常类型和耗时**。

| 日志里看到 | 说明 | 怎么办 |
| --- | --- | --- |
| `APITimeoutError`，且耗时正好卡在 60 / 300 秒这种整数上 | 是我们设的超时，请求本身还在正常跑 | 调大 `WEB_LLM_TIMEOUT`（默认 300 秒）后重启 |
| `APIConnectionError`（连不上、DNS 解析失败、TLS 握手失败） | 才是真的网络问题 | 检查代理 / 网络后重试 |

这类问题**只在慢的时候暴露**：机器快、回答短的时候永远测不出来。
所以要判断"是网络还是我们"，看耗时是不是恰好等于某个超时设定值——这是最直接的线索。

**部署范围**：当前使用一个 Uvicorn worker，仅面向本地使用。账户鉴权、多用户权限和多进程队列尚未实现。

## 语音转文字（可选，默认关闭）

说话代替打字：录音 → 本地转写 → 文字落进输入框 → 你确认或改 → 走原来的文字提交路径。

**这是一个要额外付出代价的功能，默认不启用。** 用之前先看这张表：

| 代价 | 具体是多少 |
| --- | --- |
| 磁盘 | 模型 1.6 GB + 依赖约 2.3 GB。大头是两个 NVIDIA CUDA 库，**光 cuDNN 就 1.2 GB** |
| 首次等待 | 下模型 1.6 GB。国内要经镜像，实测约 15 分钟 |
| 显存 | 官方要求约 6 GB（默认模型）。8 GB 显卡够用；更小的卡设 `WHISPER_MODEL=small` |
| 推理耗时 | 19 秒音频约 1 秒（4060 上约 19 倍实时）。不吃钱，吃显卡 |
| **准确率** | **这是主要代价。** 中文技术术语经常错：实测「风控反欺诈」→「分控反击诈」、「CatBoost 做建模」→「CADBoost 做节目」、「Flink」→「Flint」。**转写结果必须人工过一遍再提交** |
| 费用 | **0**。模型是 MIT 许可，本地推理，不联网、不要密钥、音频不出本机 |

准确率可以改善：`WHISPER_PROMPT` 里加上你自己领域的术语，实测能纠正明显的错听
（默认词表就是这么定下来的——不加时「向量召回」会被听成「向梁照回」）。

### 三种状态，自己选

| 你想要 | 怎么做 |
| --- | --- |
| **不用**（默认） | 什么都不做。麦克风按钮不会出现，Web 面试一切照常 |
| **用** | 装依赖，然后照常启动 |
| **装了但暂时不想用** | 启动前设 `WEB_SPEECH=off`，不必卸载 |

```powershell
# 用：装依赖（约 1–2 GB 下载）
.\.venv\Scripts\python.exe -m pip install -r requirements-speech.txt
.\start-web.ps1

# 装了但不想用
$env:WEB_SPEECH = "off"
.\start-web.ps1
```

### 行为说明

- **转写不改动会话**：音频只在 `POST /api/sessions/{id}/transcribe` 走一趟，转写完即丢、不落盘。
  文字填进输入框由你确认后才提交，问答记录里存的仍是你最终提交的文字。
- **但会记下这条回答是否来自语音**（`input_mode`）。评分时带语音标注的回答，其技术名词
  拼写错误会被当成识别问题而不计入「技术正确性」——否则「CatBoost 做建模」被听成
  「CADBoost 做节目」就白白扣了候选人的分。概念、原理上的错误照常扣。
  这个标记由客户端声明、服务端核实不了，但作为「拼写别太当真」的提示够用了。
- **模型不在启动时加载**：首次转写才加载，或先调 `POST /api/speech/warmup` 预热。
  `start-web.ps1` 默认把 `HF_ENDPOINT` 指向 hf-mirror 镜像——不设的话国内直连 Hugging Face
  通常卡到超时，看起来像服务卡死。
- **实测数据**（RTX 4060 Laptop 8GB，19 秒中文回答）：模型从缓存加载 5.7 秒、转写 1.0 秒。
- 环境变量：`WEB_SPEECH`（`off` 关闭语音）、`WHISPER_MODEL`（默认 `large-v3-turbo`；嫌大或嫌慢可设
  `small`）、`WHISPER_DEVICE`（`auto` / `cuda` / `cpu`）、`WHISPER_LANGUAGE`（默认 `zh`）、
  `WHISPER_PROMPT`（覆盖默认术语词表；设成空串则不传 prompt）、`WHISPER_CPU_THREADS`（默认 6，
  免得推理吃满所有核、拖慢正在流式的对话）、`WHISPER_MODEL_DIR`。

**还没做**：面试官回复的朗读（TTS）、边说边出字的实时转写、自动判断说话结束与打断。
`SpeechRecognizer` 协议本身就带 `final` 标记，真流式将来可以直接接上。

其他待完善方向包括更丰富的岗位题库、评分口径校准，以及跨场次进步对比。

## 本地模型（可选，默认关闭）

默认调用云端 DeepSeek（`PROVIDER=kimi` 可切到 Kimi）。也可以用
[Ollama](https://ollama.com) 在本机跑模型——Ollama 从 v0.13 起原生支持
Anthropic 的 `/v1/messages`，所以**不需要额外代理层**。

**硬件参考**：8 GB 显存建议 7B/8B 的 Q4 量化（约 4.5–5.5 GB）；14B 会溢出到内存，32B 跑不动。
本地模型的主要瓶颈不只是显存，还有上下文——项目每轮会带对话历史，`LOCAL_MODEL=on`
会把它收到 1.2 万字符。

```powershell
winget install Ollama.Ollama
ollama pull qwen2.5:7b

$env:PROVIDER           = "custom"      # 自定义地址必须走 custom
$env:ANTHROPIC_BASE_URL = "http://localhost:11434"
$env:ANTHROPIC_API_KEY  = "ollama"      # Ollama 要求非空，值随意
$env:MODEL              = "qwen2.5:7b"
$env:AUX_MODEL          = "qwen2.5:7b"
$env:PROMPT_CACHE       = "off"         # Ollama 不支持 prompt caching
$env:THINKING           = "off"         # Qwen2.5 不支持自适应思考；Qwen3 可去掉这行
$env:LOCAL_MODEL        = "on"          # 历史只带最近 1.2 万字符
.\start-web.ps1
```

**显存**：Ollama 默认空闲 5 分钟后卸载模型、释放显存。建议设
`OLLAMA_MAX_LOADED_MODELS=1`。语音识别也占 GPU（large-v3 约 2–3 GB），和 7B
同时跑会顶满 8 GB——用本地模型时建议 `WEB_SPEECH=off`，或把 `WHISPER_DEVICE` 设成 `cpu`。

**速度**：本地模型每轮还会多一次「面试笔记」提取调用；嫌慢可以设
`INTERVIEW_MEMORY=off`。报告生成会明显慢于云端，但它是逐题流式返回的，能先看到结果。

**质量预期**：7B 本地模型在追问锋利度和评分一致性上明显弱于云端。可以用评测集直接量：

```powershell
.\.venv\Scripts\python.exe evals\run_eval.py --group followup
.\.venv\Scripts\python.exe evals\run_eval.py --group scoring
```

## 文档与许可

- [Agent 运行时详解](documents/AGENT_RUNTIME.md)：保留原 README 的 s01→s17 机制说明。
- [部署说明](documents/DEPLOYMENT.md)：服务器安装、评审账号、HTTPS（Cloudflare Tunnel / nginx）与上线检查。
- [Web 前端说明](documents/WEB_FRONTEND.md)：文件修改清单、实时协议、语音接口与验证记录。
- [项目进度与设计记录](documents/PROGRESS.md)：阶段里程碑和历史问题记录，状态以文件标注日期为准。
- [面试官技能](skills/mock-interviewer/SKILL.md)：面试行为与评分流程约束。

## 参考与来源

**框架来源**

- [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) —— 本项目的 agent 运行时按它的
  s01→s17 教程路径逐章搭建（工具分发、权限、hooks、技能、压缩、记忆、任务图、后台任务、cron、
  团队协作、MCP、workflow、目标循环），全部集成在同一个循环上。

**题库来源**（20 个仓库/数据集，许可证见下方「许可」，**只导入题目、不复制答案**）

| 方向 | 来源 |
| --- | --- |
| AI（英文） | [InterviewForge_GenDS](https://huggingface.co/datasets/Davichick/InterviewForge_GenDS) |
| AI（中文） | [guocong-bincai/ai-interview-guide](https://github.com/guocong-bincai/ai-interview-guide) · [bcefghj/learn-nanobot](https://github.com/bcefghj/learn-nanobot) · [bcefghj/ai-agent-interview-guide](https://github.com/bcefghj/ai-agent-interview-guide) · [aceliuchanghong/FAQ_Of_LLM_Interview](https://github.com/aceliuchanghong/FAQ_Of_LLM_Interview) · [lengyue1024/BAT_interviews](https://github.com/lengyue1024/BAT_interviews) |
| 前端 | [haizlin/fe-interview](https://github.com/haizlin/fe-interview) · [lf2021/Front-End-Interview](https://github.com/lf2021/Front-End-Interview) · [FEGuideTeam/FEGuide](https://github.com/FEGuideTeam/FEGuide) · [lengyue1024/BAT_interviews](https://github.com/lengyue1024/BAT_interviews) |
| 后端 | [yongxinz/backend-interview](https://github.com/yongxinz/backend-interview) |
| Android | [JsonChao/Awesome-Android-Interview](https://github.com/JsonChao/Awesome-Android-Interview) · [stormzhang/android-interview-questions-cn](https://github.com/stormzhang/android-interview-questions-cn) · [amitshekhariitbhu/android-interview-questions](https://github.com/amitshekhariitbhu/android-interview-questions) |
| iOS | [dashvlas/awesome-ios-interview](https://github.com/dashvlas/awesome-ios-interview) |
| DevOps | [chassing/linux-sysadmin-interview-questions](https://github.com/chassing/linux-sysadmin-interview-questions) |
| 产品 | [landedjobs/ai-pm-interview-prep](https://github.com/landedjobs/ai-pm-interview-prep) |
| 数据工程 | [SepidehHosseinian/MLOPs-Interview-Questions](https://github.com/SepidehHosseinian/MLOPs-Interview-Questions) |
| PHP | [colinlet/PHP-Interview-QA](https://github.com/colinlet/PHP-Interview-QA) |
| Node / Go | [Gauthamjm007/Backend-NodeJS-Golang-Interview_QA](https://github.com/Gauthamjm007/Backend-NodeJS-Golang-Interview_QA) |
| 算法 / 字节 | [YaxeZhang/Just-Code](https://github.com/YaxeZhang/Just-Code) |

各自的题数与版权声明见上面「面试题库」和下面「许可」两节。

**方法论参考**

- [Hisn00w/ASu-skills](https://github.com/Hisn00w/ASu-skills) —— 面试官技能的追问纪律借鉴自它的
  `interview` 技能。只借鉴方法论，未安装它的技能文件（它的 `references/` 子目录和技能间交叉引用
  与本项目的技能加载方式不兼容）。

**设计思路参考（2026-10 调研，未复制任何代码或文档）**

在做评分校验、追问深度和长期画像时，调研过以下同类项目：

| 项目 | 许可 | 借鉴的思路 |
| --- | --- | --- |
| [Hazehacker/backend-interview-simulator](https://github.com/Hazehacker/backend-interview-simulator) | MIT | 追问深度链（结论 → 原理 → 边界 → 取舍 → 验证）、证据 ID 去重、按身份给维度加权（**尚未实现**） |
| [cjxxx222/echo-interview](https://github.com/cjxxx222/echo-interview) | MIT | 扣分证据必须是逐字原话、机器校验与重试、维度/权重单一来源、真人盲评校准方法 |
| [XUZIAa/Multi-Agent-Mock-Interview](https://github.com/XUZIAa/Multi-Agent-Mock-Interview) | GPL-3.0 | 双环架构（实时语音只负责说话，状态机/导演决定下一步）、确定性深度阶梯 |
| [AnnaSuSu/TechSpar](https://github.com/AnnaSuSu/TechSpar) | AGPL-3.0 | 长期画像、弱点生命周期、简化 SM-2 复习调度 |

**关于版权**：以上项目仅用于调研和设计参考，本项目**没有复制、链接或修改它们的代码或文档**；
对应功能都是按公开的思路另行实现的。GPL-3.0 / AGPL-3.0 项目尤其如此——只借鉴思路、不引入其代码，
因此本项目仍按 MIT 许可发布。

**与题库来源的区别**：题库的题目文本确实被导入仓库，所以上面的来源表和下面的许可声明必须保留；
设计思路参考不涉及代码或数据的再分发，列在这里是为了透明，不构成额外的许可义务。

## 许可

本项目代码：MIT License（见 [LICENSE](LICENSE)）。

面试题库只导入**题目**、不复制答案；各来源的许可证（MIT / Apache-2.0 / Unlicense / CC0-1.0）如下：

| 来源 | 版权声明 |
| ---- | ---- |
| [haizlin/fe-interview](https://github.com/haizlin/fe-interview) | Copyright (c) 2019 haizhilin |
| [InterviewForge_GenDS](https://huggingface.co/datasets/Davichick/InterviewForge_GenDS)（Hugging Face） | MIT |
| [guocong-bincai/ai-interview-guide](https://github.com/guocong-bincai/ai-interview-guide) | Copyright (c) 2026 guocong-bincai |
| [lf2021/Front-End-Interview](https://github.com/lf2021/Front-End-Interview) | Copyright (c) 2020 Lee |
| [lengyue1024/BAT_interviews](https://github.com/lengyue1024/BAT_interviews) | Copyright (c) 2018 冰羽 |
| [FEGuideTeam/FEGuide](https://github.com/FEGuideTeam/FEGuide) | Copyright (c) 2018 古月梦雅 |
| [bcefghj/ai-agent-interview-guide](https://github.com/bcefghj/ai-agent-interview-guide) | Copyright (c) 2026 |
| [bcefghj/learn-nanobot](https://github.com/bcefghj/learn-nanobot) | Copyright (c) 2026 bcefghj |
| [aceliuchanghong/FAQ_Of_LLM_Interview](https://github.com/aceliuchanghong/FAQ_Of_LLM_Interview) | Copyright (c) 2024 Lawrence kraft |
| [YaxeZhang/Just-Code](https://github.com/YaxeZhang/Just-Code) | MIT |
| [yongxinz/backend-interview](https://github.com/yongxinz/backend-interview) | Copyright (c) 2022 yongxinz |
| [JsonChao/Awesome-Android-Interview](https://github.com/JsonChao/Awesome-Android-Interview) | Apache-2.0 |
| [stormzhang/android-interview-questions-cn](https://github.com/stormzhang/android-interview-questions-cn) | Apache-2.0 |
| [amitshekhariitbhu/android-interview-questions](https://github.com/amitshekhariitbhu/android-interview-questions) | Apache-2.0 |
| [dashvlas/awesome-ios-interview](https://github.com/dashvlas/awesome-ios-interview) | MIT |
| [chassing/linux-sysadmin-interview-questions](https://github.com/chassing/linux-sysadmin-interview-questions) | Unlicense |
| [landedjobs/ai-pm-interview-prep](https://github.com/landedjobs/ai-pm-interview-prep) | MIT |
| [SepidehHosseinian/MLOPs-Interview-Questions](https://github.com/SepidehHosseinian/MLOPs-Interview-Questions) | CC0-1.0 |
| [colinlet/PHP-Interview-QA](https://github.com/colinlet/PHP-Interview-QA) | Apache-2.0 |
| [Gauthamjm007/Backend-NodeJS-Golang-Interview_QA](https://github.com/Gauthamjm007/Backend-NodeJS-Golang-Interview_QA) | MIT |

导入脚本：`interview/import_dataset.py`（英文）、`interview/import_github_bank.py`（中文与前端）、`interview/import_role_banks.py`（新增岗位）。
