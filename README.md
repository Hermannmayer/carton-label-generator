# 箱唛标签生成器 (Carton Label Generator)

出口外箱唛头（箱唛）标签在线生成工具。输入纸箱尺寸和唛头信息，自动生成 4 格横向排列的标签 SVG/PDF。

## 功能特点

- **真实比例** — 面板宽度按箱长/箱宽 1:1 比例，高度按箱高
- **多规格管理** — 同时管理多个不同尺寸的箱子规格
- **混箱支持** — 一个纸箱内装多款产品时，侧唛自动多行排列
- **EAN-13 条码** — 输入条码号自动生成标准条码
- **实时预览** — 缩放/滚动查看 SVG 预览
- **导出格式** — SVG（Illustrator 可编辑）/ PDF（1:1 尺寸）
- **本地保存** — 浏览器 localStorage 保存历史记录

## 使用方法

1. 直接打开 `index.html` 即可使用（或部署到任意静态服务器）
2. 填写箱规（长/宽/高）和箱唛信息
3. 右侧实时预览标签效果
4. 下载 SVG 或 PDF

### 标签布局

四个面板横向排列，对应纸箱四个面：
- 面板 1、3（正唛）：品牌菱形 + CTN NO + MADE IN CHINA
- 面板 2、4（侧唛）：产品简笔画 + 条码后4位 + 信息表格

## 技术栈

纯前端，无服务器依赖：
- SVG 矢量图形（原生 JavaScript 生成）
- [jsPDF](https://github.com/parallax/jsPDF) + [svg2pdf.js](https://github.com/yWorks/svg2pdf.js) — PDF 导出
- [JsBarcode](https://github.com/lindell/JsBarcode) — EAN-13 条码生成

## 文件结构

```
箱唛生成器/
├── index.html      # 唯一文件（含全部 HTML/CSS/JS）
└── README.md
```

## 许可证

MIT
