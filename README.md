<h1 align="center">左英右中 · 出版级双语对照 PDF 排版引擎（Bilingual Book PDF Skill）</h1>

<p align="center">
  <strong>把任意英文原版书或长文稿，一键翻译并排版成「左页英文原著 · 右页中文精译」的可直接打印双语对照 PDF</strong>
</p>

<p align="center">
  严格跨页段落级对齐 · 镜像装订留白（A5 / B5）· 动态双语目录与书签 · 自动双面打印补页 · 打印版 + 对页预览版双输出
</p>

<p align="center">
  <a href="README_EN.md">
    <img src="https://img.shields.io/badge/Docs-English%20Version-111113?style=for-the-badge" alt="English Version" />
  </a>
  <a href="https://github.com/chao-bro0104/bilingual-book-pdf-skill/stargazers">
    <img src="https://img.shields.io/github/stars/chao-bro0104/bilingual-book-pdf-skill?style=for-the-badge&color=f59e0b" alt="GitHub Stars" />
  </a>
  <img src="https://img.shields.io/badge/Python-3.9+-2563eb?style=for-the-badge" alt="Python 3.9+" />
  <img src="https://img.shields.io/badge/Output-A5%20%7C%20B5%20Print%20Ready-10b981?style=for-the-badge" alt="Print Ready" />
</p>

---

## 为什么要做这个工具？

读英文原版书最折磨人的体验只有两个：
1. **用沉浸式翻译直接导双语电子书**：中英上下混排视觉割裂，或者翻着翻着左右页早就错位三四段，根本没法像实体双语书一样对照精读；
2. **想打印出来做纸质批注**：普通 PDF 没有奇偶页镜像装订边，打出来装订后内侧字全被夹进书脊里，页眉页码也是乱的。

**Bilingual Book PDF Skill** 直接把实体出版排版规范搬进本地自动化渲染：通过无头 Chrome DOM 逐块实测中英文真实高度，保证**每一组对开页（左页英文、右页中文）严格以同一段起止、零裁切、零错页**，导出来拿去打印店装订就能直接当实体双语书读。

---

## 核心特性

- **实体书奇偶页规范**：第 1 页为极简右页（Recto）扉页；此后每一组对开页严格遵守 **偶数页在左（英文原版）、奇数页在右（中文文学精译）**。
- **镜像装订留白与页眉页码**：A5 默认内侧装订边 `21mm`、外侧切口 `15mm`、上下 `17mm`（同步支持 B5），页眉与外侧页码自动左右镜像，打印装订不压字。
- **零错位跨页排版 + 自适应行距平衡**：排版前在无头 Chrome DOM 中精确测量每段渲染高度，带标题防孤行保护；当右页中文略长时自动微调左页英文行距，左右页面视觉自然平衡。
- **双遍历动态双语目录 + PDF 书签**：自动回填每一章/节准确的左英/右中起始页码，并写入可点击的 PDF 大纲书签。
- **双面打印直接可用**：末尾页数为奇数时自动补齐一张空白反面页，防止打印店装订错位。
- **一次输出双版本**：
  - `<slug>_Bilingual_Print.pdf`：A5（`148×210mm`）或 B5（`176×250mm`）单页版，直接发打印店双面打印装订；
  - `<slug>_Bilingual_SpreadPreview.pdf`：矢量级双页对开预览版（左英 | 右中），适合平板 / 电脑直接精读与人工抽检。

---

## 3 分钟快速上手

### 第一步：安装 Skill

```bash
# Antigravity 全局路径
git clone https://github.com/chao-bro0104/bilingual-book-pdf-skill ~/.gemini/config/skills/bilingual-book-pdf

# 或跨 Agent 通用路径
git clone https://github.com/chao-bro0104/bilingual-book-pdf-skill ~/.agents/skills/bilingual-book-pdf
```

### 第二步：准备本地依赖

- **Python 3.9+**
- Python 依赖：`playwright`、`pymupdf`（`fitz`）
- 本机安装 Google Chrome / Chromium，以及中文字体（如 `Songti SC` / `STSong` / `Noto Serif CJK SC`）

### 第三步：对话直接触发（或用 CLI）

在新对话里丢入英文书稿（`.txt` / `.md`），直接说：
- `用 bilingual-book-pdf 把这本英文书做成左英右中的可打印双语 PDF，先出一个 Demo 看看`

<details>
<summary>点击展开命令行（CLI）直接调用方式与目录结构</summary>

```bash
# 1. 校验译文覆盖率、类型、中文比例与术语表
python3 ~/.gemini/config/skills/bilingual-book-pdf/scripts/validate_translations.py \
  --book data/book_structure.json \
  --trans-dir data/translated

# 2. 渲染打印版 PDF 与双页对开预览版 PDF
python3 ~/.gemini/config/skills/bilingual-book-pdf/scripts/render_bilingual_book.py \
  --book data/book_structure.json \
  --trans-dir data/translated \
  --out-dir output \
  --size a5
```

```text
bilingual-book-pdf/
├── SKILL.md                              # 核心 Agent 翻译与排版工作流指令
├── README.md                             # 中文文档（当前文件）
├── README_EN.md                          # 英文原版文档
├── docs/assets/                          # 联系方式二维码素材
├── references/
│   ├── schema_and_parser_guide.md        # book_structure.json 结构与脚注清洗规范
│   └── translation_style_guide.md        # 文学级英译中风格与并行翻译子 Agent 指南
└── scripts/
    ├── validate_translations.py          # 译文质量与完整性校验 CLI
    └── render_bilingual_book.py          # 双遍历 Playwright + PyMuPDF 排版渲染 CLI
```

</details>

---

## 交流反馈 & 联系作者（超哥 AI）

如果这套双语排书工具帮你顺利啃下了英文原著，欢迎点亮右上角 **Star ⭐** 支持持续维护。

我在日常持续开源 **AI 个人提效 Skill、私人定制播客与中小企业 AI 落地工具**，欢迎扫码交流使用心得或探讨 AI 工作流落地：

<table align="center">
  <tr>
    <td align="center" width="270">
      <img src="docs/assets/wechat-qr.png" alt="超哥个人微信 acg0401" width="200" /><br />
      <strong>超哥个人微信（微信号：<code>acg0401</code>）</strong><br />
      <sub>加微信请备注 <code>双语书</code> 或 <code>GitHub</code> 优先通过</sub>
    </td>
    <td align="center" width="270">
      <img src="docs/assets/mp-qr.png" alt="微信公众号：超哥AI企服提效" width="200" /><br />
      <strong>微信公众号：<code>超哥AI企服提效</code></strong><br />
      <sub>分享 AI 开源工具拆解、个人提效与企业落地实战复盘</sub>
    </td>
  </tr>
</table>
