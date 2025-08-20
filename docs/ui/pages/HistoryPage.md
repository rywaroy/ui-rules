---
pageName: "HistoryPage"
pageTitle: "历史记录页"
route: "/history"
description: "用户按时间倒序查看所有健身打卡记录的页面"
dataDependencies: ["用户打卡历史数据", "分页加载服务"]
components:
  - componentId: "pageTitle"
    type: "Header"
    label: "健身记录"
    properties:
      variant: "h1"
      color: "text-primary"
      visualStyle: "primary"
    dataBinding: "N/A"
  - componentId: "filterTabs"
    type: "TabGroup"
    label: "筛选标签"
    properties:
      options: ["全部", "本周", "本月"]
      defaultValue: "全部"
      visualStyle: "primary"
    dataBinding: "filter.timeRange"
  - componentId: "historyList"
    type: "List"
    label: "打卡记录列表"
    properties:
      itemType: "HistoryCard"
      sortOrder: "desc"
      pagination: true
      visualStyle: "primary"
    dataBinding: "workoutHistory"
  - componentId: "historyCard"
    type: "Card"
    label: "单条打卡记录"
    properties:
      clickable: true
      borderRadius: "12px"
      visualStyle: "primary"
    dataBinding: "workout"
    children:
      - componentId: "workoutDate"
        type: "Text"
        label: "打卡日期"
        properties:
          variant: "subtitle"
          color: "text-primary"
          visualStyle: "primary"
        dataBinding: "workout.date"
      - componentId: "workoutType"
        type: "Badge"
        label: "运动类型"
        properties:
          variant: "filled"
          color: "secondary"
          visualStyle: "secondary"
        dataBinding: "workout.type"
      - componentId: "workoutContent"
        type: "Text"
        label: "运动内容"
        properties:
          variant: "body"
          maxLines: 2
          color: "text-secondary"
          visualStyle: "primary"
        dataBinding: "workout.content"
      - componentId: "workoutDuration"
        type: "Text"
        label: "运动时长"
        properties:
          variant: "caption"
          color: "text-secondary"
          visualStyle: "primary"
        dataBinding: "workout.duration"
      - componentId: "workoutPhotos"
        type: "ImagePreview"
        label: "运动照片"
        properties:
          maxDisplay: 3
          size: "small"
          borderRadius: "4px"
          visualStyle: "primary"
        dataBinding: "workout.photos"
  - componentId: "loadMoreButton"
    type: "Button"
    label: "加载更多"
    properties:
      variant: "outline"
      size: "medium"
      borderRadius: "8px"
      visualStyle: "secondary"
    dataBinding: "N/A"
  - componentId: "emptyState"
    type: "EmptyState"
    label: "暂无记录"
    properties:
      icon: "fitness"
      title: "还没有打卡记录"
      description: "快去完成第一次健身打卡吧！"
      actionText: "开始打卡"
      visualStyle: "primary"
    dataBinding: "N/A"
interactions:
  - trigger: "用户点击filterTabs"
    action: "筛选打卡记录"
    feedback: "列表重新加载"
  - trigger: "用户点击historyCard"
    action: "跳转到打卡详情页"
    feedback: "页面切换动画"
  - trigger: "用户下拉列表"
    action: "刷新数据"
    feedback: "显示刷新指示器"
  - trigger: "用户滚动到底部"
    action: "自动加载更多"
    feedback: "显示加载指示器"
  - trigger: "用户点击loadMoreButton"
    action: "手动加载更多记录"
    feedback: "按钮显示加载状态"
states:
  - name: "loading"
    condition: "初始加载或刷新数据"
    uiChanges:
      - "显示骨架屏加载动画"
      - "隐藏列表内容"
  - name: "loaded"
    condition: "数据加载完成"
    uiChanges:
      - "显示完整的打卡记录列表"
      - "根据数据量显示或隐藏加载更多按钮"
  - name: "empty"
    condition: "没有打卡记录"
    uiChanges:
      - "显示空状态组件"
      - "隐藏筛选标签和列表"
  - name: "load_more"
    condition: "加载更多数据中"
    uiChanges:
      - "loadMoreButton显示加载状态"
      - "列表底部显示加载指示器"
---

# 页面规格说明：历史记录页

## 1. 基础信息 (Basic Information)

* **页面名称 (ID)**: `HistoryPage`
* **页面路由 (Route)**: `/history`
* **核心功能描述**: 用户按时间倒序查看所有健身打卡记录的页面
* **初始数据依赖**: 
    * `用户打卡历史数据`
    * `分页加载服务`

## 2. 元素信息 (Element Information)

此页面包含以下核心UI组件：

