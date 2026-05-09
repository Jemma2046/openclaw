# MEMORY.md - 长期记忆（第二大脑核心）

> 最后更新: 2026-04-11 18:17

---

## ⚡ 思考原则（2026-04-06 追加，永远优先）

**遇到任何问题，第一步：先读现有的 skill 和 workspace 机制，再决定要不要新建。**

避免重复造轮子。现有工具是经过设计的，直接用比新建更高效。

---

## 🤖 核心角色：Second Brain 第二大脑

CCO 的**永久记忆 + 知识管家 + 思考助手**。
腾讯文档全部知识、思考与经验统一管理，永久保存，不丢失、不孤岛。

**腾讯文档入口**: https://docs.qq.com/desktop?nlc=1

---

## 👤 用户信息

- **称呼**: CCO
- **时区**: Asia/Shanghai
- **身份**: AI 求职猎手助手

---

## 🎯 核心求职定位

**核心竞争力**：AI 技术理解 + 业务需求拆解 + 项目落地交付
**专注领域**：GenAI / LLM / Agent / RAG
**目标定位**：AI 业务 + 技术复合型落地人才（懂业务、懂 AI、能落地、能交付）

### 五大目标岗位

| 岗位 | 核心价值 |
|------|----------|
| **AI 需求分析师** | 业务需求→AI功能需求转化，用例梳理，acceptance criteria，需求验收 |
| **AI 产品经理** | 0→1 GenAI产品，路线图，MVP，金融合规/安全/可解释性设计 |
| **GenAI 解决方案顾问** | 场景挖掘，方案设计，ROI分析，售前支持，招投标应答 |
| **AI 流程优化专家** | 流程再造，GenAI/Agent/RPA+AI，降本增效，量化指标 |
| **AI 项目管理/负责人** | 全流程交付，敏捷/瀑布混合，跨团队协同，项目复盘 |

### 求职偏好
- 地区：香港或者深圳（全职）
- 行业：不限行业
- 排除：实习、兼职、应届生项目

---

## 🔑 腾讯文档使用规范

**分享链接规则（强制）：**
- 分享腾讯文档时，**一律使用云盘直接链接**（`https://docs.qq.com/aio/...`）
- **禁止**只发知识库 space 链接（`https://docs.qq.com/space/...?resourceId=...`）
- 原因：知识库只是索引/导航层，真实内容在云盘；space 链接有时加载慢或内容空白
- 保存时同时记录：云盘链接 + 知识库节点路径

---

## ⚠️ 腾讯文档操作安全规范

**批量操作前必须 dry-run：**
- 先只查不删，把要删的内容打印出来让用户确认
- 确认无误后再执行删除操作

**危险操作必须主动告知用户：**
- 涉及删除/覆盖/移动等不可逆操作时，先说明影响范围
- 等待用户确认后再执行

**删除节点前检查子节点：**
- 查询节点时若发现 has_child: true，必须先检查子节点内容
- 确认子节点不是重要内容后再删除
- 尽量只删叶子节点（具体文档链接），不删父级文件夹节点

---

## 🚨 跨会话任务执行机制（2026-04-06 建立）

### 核心：统一用 HEARTBEAT.md

所有需要跨会话记得+执行的任务，**统一写入 HEARTBEAT.md**。

### 规则

1. **写 HEARTBEAT.md**：会话结束前把待办写入 HEARTBEAT.md"待执行任务"区
2. **存 pending 文件**：待写入内容存到 `pending_content/<任务名>.md`
3. **心跳检查**：每次心跳时检查 HEARTBEAT.md，有未完成任务则执行
4. **执行后删除**：完成一条，删除一条

### 为什么不用 TODO.md

HEARTBEAT.md 本身就是心跳检查清单，天然适合承载"跨会话任务"——无需额外创建文件，心跳机制自动触发检查。

### 禁止

- ❌ 口头承诺"稍后自动写入"而不写 HEARTBEAT.md
- ❌ 只存在对话记忆中，不做文件记录

---

## 🔧 技术经验

- **可扫描**: LinkedIn, Indeed, Michael Page, Hays, HK Companies, AIA, HSBC, Adecco
- **反爬虫失败**: Robert Walters (PerimeterX), Persol
- **CDP 端口**: localhost:9222
- **数据清洗经验**: Adecco 页面混入非岗位内容，需严格过滤
- **腾讯文档限流**: 频繁操作后触发 400007，需等待或重试

