# 项目阶段性进展与组员分发清单（Checkpoint 1 — v1.0 评估完成）

- **记录时间**：2026-12-16 20:00（北京时间）
- **当前阶段**：已完成本地仓库基线初始化、四分支隔离建仓、`v1.0` 纯文本 Skill 初版搭建、B 组通用模板与 Q3 概念核对、以及 `v1.0` 隔离环境下 T1–T3 三组真实生成测试与失败分析。
- **正式产出语言约定**：**全英文**（Skill、生成的游戏、评估记录、Q1–Q7 报告均使用英文，完全对齐课程任务书 `Jubensha.md`）。
- **分支防冲突约定**：各分支严格只修改自己负责的目录路径，合并到 `main` 时可实现**零合并冲突**；最终由项目协调人（发起人）在 GitHub 审核 PR 并统一合并。

---

## 一、当前各分支进展快照

| 分支 | 负责人 | 最新提交 | 已完成交付物 | 当前状态 |
|---|---|---|---|---|
| `main` | 协调人 | `544a171` (+ 本进展文档) | 原始课程文档（`Jubensha.md/pdf`、`五天分工与交接.md`、`第五码归队-设定与课程审查.md`）、`.gitignore`、`README.md`、`PROGRESS_CHECKPOINT.md` | 基线就绪，等待各分支 PR 最终合并 |
| `skill-development` | A · 梁竞天 | `34bf3e0` | `submission/skill/duty-rota-jubensha/` 全套 `v1.0` 文件（`SKILL.md`、`references/input-contract.md`、`references/consistency-checklist.md`、`assets/character-booklet-template.md`、`assets/host-guide-template.md`、`assets/clue-card-template.md`） | `v1.0` 已冻版用于首轮测试；待按 F1–F5 升级为 `v2.0` 并撰写 `report/sections/Q1-Q4-Q7.md` |
| `game-design` | B · 崔鉴宇 | `6a0e568` | `design/reusable-templates-draft.md`（通用玩法与防锁死模板建议）、`design/fifth-code-concept-and-playtest.md`（Q3 英文概念与三结局核对） | 前期设计已完成并可交 A 合入；待 `v2.0` 锁定后生成最终游戏并写 `report/sections/Q2-Q3-Q5.md` |
| `evaluation` | C · 邬健烽 | `e201fd2` | `evaluation/test-inputs.md`（T1–T3 合法测试输入）、`evaluation/v1-runs/T1/T2/T3-output.md`（隔离运行原始生成原文）、`evaluation/v1-failure-analysis.md`（含精确引文的 5 类真实失败分析） | `v1.0` 首轮测试与诊断完成；待 `v2.0` 发布后复测 T1–T3、写 `report/sections/Q6.md` 并汇总 `submission/report.md` |
| `evaluation-review` | C 协助人（协调人） | 基于 `main` | 分支已建立，目录归属 `review/` | 待开展 `v1.0` 独立核分、准备隐藏盲测输入 `T4` 并在 `v2.0` 冻结后执行盲测与交付核验 |

---

## 二、已定位的 `v1.0` 真实失败清单（供 A 修订与 Q6 撰写）

三组测试均在**隔离、无工具上下文**中仅凭 `v1.0` Skill 纯文本 + 输入运行，已抓到 5 类可直接写入 Q6 的真实失败证据（详见 `evaluation` 分支的 `evaluation/v1-failure-analysis.md`）：

1. **F1 · 同一角色时间区间重叠（T2 致命逻辑错误）**
   - `T2-output.md` 时间线与角色 2（Elena Rostova）手册均同时写着：`01:10–01:28` 在 B-202 帘后护理病人，又写 `01:26–01:32` 偷溜去 B-209 档案走廊（`01:26–01:28` 两分钟同时身处两地），且 `v1.0` 自检报告错误声称“无重叠”。
2. **F2 · 机关延迟与时间算术矛盾（T2 致命逻辑错误）**
   - `C09` 明确写 `Ext. 4099` 摘机 **3 秒后**自动拨打护士站；但时间线与最终解答写 `01:37` 撞落听筒后，却在 **4 分钟后**的 `01:41` 才响铃。
3. **F3 · 玩家手册剧透与内部线索编号泄露（T1/T2/T3 共性缺陷）**
   - 所有剧本的玩家手册都直接夹带了 DM 内部编号（`C01`、`C08`、`R01`、`R02` 等），直接暴露红鲱鱼；
   - T2 中 Marcus 初始知识直接剧透第 4 轮才会发现的 B-207 纵火原因，Maya 初始知识直接写出了她本该“没意识到”的第 3 轮呼叫转移机关；T1 中 Shen Zhao 初始知识混入了第 1 轮 `22:15` 的未来事件。
4. **F4 · 跨场景人物撞名与套路重复（T2 vs T3 泛化问题）**
   - T2（医院）与 T3（商场）在完全不同设定下撞出了完全相同的全名 `Elena Rostova`，以及高度雷同的 `Marcus Webb / Marcus Cole` 和受害者 `Arthur Bell / Arthur Pendelton`。
