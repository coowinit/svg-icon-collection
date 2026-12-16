# 贡献与维护指南

[返回首页](README.md) · [更新记录](CHANGELOG.md)

图库由 [SVG 文件](icons/) 和 [ICONS 清单](js/icons.js) 共同维护。只复制文件不会自动生成卡片，只添加清单记录则会产生缺图。

## 1. 选择名称与样式

先搜索现有清单，确认是否已有相同用途、品牌或地区的图标。文件名使用小写英文字母、数字和短横线，扩展名统一为 `.svg`。

| 类型 | 示例 | 约定 |
| --- | --- | --- |
| 国家和地区 | `flag-gb.svg` | 使用 ISO 3166-1 两位代码。`flag-` 前缀控制页面分类，仅用于旗标。 |
| 品牌资源 | 外部文字链接 | 更新首页导航和品牌资源表，勿加入品牌 SVG。 |
| 通用图标 | `home.svg` | 用简短的功能名称。新绘制的线性图标可参考 [home.svg](icons/home.svg) 的 24 × 24 画布、1.8 描边及圆角端点。 |
| 同一图标的变体 | `cart-shopping-regular.svg`、`cart-shopping-solid.svg` | 使用相同主名称，后缀区分样式。 |

已有文件可能被外部项目引用。更新同一图标时优先保留文件名，确需改名或删除时在更新记录中写明旧路径和替代路径。

## 2. 核对来源与 SVG 内容

Tabler 图标的来源 URL 需包含正确的样式目录（`outline` 或 `filled`）。`cart.svg` 和 `cart-shopping-regular.svg` 是同图形的兼容路径，更新时请同步检查。Tabler 图标同步更新 [tabler.csv](tabler.csv)。保留文件内许可，核对 [第三方声明](THIRD_PARTY_NOTICES.md) 和 [页面说明](notices.html)。

- 确认来源条款允许公开提供 SVG 原文件下载。记录文件名、作者或项目、原始链接、获取日期、版本和许可，保留适用的署名及许可声明。来源不明的文件先暂缓收录。
- 品牌外链同步更新 [BRAND_SOURCES.md](BRAND_SOURCES.md)。旗标同步更新 [flags.csv](flags.csv)，升级素材版本时核对来源链接、[许可文件](LICENSE-CIRCLE-FLAGS.md) 和 README。
- 其他第三方素材在 README 的来源表中补充记录。修改原图时说明改动。如需保留版权注释，优化工具不得删除这些注释。
- 检查 SVG 能独立打开，具备正确的 `viewBox`。排除脚本、事件属性、外部资源依赖和不明嵌入内容。保留内部遮罩、渐变和裁剪路径所需的引用。

可从 [Lucide](https://lucide.dev/icons/)、[Tabler](https://tabler.io/icons)、[Bootstrap Icons](https://icons.getbootstrap.com/)、[Heroicons](https://heroicons.com/)、[Remix Icon](https://remixicon.com/) 和 [Simple Icons](https://simpleicons.org/) 查找素材。收录前核对所用版本和具体文件的条款。

## 3. 同步页面清单

将 SVG 放入 `icons/`，在 `js/icons.js` 的 `ICONS` 数组中添加对象。相邻对象用逗号分隔。以下为格式示例。

```js
{
  "file": "example-icon.svg",
  "name": "Example Icon",
  "keywords": "示例 图标 example sample"
}
```

- `file` 只填写文件名，大小写及扩展名与磁盘文件一致。
- `name` 是卡片显示名称。`keywords` 用单个英文空格分隔中英文关键词和常用别名。
- 删除时同步移除文件、清单记录和相关表格条目。保留历史变更记录。

### 旗标字段顺序

当前 [搜索逻辑](js/app.js) 读取 `keywords` 的第 2、3 个词作为代码，鼠标悬停提示取第 1 个词。请保持前三项依次为**中文名称、两位代码、三位代码**。别名放在后面，前三项之间不要加入多余空格。

```js
{
  "file": "flag-us.svg",
  "name": "United States",
  "keywords": "美国 us USA flag country 国旗 圆形 旗帜 America 美利坚合众国"
}
```

这是现有条目，请勿重复添加。对照表使用 `ISO2, ISO3, 中文, English, File, Source` 六列。多个地区共用同一图案时，保留各自的代码文件。

## 4. 验证变更

在仓库根目录打开 `index.html`，按以下清单复核。

- [ ] 新增图标可预览，下载文件名正确，下载后的 SVG 可独立打开。
- [ ] 中文、英文、文件名均能检索到目标图标。「国家和地区」中输入 `GB` 和 `GBR` 均能找到英国旗标。
- [ ] 检查三个分类的数量、空结果提示及 `/`、`Esc` 快捷键。
- [ ] 更新 README 徽章、分类数量、总数和相关示例。新增或移除旗标时核对 CSV 行数。
- [ ] 若静态站仍加载旧清单，检查 `index.html` 中对应资源的 `?v=` 缓存版本。
- [ ] 在 [CHANGELOG.md](CHANGELOG.md) 的「未发布」下记录变化。发布时移入对应日期，注明有影响的文件路径变更。

### 可选的清单检查

已安装 Node.js 时，在仓库根目录运行 `node`，再粘贴以下代码。它会检查重复登记、缺失文件和未登记文件，并输出统计。此检查只读取本地文件。

```js
{
  const fs = require('node:fs');
  const vm = require('node:vm');
  const source = fs.readFileSync('js/icons.js', 'utf8');
  const items = vm.runInNewContext(source + '\nICONS', {}, { timeout: 1000 });
  const files = fs.readdirSync('icons').filter(f => /\.svg$/i.test(f));
  const names = items.map(item => item.file);
  const registered = new Set(names);
  const disk = new Set(files);
  const flags = files.filter(f => f.startsWith('flag-')).length;
  const brands = files.filter(f => f.startsWith('brand-')).length;
  console.log({
    total: files.length, flags, brands, other: files.length - flags - brands,
    duplicates: names.filter((f, i) => names.indexOf(f) !== i),
    missing: names.filter(f => !disk.has(f)),
    unregistered: files.filter(f => !registered.has(f))
  });
}
```

最后三个数组应为空。统计中的 `other` 表示通用及功能图标，当前版本的 `brands` 应为 0。

## 5. 提交

按变更目的组织提交，确保同一批素材、清单和来源记录一起提交。建议用 `feat:` 标记新增功能或素材，`fix:` 标记修复，`docs:` 标记纯文档更新。提交前检查差异，避免夹带临时文件和无关格式改动。
