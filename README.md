# BOM 差异对比器 · bom-diff

拖两个版本的 BOM 文件进来，自动告诉你**哪颗料新增了、哪颗删了、哪个用量变了、哪个涨价了**。

纯前端单页，零后端、零上传、零安装。打开就能用。

![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![No Dependencies](https://img.shields.io/badge/dependencies-0-00A870)
![License](https://img.shields.io/badge/license-MIT-blue)
![Offline](https://img.shields.io/badge/offline-ready-165DFF)

---

## 为什么写这个

改一版 BOM，评审会上被问「这版和上版差哪儿了」，然后开始两个人对着两个 Excel 一行行找——

眼睛会花，手会抖，漏一行就是一次返工。

这个小工具就是干一件事：把两份 BOM 丢进去，秒出变更清单，能导出 CSV 贴进评审记录。

## 功能

- **自动识别表头**：不要求固定的列名和列顺序，中英文表头都能认（物料编码 / 料号 / Item No / 编码……）
- **自动识别表头行**：前面有标题行、合并单元格也不影响，会自己往下找真正的表头
- **五类变更**：新增 / 删除 / 数量变更 / 单价变更 / 信息变更（名称、规格、单位）
- **列映射可改**：认错了随时手动指到正确的列，结果实时重算
- **多工作表切换**：一个 Excel 里有多个 Sheet，可以指定读哪个
- **筛选 + 搜索 + 分页**：几千行 BOM 也不卡
- **导出 CSV**：UTF-8 BOM 编码，Excel 打开中文不乱码
- **一键复制 Markdown 表格**：直接贴进飞书、企微、GitHub Issue、评审记录
- **完全离线**：SheetJS 打包在 `vendor/`，断网也能跑，文件不会离开你的电脑

## 使用

### 在线

**<https://gongxianxin.github.io/bom-diff/>**

打开就能用，不用下载。想试试效果可以拖 `samples/` 里那两个 BOM 文件。

### 本地

```bash
git clone https://github.com/gongxianxin/bom-diff.git
cd bom-diff
# 直接双击 index.html 也行；起个本地服务更稳
npx serve .
```

## 怎么比对

1. 左边拖入**旧版** BOM，右边拖入**新版** BOM
2. 工具自动识别表头并完成比对
3. 结果按「新增 → 删除 → 变更 → 未变」排序，红色行是删掉的，绿色行是新加的
4. 需要交付时点「导出 CSV」或「复制清单」

匹配规则：

- 有物料编码列 → 按**编码**匹配（去空格、忽略大小写）
- 没有编码列 → 按 **名称 + 规格** 组合匹配

数量容差 `1e-6`，单价容差 `0.0001`，避免浮点误差误报。

## 支持的格式

`.xlsx` / `.xls` / `.csv`

CSV 自动识别编码：UTF-8（含 BOM）、UTF-16、GBK 都能正确读取，Excel 直接另存的 CSV 也能用。

## 技术栈

没有技术栈。

一个 `index.html`（HTML + CSS + 原生 JS）+ 一个 SheetJS。没有构建步骤，没有 npm install，没有 node_modules。

## 项目结构

```
bom-diff/
├── index.html                  # 全部逻辑都在这里
├── vendor/
│   └── xlsx.full.min.js        # SheetJS，本地化避免 CDN 挂掉
├── samples/
│   ├── BOM_旧版.csv
│   └── BOM_新版.csv            # 拿这两个文件可以直接试
└── .github/
    └── ISSUE_TEMPLATE/         # Issue 模板
```

## 路线图

- [ ] 支持三版以上对比
- [ ] 变更汇总按「父件 / 层级」分组
- [ ] 导出带样式的 Excel（而不只是 CSV）
- [ ] 变更前后差异高亮对比视图

有想法直接开 Issue。

如果这个工具帮你省下一次对着两个 Excel 找差异的时间，点个 ⭐ 就够了。

## License

MIT
