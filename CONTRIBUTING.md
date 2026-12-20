# 贡献指南（Contributing）

感谢你为西浦同学分享复习资料！整个流程只需要 3 步。

## 1. 准备你的复习 HTML

- 推荐制作成**单文件 `index.html`**（CSS 和 JS 内联，数学公式可用 KaTeX / MathJax CDN），确保在浏览器里直接打开就能正常显示。
- **合规要求**：只放二次整理后的知识点、公式总结、解题套路、自制例题与互动卡片；**不要**直接粘贴老师原始 PPT 截图、官方试题原卷 PDF 或个人作业答案。

## 2. 放入对应目录并登记

1. 将你的文件放到对应路径：
   ```text
   schools/<学院简称>/<年级>/<课程代码>/index.html
   ```
   例如：`schools/AIAT/Year3/COS205/index.html`。
2. 在根目录的 `courses.js` 数组中添加一条记录：
   ```js
   {
     school: "AIAT",
     year: "Year3",
     code: "COS205",
     title: "Signals, Systems and Information Theory",
     summary: "L1-L11 知识点速览、公式表、Quiz 考点与解题思路。",
     path: "schools/AIAT/Year3/COS205/index.html",
     status: "ready", // "ready" 或 "wip"
     updated: "2026-12"
   }
   ```
3. 提交 Pull Request 即可。如果不熟悉 Git，也可以直接开一个 Issue 附上你的 `index.html` 和课程信息，由维护者帮你合入。

---

## 附：用 AI 生成单文件复习 HTML 的 Prompt 模板

你可以把自己的 Lecture、Tutorial、Quiz 笔记喂给 AI，再附上这段指令：

```text
请根据我提供的课程资料（Lecture、Tutorial、Quiz 笔记等），生成一份用于期末复习的单文件交互式 HTML（index.html）。

要求：
1. 所有样式和脚本内联在一个 index.html 中（数学公式使用 KaTeX CDN 渲染，代码高亮可选）。
2. 结构清晰：左侧或顶部有章节目录导航，支持关键词搜索和「展开/收起答案」。
3. 内容以「考试实战」为导向：
   - 每章提炼核心概念、关键公式（注明符号含义与适用条件）、高频考点与常见坑点；
   - 给出典型题型的标准化解题步骤（不要照搬原卷原题，而是提炼方法与自拟变式例题）；
   - 附一份「考前速查 Cheat Sheet」和交互式自测卡片（点击翻面/显示解析）。
4. 排版简洁现代，兼顾电脑端和手机端阅读体验，适合打印或直接浏览器复习。
```