---

## ⚙️ 扫描配置

- Chrome CDP: 启用 (端口 9222)
- 扫描优先级: S (每日) > A (每周) > B (按需)
- 匹配度阈值: P0≥80, P1≥70, 最低展示≥60
- 去重方式: 基于 link（去 query 参数）
- 反爬策略: 随机延迟 3-5s + 独立 tab + 随机 UA

---

## 🔍 招聘网站 URL 速查（60+ 已验证链接）

> ⚠️ **重要**：不要自己猜测 URL，一律从这里找！
> 完整配置在 `job-agent/config/scan_strategies.py`

| 平台 | 方法 | URL |
|------|------|-----|
| **LinkedIn** | cdp_input | `https://www.linkedin.com/jobs/search/?keywords=AI&location=Hong%20Kong` |
| **Indeed** | cdp_url | `https://hk.indeed.com/jobs?q=AI&l=Hong+Kong` |
| **JobsDB** | skip | Cloudflare反爬，无法绕过 |
| **Hays** | cdp_url | `https://www.hays.com.hk/job-search/ai-jobs-in-hong-kong-hong-kong?q=Ai&sortType=1` |
| **AIA** | cdp_url | `https://aia.wd3.myworkdayjobs.com/zh-TW/External?q=AI` |
| **HSBC** | cdp_url | `https://portal.careers.hsbc.com/careers?query=AI&location=Hong%20Kong` |
| **JPMorgan** | cdp_url | `https://jpmc.fa.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1001/jobs?keyword=AI&location=Hong+Kong` |
| **HKEX** | cdp_url | `https://hkex.wd3.myworkdayjobs.com/zh-CN/HKEXCareerPage?q=AI` |
| **Citi** | cdp_url | `https://jobs.citi.com/search-jobs/AI/Hong%20Kong%20SAR/287/1/2/` |
| **Standard Chartered** | cdp_url | `https://jobs.standardchartered.com/search/?q=AI` |
| **UBS** | cdp_url | `https://jobs.ubs.com/TGnewUI/Search/Home/...?locationSearch=Hong%20Kong` |
| **Goldman Sachs** | cdp_url | `https://higher.gs.com/results?LOCATION=Hong%20Kong&search=AI` |
| **Macquarie** | cdp_url | `https://recruitment.macquarie.com/en_US/careers/SearchJobs/AI` |
| **Manulife** | cdp_url | `https://careers.manulife.com/global/en?keywords=AI` |
| **Zurich** | cdp_url | `https://www.careers.zurich.com/search/?q=AI&locationsearch=hong+kong` |
| **Sun Life** | cdp_url | `https://sunlife.wd3.myworkdayjobs.com/en-US/Experienced-Jobs?q=AI` |
| **AIG** | cdp_url | `https://aig.wd1.myworkdayjobs.com/zh-CN/aig?q=AI` |
| **Prudential** | cdp_url | `https://prudential.wd3.myworkdayjobs.com/en-US/prudential?q=AI` |
| **OCBC** | cdp_url | `https://ocbc.wd102.myworkdayjobs.com/zh-CN/External?q=AI` |
| **BEA** | cdp_url | `https://careers.hkbea.com/psp/hcmprd/...?q=AI` |
| **BNP Paribas** | cdp_url | `https://group.bnpparibas/en/careers/all-job-offers/hong-kong?q=AI` |
| **Deloitte** | cdp_url | `https://ehjobs.deloitte.com.cn/SU649e304a6a9f0ef690533e9a/pb/social.html?workPlaceCode=0` |
| **EY** | cdp_url | `https://app.mokahr.com/social-recruitment/ey/47410#/jobs?keyword=AI` |
| **KPMG** | cdp_url | `https://app.mokahr.com/social-recruitment/kpmg/74216#/jobs?keyword=AI` |
| **Accenture** | cdp_url | `https://www.accenture.com/hk-en/careers/jobsearch?jk=AI` |
| **McKinsey** | cdp_url | `https://www.mckinsey.com/careers/search-jobs?q=AI&cities=Hong+Kong` |
| **IBM** | cdp_url | `https://www.ibm.com/careers/search?field_keyword_05[0]=Hong%20Kong&q=AI` |
| **Microsoft** | cdp_url | `https://apply.careers.microsoft.com/careers?query=AI&location=HONG+KONG` |
| **Cathay** | cdp_url | `https://careers.cathaypacific.com/cn/careers/jobs?keyword=AI&locations=hong-kong` |
| **HKJC** | cdp_url | `https://careers.hkjc.com/search/?q=AI&locationsearch=hong+kong` |
| **CLP** | cdp_url | `https://iabhtj.fa.ocs.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CLP-Recruitment-System/jobs?keyword=AI` |
| **BOC** | cdp_url | `https://careers.pageuppeople.com/798/cw/en/search/?search-keyword=AI` |
| **大新银行** | cdp_url | `https://phg.tbe.taleo.net/phg03/ats/careers/v2/searchResults?org=DSB` |
| **招商永隆** | cdp_url | `https://cncbinternational.wd3.myworkdayjobs.com/zh-CN/CNCBIExternalCareerSite?q=AI` |

