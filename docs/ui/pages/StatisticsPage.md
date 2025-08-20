---
pageName: "StatisticsPage"
pageTitle: "数据统计页"
route: "/statistics"
description: "通过数据可视化展示用户健身成果，提供持续动力和成就感"
dataDependencies: ["用户统计数据", "图表渲染服务", "日历数据"]
components:
  - componentId: "pageTitle"
    type: "Header"
    label: "数据统计"
    properties:
      variant: "h1"
      color: "text-primary"
      visualStyle: "primary"
    dataBinding: "N/A"
  - componentId: "timePeriodSelector"
    type: "SegmentedControl"
    label: "时间周期"
    properties:
      options: ["本周", "本月", "全部"]
      defaultValue: "本月"
      visualStyle: "primary"
    dataBinding: "filter.timePeriod"
  - componentId: "totalDaysCard"
    type: "StatCard"
    label: "累计打卡天数"
    properties:
      icon: "calendar-check"
      color: "primary"
      size: "large"
      visualStyle: "primary"
      borderRadius: "12px"
    dataBinding: "stats.totalDays"
  - componentId: "streakDaysCard"
    type: "StatCard"
    label: "连续打卡天数"
    properties:
      icon: "fire"
      color: "accent"
      size: "large"
      visualStyle: "accent"
      borderRadius: "12px"
    dataBinding: "stats.streakDays"
  - componentId: "totalHoursCard"
    type: "StatCard"
    label: "累计运动时长"
    properties:
      icon: "clock"
      color: "success"
      size: "large"
      unit: "小时"
      visualStyle: "success"
      borderRadius: "12px"
    dataBinding: "stats.totalHours"
  - componentId: "calendarView"
    type: "Calendar"
    label: "打卡日历"
    properties:
      type: "heatmap"
      showToday: true
      highlightWorkouts: true
      visualStyle: "primary"
      borderRadius: "8px"
    dataBinding: "stats.workoutCalendar"
  - componentId: "durationTrendChart"
    type: "Chart"
    label: "运动时长趋势"
    properties:
      type: "bar"
      xAxis: "time"
      yAxis: "duration"
      color: "primary"
      visualStyle: "primary"
      borderRadius: "8px"
    dataBinding: "stats.durationTrend"
  - componentId: "workoutTypePieChart"
    type: "Chart"
    label: "运动类型分布"
    properties:
      type: "pie"
      showLegend: true
      showPercentage: true
      colors: ["primary", "secondary", "accent", "success"]
      visualStyle: "primary"
      borderRadius: "8px"
    dataBinding: "stats.workoutTypeDistribution"
  - componentId: "achievementSection"
    type: "Section"
    label: "成就徽章"
    properties:
      title: "成就徽章"
      collapsible: false
      visualStyle: "primary"
    dataBinding: "N/A"
    children:
      - componentId: "achievementGrid"
        type: "Grid"
        label: "徽章网格"
        properties:
          columns: 3
          gap: 16
          visualStyle: "primary"
        dataBinding: "stats.achievements"
        children:
          - componentId: "achievementBadge"
            type: "Badge"
            label: "成就徽章"
            properties:
              variant: "achievement"
              size: "large"
              clickable: true
              visualStyle: "primary"
            dataBinding: "achievement"
interactions:
  - trigger: "用户切换timePeriodSelector"
    action: "刷新统计数据"
    feedback: "图表重新渲染"
  - trigger: "用户点击日历日期"
    action: "显示当天打卡详情"
    feedback: "弹出详情卡片"
  - trigger: "用户点击统计卡片"
    action: "显示详细统计信息"
    feedback: "展开详细数据"
  - trigger: "用户点击成就徽章"
    action: "显示成就详情"
    feedback: "弹出成就说明"
  - trigger: "页面下拉"
    action: "刷新所有统计数据"
    feedback: "显示刷新指示器"
states:
  - name: "loading"
    condition: "初始加载统计数据"
    uiChanges:
      - "显示骨架屏加载动画"
      - "统计卡片显示占位符"
      - "图表区域显示加载状态"
  - name: "loaded"
    condition: "数据加载完成"
    uiChanges:
      - "显示完整的统计数据"
      - "图表渲染完成"
      - "成就徽章正常显示"
  - name: "no_data"
    condition: "用户没有足够的数据"
    uiChanges:
      - "显示空状态提示"
      - "隐藏图表区域"
      - "显示激励文案"
  - name: "refreshing"
    condition: "用户刷新数据"
    uiChanges:
      - "顶部显示刷新指示器"
      - "保持现有内容可见"
---

# 页面规格说明：数据统计页

## 1. 基础信息 (Basic Information)

* **页面名称 (ID)**: `StatisticsPage`
* **页面路由 (Route)**: `/statistics`
* **核心功能描述**: 通过数据可视化展示用户健身成果，提供持续动力和成就感
* **初始数据依赖**: 
    * `用户统计数据`
    * `图表渲染服务`
    * `日历数据`

## 2. 元素信息 (Element Information)

此页面包含以下核心UI组件：

