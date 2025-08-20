---
# ===============================================================
# 此 YAML Frontmatter 由 agent 自动填充用户最终确认的视觉风格设定。
# ===============================================================
design_system_reference: "原创设计风格"
overall_style: "活力现代风"
mood_tone: "积极向上、现代简约、运动活力"
style_keywords: ["活力", "现代", "激励", "清新", "友好", "简洁"]
color_theme: "活力橙色系"
primary_color: "#FF6B35"
secondary_color: "#FFE5DC"
accent_color: "#FF4500"
background_color: "#FFFFFF"
text_color: "#333333"
success_color: "#4CAF50"
warning_color: "#FF9800"
error_color: "#F44336"
font_system: "现代无衬线组合"
button_style: "圆角渐变风格"
icon_style: "圆润线性图标"
---

# 视觉风格与美学设定 (Visual Style & Aesthetics)

**文档生成日期**: 2024年12月19日
**版本**: 1.0

本文档基于已确定的应用基础设定，详细定义了产品的整体视觉语言、氛围和美学规范。

---

## 1. 核心风格与氛围 (Core Style & Mood)

| 分类 | 选定方案 |
| :--- | :--- |
| **整体风格 (Overall Style)** | 活力现代风 (Energetic Modern) |
| **氛围与情绪 (Mood & Tone)** | 积极向上、现代简约、运动活力 |

**风格关键词**: `活力`, `现代`, `激励`, `清新`, `友好`, `简洁`

**设计理念**: 结合运动活力与现代简约，通过鲜明的色彩对比和流畅的线条传达健身的正能量和现代感。整体氛围积极向上，既能激励用户坚持健身，又保持简洁易用的轻量化特性。

---

## 2. 色彩配置 (Color Palette)

**色板主题**: 活力橙色系 - 传达运动活力与积极能量

| 角色 | 颜色预览 (HEX) | 用途说明 |
| :--- | :--- | :--- |
| **主色 (Primary)** | `#FF6B35` | 关键操作按钮、品牌色、打卡成功状态、主要导航。 |
| **辅色 (Secondary)** | `#FFE5DC` | 次要按钮背景、卡片背景、标签、辅助信息区域。 |
| **强调色 (Accent)** | `#FF4500` | 重要提醒、连续打卡成就、特殊标记、hover状态。 |
| **背景色 (Background)** | `#FFFFFF` | 页面主背景、卡片内容区、输入框背景。 |
| **文本/标题色 (Text)** | `#333333` | 主要文字、段落内容、标题文本。 |
| **成功 (Success)** | `#4CAF50` | 打卡成功提示、数据增长、正向反馈。 |
| **警告 (Warning)** | `#FF9800` | 注意提醒、数据异常、需要关注的信息。 |
| **错误 (Error)** | `#F44336` | 错误提示、表单验证失败、删除等危险操作。 |

**辅助色彩**:
- **浅灰 (Light Gray)**: `#F5F5F5` - 分割线、禁用状态、次要背景
- **中灰 (Medium Gray)**: `#999999` - 次要文字、图标、占位符文本
- **深灰 (Dark Gray)**: `#666666` - 副标题、说明文字

---

### Tailwind CSS 配置建议

为了在开发中精准地实现此色彩体系，并建立统一的颜色语言，建议在 `tailwind.config.js` 文件中按如下方式定义自定义颜色：

| 角色 | 颜色预览 (HEX) | 建议的 Tailwind 自定义名称 |
| :--- | :--- | :--- |
| **主色 (Primary)** | `#FF6B35` | `primary` |
| **辅色 (Secondary)** | `#FFE5DC` | `secondary` |
| **强调色 (Accent)** | `#FF4500` | `accent` |
| **背景色 (Background)**| `#FFFFFF` | `background` |
| **文本/标题色 (Text)**| `#333333` | `text-primary` |
| **成功 (Success)** | `#4CAF50` | `success` |
| **警告 (Warning)** | `#FF9800` | `warning` |
| **错误 (Error)** | `#F44336` | `error` |

**配置示例**:
```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: '#FF6B35',
        secondary: '#FFE5DC',
        accent: '#FF4500',
        background: '#FFFFFF',
        'text-primary': '#333333',
        success: '#4CAF50',
        warning: '#FF9800',
        error: '#F44336',
      }
    }
  }
}
```