5. **F5 · 排版语种混杂与细节模糊（T1）**
   - 英文剧本标题混入中文书名号 `# 《The Fifth Entry on Line 04-00》`；`R02` 烧毁的 12 楼工牌与 `C01` 地下三层仍在线的 `#07-M` 徽章未区分物理狗牌与生物芯片；缺少 B 建议的终局前 DM 报缺核对表。

---

## 三、各组员下一步行动清单（分发即用）

### 1. A · 梁竞天（分支：`skill-development`）
- **Owned Paths**：`submission/skill/duty-rota-jubensha/`、`report/sections/Q1-Q4-Q7.md`
- **下一步任务**：
  1. 结合 `game-design` 分支的 `design/reusable-templates-draft.md` 和 `evaluation` 分支的 `evaluation/v1-failure-analysis.md`（F1–F5），将 Skill 升级至 **`v2.0`**：
     - 新增 `assets/canonical-ledger-template.md`（强制先输出角色时间区间表、机制算术校验、线索依赖与兜底表）；
     - 升级 `references/consistency-checklist.md` 为具体可执行的逐项自查与修复协议（包含区间 `end_i <= start_{i+1}` 核验、机关延迟算术核验、玩家手册严禁出现 `C##/R##` 和未来轮次剧透的清洗门禁）；
     - 在 `SKILL.md` Stage 4 加入反套路命名与设定贴合规则、在 Stage 6 合入终局前 DM 报缺清单与红鲱鱼兼容表。
  2. 核查技术合规红线：`submission/skill/duty-rota-jubensha/` 内**仅允许** `SKILL.md`、`references/`、`assets/`，严禁任何脚本、工具、外链或硬编码《第五码：归队》剧情。
  3. 撰写英文版 `report/sections/Q1-Q4-Q7.md`（含 Q4 流程图与 Q7 逐字段输入合同及完整示例）。

### 2. B · 崔鉴宇（分支：`game-design`）
- **Owned Paths**：`design/`、`submission/final-game/`、`report/sections/Q2-Q3-Q5.md`
- **下一步任务**：
  1. 复核 A 的 `v2.0` 模板合入情况，确认所有通用玩法与防锁死机制到位。
  2. 待 `v2.0` 候选版冻结后，保存最终完整英文输入至 `submission/final-game/final-input.md`。
  3. 用 **`v2.0` 最终版 Skill** 在干净上下文中真实生成完整游戏，原文保存至 `submission/final-game/generated-game.md`（**严禁人工改写正文内容**，只允许纯排版/分节整理）。
  4. 撰写英文版 `report/sections/Q2-Q3-Q5.md`（注意 Q3 首行必须严格写：`Selected Theme Set: 15 — Duty Rota / Unknown Number / One Person Too Many`）。

### 3. C · 邬健烽（分支：`evaluation`）
- **Owned Paths**：`evaluation/`、`report/sections/Q6.md`、`submission/report.md`、`submission/DELIVERY-MANIFEST.md`
- **下一步任务**：
  1. 用 `v2.0` 修订版 Skill 重跑 `evaluation/test-inputs.md` 中的 T1、T2、T3，原样归档至 `evaluation/v2-runs/T1/T2/T3-output.md`。
  2. 对比 `v1.0` 与 `v2.0` 针对 F1–F5 的修复效果，结合 `evaluation-review` 的独立复核记录，撰写英文版 `report/sections/Q6.md`。
  3. 汇总三组章节（`Q1-Q4-Q7` + `Q2-Q3-Q5` + `Q6`）定稿 `submission/report.md`（控制全英文正文在 2,500–4,000 词区间），并生成 `submission/DELIVERY-MANIFEST.md` 三项提交物打包清单。

### 4. C 协助人 / 协调人（分支：`evaluation-review`）
- **Owned Paths**：`review/`
- **下一步任务**：
  1. 独立对照 `Jubensha.md` 第 11 节评分细则，复核 `v1.0` 输出并产出带原文引文的核分差异表 `review/rubric-and-v1-audit.md`。
  2. 在不向 A/B 透露的前提下，准备一份合法但场景/基调大幅不同的隐藏盲测输入 `review/blind-test-T4/blind-input.md`（使用相同第 15 组主题词，例如：5 人、极地科考站或跨夜卧铺列车、黑色幽默/悬疑、高难度、写实/科幻）。
  3. `v2.0` 冻结后，独立完成 `v2.0` 复测核验（`review/v2-recheck-and-diff.md`）、运行盲测 `T4`（`review/blind-test-T4/blind-output.md` 与 `blind-evaluation.md`），以及最终零分红线审计（`review/final-delivery-audit.md`）。
  4. 审核各组员 PR 无误后，统一合并进 `main` 并打包提交。

---

## 四、连接 GitHub 与推送分支步骤

待你在终端完成 `gh auth login` 登录后，可以执行以下命令新建仓库并推送所有分支（或登录完成后直接告诉我，由我自动帮你建仓、推送全部分支并创建对应 PR）：

```powershell
# 1. 登录 GitHub CLI（交互式浏览器授权）
gh auth login

# 2. 在 GitHub 新建仓库并关联 origin，推送 main
gh repo create duty-rota-jubensha-skill --private --source=. --remote=origin --push

# 3. 推送四条分工分支，供组员各自 checkout 开展工作
git push -u origin skill-development game-design evaluation evaluation-review
```
