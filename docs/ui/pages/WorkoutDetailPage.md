---
pageName: "WorkoutDetailPage"
pageTitle: "打卡详情页"
route: "/workout/:id"
description: "展示单次健身打卡的完整详细信息，支持编辑和删除操作"
dataDependencies: ["单次打卡详细数据", "编辑权限验证"]
components:
  - componentId: "backButton"
    type: "IconButton"
    label: "返回"
    properties:
      icon: "arrow-left"
      variant: "ghost"
      size: "medium"
      visualStyle: "primary"
    dataBinding: "N/A"
  - componentId: "editButton"
    type: "IconButton"
    label: "编辑"
    properties:
      icon: "edit"
      variant: "ghost"
      size: "medium"
      visualStyle: "primary"
    dataBinding: "N/A"
  - componentId: "deleteButton"
    type: "IconButton"
    label: "删除"
    properties:
      icon: "trash"
      variant: "ghost"
      size: "medium"
      visualStyle: "error"
    dataBinding: "N/A"
  - componentId: "workoutDate"
    type: "Text"
    label: "打卡日期"
    properties:
      variant: "h2"
      color: "text-primary"
      visualStyle: "primary"
    dataBinding: "workout.date"
  - componentId: "workoutType"
    type: "Badge"
    label: "运动类型"
    properties:
      variant: "filled"
      size: "large"
      color: "primary"
      visualStyle: "primary"
    dataBinding: "workout.type"
  - componentId: "durationCard"
    type: "StatCard"
    label: "运动时长"
    properties:
      icon: "clock"
      unit: "分钟"
      visualStyle: "primary"
      borderRadius: "12px"
    dataBinding: "workout.duration"
  - componentId: "contentSection"
    type: "Section"
    label: "运动内容"
    properties:
      title: "运动内容"
      collapsible: false
      visualStyle: "primary"
    dataBinding: "N/A"
    children:
      - componentId: "contentText"
        type: "Text"
        label: "运动详情"
        properties:
          variant: "body"
          color: "text-primary"
          lineHeight: 1.6
          visualStyle: "primary"
        dataBinding: "workout.content"
  - componentId: "notesSection"
    type: "Section"
    label: "心得备注"
    properties:
      title: "心得备注"
      collapsible: false
      optional: true
      visualStyle: "primary"
    dataBinding: "workout.notes"
    children:
      - componentId: "notesText"
        type: "Text"
        label: "备注内容"
        properties:
          variant: "body"
          color: "text-secondary"
          lineHeight: 1.6
          visualStyle: "primary"
        dataBinding: "workout.notes"
  - componentId: "photosSection"
    type: "Section"
    label: "运动照片"
    properties:
      title: "运动照片"
      collapsible: false
      optional: true
      visualStyle: "primary"
    dataBinding: "workout.photos"
    children:
      - componentId: "photoGallery"
        type: "ImageGallery"
        label: "照片集"
        properties:
          layout: "grid"
          columns: 2
          aspectRatio: "1:1"
          borderRadius: "8px"
          clickable: true
          visualStyle: "primary"
        dataBinding: "workout.photos"
  - componentId: "timestampInfo"
    type: "Text"
    label: "创建时间"
    properties:
      variant: "caption"
      color: "text-secondary"
      visualStyle: "primary"
    dataBinding: "workout.createdAt"
interactions:
  - trigger: "用户点击backButton"
    action: "返回历史记录页"
    feedback: "页面返回动画"
  - trigger: "用户点击editButton"
    action: "进入编辑模式"
    feedback: "切换到编辑界面"
  - trigger: "用户点击deleteButton"
    action: "显示删除确认对话框"
    feedback: "弹出确认删除对话框"
  - trigger: "用户点击照片"
    action: "打开图片查看器"
    feedback: "全屏显示图片"
  - trigger: "用户确认删除"
    action: "删除打卡记录"
    feedback: "显示删除成功提示并返回"
states:
  - name: "loading"
    condition: "页面加载详情数据"
    uiChanges:
      - "显示骨架屏加载动画"
      - "隐藏操作按钮"
  - name: "view_mode"
    condition: "正常查看模式"
    uiChanges:
      - "显示完整的打卡详情"
      - "显示编辑和删除按钮"
  - name: "edit_mode"
    condition: "编辑模式"
    uiChanges:
      - "内容区域变为可编辑状态"
      - "显示保存和取消按钮"
  - name: "delete_confirm"
    condition: "删除确认状态"
    uiChanges:
      - "显示删除确认对话框"
      - "背景添加遮罩"
  - name: "deleting"
    condition: "删除操作进行中"
    uiChanges:
      - "显示删除进度指示器"
      - "禁用所有交互"
---

# 页面规格说明：打卡详情页

## 1. 基础信息 (Basic Information)

* **页面名称 (ID)**: `WorkoutDetailPage`
* **页面路由 (Route)**: `/workout/:id`
* **核心功能描述**: 展示单次健身打卡的完整详细信息，支持编辑和删除操作
* **初始数据依赖**: 
    * `单次打卡详细数据`
    * `编辑权限验证`

## 2. 元素信息 (Element Information)

此页面包含以下核心UI组件：

