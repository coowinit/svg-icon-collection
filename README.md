# SVG Icon Collection

[![最新版本](https://img.shields.io/github/v/release/coowinit/svg-icon-collection)](https://github.com/coowinit/svg-icon-collection/releases/latest) [![最近提交](https://img.shields.io/github/last-commit/coowinit/svg-icon-collection)](https://github.com/coowinit/svg-icon-collection/commits/main/)

![SVG 文件 360](https://img.shields.io/badge/SVG-360-2459C4) ![圆形旗标 249](https://img.shields.io/badge/Circle_Flags-249-087F73) ![品牌链接 23](https://img.shields.io/badge/Brand_links-23-6849A8)

[打开图标收藏页](https://coowinit.github.io/svg-icon-collection/) · [下载最新版本](https://github.com/coowinit/svg-icon-collection/releases/latest) · [在线许可说明](https://coowinit.github.io/svg-icon-collection/notices.html) · [国家和地区对照表](flags.csv) · [更新记录](CHANGELOG.md) · [贡献指南](CONTRIBUTING.md)

为网页设计和前端开发整理的 SVG 素材库。按名称、关键词或国家代码查找图标，预览后可直接下载原始 SVG。页面使用 HTML、CSS 和原生 JavaScript，无需构建或安装依赖。

## 馆藏概览

| 类型 | 文件数 | 示例 |
| --- | ---: | --- |
| 国家和地区圆形旗标 | 249 | [flag-us.svg](icons/flag-us.svg) |
| 通用及功能图标 | 111 | [home.svg](icons/home.svg) · [cart-shopping-solid.svg](icons/cart-shopping-solid.svg) |
| **合计** | **360** | [查看全部文件](icons/) |

统计按文件计数。「其他图标」有 111 个文件。展开「品牌资源导航」可访问 23 个品牌网站或指南，链接不计入下载数量。

## 快速查找

1. 选择「全部」「国家和地区」或「其他图标」。
2. 按 `/` 聚焦搜索框，输入中英文名称、文件名或关键词。搜索框内按 `Esc` 可清空关键词并退出输入，当前分类会保留。
3. 点击卡片下方的「下载」，保存对应 SVG 文件。使用前请查看下方的来源与许可说明。

| 想找的图标 | 建议范围 | 输入示例 |
| --- | --- | --- |
| 英国旗标 | 国家和地区 | `GB`、`GBR`、`英国` |
| 美国旗标 | 国家和地区 | `US`、`USA`、`United States` |
| 购物车的不同样式 | 其他图标 | `购物车`、`cart-shopping` |

**按代码精确查找时，请先选「国家和地区」。** 在此范围内，匹配到两位或三位代码时优先显示对应旗标。未匹配到代码时按普通关键词搜索。「全部」范围使用包含匹配，短词可能命中多个文件。

## 全球圆形旗标

[flags.csv](flags.csv) 收录 ISO 3166-1 的 249 个国家和地区，列出两位代码、三位代码、中英文名称、文件名及逐项来源。部分地区共用同一旗帜，仍分别保留文件，方便按代码调用。

按 `flag-{两位小写代码}.svg` 拼接路径。例如英国使用 `flag-gb.svg`。如果手中是三位代码 `GBR`，先查对照表转换为 `GB`。语言代码与国家代码含义不同，网站语言选择器应按目标地区指定旗标。

## 购物车样式

搜索 `cart-shopping` 可对比[线框](icons/cart-shopping-regular.svg)和[实心](icons/cart-shopping-solid.svg)两种样式，分别对应 Tabler 的 `outline/shopping-cart.svg` 和 `filled/shopping-cart.svg`。两者均使用 24 × 24 画布与 `currentColor`。旧路径 [cart.svg](icons/cart.svg) 与线框版内容相同，保留它以兼容已有引用。

## 网页使用示例

将所需文件复制到网页同级的 `icons/` 目录。独立传达信息的图标可用 `alt` 标明含义，旁边已有同义文字时可使用空的 `alt`，避免屏幕阅读器重复朗读。

```html
<img src="icons/flag-us.svg" width="24" height="24" alt="美国">
<span><img class="svg-icon" src="icons/home.svg" alt=""> 首页</span>
```

```css
.svg-icon {
  width: 1em;
  height: 1em;
  vertical-align: -0.125em;
  object-fit: contain;
}
```

### 调整图标颜色

Tabler 图标通过 `currentColor` 设置描边或填充色。要让图标跟随按钮文字变色，可将 SVG 源码直接放入 HTML。下面以首页图标为例，复制 [home.svg](icons/home.svg) 的完整内容，替换示例中的注释，并保留文件内的许可声明。

```html
<button class="home-button" type="button">
  <span aria-hidden="true">
    <!-- 在这里粘贴 home.svg 的完整源码 -->
  </span>
  首页
</button>
```

```css
.home-button {
  color: #2459c4;
}

.home-button:hover,
.home-button:focus-visible {
  color: #163b87;
}

.home-button svg {
  width: 1em;
  height: 1em;
  vertical-align: -0.125em;
}
```

通过 `<img>` 引用外部 SVG 时，图形通常不会继承父元素的 `color`。彩色旗标建议使用 `<img>` 展示并保留原始配色。

## 本地预览与部署

下载仓库压缩包并解压，或运行以下命令克隆仓库。

```bash
git clone https://github.com/coowinit/svg-icon-collection.git
cd svg-icon-collection
```

直接打开根目录的 `index.html` 即可预览。若浏览器限制本地下载，且电脑已安装 Python 3，可在仓库根目录运行 `python -m http.server 8000 --bind 127.0.0.1`，然后访问 [本地预览页](http://127.0.0.1:8000/)。

使用 GitHub Pages 发布时，在 **Settings → Pages → Build and deployment** 选择 **Deploy from a branch**，指定 `main` 和 `/(root)` 后保存。

## 图标来源与许可

当前收录的 **360 个 SVG 文件**分别来自 Circle Flags 和 Tabler Icons，两个上游项目均采用 MIT 许可。每个 SVG 文件都内嵌了对应的版权声明和许可全文。复制、修改或分发图标时，请保留这些声明，尤其要注意 SVG 压缩工具是否会删除注释。

上述许可说明适用于相应的 SVG 素材。仓库中的 HTML、CSS 和 JavaScript 代码需另行确认授权范围。使用国旗、徽记等特殊标识时，还应核对使用地区及具体场景的适用规定。

| 素材 | 来源与使用说明 |
| --- | --- |
| 圆形旗标 | [Circle Flags 2.8.3](https://www.npmjs.com/package/circle-flags/v/2.8.3) · Copyright (c) 2026 HatScripts。原图重命名并加入许可注释，分发时保留[版权与 MIT 许可全文](LICENSE-CIRCLE-FLAGS.md)。 |
| 通用及功能图标 | [Tabler Icons 3.34.1](https://www.npmjs.com/package/@tabler/icons/v/3.34.1) · Copyright (c) 2020-2024 Paweł Kuna。111 个文件覆盖 110 款图形，详见[逐项来源](tabler.csv)及[MIT 许可全文](LICENSE-TABLER.txt)。 |

详见 [第三方声明](THIRD_PARTY_NOTICES.md) 和 [在线许可说明](https://coowinit.github.io/svg-icon-collection/notices.html)。

## 文件索引

| 路径 | 用途 |
| --- | --- |
| [index.html](index.html) · [css/style.css](css/style.css) | 页面结构与响应式样式 |
| [js/icons.js](js/icons.js) · [js/app.js](js/app.js) | 图标清单及筛选、搜索、下载逻辑 |
| [icons/](icons/) | SVG 原文件 |
| [flags.csv](flags.csv) · [LICENSE-CIRCLE-FLAGS.md](LICENSE-CIRCLE-FLAGS.md) | 旗标对照表与许可 |
| [tabler.csv](tabler.csv) · [LICENSE-TABLER.txt](LICENSE-TABLER.txt) | 通用图标的上游文件映射与许可 |
| [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) · [notices.html](notices.html) | 第三方素材署名、历史来源记录及许可页面源码 |
| [BRAND_SOURCES.md](BRAND_SOURCES.md) | 品牌资源导航 |
| [README.md](README.md) · [CHANGELOG.md](CHANGELOG.md) · [CONTRIBUTING.md](CONTRIBUTING.md) | 使用说明、更新历史与维护流程 |

新增、替换或删除图标前，请参阅[贡献指南](CONTRIBUTING.md)，同步更新清单、来源记录和数量统计。
