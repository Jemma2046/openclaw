# HEARTBEAT.md

---

## 🔴 待执行任务（跨会话持久）

> 检查到未完成任务时，执行后删除对应条目

- [x] **linkedin** — Code Frozen (2026-04-14) [6 matched: P0×1 BI Manager (90), P1×2 Data Analyst (×2), P2×3] ⭐ href去重翻页，URL动态读取，编码安全打印，评分同kpmg ✅
- [ ] indeed — 待调试（需要用户提供验证URL）
- [x] **jobsdb** — ✅ 修复完成 (2026-04-28) [Plan C+Plan X+Excel，CDP模式翻页，href去重，JSON格式同zurich_2026-04-13.json]
- [ ] michaelpage — 历史有数据，需重新验证（需要验证用户提供的URL）
- [x] **sc (Standard Chartered)** — Code Frozen (2026-04-16) [0 matched: 2 raw - below threshold 70]
- [x] **ubs** — Code Frozen (2026-04-13) [2 matched: P1×2 Global Banking IB Analyst HK (75), IB Analyst Canada (75)]
- [x] **accenture** — Code Frozen (2026-04-13) [4 matched: P0×2 BA Lead/BA Assoc. (100), P1×2 Data Analyst (85)/Consulting Manager (75)]
- [x] **zurich** — Code Frozen (2026-04-13) [1 matched: P1 Manager/Asst Manager Distribution Management & Transformation (75)]
- [x] **PCCW** — ✅ Code Frozen (2026-04-13) [3 matched] ⭐ 2026-04-29 修复：Plan C + JD文件保存 + Excel回填
- [x] **BOCHK** — Code Frozen (2026-04-13) [3 matched: P0 Sr Wealth Mgmt Product Manager (100), P1 Tech Risk Mgr AI (80), Credit Risk Mgr LLM (80)]
- [x] **FWD** — Code Frozen (2026-04-13) [7 matched: P0×1 BA Manager OpEx (100), P1×6]
- [x] **CRC** — Code Frozen (2026-04-15) [0 matched - 当前无AI相关职位] ⚠️ 2026-04-17: 用户反馈不符，暂跳过
- [x] **BEA** — Code Frozen (2026-04-15) [10 matched: P0×4 Project Manager/BA Manager (100/90), P1×6]
- [x] **CICC** — Code Frozen (2026-04-16) [1 matched: P0×1 International Business Analyst (100)]
- [x] **DBS** — Code Frozen (2026-04-16) [5 matched: P0×1 Data/Business Analyst (100), P1×4]
- [x] **CCB** — Code Frozen (2026-04-16) [1 matched: Senior Relationship Manager Global Banking PP1 (75)]
- [x] **Deloitte** — ✅ Code Frozen (2026-04-18) [9 matched / 78 raw]
- [x] **PwC** — Code Frozen (2026-04-19) [9 matched: P0×5 AI Product Mgr/BA/Consulting, P1×4]
- [x] **hkairport** — Code Frozen (2026-04-19) [0 matched: 9 raw, all IT/Engineering]
- [x] **scan_manulife.py** — 硬编码缺少 Location_Country（668 jobs→99 jobs）
- [x] **Manulife** — ✅ Code Frozen (2026-04-20) [7 matched / 100 raw] ⭐ Plan C JD抓取已实现
- [x] **Plan X** — ✅ 已实现 (2026-04-20) ⭐ `seen_jobs.py` + `merge_results.py --new-only`
- [x] **Plan C** — ✅ 已实现 (2026-04-20) ⭐ `job_scanner_base.get_jd_from_url()` 公共函数
- [x] **AIA** — ✅ Code Frozen (2026-04-20) [3 matched P1]
- [x] **AIG** — ✅ Code Frozen (2026-04-20) [3 matched P1]
- [x] **scan_sunlife.py** — 硬编码改用 scan_strategies.py
- [x] **scan_prudential.py** — 硬编码改用 scan_strategies.py
- [x] **scan_aig.py** — 主站域名→Workday域名 + UTF-8 wrapper fix
- [x] **scan_ocbc.py** — 主站域名→Workday域名
- [x] **scan_cncb.py** — 主站域名→Workday域名
- [x] **scan_hkex.py** — 硬编码改用 scan_strategies.py
- [x] JD完整性修复 — ✅ Code Freeze (2026-04-24) [13/13完成]
- [x] extract_jd_summary升级 (2026-04-24) — ✅ `_strip_html()` + `_split_paragraphs()` + 三层fallback关键词匹配

### 已完成

