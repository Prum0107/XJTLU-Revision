# XJTLU Revision

西交利物浦大学（XJTLU）开源课程期末复习导航站——以**单文件交互式 HTML** 为载体，按 **年份 → 学院 → 年级 → 课程** 组织，支持通过 GitHub Pages 直接在浏览器中打开复习。

## 目录结构

```text
XJTLU-Revision/
├── index.html                  # 总导航页（支持按年份、学院、年级筛选与课程搜索）
├── courses.js                  # 课程索引清单
├── CONTRIBUTING.md             # 投稿指南 & AI 生成复习 HTML 的 Prompt 模板
└── <年份>/                     # 例如 2026, 2027（应对每年的课改与考纲变化）
    └── <学院简称>/             # 例如 AIAT, SAT, IBSS, HSS, ...
        └── <年级>/             # Year1 / Year2 / Year3 / Year4 / PG
            └── <课程代码>/     # 例如 ADS205, COS205
                └── index.html  # 单文件复习页面
```

### 目录划分约定

- **年份放最前（如 `2026/`）**：每年课程大纲、授课老师或考核形式可能发生课改，按年份作为顶层目录可以清晰区分不同届的版本，避免旧版内容误导新生。
- **学院 → 年级 → 课程代码**：避免按专业划分导致公共课重复，年级与 XJTLU 课程编号规则天然对应：

- `Year1`：`0xx` 课程
- `Year2`：`1xx` 课程
- `Year3`：`2xx` 课程（如 `ADS205`、`COS205`）
- `Year4`：`3xx` 课程
- `PG`：研究生 `4xx` 课程

跨年级选修课统一放在课程编号对应的主修年级下，首页搜索可直接按课程号直达。

### 学院目录对照表（2026）

所有学院及 `Year1`–`Year4`、`PG` 子目录已在 `2026/` 下预建完成，贡献者可直接把 `<课程代码>/index.html` 放入对应目录提 PR：

| 目录简称 | 英文全称 | 中文名称 / 覆盖范围 |
| :--- | :--- | :--- |
| `AIAT` | Academy of Artificial Intelligence and Advanced Technology | 人工智能与先进技术学院 |
| `IBSS` | International Business School Suzhou | 西浦国际商学院 |
| `SMP` | School of Mathematics and Physics | 数学物理学院 |
| `AoLNS` | Academy of Life and Natural Sciences | 生命与自然科学学院（含原 Science / 药学院） |
| `DES` | Design School | 设计学院 |
| `HSS` | School of Humanities and Social Sciences | 人文社科学院 |
| `AFCT` | Academy of Film and Creative Technology | 影视与创意科技学院 |
| `AFE` | Academy of Future Education | 未来教育学院 |
| `XEC` | XJTLU Entrepreneur College (Taicang) | 西浦创业家学院·太仓（CHIPS / IFB / IME / IoT / Robotics / EEH） |
| `JITRI` | XJTLU-JITRI Academy of Industrial Technology | 西浦-集萃学院 |
| `GCLH` | Global Cultures and Languages Hub | 全球文化与语言中心（EAP / 语言与跨文化课） |
| `General` | General & Cross-School Modules | 全校公共课与跨学院通识课（中国文化 / 体育等） |

## 版权与学术诚信声明

为了保护所有贡献者与社区的长期安全，本仓库**仅收录原创或二次整理的复习网页（HTML）**：

- **请勿上传**：教师原始 Lecture/Tutorial PPT 或 PDF、官方 Past Paper / Quiz 原卷与官方答案、个人作业/实验报告/课程设计源码。
- **欢迎提交**：结合课件与笔记二次总结的知识点梳理、公式速查、解题思路与方法论、常见易错点、自制交互式练习页。

如本仓库中任何内容无意侵犯了版权，请提交 Issue，我们会第一时间核实并移除。

## 如何贡献

欢迎所有西浦同学把自己的复习 HTML 放进来！你可以用自己的 AI 工具整理资料生成单文件 `index.html`，然后提交 Pull Request。详细步骤与现成的 AI Prompt 模板见 [CONTRIBUTING.md](./CONTRIBUTING.md)。
