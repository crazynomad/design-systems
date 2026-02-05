# 不现实档案馆 / Oddity Archive

## 核心理念

**FBI机密档案风格** - 将内容呈现为机密档案文件，营造神秘、专业、收藏价值的品牌氛围。

**品牌口号**：用不现实回应现实

---

## 色彩系统

### 主色

| 名称 | HEX | RGB | 用途 |
|------|-----|-----|------|
| **Paper** | `#F5F0E1` | 245, 240, 225 | 主背景色，牛皮纸色调 |
| **Ink** | `#1A1A1A` | 26, 26, 26 | 主文字色，深黑高对比 |
| **Brand Yellow** | `#FFE500` | 255, 229, 0 | 品牌强调色，亮黄 |
| **Stamp Red** | `#C41E3A` | 196, 30, 58 | 邮戳红，官方印章 |

### 辅助色

| 名称 | HEX | 用途 |
|------|-----|------|
| **Paper Dark** | `#E8E3D4` | 深纸色，分割线、悬停 |
| **Paper Manila** | `#D4C8A8` | 牛皮纸棕，档案馆色调 |
| **Ink Light** | `#4A4A4A` | 次要文本 |
| **Ink Gray** | `#666666` | 禁用态、说明文本 |

### 透明色

| 名称 | 值 | 用途 |
|------|-----|------|
| **Highlight** | `rgba(255, 229, 0, 0.4)` | 黄色高亮背景 |
| **Vignette** | `rgba(139, 90, 43, 0.08)` | 页面暗角晕染 |
| **Noise** | `rgba(0, 0, 0, 0.03)` | 纸张纹理 |

---

## 字体系统

### 英文字体

| 用途 | 首选 | 备选 |
|------|------|------|
| **打字机** | Special Elite | Courier Prime, monospace |
| **数据** | Courier Prime | Courier New, monospace |
| **邮戳** | Black Ops One | Special Elite |

### 中文字体

| 用途 | 首选 | 备选 |
|------|------|------|
| **正文** | Noto Serif SC | Songti SC, serif |
| **标题** | Noto Sans SC | PingFang SC, sans-serif |
| **手写** | Ma Shan Zheng | cursive |
| **大标题** | ZCOOL XiaoWei | FangSong |

### 字号规范

| 层级 | 字号 | 用途 |
|------|------|------|
| 超大标题 | 56px (3.5rem) | 首页主标题 |
| 大标题 | 32-48px | 页面 H1 |
| 中标题 | 20-24px | 区域标题 |
| 正文 | 16px | 主要内容 |
| 辅文 | 14-15px | 描述说明 |
| 标签 | 11-12px | 文件号、分类 |
| 超小 | 9-10px | 印章、注释 |

---

## 设计原则

### 1. 档案馆美学
- 纸张质感背景 + 噪点纹理叠加
- 暗角晕染效果（棕色径向渐变）
- 直角设计，极少圆角

### 2. 官方印章系统
- 邮戳：圆形 + 旋转(-15deg) + 半透明
- 徽章：边框 + 字距 + 旋转(-2deg)
- 品牌黄用于分类标签和强调

### 3. 档案馆装饰
- 回形针（右上角，旋转15deg）
- 咖啡渍（径向渐变圆形）
- 证据照片（厚边框 + 阴影）
- 文件号（左上角小字）

### 4. 边框优先
- 主边框：1-2px solid #1A1A1A
- 粗边框：2-4px（强调、邮戳）
- 虚线：图片框、滚动提示

---

## 组件样式

### 按钮

**Primary**
```css
背景: #FFE500
文字: #1A1A1A
边框: 2px solid #1A1A1A
字体: Special Elite
悬停: translate(-2px, -2px) + shadow(4px 4px 0)
```

**Secondary**
```css
背景: transparent
边框: 2px solid #1A1A1A
悬停: 背景变黑，文字变浅
```

### 卡片
```css
背景: #F5F0E1
边框: 1px solid #1A1A1A
内边距: 40px
悬停: translateY(-5px) + 阴影加深
```

### 邮戳
```css
边框: 4px solid (颜色)
圆形: 50%
字体: Black Ops One
旋转: -15deg
透明度: 0.85
```

### 涂黑文字 (Redacted)
```css
背景: #1A1A1A
文字: #1A1A1A (隐藏)
悬停: 背景透明，显示原文
```

---

## 动画系统

| 动画 | 时长 | 说明 |
|------|------|------|
| scanline | 4s | 扫描线上到下 |
| typewriter | 2s | 打字机效果 |
| stamp-in | 0.3s | 邮戳缩放进场 |
| fadeInUp | 0.6s | 淡入+向上 |
| bounce-subtle | 2s | 微妙跳动 |

---

## 色彩快速参考

```
主色
██████  #F5F0E1  Paper (牛皮纸)
██████  #1A1A1A  Ink (深墨)
██████  #FFE500  Brand Yellow (品牌黄)
██████  #C41E3A  Stamp Red (邮戳红)

辅助色
██████  #E8E3D4  Paper Dark
██████  #D4C8A8  Paper Manila
██████  #4A4A4A  Ink Light
██████  #666666  Ink Gray
```

---

## 适用场景

- 创意电商、收藏品商店
- 神秘主题网站
- 复古档案风格项目
- 需要"官方感"的品牌

---

*来源: odditystore.net / 不现实商店*
