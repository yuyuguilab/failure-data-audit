[English](README.md) | **简体中文**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23355929.svg)](https://doi.org/10.5281/zenodo.23355929)

# 成功给方向，失败给精度：大模型训练中失败数据的结构化审计

**余玉桂**（余玉桂战略研究室）

**[阅读中文版论文 (PDF)](paper_zh.pdf) · [English paper](paper.pdf) · [编码手册](docs-codebook.md)**

[AGI 人本拟合论](https://github.com/yuyuguilab/practice-fitting-theory)纲领中失败数据论述的证据基础。当前大模型的训练流水线几乎完全建立在“成功”之上：拒绝采样微调只保留验证通过的轨迹，蒸馏只发布通过的 rollout，偏好优化把失败压缩成偏好对的被拒绝侧。而独立证据（困难负样本对比学习、过程监督错误标注、错误-修正微调如 LEMA）一致表明：显式标注并加以反思的失败数据，恰好改进当前模型最弱的两个维度——**泛化与校准**。

本文对**两个层级共 33 个单元**进行审计（公开训练数据集与开源配方 28 个 + 2026 年五家前沿流水线：GPT-6 Astra、Claude Opus 5.5、GLM-5.3、MiMo-V2.6、DeepSeek-V4.1-Flash），使用五级序数生命周期编码：**L0 丢弃 / L1 影子 / L2 瞬时 / L3 组件 / L4 一等公民**（定位+归因+反思三要素规模化）。

## 核心发现

1. **L4 层空缺：0/33。** 无任何已披露的流水线把失败数据当作方法论级的一等资产，也无任何前沿实验室公开失败标注数据集（前沿开放性 0/5）。
2. **主流开源配方垫底**：0/15 达到 L3 或以上；SFT 层 7/7 纯 L0（丢弃）。
3. **2026 前沿出现代际转变**：4/5 达到 L3（序数中位数 L1→L3）。DeepSeek-V4.1-Flash（员工提交失败案例→系统性失败重放环境→定向 RL，且进入能力域）与 MiMo-V2.6（奖励作弊失败→保留原错误的反思-修正数据）最接近 L4。
4. **失败信号载体正在迁移**：从偏好对（主流配方 6/15；前沿机制 0/14）迁移到 RL 环境与审计回路。

文末给出失败数据一等公民化路线图：采集协议、有害样本清洗、“错误类型+根因+修正”三元数据模式、开放失败语料建议。

**信度**：预注册盲法重编码（分层 20% 样本：语料 A 六单元＋一条完整前沿＋同一脉络下三个文献单元；全新独立 AI 编码者，种子 20261121）在 74 个判定上取得原始一致率 0.838、Cohen's κ = 0.818（门槛 0.70；主码单独 0.900/0.841）。数据与计算脚本：`analysis/kappa_recoding_v1.json`。

## 编译

```bash
cd analysis && python3 coding_data.py   # 从内嵌编码记录重建全部表格与图
tectonic paper.tex                      # 重编译英文 PDF
tectonic paper_zh.tex                   # 重编译中文 PDF
```

`analysis/coding_data.py` 中每条编码决策都附支撑引句、来源 URL 与置信度分级（一手/转引）。所有结论限定于*已披露实践*：未披露 ≠ 不存在。

## 版本

```
paper.pdf / paper_zh.pdf      # 英文/中文论文（编译产物）
paper.tex / paper_zh.tex      # LaTeX 源码
paper.bbl / references.bib    # 45 条参考文献
04_manuscript.md              # 英文版（Markdown）
04_manuscript_zh.md           # 中文版（Markdown）
docs-codebook.md              # 审计协议 + L0-L4 编码手册
figures/                      # 图 1 生命周期框架、图 2 分布对比
analysis/coding_data.py       # 全部 44 条机制级编码记录 + 可复现表格/图表
analysis/output/              # CSV 编码表
```

## 引用

```bibtex
@article{yu2026failuredata,
  title   = {Success Provides Direction, Failure Provides Precision:
             A Structured Audit of Failure Data in LLM Training},
  author  = {Yugui Yu},
  journal = {Zenodo},
  year    = {2026},
  doi     = {10.5281/zenodo.23355929},
  url     = {https://doi.org/10.5281/zenodo.23355929}
}
```

## 同纲领论文

本审计是两项后续研究的证据基础：AGI 人本拟合论（human-referential fitting theory）（[概念 DOI 10.5281/zenodo.23391808](https://doi.org/10.5281/zenodo.23391808)，[GitHub](https://github.com/yuyuguilab/practice-fitting-theory)）与实践拟合数据方法论（[GitHub](https://github.com/yuyuguilab/practice-fitting-methodology)）。

## 许可

- **代码**（`analysis/`）：MIT
- **论文、编码手册、图表与编码数据**：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## 联系方式

余玉桂 · 余玉桂战略研究室 · they4897@gmail.com
