# 排版规范指南

## 字体系统

### 英文字体栈
```
font-family: 'Inter', 'Helvetica Neue', Helvetica, Arial, sans-serif;
```

### 中文字体栈
```
font-family: '-apple-system', 'BlinkMacSystemFont', 'Segoe UI', 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Helvetica Neue', Helvetica, Arial, sans-serif;
```

### 代码字体栈
```
font-family: 'Monaco', 'Menlo', 'Ubuntu Mono', 'Courier New', monospace;
```

---

## 字号体系

| 用途 | 字号 | 用途描述 |
|------|------|--------|
| **H1** 主标题 | 32px / 2.0rem | 页面最大标题，通常出现一次 |
| **H2** 副标题 | 24px / 1.5rem | 主要章节标题 |
| **H3** 小标题 | 20px / 1.25rem | 小章节或模块标题 |
| **H4** 标签 | 16px / 1.0rem | 卡片标题、列表标题 |
| **H5** 强调 | 14px / 0.875rem | 强调文本、标签 |
| **Body Large** 大正文 | 18px / 1.125rem | 导语、重点内容 |
| **Body Regular** 正文 | 16px / 1.0rem | 标准段落、描述文本 |
| **Body Small** 小正文 | 14px / 0.875rem | 次要信息、辅助文本 |
| **Caption** 标题 | 12px / 0.75rem | 时间戳、图片说明、水印 |

---

## 行高规范

| 字号 | 行高 | 行高比例 | 应用场景 |
|------|------|--------|--------|
| 32px (H1) | 40px | 1.25 | 标题，内容较少 |
| 24px (H2) | 32px | 1.33 | 标题 |
| 20px (H3) | 28px | 1.4 | 标题 |
| 16px (H4/Body Reg) | 24px | 1.5 | 标准文本 |
| 14px (Body Small) | 20px | 1.43 | 次要文本 |
| 12px (Caption) | 16px | 1.33 | 辅助文本 |

---

## 字重规范

| 字重 | 值 | 应用场景 |
|------|-----|--------|
| **Light** | 300 | 辅助文本、禁用状态 |
| **Regular** | 400 | 正文、默认文本 |
| **Medium** | 500 | 强调、按钮文本 |
| **Semibold** | 600 | 标题、导航 |
| **Bold** | 700 | 重点标题、强调信息 |

---

## 排版示例

### 标题层级

```html
<!-- H1: 主标题 -->
<h1>产品名称</h1>

<!-- H2: 副标题 -->
<h2>功能介绍</h2>

<!-- H3: 小标题 -->
<h3>核心优势</h3>

<!-- H4: 卡片标题 -->
<h4>特性说明</h4>
```

### 正文排版

```html
<!-- Body Regular + 行高 1.5 -->
<p>这是标准段落文本，用于展示产品描述、说明和长篇内容。
确保行高为 1.5 倍字号，保证可读性。</p>

<!-- Body Small + 行高 1.43 -->
<p class="text-small">这是辅助文本，用于显示次要信息、
时间戳或其他辅助内容。</p>
```

---

## CSS 实现参考

```css
/* 标题样式 */
h1 {
  font-size: 32px;
  line-height: 40px;
  font-weight: 700;
  margin-bottom: 24px;
}

h2 {
  font-size: 24px;
  line-height: 32px;
  font-weight: 600;
  margin-bottom: 20px;
}

h3 {
  font-size: 20px;
  line-height: 28px;
  font-weight: 600;
  margin-bottom: 16px;
}

/* 正文样式 */
p {
  font-size: 16px;
  line-height: 24px;
  font-weight: 400;
  color: #333333;
}

.text-large {
  font-size: 18px;
  line-height: 28px;
}

.text-small {
  font-size: 14px;
  line-height: 20px;
  color: #666666;
}

.text-caption {
  font-size: 12px;
  line-height: 16px;
  color: #999999;
}

/* 字重变体 */
.font-light {
  font-weight: 300;
}

.font-medium {
  font-weight: 500;
}

.font-semibold {
  font-weight: 600;
}

.font-bold {
  font-weight: 700;
}
```

---

## 最佳实践

✅ **推荐做法：**
- 保持行高与字号的比例一致，提高可读性
- 标题使用较高的字重（600+），正文使用 400-500
- 正文最小字号不低于 14px，特殊情况下 12px
- 相邻段落之间留足够的间距（至少一个行高）

❌ **避免做法：**
- 过小的行高（< 1.2）导致文本拥挤
- 混用不同的字体栈，保持一致性
- 过多的字号等级，应该控制在 6-8 个之内
- 长段落使用过小字号

---

## 更新日志

| 版本 | 日期 | 更新内容 |
|------|------|--------|
| v1.0 | 2026-07-26 | 初版排版规范 |