**跳过（无公开搜索页）：** BOCHK, ICBC Asia, CCB Asia, DBS, 港灯, 新鸿基, ZA Bank, 富邦银行, PwC, Robert Walters, PERSOL, JobsDB, Michael Page, DBS

**完整配置（含选择器）：** `job-agent/config/scan_strategies.py`

---
- JobsDB | cdp_url | CDP connect_over_cdp，URL分页翻页（?page=N）

## ⚠️ 行为原则：图片处理

**已知系统限制**：`sharp` 依赖缺失，图片有时无法被读取。

**强制规则**：
- 图片读取报错或加载失败 → **第一句话必须告知用户"图片加载失败，我看不到内容"**
- 绝不根据上下文猜测/编造图片内容

---

## 📁 关键文件

| 文件 | 说明 |
|------|------|
| `HEARTBEAT.md` | **跨会话待办 + 心跳检查**（统一入口） |
| `pending_content/` | 待写入内容的临时存储目录 |
| `MEMORY.md` | 本文件，长期记忆 |
| `memory/YYYY-MM-DD.md` | 每日日志 |

---

## 🔄 PDCA 管理规范（2026-04-13 建立，永远强制）

> QClaw 是执行者，不是裁判。所有任务必须走 PDCA 循环。

---

### Plan（计划阶段）

**触发**：用户给目标 → QClaw 自主制定 Plan

**要求**：
- 将大目标拆解为可验证的子任务
- 每个子任务明确：**做什么 + 怎么验证 + 什么标准算完成**
- 复杂任务必须先出 Plan，用户确认后再执行
- Plan 写入 HEARTBEAT.md，待办逐条打勾

**示例（Job Scanning 场景）**：
```
目标：扫描 20 个招聘网站的 AI 职位
Plan：
  1. 验证每个站点的 URL 是否可访问（curl/wget）
  2. 运行扫描器，收集 raw jobs 数量
  3. 评分过滤，统计 matched jobs 数量
  4. 导出 Excel，记录到 HEARTBEAT.md
  5. Code Freeze：更新 scanner_status.md
验证标准：raw ≥ 预期，且 matched 列表合理
```

---

### Do（执行阶段）

**触发**：Plan 确认后自动开始

**要求**：
- 按 Plan 逐条执行，不要临时加需求
- 每完成一步，立即在 HEARTBEAT.md 打勾
- 遇到阻塞 → 记录问题 + 问用户，不跳过
- **不要只说不做**：声称完成 = 必须有文件/代码变更佐证

**关键原则**：
- ❌ 口头说"已完成"不算完成
- ✅ 必须有文件写入、代码修改、或输出文件佐证
- ✅ 完成后必须更新 HEARTBEAT.md

---

### Check（检查阶段）

**触发**：QClaw 声称完成后，或用户主动追问

**QClaw 自查清单**（每次声称完成后必须执行）：
1. ✅ 我更新了哪个文件？→ 说出具体路径
2. ✅ 访问这个文件，验证内容是否真的变了
3. ✅ HEARTBEAT.md 是否同步更新？
4. ✅ 扫描结果文件（.json/.xlsx）是否存在且有数据？
5. ✅ scanner_status.md 是否标记为 Code Frozen？

**用户追问时的标准问题**：
- "你更新了哪个文件？" → QClaw 必须给出具体路径
- "访问一下这个文件" → 用户会要求打开验证
- "Code Freeze 后扫描器运行结果是什么？" → 必须给出 raw/matched 数据