| 组件ID (Component ID) | 组件类型 (Type) | 标签/内容 (Label/Content) | 属性/配置 (Properties/Config) | 数据绑定 (Data Binding) |
| :-------------------- | :---------------- | :------------------------ | :------------------------------ | :-------------------- |
| `pageTitle` | `Header` | `数据统计` | `variant: "h1", color: "text-primary"` | `N/A` |
| `timePeriodSelector` | `SegmentedControl` | `时间周期` | `options: ["本周", "本月", "全部"], defaultValue: "本月"` | `filter.timePeriod` |
| `totalDaysCard` | `StatCard` | `累计打卡天数` | `icon: "calendar-check", color: "primary", size: "large"` | `stats.totalDays` |
| `streakDaysCard` | `StatCard` | `连续打卡天数` | `icon: "fire", color: "accent", size: "large"` | `stats.streakDays` |
| `totalHoursCard` | `StatCard` | `累计运动时长` | `icon: "clock", color: "success", unit: "小时"` | `stats.totalHours` |
| `calendarView` | `Calendar` | `打卡日历` | `type: "heatmap", showToday: true, highlightWorkouts: true` | `stats.workoutCalendar` |
| `durationTrendChart` | `Chart` | `运动时长趋势` | `type: "bar", xAxis: "time", yAxis: "duration"` | `stats.durationTrend` |
| `workoutTypePieChart` | `Chart` | `运动类型分布` | `type: "pie", showLegend: true, showPercentage: true` | `stats.workoutTypeDistribution` |
| `achievementSection` | `Section` | `成就徽章` | `title: "成就徽章", collapsible: false` | `N/A` |
| `achievementGrid` | `Grid` | `徽章网格` | `columns: 3, gap: 16` | `stats.achievements` |
| `achievementBadge` | `Badge` | `成就徽章` | `variant: "achievement", size: "large", clickable: true` | `achievement` |

## 3. 布局设计 (Layout Design)

**页面结构**: 采用卡片式布局，数据分层展示，重点突出关键指标和可视化图表。

**具体布局方案**:
- **顶部控制区**:
  - 页面标题居中显示
  - 时间周期选择器紧贴标题下方，三个选项水平排列
  - 选中状态使用主色背景，圆角8px
- **核心指标区**:
  - 三个统计卡片水平排列，响应式布局
  - 移动端单列显示，平板端可2-3列
  - 每个卡片包含图标、数值、单位和标题
  - 使用不同的主题色区分：主色、强调色、成功色
- **日历视图区**:
  - 热力图样式的月历，显示打卡密度
  - 已打卡日期用主色标记，强度表示运动时长
  - 当前日期有特殊边框标识
  - 支持左右滑动查看不同月份
- **图表分析区**:
  - 运动时长趋势图：柱状图，展示周/月数据变化
  - 运动类型分布图：饼图，显示各类型运动占比
  - 两个图表垂直排列，移动端单列，平板端可并列
- **成就徽章区**:
  - 3列网格布局展示已获得的成就
  - 每个徽章包含图标、标题和获得日期
  - 未获得的徽章显示为灰色占位符

**视觉层次**:
- 核心统计数字使用大字号和粗字重，最高优先级
- 图表区域使用卡片容器，清晰分割不同类型的数据
- 成就徽章使用活跃的色彩，增加趣味性和成就感
- 整体使用充足的留白，避免信息过载

## 4. 交互 (Interactions)

### 4.1 用户操作 (User Actions)

定义了用户与组件交互后触发的行为。

* **当用户切换 `timePeriodSelector` 时**:
    * **触发动作**: 根据选中的时间周期重新计算和加载统计数据
    * **UI反馈**: 所有图表和统计卡片平滑更新，显示对应周期的数据
* **当用户点击日历中的日期时**:
    * **触发动作**: 显示该日期的详细打卡信息
    * **UI反馈**: 弹出卡片显示当天的运动类型、时长等详情
* **当用户点击统计卡片时**:
    * **触发动作**: 展开显示该指标的详细统计信息
    * **UI反馈**: 卡片轻微放大，显示趋势图或详细数据
* **当用户点击成就徽章时**:
    * **触发动作**: 显示该成就的获得条件和进度
    * **UI反馈**: 弹出模态框显示成就详情和激励文案
* **当用户下拉页面时**:
    * **触发动作**: 刷新所有统计数据
    * **UI反馈**: 显示下拉刷新指示器，完成后平滑更新所有内容

### 4.2 页面状态 (Page States)

定义了页面在不同条件下的视觉和行为表现。

* **加载中 (loading)**:
    * **触发条件**: 页面初始加载或切换时间周期时
    * **UI变化**:
        * 统计卡片显示骨架屏动画
        * 图表区域显示加载占位符
        * 日历显示加载状态
        * 时间周期选择器禁用
* **已加载 (loaded)**:
    * **触发条件**: 所有统计数据成功加载完成
    * **UI变化**:
        * 显示完整的统计数据和图表
        * 所有交互组件恢复正常功能
        * 成就徽章根据条件显示获得状态
* **数据不足 (no_data)**:
    * **触发条件**: 用户打卡记录太少，无法生成有意义的统计
    * **UI变化**:
        * 显示友好的空状态提示
        * 隐藏图表区域，显示激励文案
        * 提供"开始打卡"按钮引导用户行动
* **刷新中 (refreshing)**:
    * **触发条件**: 用户主动刷新数据时
    * **UI变化**:
        * 顶部显示刷新进度指示器
        * 保持现有内容可见，避免闪烁
        * 完成后平滑更新变化的数据