| 组件ID (Component ID) | 组件类型 (Type) | 标签/内容 (Label/Content) | 属性/配置 (Properties/Config) | 数据绑定 (Data Binding) |
| :-------------------- | :---------------- | :------------------------ | :------------------------------ | :-------------------- |
| `backButton` | `IconButton` | `返回` | `icon: "arrow-left", variant: "ghost"` | `N/A` |
| `editButton` | `IconButton` | `编辑` | `icon: "edit", variant: "ghost"` | `N/A` |
| `deleteButton` | `IconButton` | `删除` | `icon: "trash", variant: "ghost", color: "error"` | `N/A` |
| `workoutDate` | `Text` | `打卡日期` | `variant: "h2", color: "text-primary"` | `workout.date` |
| `workoutType` | `Badge` | `运动类型` | `variant: "filled", size: "large", color: "primary"` | `workout.type` |
| `durationCard` | `StatCard` | `运动时长` | `icon: "clock", unit: "分钟"` | `workout.duration` |
| `contentSection` | `Section` | `运动内容` | `title: "运动内容", collapsible: false` | `N/A` |
| `contentText` | `Text` | `运动详情` | `variant: "body", lineHeight: 1.6` | `workout.content` |
| `notesSection` | `Section` | `心得备注` | `title: "心得备注", optional: true` | `workout.notes` |
| `notesText` | `Text` | `备注内容` | `variant: "body", color: "text-secondary"` | `workout.notes` |
| `photosSection` | `Section` | `运动照片` | `title: "运动照片", optional: true` | `workout.photos` |
| `photoGallery` | `ImageGallery` | `照片集` | `layout: "grid", columns: 2, clickable: true` | `workout.photos` |
| `timestampInfo` | `Text` | `创建时间` | `variant: "caption", color: "text-secondary"` | `workout.createdAt` |

## 3. 布局设计 (Layout Design)

**页面结构**: 采用垂直滚动的详情页布局，信息分层展示，重点突出核心数据。

**具体布局方案**:
- **顶部导航区**:
  - 固定在页面顶部，包含返回按钮(左)和操作按钮组(右)
  - 背景半透明，支持内容滚动时的毛玻璃效果
  - 高度48px，左右内边距16px
- **核心信息区**:
  - 大尺寸日期显示，居中对齐
  - 运动类型标签紧贴日期下方，同样居中
  - 运动时长使用突出的统计卡片样式
  - 整个区域使用主色背景渐变，文字使用白色
- **详细内容区**:
  - 白色背景的内容卡片，圆角12px
  - 运动内容区域使用较大的行高，提升可读性
  - 心得备注区域使用较轻的文字颜色，区分层次
  - 照片区域使用2列网格布局，正方形宽高比
- **底部信息区**:
  - 显示创建时间等元数据
  - 使用小字体和浅色，不抢夺主要内容的注意力

**视觉层次**:
- 日期和运动类型作为页面焦点，使用最大的视觉权重
- 运动时长使用卡片样式突出显示
- 运动内容使用标准字体大小，确保良好的可读性
- 照片区域提供视觉休息和记忆点

## 4. 交互 (Interactions)

### 4.1 用户操作 (User Actions)

定义了用户与组件交互后触发的行为。

* **当用户点击 `backButton` 时**:
    * **触发动作**: 返回到历史记录页面
    * **UI反馈**: 页面向右滑动的返回动画
* **当用户点击 `editButton` 时**:
    * **触发动作**: 进入编辑模式，所有内容变为可编辑状态
    * **UI反馈**: 内容区域变为表单输入框，显示保存和取消按钮
* **当用户点击 `deleteButton` 时**:
    * **触发动作**: 显示删除确认对话框
    * **UI反馈**: 弹出"确定要删除这条记录吗？"的确认对话框
* **当用户点击照片时**:
    * **触发动作**: 打开全屏图片查看器
    * **UI反馈**: 图片放大动画，支持滑动查看多张照片
* **当用户确认删除时**:
    * **触发动作**: 调用删除API，移除打卡记录
    * **UI反馈**: 显示删除成功提示，自动返回历史记录页

### 4.2 页面状态 (Page States)

定义了页面在不同条件下的视觉和行为表现。

* **加载中 (loading)**:
    * **触发条件**: 页面初始加载打卡详情数据时
    * **UI变化**:
        * 显示骨架屏加载动画，模拟内容结构
        * 隐藏操作按钮
        * 保持页面基本结构可见
* **查看模式 (view_mode)**:
    * **触发条件**: 数据加载完成，正常查看状态
    * **UI变化**:
        * 显示完整的打卡详情信息
        * 显示编辑和删除操作按钮
        * 所有内容为只读状态
* **编辑模式 (edit_mode)**:
    * **触发条件**: 用户点击编辑按钮
    * **UI变化**:
        * 运动内容和心得备注变为可编辑的文本框
        * 照片区域显示添加/删除照片的控件
        * 顶部操作按钮变为"保存"和"取消"
* **删除确认 (delete_confirm)**:
    * **触发条件**: 用户点击删除按钮
    * **UI变化**:
        * 显示模态确认对话框
        * 背景添加半透明遮罩
        * 对话框包含警告文案和"取消"、"确定删除"按钮
* **删除中 (deleting)**:
    * **触发条件**: 用户确认删除操作
    * **UI变化**:
        * 显示删除进度指示器
        * 禁用所有用户交互
        * 完成后显示成功提示并自动返回
