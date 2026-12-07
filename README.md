# 企业级 AI FDE 实战全量百科｜Enterprise AI FDE Field Guide

> 一份面向企业级 AI 落地的 **FDE（Forward Deployed Engineer，前线部署工程师）** 全量实战知识库：涵盖商业本质、谈钱定价、客户筛选红线、生产级防幻觉架构、组织防吃灰制度与 6 位一线实践者深度 Q&A。

- **在线交互百科白板（GitHub Pages）**：https://kevincc12578-design.github.io/fde-playbook/
- **在线一屏总图（支持画笔批注 / 全屏）**：https://kevincc12578-design.github.io/fde-playbook/overview.html
- **在线 21 页手绘白板 PPT**：https://kevincc12578-design.github.io/fde-playbook/slides.html
- **开箱即用离线压缩包（免 Git 一键下载解压双击即看）**：[Releases v1.0.0](https://github.com/kevincc12578-design/fde-playbook/releases/latest)
- **核心信源**：2026-12-05 何境舟（[@hejingzhouai](https://x.com/hejingzhouai)）× 陈大黄（[@realchendahuang](https://x.com/realchendahuang)）× KOSX（[@KOSX_ai](https://x.com/KOSX_ai)）X Space 闭门深谈（总时长 `01:58:20`，540+ 实时在线，4.9 万字精校）

---

## 一屏看穿全局（4K 手绘白板总图）

> 点击图片可查看原尺寸 4K 无损大图（[assets/fde-overview-4k.png](assets/fde-overview-4k.png)）。

![企业级 AI FDE 实战一屏总图](assets/fde-overview-4k.png)

---

## 仓库资产总览

| 路径 | 内容说明 |
| :--- | :--- |
| [docs/index.html](docs/index.html) | **交互式全量百科白板**（离线单文件，零外部依赖）：含 8 大展区、30 条带时间戳原声金句、20 个行业术语、三大定价锚点速算器、客户四不接红绿灯打分器、5 套一键复制实战剧本、221 条精校逐字稿秒搜 |
| [docs/overview.html](docs/overview.html) | **一屏架构总图交互网页**（支持 `D` 画笔 / `F` 全屏 / `H` 隐栏 / `P` 打印） |
| [docs/slides.html](docs/slides.html) | **21 页手绘白板演示 PPT**（支持键盘翻页、适合团队内训与分享演示） |
| [assets/fde-overview-4k.png](assets/fde-overview-4k.png) | **4K 一屏总图 PNG**（1.29 MB，适合直接保存、打印或团队内部分享） |
| [FDE实战全量整理_何境舟XSpace.md](FDE实战全量整理_何境舟XSpace.md) | **全量精编长文版**（含 L0→L2 骨相矩阵、完整时间轴、6 大模块深度拆解与原声金句索引） |
| [encyclopedia/volumes/](encyclopedia/volumes/) | **四大专题全量分卷 Markdown**（本质与商业演进 / 谈钱定价与筛客 / 生产防幻觉与组织制度 / 6 位现场 Q&A 与生态索引） |
| [encyclopedia/data/](encyclopedia/data/) | **四份结构化 JSON 数据**（便于二次检索、RAG 导入或可视化分析） |
| [transcripts/space_1lgKLLvWkKzEeW_clean.md](transcripts/space_1lgKLLvWkKzEeW_clean.md) | **完整 4.9 万字精校逐字稿**（带说话人分离与精确时间戳，另附 `.srt` 字幕） |
| [notes/background_context.md](notes/background_context.md) | **会前 X 评论区征集问题与覆盖对照存档** |

---

## 本地离线使用

无需任何运行环境，直接克隆或下载本仓库后双击即可在浏览器离线打开：

```bash
git clone https://github.com/kevincc12578-design/fde-playbook.git
# 双击打开 docs/index.html（全量交互百科白板）或 docs/overview.html（一屏总图）
```

---

## 核心框架速览

1. **本体与能力排序**：代码能力在 AI 时代排最末；FDE 核心在于把传统 ERP 割裂的「销售 / 售前 / 交付 / 研发」重新粘合，按 **商业 ROI 识别 > 业务访谈与制度转化 > CS 架构认知 > 编码实现** 排序。
2. **商业演进三步飞轮**：告别易沦为“保姆 + 兔死狗烹”的纯月包模式，改走 **两阶段企业内训（消抵触） → 实战驻场陪跑（跨死循环） → 垂类行业套件（跨客户复用）**。
3. **谈钱与定价铁律**：严禁当面秀 Vibe Coding；按 **市场锚点法（对标金蝶/用友/鼎捷 50 万 / 150 万）**、**业务结果对赌法（30% 省钱分润逼出一口价）** 或 **人天兜底（3–5 千/人天）** 报价，首款锁定 60–70%，严守客户“四不接”红线。
4. **生产级防幻觉与防吃灰**：走 **非标数据治理 → Harness 收紧动作边界 → 确定性脚本执行（AI 定期维护）** 三段架构；基层不做自由对话框而做“批奏章式”审批，老板端放开 AI 每日全盘扫风险；以 **「AI 审计会」** 嵌入周会月会查 PR 根治“三周吃灰”。

---

## 致谢与版权声明

- 本仓库为 2026-12-05 公开 X Space 直播的个人听后笔记整理、结构化拆解与交互白板呈现，仅用于学习交流。
- 直播中的实战案例、方法论与口述观点版权归原主讲嘉宾 **何境舟（`@hejingzhouai`）**、主持人 **陈大黄（`@realchendahuang`）**、主办方 **KOSX（`@KOSX_ai`）** 及各位连麦嘉宾所有。
- 交互白板页面与结构化整理框架采用 MIT 协议开源；若原嘉宾或主办方对公开整理内容有任何修改或下架建议，欢迎提 Issue 或通过 X（[@wangkevin12578](https://x.com/wangkevin12578)）联系，第一时间响应处理。
