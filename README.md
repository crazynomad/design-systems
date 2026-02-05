# Design Systems

可复用的设计风格库，用于快速创建一致风格的演示文稿、网页和文档。

## 使用方法

告诉 Claude：
```
使用 design-systems 中的 [主题名] 风格
```

或直接引用 CSS 变量文件：
```html
<link rel="stylesheet" href="themes/[主题名]/variables.css">
```

## 可用主题

### 1. Minimal Edge / 极简先锋

**目录**: `themes/minimal-edge/`

简约而不简单，专业且高效。以纯净的黑白为基调，荧光绿作为点睛之笔。

| 色彩 | HEX | 用途 |
|------|-----|------|
| 墨玉黑 | `#18181b` | 主色、标题 |
| 荧光绿 | `#00ff88` | 强调、交互 |
| 云白 | `#fafafa` | 页面背景 |

**适用场景**：科技公司、互联网产品、现代商务演示

---

### 2. Oddity Archive / 不现实档案馆

**目录**: `themes/oddity-archive/`

FBI机密档案风格，将内容呈现为机密文件，营造神秘、专业、收藏价值的氛围。

| 色彩 | HEX | 用途 |
|------|-----|------|
| Paper | `#F5F0E1` | 牛皮纸背景 |
| Ink | `#1A1A1A` | 深墨文字 |
| Brand Yellow | `#FFE500` | 品牌强调 |
| Stamp Red | `#C41E3A` | 邮戳、警告 |

**视觉特点**：
- 打字机字体 (Special Elite)
- 邮戳徽章系统
- 纸张纹理 + 暗角晕染
- 涂黑文字效果 (Redacted)
- 回形针、咖啡渍装饰

**适用场景**：创意电商、收藏品商店、神秘主题、复古档案风格

---

## 添加新主题

1. 在 `themes/` 下创建新目录
2. 添加 `README.md` 品牌指南
3. 添加 `variables.css` CSS 变量
4. 更新本文档

## 目录结构

```
design-systems/
├── README.md
└── themes/
    ├── minimal-edge/
    │   ├── README.md
    │   ├── variables.css
    │   └── template.html
    └── oddity-archive/
        ├── README.md
        └── variables.css
```
