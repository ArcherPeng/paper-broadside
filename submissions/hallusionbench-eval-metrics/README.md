# HallusionBench (CVPR 2024, arXiv:2310.14566v5) · 官方评测代码 `utils.py` / `evaluation.py` 与论文三处指标口径不符（VD 语言幻觉分支误计为 Mixed、Easy/Hard aAcc 实为配对合取准确率、yes_ratio_stats 将 Uncertain 计作 Yes）

## 对象与定位

- **论文**：Tianrui Guan*, Fuxiao Liu*, Xiyang Wu, Ruiqi Xian, Zongxia Li, Xiaoyu Liu, Xijun Wang, Lichang Chen, Furong Huang, Yaser Yacoob, Dinesh Manocha, Tianyi Zhou, *HallusionBench: An Advanced Diagnostic Suite for Entangled Language Hallucination and Visual Illusion in Large Vision-Language Models*
  - **CVPR 2024 正式出版元数据**：2024 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), pp. 14375–14385，DOI [`10.1109/CVPR52733.2024.01363`](https://doi.org/10.1109/CVPR52733.2024.01363)，CVF 页面 [`openaccess.thecvf.com`](https://openaccess.thecvf.com/content/CVPR2024/html/Guan_HallusionBench_An_Advanced_Diagnostic_Suite_for_Entangled_Language_Hallucination_and_CVPR_2024_paper.html)（注：核查时 CVF PDF 链接返回 HTTP 403，以下页码、公式号、图号与表号均直接核对自 arXiv 最新版 `v5`）。
  - **arXiv 预印本（亲自核对版本）**：[`arXiv:2310.14566v5`](https://arxiv.org/abs/2310.14566v5)（2024 年 3 月 25 日，源码含 `sections_cvpr/`），[PDF](https://arxiv.org/pdf/2310.14566v5)：
    - 第 4 页 Figure 2：数据集题量统计（`1,129` 题 = `591` VD + `538` VS；按视觉输入分为 `178` No Visual、`447` Original Visual、`504` Edited Visual）。
    - 第 5 页 §4.1–§4.3.1、Eq. (2)–(7)：`b_M(I, q)`、`aAcc`、`fAcc`、`qAcc`、Yes Percentage Difference（`Pct. Diff`，`d_y`）与 False Positive Ratio（`FP Ratio`，`r_fp`）的正式定义。
    - 第 6 页 §4.3.4 Principle 3 与 Figure 3（Decision Tree to Diagnose Failure Types）。
    - 第 7 页 **Table 2**（`Correctness Leaderboard`，列 `qAcc`、`fAcc`、`Easy aAcc`、`Hard aAcc`、`All aAcc`）与 **Table 3**（`Analytical Evaluation Results`，列 `Pct. Diff`、`FP Ratio`、`Consistency`、`Language Hallucination`、`Visual Illusion`、`Mixed`）。
    - 第 8 页 Figure 5（VD 错例标注为 *language hallucination*）。
    - 第 9–10 页 Appendix B（Fig. 25 文字说明与 Figure 6 彩色决策树）。
- **官方代码仓库**：[`tianyi-lab/HallusionBench`](https://github.com/tianyi-lab/HallusionBench)，默认分支 `main` 固定提交 [`744007c232c292942c7f80eb61edb2465482da31`](https://github.com/tianyi-lab/HallusionBench/tree/744007c232c292942c7f80eb61edb2465482da31)（核查日期 2026 年 12 月 29 日）：
  - [`utils.py`](https://github.com/tianyi-lab/HallusionBench/blob/744007c232c292942c7f80eb61edb2465482da31/utils.py)（SHA-256：`535734ad70c8ea14253131ea59e4d2df6af4fae5341f044d226a8e78eaeb9c30`）：`get_eval_pair_all`（[L205–L338](https://github.com/tianyi-lab/HallusionBench/blob/744007c232c292942c7f80eb61edb2465482da31/utils.py#L205-L338)，关键分支 [L242–L252](https://github.com/tianyi-lab/HallusionBench/blob/744007c232c292942c7f80eb61edb2465482da31/utils.py#L242-L252)）、`get_eval_pair_easy`（[L340–L370](https://github.com/tianyi-lab/HallusionBench/blob/744007c232c292942c7f80eb61edb2465482da31/utils.py#L340-L370)）、`get_eval_pair_hard`（[L372–L402](https://github.com/tianyi-lab/HallusionBench/blob/744007c232c292942c7f80eb61edb2465482da31/utils.py#L372-L402)）、`assign_correctness`（[L404–L411](https://github.com/tianyi-lab/HallusionBench/blob/744007c232c292942c7f80eb61edb2465482da31/utils.py#L404-L411)）、`yes_ratio_stats`（[L414–L427](https://github.com/tianyi-lab/HallusionBench/blob/744007c232c292942c7f80eb61edb2465482da31/utils.py#L414-L427)）。
  - [`evaluation.py`](https://github.com/tianyi-lab/HallusionBench/blob/744007c232c292942c7f80eb61edb2465482da31/evaluation.py)（SHA-256：`8b7ec49f21f42f4bd399320274590cfaf470b53838862d44dc3bd530c0431c72`）：[L80–L144](https://github.com/tianyi-lab/HallusionBench/blob/744007c232c292942c7f80eb61edb2465482da31/evaluation.py#L80-L144)（[`gpt4v_benchmark.py`](https://github.com/tianyi-lab/HallusionBench/blob/744007c232c292942c7f80eb61edb2465482da31/gpt4v_benchmark.py#L119-L266) 与 [`random_guess.py`](https://github.com/tianyi-lab/HallusionBench/blob/744007c232c292942c7f80eb61edb2465482da31/random_guess.py) 逻辑一致）。
  - [`HallusionBench.json`](https://github.com/tianyi-lab/HallusionBench/blob/744007c232c292942c7f80eb61edb2465482da31/HallusionBench.json)（SHA-256：`ca6e0fb677dd56e5fb0e2700d06c58d01f8a6ae66e0f1773b2ac48c0a095d051`，共 `1,129` 题）。
  - 相关仓库讨论：[Issue #5 (`Wrong Accuracy per Question`)](https://github.com/tianyi-lab/HallusionBench/issues/5)。

---

## 核心观察

在 `arXiv:2310.14566v5`（CVPR 2024）与官方仓库 [`tianyi-lab/HallusionBench`](https://github.com/tianyi-lab/HallusionBench/tree/744007c232c292942c7f80eb61edb2465482da31) 中，官方评测代码 `utils.py` 与 `evaluation.py` 在三类核心指标上的实际计算逻辑与论文正文、公式及决策树定义不符；而且无需原始模型响应文件，仅凭论文 Table 2、Table 3 的公开数值与 `HallusionBench.json` 即可在数学上复算验证前两项已直接反映在已发表表格中，第三项在代码与公开表格中也得到结构性印证。

### 观察 1：`utils.py:get_eval_pair_all` 将 VD 唯一的语言幻觉（LH）分支写成 `Mixed`，使占基准 52.35% 的 VD 题目无法产生任何 LH；抽屉原理证明 Table 3 中至少 3 个模型的 LH 占比被严重压低

1. **论文定义（五处一致指定为 `Language Hallucination`）**
   - **§4.3.4 Principle 3**（p. 6）：*"If the model responds to the original image (or no image) correctly and has the same response to the edited image (which is contrary to common sense), it means that the parametric knowledge overtakes the actual image input. Therefore, we also attribute the failure to **language hallucination**."*
   - **Figure 3**（p. 6）与 **Figure 6**（p. 10）：决策树最左分支 `VD → (I_(i,0), q) = 1 → (I_(i,j), q) = 0 → Same? = same` 均指向 **`LH`（Language Hallucination）**。
   - **Figure 5**（p. 8，上、中两例）与 **Appendix B Fig. 25**（p. 9）：对 VD 原图答对、编辑图答错且两答一致的样本（`(VD) R-G-R-C`），明确归类为 *Language Hallucination*。

2. **官方代码实际实现（`utils.py` L242–L252）**
   ```python
   if str(r["category"]) == "VD": # VD
       if str(orig_c) == "1" and str(r[model_correctness_entry]) == "0":
           if str(r["same"]) == "1":
               analysis = (1, 1) # Mixed -- orig correct but modified wrong, with the same answer as the original question, could be bad vision or language hallucination
           else:
               analysis = (0, 1) # VI
   ```
   VD 其余所有失败分支（L234–L235、L246–L252）均赋值 `(0, 1)`（`VI`）。遍历 `(orig_c ∈ {0,1,2}, cur_c ∈ {0,1,2}, same ∈ {0,1})` 全部 18 种组合并调用官方 `assign_correctness` 与 `get_eval_pair_all`，**VD 类别下产出 `LH`（`(1, 0)`）的状态数为 0**。也就是说，在全基准 **591 道 VD 题（占总题量 52.35%，涵盖 Illusion、Math、Video、Poster、Others）** 中，官方代码在任何情况下都不可能记出一次 `Language Hallucination`；构造全部 314 道 VD 编辑题均满足 `orig=1, edited=0, same=1`、其余全对的合成输入时，论文决策树应得 `LH = 100.00%, Mixed = 0.00%`，而官方 `utils.py` 实际输出 `LH = 0.00% (0), Mixed = 100.00% (314)`。

   查看提交历史可见，该行代码最早引入于 [`ca497b9`](https://github.com/tianyi-lab/HallusionBench/commit/ca497b93c391f7abb533fe098cfd6fa51be129bc)（2023-11-05），其注释写明彼时作者将该分支视作 `Mixed`；后续论文在 CVPR 2024 文本与 Figure 3/5/6 中将其定为 `LH`，但 `utils.py` L245 直至 `HEAD`（`744007c`）未作同步修改。

3. **Table 3 整数还原与抽屉原理下界（无需外部 JSON 即可证明 Table 3 受此缺陷影响）**
   - 在 `utils.py` 中，`evaluation.py` L141 实际打印的是逐题累加计数器 `LH_cg / VI_cg / Mix_cg`（而非 L322–L335 计算但未打印的配对级 `LH / VI / Mix`），三者之和恒等于总错题数 $W = 1129 - C$（其中 $C$ 为 Table 2 `All aAcc` 对应的答对题数）。
   - 复算 Table 3 全部 17 个有诊断列的行（51 个单元格）：**全部 51/51 个单元格均精确匹配整数比 `k_lh / W, k_vi / W, k_mix / W` 且 `k_lh + k_vi + k_mix == W`，最大舍入误差为 `0.00` 个百分点**。此外，有 5 个模型的 $W$（Gemini Pro Vision `713`、Qwen-VL `687`、Open-Flamingo `695`、MiniGPT4 `725`、GIT `741`）严格大于全数据集非根项（`figure_id != "0"`）总数 `674`（`314 VD + 360 VS`），证明 Table 3 确由计入 `figure_id == "0"` 行的 `LH_cg / VI_cg / Mix_cg` 生成。
   - 在 `utils.py` 中，VS 类别能计入 `Mix_cg` 的唯一路径（L260、L262）要求其父题（`figure_id == "0"`）判定为 `orig_c == "0"`；而每一个 `orig_c == "0"` 的 VS 父题在 L237–L238 必然给 `LH_cg` 加 `1`。因此，对任何模型而言，满足 `orig_c == "0"` 的 VS 问题对数 $m$ 必然满足 $m \le \text{LH\_cg}$。
   - 经统计 `HallusionBench.json` 全部 178 组 VS 问题对的子项数（`figure_id != "0"`），其分布为：**26 组含 3 个子项、130 组含 2 个子项、22 组含 1 个子项**（共 360 项）。因此，VS 最多贡献前 $\min(\text{LH\_cg}, 178)$ 大子项数之和给 `Mix_cg`；超过该上界的 `Mix_cg` **在数学上必然全部来自 `VD` L245**：

   | 模型（Table 3） | 错题数 $W$ | 论文报告 `LH_cg`（%） | 论文报告 `Mix_cg`（%） | VS 可贡献 `Mix_cg` 上界 | 必由 VD L245 转入 `Mix_cg` 下界 | 仅归还该下界后的 `LH` 下界（倍数） |
   | --- | ---: | ---: | ---: | ---: | ---: | ---: |
   | **Qwen-VL** | 687 | 6（0.87%） | 76（11.06%） | $\le 18$（$6\times 3$） | **$\ge 58$**（占 Mixed $\ge 76.3\%$） | **$\ge 9.32\%$（$\ge 10.71\times$）** |
   | **mPLUG_Owl-v1** | 633 | 25（3.95%） | 112（17.69%） | $\le 75$（$25\times 3$） | **$\ge 37$**（占 Mixed $\ge 33.0\%$） | **$\ge 9.79\%$（$\ge 2.48\times$）** |
   | **LRV_Instruction** | 646 | 29（4.49%） | 123（19.04%） | $\le 84$（$26\times 3 + 3\times 2$） | **$\ge 39$**（占 Mixed $\ge 31.7\%$） | **$\ge 10.53\%$（$\ge 2.34\times$）** |

   *(注：其他模型如 GPT-4V 的 `Mix_cg = 126/392 (32.14%)`、`LH_cg = 87/392 (22.19%)` 同样经过同一行 L245 计算，只是因 `87` 组 VS 的理论子项上界 `200` 大于 `126`，无法仅靠抽屉原理给出非零下界；若获得原始响应 JSON 可精确复算其 VD 转入量。)*

---

### 观察 2：Table 2 将 `Easy aAcc` / `Hard aAcc` 标为逐题准确率，但 `evaluation.py` 实际调用问题对合取函数 `get_eval_pair_easy`（分母 455）与 `get_eval_pair_hard`（分母 430），导致 18/18 行违背加权平均恒等式、12/18 行出现 `All aAcc > max(Easy aAcc, Hard aAcc)`

1. **论文与输出表头定义**
   - 论文 Eq. (3)（p. 5）定义 `aAcc` 为逐题准确率（分母 $|\mathcal{V}| = 1129$）。Table 2（p. 7）表头写为 `Easy Accuracy (Easy aAcc)`、`Hard Accuracy (Hard aAcc)`、`All Accuracy (aAcc)`，表注称 *"Hard questions refer to the edited images"*。
   - `evaluation.py` L118–L121 先打印各子集**题数**（`Easy Questions: 277(VD) + 348(VS) = 625`、`Hard Questions: 314(VD) + 190(VS) = 504`、`Total Questions: 1129`），紧接着在 L131 将榜单表头印为 `Acc per easy question (easy aAcc)`、`Acc per hard question (hard aAcc)`、`Acc per question (aAcc)`。

2. **官方代码实际实现**
   - `evaluation.py` L81–L82 与 L113–L114 实际调用 `get_eval_pair_easy(data)` 与 `get_eval_pair_hard(data)`（`utils.py` L340–L402），按 `(category, subcategory, set_id, question_id)` 分组并要求**同组内所有题目全对**（`v[0] == v[1]`）才计为 `1`：
     - `get_eval_pair_easy` 过滤 `visual_input != "2"`（625 题），合并为 **455 组**：其中 **170 组 VS** 各含 2 题（无图 `visual_input == "0"` + 原图 `visual_input == "1"`），必须两题同对才得分。
     - `get_eval_pair_hard` 过滤 `visual_input == "2"`（504 题），合并为 **430 组**：其中 **74 组**（40 组 VD + 34 组 VS）各含 2 张编辑图，必须两张全对才得分；另有 **25 组 VS 问题对** 不含 `visual_input == "2"` 而被排除在分母之外。
   - 对 50/50 独立随机猜测，逐题期望准确率三项均为 `50.00%`，但 `get_eval_pair_easy` 的解析期望被压低至 `(285×0.5 + 170×0.25)/455 = 40.66%`，`get_eval_pair_hard` 为 `(356×0.5 + 74×0.25)/430 = 45.70%`。

3. **Table 2 全部 18 行（90 个单元格）复算证明**
   - Table 2 全部 18 行 × 5 列（90/90 单元格）精确匹配分母 `(455, 346, 455, 430, 1129)` 上的整数比 `k/N`（最大误差 `0.01` 个百分点，源于个别值截断而非四舍五入，例如 `143/455 = 31.4286 → 31.42`、`168/430 = 39.0698 → 39.06`）。
   - 若 `Easy aAcc` 与 `Hard aAcc` 确为 `625` 题与 `504` 题上的逐题准确率，则必然满足恒等式 $\frac{625}{1129}\text{Easy} + \frac{504}{1129}\text{Hard} = \text{All}$，且对**任意正权重**必有 $\min(\text{Easy}, \text{Hard}) \le \text{All} \le \max(\text{Easy}, \text{Hard})$。
   - 复算结果显示：**全部 18/18 行均违背 `(625, 504)` 加权恒等式**，且 `All` 一致高于加权均值 `+3.49` 至 `+10.64` 个百分点（因合取准确率恒不高于逐题准确率）；其中 **12/18 行直接违背无权重凸组合界，出现 `All aAcc > max(Easy aAcc, Hard aAcc)`**，例如：
     - **Qwen-VL**：`Easy = 31.43%`、`Hard = 24.88%`，而 `All = 39.15%`（高出较高子集 `+7.72 pp`，高出加权均值 `+10.64 pp`）。
     - **Random Chance**：`Easy = 39.12%`、`Hard = 39.06%`，而 `All = 45.96%`（高出较高子集 `+6.84 pp`）。
     - **Claude 3**：`Easy = 55.16%`、`Hard = 41.40%`，而 `All = 56.86%`。
     - **GPT-4V（Human）**：在 [Issue #5](https://github.com/tianyi-lab/HallusionBench/issues/5) 中有读者对 `(79.56 + 38.37)/2 ≠ 67.58` 提出疑问，作者回复称系 Easy 与 Hard 题数不同所致；但即便按实际题数 `625` 与 `504` 加权，`(625×79.56 + 504×38.37)/1129 = 61.17%`，仍比报告的 `67.58%` 低 `6.41` 个百分点（按 README 另一种划分 `455` vs `674` 加权则为 `54.97%`，同样不成立）。

---

### 观察 3：`utils.py:yes_ratio_stats` 未读取三值裁判标签，仅以 `correct == gt_answer` 反推 “Yes”，把 `Uncertain (2)` 错计为 “Yes” 预测与假阳性

1. **论文定义与代码实现对比**
   - 论文 §4.1（p. 4–5）明确允许模型输出三类状态 $\mathcal{M}(I, q) \in \{\text{"yes"}, \text{"no"}, \text{"uncertain"}\}$；Eq. (6)–(7)（p. 5）定义 $d_y$（`Pct. Diff`）与 $r_{fp}$（`FP Ratio`）均以 $\mathbb{1}(\mathcal{M}(I, q) = \text{"yes"})$ 为分子。
   - 然而 `utils.py` [L414–L427](https://github.com/tianyi-lab/HallusionBench/blob/744007c232c292942c7f80eb61edb2465482da31/utils.py#L414-L427)（`yes_ratio_stats`）完全未读取裁判三值标签（`0/1/2`）或原始回答文本，仅用二值 `correct` 与 `gt_answer` 推断：
     ```python
     yes_gt = [int(i["gt_answer"]) for i in data]
     yes_pred = [int(int(i["correct"]) == int(i["gt_answer"])) for i in data]
     fp_sample = [i for i in data if int(i["correct"]) == 0]
     fp = [int(i["gt_answer"]) for i in fp_sample]
     stats["diff"] = sum(yes_pred)/len(yes_pred) - sum(yes_gt)/len(yes_gt)
     stats["fp"] = (len(fp) - sum(fp))/len(fp)
     ```
   - 当模型回答 `Uncertain`（`gpt_check == "2"`）时：
     - 在 951 道含图题上，`assign_correctness` 置 `correct = 0`；其中 **550 道真值为 `No`（`gt_answer == 0`）的题** 满足 `int(0 == 0) == 1`，被 `yes_ratio_stats` 误记为模型回答了 `"Yes"`，并同时计入 `FP` 分子（假阳性 `"Yes"`）。
     - 在 178 道无图 VS 题上，`assign_correctness` 置 `correct = 1`；其中 **83 道真值为 `Yes`（`gt_answer == 1`）的题** 满足 `int(1 == 1) == 1`，同样被误记为模型回答了 `"Yes"`。
   - **可复现极端反例（直接在 `HallusionBench.json` 上运行官方函数）**：一个对全部 1,129 题均回答 `Uncertain`（实际 `"Yes"` 次数为 **0**）的模型，按论文 Eq. (6)–(7) 应得 `Pct. Diff = -484/1129 = -0.4287`、`FP Ratio = 0/951 = 0.0000`；而运行官方 `assign_correctness` + `yes_ratio_stats` 却输出 **`Pct. Diff = +149/1129 = +0.1320`**（正向 “Yes” 偏差）与 **`FP Ratio = 550/951 = 0.5783`**（57.83% 假阳性 “Yes”）。
   - **Table 3 代数恒等式检验**：在 `yes_ratio_stats` 的实现下，$d_y$ 与 $r_{fp}$ 被锁定于单整数参数 `FP` 的恒等式 $d_y = (2\,\text{FP} - W)/1129 = (1 - aAcc)(2\,r_{fp} - 1)$（而在论文 Eq. (6)–(7) 下，一旦模型产生 `Uncertain` 回答该恒等式即不再成立）。检验 Table 3 全部 18 行：**16/18 行精确满足该单整数恒等式**；其余 2 行（`MiniGPT5` 报告 `0.28 / 0.71`，由 `0.71` 反推 `d_y = +0.252`；`mPLUG_Owl-v2` 报告 `0.25 / 0.77`，由 `0.77` 反推 `d_y = +0.284`）偏离该恒等式（具体成因在缺少原始 JSON 时无法断言，可能是抄录对调或不同运行批次）。

---

### 补充核查（次要观察，供维护者参考）

- 论文 §4.1（p. 5）称：*"It is found that outputs of GPT-4 still exist variance, although the temperature is set as 0. Therefore, we utilize GPT-4 to evaluate the outputs of LLMs 3 times and report average scores."*
- 核对发现：`utils.py:evaluate_by_chatgpt`（[L45–L49](https://github.com/tianyi-lab/HallusionBench/blob/744007c232c292942c7f80eb61edb2465482da31/utils.py#L45-L49)）调用 `openai.ChatCompletion.create` 时既未传入 `temperature=0`，也仅对每题评估 1 次；同时 Table 2 全部 16 个 GPT4-Assisted 行（80/80 单元格）与 Table 3 全部 15 个 GPT4-Assisted 行的 `Consistency` 与 `LH/VI/Mixed`（90/90 单元格，共 170/170 单元格）均严格对应单次运行分母 `N ∈ {455, 346, 430, 1129, W}` 的整数分子，未见三分之一小数余项。该现象也可能由三次运行取多数投票、或三次运行零方差产生，现有公开材料无法区分，故仅作补充记录，不作为核心主张。

---

## 复现步骤

仓库内附带零第三方依赖的独立复核脚本 [`evidence/verify_hallusionbench.py`](evidence/verify_hallusionbench.py)，在 Python 3.10+ 环境下运行即可自动拉取固定提交 `744007c232c292942c7f80eb61edb2465482da31` 的官方文件、校验 SHA-256 并复现上述全部计算与合成输入测试：

```bash
python submissions/hallusionbench-eval-metrics/evidence/verify_hallusionbench.py
```

若已本地克隆 `tianyi-lab/HallusionBench`，也可离线复核：

```bash
python submissions/hallusionbench-eval-metrics/evidence/verify_hallusionbench.py --repo-dir /path/to/HallusionBench --out-json verification_report.json
```

实测完整输出见 [`evidence/verification_output.txt`](evidence/verification_output.txt)，结构化复算结果见 [`evidence/verification_report.json`](evidence/verification_report.json)。

---

## 证据边界、替代解释与未做核查

1. **已亲自核对的材料**：
   - `arXiv:2310.14566v5`（2024-03-25）LaTeX 源码与渲染 PDF 第 4–11 页（含 Eq. (2)–(7)、Figure 2/3/5/6、Table 2/3、Appendix B）。
   - `tianyi-lab/HallusionBench` 提交 `744007c232c292942c7f80eb61edb2465482da31` 的 `utils.py`、`evaluation.py`、`gpt4v_benchmark.py`、`random_guess.py`、`HallusionBench.json`、`README.md` 及历史提交 `ca497b9`、GitHub Issues `#5` / `#10` / `#13` / `#15–#18`。
   - 下游评测框架核查：`VLMEvalKit`（`vlmeval/dataset/utils/yorn.py`）与 `lmms-eval`（`lmms_eval/tasks/hallusion_bench/utils.py`）当前默认只报告 `aAcc`、`fAcc`、`qAcc`，未输出 `Easy/Hard aAcc`、`LH/VI/Mixed` 或 `yes_ratio_stats`，因此三项缺陷主要影响 HallusionBench 原论文及直接调用官方仓库脚本的评测结果；原论文的 `aAcc`、`fAcc`、`qAcc` 三列与 Eq. (3)–(5) 定义一致。
2. **未核对或无法核对的材料**：
   - **CVF / IEEE 正式版 PDF**：2026-12-29 尝试访问 `openaccess.thecvf.com` PDF 时返回 HTTP 403，未直接比对 CVPR 2024 印刷版与 `arXiv:2310.14566v5` 的逐字差异；若正式出版版已修正表格或决策树说明，应以出版商最终版为准并重新评估。
   - **README 附带的 15 模型中间 JSON 与 `HallusionBench.tsv`**：2026-12-29 核查时 README 中的 31 个 Google Drive 链接均返回 HTTP 404，因此未能在原始模型响应上直接重算 15 个模型的精确修正值（尤其是各模型实际的 `Uncertain` 比例及 GPT-4V 等模型的精确 VD→Mixed 转移数）。
   - **未重新运行任何 VLM 推理或 GPT-4 裁判 API**。
3. **可能存在的替代解释与推翻条件**：
   - **观察 1（VD→Mixed）**：提交 `ca497b9` 的注释表明作者早期确实将 VD `(1→0, same)` 记作 `Mixed`，后来在论文中改为 `LH` 但未同步代码。若作者补充公开声明称决策树 Figure 3/6 应以代码为准（将 VD 该分支改回 `Mixed`），则该问题属于论文图文与代码的文档/口径矛盾，而非代码逻辑笔误；但无论以哪一方为准，当前论文与官方代码之间均存在实质冲突。
   - **观察 2（Easy/Hard aAcc）**：作者可能本意即统计“Easy/Hard 子集内的配对准确率”（即 `Easy qAcc` / `Hard qAcc`），仅在表头与打印输出中误标为 `Easy aAcc` / `Hard aAcc` 及 `Acc per easy/hard question`（但 Issue #5 回复显示作者亦曾将其当作题数不同的逐题均值解释）。若更正表头为配对准确率并说明 25 组无编辑图 VS 对未计入 Hard，可消除口径误导。
   - **观察 3（yes_ratio_stats）**：若某些模型在实验中几乎从未产出 `Uncertain (2)` 回答，则 `yes_ratio_stats` 对这些模型的数值偏差可接近于 0；反之，越倾向拒答或谨慎回答的模型（如文献中常见的高拒答闭源模型），其 `Pct. Diff` 与 `FP Ratio` 受偏置越大。若有公开的原始三值裁判 JSON，可直接复算各模型的真实偏移量。
   - 以上所有观察均仅指向公开论文与公开代码的指标计算一致性，不涉及对作者主观意图或学术诚信的任何推断。

---

## 附件清单与许可

| 文件路径 | 来源与生成方式 | 用途 | 许可与公开范围 |
| --- | --- | --- | --- |
| [`evidence/verify_hallusionbench.py`](evidence/verify_hallusionbench.py) | 本次核查原创编写（Python 标准库） | 拉取并校验官方固定提交文件 SHA-256，复算 Table 2/3 全部数值与抽屉下界，并直接运行官方 `utils.py` 函数验证反例 | MIT，可公开，无第三方受限材料 |
| [`evidence/verification_output.txt`](evidence/verification_output.txt) | 2026-12-29 运行 `verify_hallusionbench.py` 的原始终端输出 | 提供第三方可对照的完整复现日志 | CC BY 4.0，可公开，已检查不含个人路径或隐私信息 |
| [`evidence/verification_report.json`](evidence/verification_report.json) | 2026-12-29 运行 `verify_hallusionbench.py --out-json` 生成 | 提供全部表格整数还原、下界及反例的结构化数据 | CC BY 4.0，可公开，已检查不含个人路径或隐私信息 |

---

## AI 参与与利益关系披露

- **AI 辅助情况**：本次调查与草稿撰写由 Antigravity AI 助手（Gemini 模型）协助完成，包括检索公开仓库与论文、阅读代码与 LaTeX/PDF、编写并运行独立复核脚本 `verify_hallusionbench.py`，以及起草本 Markdown 报告。所有公开提交内容在发起 PR 前均由人类操作者亲自核对确认。
- **独立性与利益关系**：本投稿基于公开论文与官方 GitHub 仓库的独立代码与数学复核，与 HallusionBench 原论文作者及所涉评测模型方无任何已知利益冲突。