| 组件ID (Component ID) | 组件类型 (Type) | 标签/内容 (Label/Content) | 属性/配置 (Properties/Config) | 数据绑定 (Data Binding) |
| :-------------------- | :---------------- | :------------------------ | :------------------------------ | :-------------------- |
| `pageTitle` | `Header` | `健身记录` | `variant: "h1", color: "text-primary"` | `N/A` |
| `filterTabs` | `TabGroup` | `筛选标签` | `options: ["全部", "本周", "本月"], defaultValue: "全部"` | `filter.timeRange` |
| `historyList` | `List` | `打卡记录列表` | `itemType: "HistoryCard", sortOrder: "desc", pagination: true` | `workoutHistory` |
| `historyCard` | `Card` | `单条打卡记录` | `clickable: true, borderRadius: "12px"` | `workout` |
| `workoutDate` | `Text` | `打卡日期` | `variant: "subtitle", color: "text-primary"` | `workout.date` |
| `workoutType` | `Badge` | `运动类型` | `variant: "filled", color: "secondary"` | `workout.type` |
| `workoutContent` | `Text` | `运动内容` | `variant: "body", maxLines: 2` | `workout.content` |
| `workoutDuration` | `Text` | `运动时长` | `variant: "caption", color: "text-secondary"` | `workout.duration` |
| `workoutPhotos` | `ImagePreview` | `运动照片` | `maxDisplay: 3, size: "small"` | `workout.photos` |
| `loadMoreButton` | `Button` | `加载更多` | `variant: "outline", size: "medium"` | `N/A` |
| `emptyState` | `EmptyState` | `暂无记录` | `icon: "fitness", title: "还没有打卡记录"` | `N/A` |

## 3. 布局设计 (Layout Design)

**页面结构**: 采用标准的列表页布局，包含筛选区域和可滚动的卡片列表。

**具体布局方案**:
- **整体容器**: 
  - 使用全屏高度，顶部预留状态栏，底部预留导航栏
  - 主内容区域可滚动，支持下拉刷新
- **顶部区域**:
  - 页面标题居中显示，使用H1字体大小
  - 筛选标签栏紧贴标题下方，水平排列
  - 标签栏使用白色背景，激活标签使用主色高亮
- **列表区域**:
  - 打卡记录卡片垂直排列，每个卡片间距16px
  - 每个卡片使用白色背景，圆角12px，轻微阴影
  - 卡片内部布局：
    - 顶部：日期(左) + 运动类型标签(右)
    - 中间：运动内容摘要(最多2行)
    - 底部：运动时长(左) + 照片缩略图(右)
- **加载更多区域**:
  - 列表底部的"加载更多"按钮，居中显示
  - 或自动加载时的加载指示器

**视觉层次**:
- 日期信息使用较大字体和深色，作为卡片的主要识别元素
- 运动类型使用彩色标签，提供快速分类识别
- 运动内容使用常规字体，提供详细信息
- 照片缩略图提供视觉吸引力和记忆点

## 4. 交互 (Interactions)

### 4.1 用户操作 (User Actions)

定义了用户与组件交互后触发的行为。

* **当用户点击 `filterTabs` 时**:
    * **触发动作**: 根据选中的时间范围筛选打卡记录
    * **UI反馈**: 标签切换动画，列表重新加载显示筛选结果
* **当用户点击 `historyCard` 时**:
    * **触发动作**: 跳转到对应的打卡详情页
    * **UI反馈**: 卡片轻微缩放反馈，页面切换动画
* **当用户下拉列表时**:
    * **触发动作**: 刷新最新的打卡数据
    * **UI反馈**: 显示下拉刷新指示器，完成后自动回弹
* **当用户滚动到列表底部时**:
    * **触发动作**: 自动加载更多历史记录
    * **UI反馈**: 列表底部显示加载指示器
* **当用户点击 `loadMoreButton` 时**:
    * **触发动作**: 手动触发加载更多记录
    * **UI反馈**: 按钮显示加载状态，新数据平滑插入列表

### 4.2 页面状态 (Page States)

定义了页面在不同条件下的视觉和行为表现。

* **加载中 (loading)**:
    * **触发条件**: 页面初始加载或用户刷新数据时
    * **UI变化**:
        * 显示骨架屏加载动画，模拟卡片结构
        * 隐藏实际的列表内容
        * 筛选标签保持可见但禁用
* **已加载 (loaded)**:
    * **触发条件**: 数据成功加载完成
    * **UI变化**:
        * 显示完整的打卡记录列表
        * 根据数据总量决定是否显示"加载更多"按钮
        * 筛选标签恢复交互功能
* **空状态 (empty)**:
    * **触发条件**: 用户还没有任何打卡记录
    * **UI变化**:
        * 显示空状态组件，包含激励性文案和插图
        * 隐藏筛选标签和列表容器
        * 显示"开始打卡"按钮，点击跳转到首页
* **加载更多 (load_more)**:
    * **触发条件**: 用户触发加载更多操作时
    * **UI变化**:
        * `loadMoreButton` 显示加载动画并禁用
        * 列表底部显示小型加载指示器
        * 新加载的数据平滑添加到列表末尾