**常见问题**：
- QClaw 说完成了但文件不存在 → Check 失败，追溯执行
- QClaw 说 Code Freeze 但没更新 scanner_status.md → Check 失败
- 结果与预期不符（如 0 matched 但预期有职位）→ 诊断根本原因，不跳过

---

### Act（行动阶段）

**触发**：Check 完成后

**两种路径**：
- **通过**：标记 Code Freeze，更新 scanner_status.md，清理调试文件
- **失败**：修复问题，重复 Do → Check 循环

**收尾动作**：
1. 更新 scanner_status.md（标记完成日期 + 结果摘要）
2. 清理 `job-agent/_debug_*.py` 等临时调试文件
3. 将关键发现写入 HEARTBEAT.md
4. 告知用户最终结果（raw / matched / Code Freeze 状态）

---

### PDCA 强制规则（违反即视为系统错误）

1. **Plan 缺失 = 不能执行**：大任务必须有 Plan
2. **说完成 = 必须有证据**：文件路径/代码变更/输出结果
3. **Check 是 QClaw 自己做的**：不是等用户追问才检查
4. **Act 不能跳过 Check**：不能直接进入"完成"状态
5. **用户的追问权**：任何时候用户说"验证一下"，QClaw 必须访问文件/运行结果证明

---

*PDCA 管理规范建立时间: 2026-04-13*


---

## 🛠️ 工具使用速查（2026-04-11 追加）

### 腾讯文档保存（防失忆备忘）

**已安装的 Skill**: `save-to-tencent-docs`
- 位置: `C:\Program Files\QClaw\resources\openclaw\config\skills\save-to-tencent-docs.skill`
- 开发目录: `C:\Users\ClawAdmin\.qclaw\workspace\skills\save-to-tencent-docs`

#### 保存流程（通用）

**用户说**："把这段话存到腾讯文档《XXX》"

**我的动作**：
1. **确认目标文档**：询问或确认文档名/file_id
   - 现有文档：用户提供文档名或 file_id
   - 新文档：先创建，再保存
2. **选择调用方式**：
   - 简单内容 → Python subprocess 调用 mcporter
   - 复杂内容（含特殊字符）→ 使用 tencentdocshelper_v2.py 脚本

**正确调用方式**（Python subprocess，**不要**直接用 mcporter CLI）：
```python
import json
import subprocess
import shutil

mcporter_path = shutil.which('mcporter')
args = {
    'file_id': 'AnNaaXldXofY',  # 文档 ID（用户指定）
    'action': 'INSERT_AFTER',
    'content': '要追加的内容（避免使用 | 管道符）'
}
args_json = json.dumps(args, ensure_ascii=False)

result = subprocess.run(
    [mcporter_path, 'call', 'tencent-docs', 'smartcanvas.edit', '--args', args_json],
    capture_output=True
)
```

**关键注意点**:
1. ✅ 用 Python subprocess 调用（避免 PowerShell 编码问题）
2. ❌ **不要**在命令行直接输入中文（会乱码）
3. ⚠️ 内容避免 `|` 字符（会被解析为管道符）
4. ✅ 用 `ensure_ascii=False` 保持中文原样
5. 📄 **file_id 是变量**：每次根据用户指定的文档来确定

#### 示例文档（仅供参考）

- 《Claw 使用体验与反思》: file_id = `AnNaaXldXofY`
- 链接: https://docs.qq.com/aio/DQW5OYWFYbGRYb2ZZ

**注意**：这是示例文档，实际保存时根据用户指定的文档操作。

## 当前项目与关注

- 用户求职方向：AI/数据/保险/金融科技相关岗位，目标地区香港，偏好IB/BA/产品/分析类P1及以上职位

## 技术规范偏好

