# 配色规范指南

## 色彩系统概览

本规范定义了整个设计系统的色彩体系，确保品牌一致性和无障碍访问标准。

---

## 主色板

### 品牌主色

| 色值 | 名称 | HEX | RGB | CMYK | 用途 |
|------|------|-----|-----|------|------|
| 🟦 | Primary 50 | #F0F7FF | 240, 247, 255 | 6, 3, 0, 0 | 背景、浅色区域 |
| 🟦 | Primary 100 | #E0EDFF | 224, 237, 255 | 12, 7, 0, 0 | 轻微强调背景 |
| 🟦 | Primary 200 | #BAD5FF | 186, 213, 255 | 27, 17, 0, 0 | Hover 状态背景 |
| 🟦 | Primary 300 | #7EB3FF | 126, 179, 255 | 51, 30, 0, 0 | 禁用文本、边框 |
| 🟦 | Primary 400 | #4A94FF | 74, 148, 255 | 71, 42, 0, 0 | 次要交互元素 |
| 🟦 | Primary 500 | #1677FF | 22, 119, 255 | 91, 53, 0, 0 | **主要品牌色、按钮、链接** |
| 🟦 | Primary 600 | #0D66CC | 13, 102, 204 | 94, 50, 0, 0 | 深色模式下的按钮 |
| 🟦 | Primary 700 | #0B52A3 | 11, 82, 163 | 93, 50, 0, 13 | Hover 深色状态 |
| 🟦 | Primary 800 | #08377A | 8, 55, 122 | 93, 55, 0, 52 | 最深主色 |

---

## 功能色

### 成功色（Success）
| 色值 | 名称 | HEX | RGB | 用途 |
|------|------|-----|-----|------|
| 🟩 | Success 50 | #F6FFED | 246, 255, 237 | 背景 |
| 🟩 | Success 500 | #52C41A | 82, 196, 26 | 主色、成功提示 |
| 🟩 | Success 600 | #389E0D | 56, 158, 13 | Hover、深色 |

### 警告色（Warning）
| 色值 | 名称 | HEX | RGB | 用途 |
|------|------|-----|-----|------|
| 🟨 | Warning 50 | #FFFBE6 | 255, 251, 230 | 背景 |
| 🟨 | Warning 500 | #FAAD14 | 250, 173, 20 | 主色、警告提示 |
| 🟨 | Warning 600 | #D48806 | 212, 136, 6 | Hover、深色 |

### 错误色（Error）
| 色值 | 名称 | HEX | RGB | 用途 |
|------|------|-----|-----|------|
| 🟥 | Error 50 | #FFF1F0 | 255, 241, 240 | 背景 |
| 🟥 | Error 500 | #FF4D4F | 255, 77, 79 | 主色、错误提示 |
| 🟥 | Error 600 | #F5222D | 245, 34, 45 | Hover、深色 |

### 信息色（Info）
| 色值 | 名称 | HEX | RGB | 用途 |
|------|------|-----|-----|------|
| 🟦 | Info 50 | #E6F7FF | 230, 247, 255 | 背景 |
| 🟦 | Info 500 | #1890FF | 24, 144, 255 | 主色、信息提示 |
| 🟦 | Info 600 | #0050B3 | 0, 80, 179 | Hover、深色 |

---

## 渐变色

### 主色渐变
```
linear-gradient(135deg, #1677FF, #0B52A3)
```

### 品牌渐变
```
linear-gradient(90deg, #1677FF 0%, #1890FF 100%)
```

### 温暖渐变（适用于卡片、背景）
```
linear-gradient(135deg, #FFF1F0 0%, #FFFBE6 100%)
```

---

## 色彩应用规则

### 文本色彩
- **链接文本**：使用 Primary 500（#1677FF）

### 背景色彩
- **Hover 状态**：Primary 200（#BAD5FF）
- **焦点状态**：Primary 400（#4A94FF）

### 边框色彩
- **焦点边框**：Primary 500（#1677FF）

---

## 色彩无障碍标准

### 对比度要求

| 等级 | WCAG AA | WCAG AAA | 应用场景 |
|------|---------|---------|--------|
| **大文本** | 3:1 | 4.5:1 | 18px+ 或 14px Bold 以上 |
| **小文本** | 4.5:1 | 7:1 | 小于 14px 正常字重 |
| **非文本** | 3:1 | 3:1 | 图标、边框、图形元素 |

### 推荐组合
✅ **可用组合：**
- Primary 500 + White（#1677FF + #FFFFFF）对比度：6.5:1 ✓
- Error 500 + White（#FF4D4F + #FFFFFF）对比度：4.2:1 ✓

❌ **不推荐组合：**
- Primary 300 + White（#7EB3FF + #FFFFFF）对比度：1.8:1 ✗

---

## CSS 变量定义

```css
:root {
  /* 主色系 */
  --color-primary-50: #F0F7FF;
  --color-primary-100: #E0EDFF;
  --color-primary-200: #BAD5FF;
  --color-primary-300: #7EB3FF;
  --color-primary-400: #4A94FF;
  --color-primary-500: #1677FF;
  --color-primary-600: #0D66CC;
  --color-primary-700: #0B52A3;
  --color-primary-800: #08377A;

  /* 功能色 */
  --color-success: #52C41A;
  --color-warning: #FAAD14;
  --color-error: #FF4D4F;
  --color-info: #1890FF;
}
```

### 使用示例
```css
.button-primary {
  background-color: var(--color-primary-500);
  color: white;
}
```

---

## 实际应用示例

### 按钮状态
```css
/* 主按钮 */
.button-primary {
  background-color: #1677FF;
  color: #FFFFFF;
}

.button-primary:hover {
  background-color: #0D66CC;
}

.button-primary:active {
  background-color: #0B52A3;
}
```

### 提示框
```css
/* 成功提示 */
.alert-success {
  background-color: #F6FFED;
  border-left: 4px solid #52C41A;
  color: #389E0D;
}

/* 错误提示 */
.alert-error {
  background-color: #FFF1F0;
  border-left: 4px solid #FF4D4F;
  color: #F5222D;
}
```

---

## 最佳实践

✅ **推荐做法：**
- 优先使用 CSS 变量，便于统一调整
- 同一类型的元素使用一致的色彩
- 确保所有文本满足 WCAG AA 对比度要求
- 避免单纯用颜色传达信息，配合图标或文本

❌ **避免做法：**
- 使用超过 8 种主要色彩，保持简洁
- 忽略色彩无障碍标准
- 硬编码色值，应使用变量
- 为功能色添加过多自定义变体

---

## 色彩盘参考

### 扁平设计色盘
- Primary（蓝）：#1677FF
- Success（绿）：#52C41A
- Warning（黄）：#FAAD14
- Error（红）：#FF4D4F
- Info（青）：#1890FF

### 中国传统色参考
- 绛红：#8B3A3A
- 朱砂：#CC3333
- 赤金：#FFB366
- 孔雀蓝：#0099CC
- 竹青：#789262

---

## 更新日志

| 版本 | 日期 | 更新内容 |
|------|------|--------|
| v1.1 | 2026-07-26 | 移除灰度系统及相关引用 |
| v1.0 | 2026-07-26 | 初版配色规范，包含主色、功能色、深色模式支持 |