- [x] **JPMorgan** — ✅ Re-fixed (2026-05-04) [Plan C + Plan X + Excel, 1 P0 matched in test] ⭐ 改用公共模块 get_jd_from_url + extract_jd_summary
- [x] HKEX — Code Frozen (2026-04-11) [0 matched - 纯IT/工程岗非目标]
- [x] SunLife — Code Frozen (2026-04-11) [3 matched: AI Product Owner P0/100, AI Technical Lead P1/85, AI Innovator P1/80]
- [x] AIA — Code Frozen (2026-04-11) [3 matched P1]
- [x] HSBC — Code Frozen (2026-04-10) [1 matched: MANAGER INSURANCE INSIGHTS PP1/75]
- [x] Hays — Code Frozen (2026-04-09) [6 matched]
- [x] Citi — Code Frozen (2026-04-10) [7 jobs, 0 matched - all scoring 70]
- [x] IBM — Code Frozen (2026-04-09) [5 matched - P2 threshold 70]
- [x] Randstad — Code Frozen (2026-04-09) [3 matched]
- [x] **KPMG** — Code Frozen (2026-04-10) [1 matched: Director Finance Transformation PP1/75]
- [x] OCBC — Code Frozen (2026-04-12) [2 matched: 12 raw → 2 matched (P1×2)]
- [x] CNCB — Code Frozen (2026-04-12) [2 matched: 62 raw → 2 matched (P1×2)]
- [x] Prudential — Code Frozen (2026-04-12)
- [x] EY — Code Frozen (2026-04-12) [已验证，结果正确]
- [x] Manulife — Code Frozen (2026-04-12) [已验证，结果正确]
- [x] 目录整理：归档31个旧版扫描器 + 23个调试文件
- [x] 新增 scanner_schedule.json, scanner_status.md, merge_results.py
- [x] 历史31个JSON → 合并 → HK_AI_Jobs_All.xlsx（140行）
- [x] Git 首次提交 + scan_strategies.py 全面更新（61个URL）
- [x] 关键词统一：63个扫描器全部改为 KEYWORDS = ["AI"]
- [x] openclaw cron jobs 清理：删除历史错误的「每日AI热点毒舌评论」+「AI热搜每日推送」任务
- [x] cron delivery 规范化 (2026-04-29)：修复 scan_pccw/ubs/axa/sc 的 delivery 从字符串→对象，补充缺失 accountId

---

## 🔵 定期检查（周期性）

### ✅ FWD/SunLife cron 已正常（2026-04-29 17:20 验证）
- scan_fwd_daily: enabled=True, expr='0 12 * * *', nextRun=2026-04-30 12:00 ✅
- scan_sunlife_daily: enabled=True, expr='0 10 * * *', nextRun=2026-04-30 10:00 ✅
- jobs.json 完全干净，无 error state，cron 全部 5 段格式正确

### ⚠️ 今日新发现的问题（已修复）
1. weixin ambiguous account 错误：manulife/macquarie/pccw 的 lastError 已清除
2. jobsdb bad cron：scan_jobsdb_daily 已删除（expr='900' 格式错误）
3. delivery 格式错误：pccw/ubs/axa/sc 的 delivery 是字符串而非对象，已修复

### ✅ 2026-05-07 14:37 心跳修复
- 清理 28Hse 重复任务（52165ba4 残留禁用副本）→ 14 jobs，12 healthy，2 intentionally disabled
- 当前 cron jobs 健康状态：
  - 扫描器 12 个全部 OK（Macquarie/HKJC/HKEX/KPMG/Accenture/PCCW/BOCHK/Insurance×2/Bank×2 + 28Hse）
  - 禁用 2 个（daily-scan-bochk-ubs-axa, AI热搜每日推送 — intentional）

---

## 📝 备注（2026-04-16 更新）

**Code Freeze: 31/30 已完成**

**待处理（需用户提供验证URL）：**
- Indeed, jobsdb: 反爬/登录限制
- Michael Page: 历史有数据，需验证URL

**已跳过（无公开搜索页）：** Robert Walters, PERSOL, JobsDB, Adecco, Captar Partners, ConnectedGroup, Seamatch, Ambition

**待验证（无用户URL，暂无计划）：** BOCHK ✅, Zurich ✅, PCCW ✅, Accenture ✅, UBS ✅, BEA ✅, CICC ✅, PwC ✅, HSBC ✅, Goldman Sachs, Macquarie, McKinsey, BNP Paribas, AA香港机场, HKJC, CLP中电, Cathay Pacific, Swire Properties, ZA Bank, 富邦银行, 港灯, 南商NCB, 招银国际, 海通证券, 华润香港, 新鸿基地产, 中信国际

- [x] **CLP** — ✅ Plan C+X+Excel+LLM修复完成 (2026-05-05) [get_jd_from_url + extract_jd_summary(use_llm=True)]
- [x] **hkpc** — ✅ Code Frozen (2026-05-04) [24 raw / 1 matched: P1x1 Consultant Intelligent Automation System (80)] ⭐ Taleo SSR + --no-sandbox launch
- [x] **scan_consultant_daily_1** — ✅ 已完成 (2026-05-04) [加入 scan_ey.py，定时任务现运行 KPMG+Accenture+EY，每天21:25执行]