## 3. 字体排印 (Typography)

**字体系统**: 现代无衬线组合

**主字体栈**: 
```css
font-family: -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Helvetica Neue', sans-serif;
```

**数字专用字体** (用于数据统计): 
```css
font-family: 'SF Mono', 'Monaco', 'Consolas', monospace;
```

**字体层级**:
- **H1 标题**: 24px, font-weight: 600
- **H2 副标题**: 20px, font-weight: 600  
- **H3 小标题**: 18px, font-weight: 500
- **正文**: 16px, font-weight: 400
- **小字说明**: 14px, font-weight: 400
- **数据数字**: 18px-32px, font-weight: 600 (使用等宽字体)

## 4. 光影与材质 (Light & Texture)

* **核心描述**: 轻盈的现代阴影与纯净的色块材质，营造清爽的视觉层次
* **阴影样式 (Shadow)**: 柔和的弥散阴影，主要使用 `box-shadow: 0 2px 8px rgba(0,0,0,0.1)` 和 `0 4px 16px rgba(0,0,0,0.12)`
* **材质质感 (Texture)**: 以纯色块为主，偶尔使用微妙渐变增强按钮的立体感和吸引力

**阴影规范**:
- **卡片阴影**: `0 2px 8px rgba(0,0,0,0.1)`
- **按钮悬浮**: `0 4px 12px rgba(255,107,53,0.3)`
- **模态框**: `0 8px 32px rgba(0,0,0,0.15)`

---

## 5. 图标与动效 (Iconography & Motion)

### 图标系统风格 (Iconography System Style)

* **风格**: **圆润线性图标** - 传达友好和现代感，适合健身应用的轻松氛围
* **描边粗细**: `1.5px` - 在移动端保持清晰度的同时显得轻盈
* **端点/拐角**: `圆润` - 使用圆形端点和圆角，与整体设计保持一致

**图标规范**:
- **尺寸系统**: 16px, 20px, 24px, 32px
- **颜色**: 默认使用 `#666666`，激活状态使用主色 `#FF6B35`
- **风格**: 优先使用线性图标，重要功能可使用填充图标增强识别度

### 动画与动效 (Animation & Motion)

* **核心原则**: **微妙且平滑的渐变动效，增强操作反馈** - 提供即时的视觉反馈，增强用户的操作信心
* **基础时长**: `250ms` - 既不会显得迟缓，也不会过于急促
* **缓动函数**: `cubic-bezier(0.4, 0.0, 0.2, 1)` (Material Design 标准缓动)

**动效应用场景**:
- **按钮点击**: 轻微缩放 + 颜色过渡 (150ms)
- **页面切换**: 滑动过渡 (300ms)
- **数据加载**: 脉冲动画或骨架屏
- **成功反馈**: 弹性缩放 + 颜色变化 (400ms)

---

## 6. 组件风格规范 (Component Style Guidelines)

### 按钮 (Buttons)
- **主要按钮**: 圆角 8px，使用主色到强调色的微妙渐变
- **次要按钮**: 圆角 8px，透明背景 + 主色边框
- **文字按钮**: 无背景，主色文字，适用于次要操作

### 输入框 (Input Fields)
- **边框**: 1px solid #E0E0E0，聚焦时变为主色
- **圆角**: 6px
- **内边距**: 12px 16px
- **占位符**: #999999

### 卡片 (Cards)
- **背景**: 白色
- **圆角**: 12px
- **阴影**: 默认卡片阴影
- **内边距**: 16px-20px

### 导航 (Navigation)
- **底部导航高度**: 64px
- **图标 + 文字**: 垂直排列
- **激活状态**: 主色 + 轻微放大

---

## 7. 移动端适配原则 (Mobile Adaptation Principles)

**触摸目标尺寸**: 最小 44px × 44px
**安全区域**: 考虑刘海屏和底部指示器
**字体缩放**: 支持系统字体大小调节
**响应式断点**: 
- 小屏手机: < 375px
- 标准手机: 375px - 414px  
- 大屏手机: > 414px

---

*此文档为健身打卡H5应用的视觉风格基准，所有UI组件和页面设计都应遵循此规范，确保整体视觉体验的一致性和品牌形象的统一性。*
