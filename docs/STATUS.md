# 项目状态（ai-agent-literacy）

最后更新：2026-12-19（UTC+7）  
当前状态：**暂停中**（按 Alan 2026-12-19 通知，暂归档最新工作记录并清理共享电脑本地目录）

## 基线与发布

- 仓库：`alanxiaofeifei/ai-agent-literacy`（公开）
- 线上地址：https://alanxiaofeifei.github.io/ai-agent-literacy/
- `main` 基线：`2e3469c`（2026-08-23），课程全站知识核实日：`2026-08-22`（未改动）

## 已完成工作

- **M0 第一交付物：2026 年 10 月季度漏审差异报告**
  - 文件：`docs/reviews/2026-10-catchup-diff-report.md`
  - 产出时间：2026-11-30（UTC+7）
  - 执行工具：Codex CLI（`gpt-6.2-astra`，推理深度 `high`，`web_search=live`；首选 Claude Code `claude-opus-5-5` 因 5 小时限额触顶切换）
  - 覆盖范围：共 107 项（产品 56、订阅 8、学习资源 43，中英文均核对）
  - 结果计数：**变更 54 / 未变 23 / 未核实 30**
  - 重点口径核实：
    - Gemini CLI → Antigravity CLI：个人免费 / Google AI Pro / Ultra 自 2026-06-18 起旧 CLI 不再处理请求，新入口为 Antigravity CLI；企业独立合同及部分旧付费密钥另有过渡规则，课程不能写成“所有账号均无法使用旧 CLI”。
    - 待人工核对的一处疑似出处错配：报告第 2 节“Sora 帮助页另载 API 于 09-24 停止”所附链接 slug 为 `winding-down-the-chatgpt-plugins-beta`，进入内容编辑前需先打开该页核对。

## 尚未开始（恢复后待办）

- **M0 收尾**：修改 `QUARTERLY_UPDATE_AGENT_PROMPT.md` 等季度文档，将“直推 `main`”改为“开草稿 PR”，并与分支保护规则对齐；确认 4 项待定问题（唯一调度方、PR 审阅人、8 张订阅卡现价展示策略、首页日期与单卡核实日口径）。
- **M1 双语事实更新**：优先以 Antigravity CLI 迁移与阿里云百炼计费变更打通集中式事实数据链，再补齐其余已核实条目与未核实项台账。
- **M2 构建与 CI**：合并 4 个构建脚本，PR 接入双语/日期/交互校验，GitHub Pages 仅发布 `dist/`。
- **M3 可维护性与演练**：抽取双语共用前端逻辑，完成一次定时研究 → 草稿 PR → 人工合并 → 回读演练。