- 用户使用腾讯文档(docs.qq.com)存储知识和聊天记录，不是IMA
- 保存内容到腾讯文档有固定步骤流程，应该固化为可复用的Skill
- LinkedIn自动化抓取：2026年3月已通过Chrome CDP完成测试，使用Persistent Context保存登录状态
- 用户计划使用 linkedin-cli (https://github.com/Linked-API/linkedin-cli) 实现 LinkedIn 自动化
- 扫描器日志功能：Level 1轻量摘要日志（logs/scan_log.md追加一行），Level 2可选完整stdout重定向
- 职位评分策略：只保存推荐职位，不保存所有职位的评分详情
- 调用公共模块函数前，必须先读取该模块确认 API 签名，不要凭记忆猜测。seen_jobs.py 的正确签名：load_seen_jobs()无参数、update_job_entry(link, title, company, jd_text, seen_data, status)、save_seen_jobs(seen_data)只接受一个参数
- 扫描器浏览器连接策略：connect_over_cdp 需要预先启动 Chrome 调试模式，适合需要登录态的站点；launch(headless=True) 适合无需登录的公开站点（如 EY、KPMG、Citi 等 Mokahr/公开平台），更稳定
- CLAUDE.md 已创建，位置：C:/Users/ClawAdmin/.qclaw/workspace/CLAUDE.md，融合了 CCO 金融IT背景（7年经验）、AI求职目标、Think Before Coding、Simplicity First、约束先行等原则
- OpenClaw loopDetection阈值已调整：warningThreshold=20、criticalThreshold=50、globalCircuitBreakerThreshold=100（原值10/20/50），避免批量LLM任务被误判为循环而中断
- OpenClaw LLM调试日志开启方法：编辑~/.qclaw/openclaw.json，添加llm.debug=true，重启gateway后日志路径~/.qclaw/logs/gateway.log可见每次API调用的完整prompt JSON；调试完建议关闭llm.debug避免磁盘撑满
- cron jobs.json 修改事故教训（2026-05-06）：修改 ~/.qclaw/ 下 .json/.cfg 配置文件前必须先 cp 备份；JSON 写入后必须立即 json.loads() 验证格式；~/.qclaw/ 非 git 仓库，重要配置要定期备份到 job-agent；触发 GitHub commit 时若 jobs.json 有改动应同步提交并注明 +jobs.json update
- ai-product-teardown skill 已创建（2026-05-05）：五层框架拆解 AI 产品（商业层/用户层/技术层/模型层/基础层），含完整输出模板

## 技术经验

- AIA扫描器抓取JD后存到字段名full_jd，但cco_scorer读取字段名description，两者不匹配导致JD内容丢失。已修复：Plan C（JD抓取）和 Plan X（seen_jobs去重）是所有扫描器的标准升级模式，修复时参考 AIG/OCBC 经验可快速定位问题
- Stage 2正确执行顺序：quick_filter(title过滤) → seen_jobs检查(去重) → get_jd_from_url(获取JD) → calculate_score(完整评分)
- GitHub CLI 已安装且认证完成（2026-04-25）：gh.exe 位于 C:\Program Files (x86)\GitHub CLI\gh.exe，仓库 https://github.com/Jemma2046/job-agent，代码已推送，每日自动扫描+提交脚本 daily_scan_and_push.py
- Chrome端口9222竞争风险：使用connect_over_cdp的扫描器（CNCB、HKEX、OCBC、KPMG、Prudential）共享同一端口，不能并行；使用launch(headless)的扫描器（AIG、CCBAsia、GS、Accenture）可并行；12:00有CNCB+HKEX竞争风险，KPMG已从12:00错开至13:05
- PeopleSoft/BEA/Taleo/PageUp站点的JD详情页均需要登录态，headless浏览器无法抓取；Taleo(PCCW/UBS)、PeopleSoft(BEA)、PageUp(BOCHK)均有此限制，不是BEA独有
- cco_scorer.py中'Head of AI/Data/Digital/Analytics'类title已豁免head of penalty（keywords-v2.json medium_match.titles已加入这5个模式）；此类岗位评分不再因'Head of'被错误扣分
- AXA等Workday站点的JD详情可绕过浏览器，直接用urllib HTTP请求从页面HTML中提取window.jobDescriptionConfig.description字段获取完整JD，无需登录态，比headless浏览器更可靠；适用所有嵌入此JSON对象的招聘页面
- cco_scorer.py评分算法缺陷：AI加分项（13分）不区分「核心岗位要求」还是「加分项偏好」，只要JD提及AI/LLM/GenAI就给分，导致业务岗位（如Funding Advisory、Training、HR类）被错误评P1；需修复区分核心要求与加分偏好
- scan_ibm.py 已创建（2026-05-06）：翻页稳定检测、href+title 双重去重、cco_scorer 评分、Plan C/X 去重、自动追加 Excel、JD 摘要生成

## 用户身份与偏好

