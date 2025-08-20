---
pageName: "HomePage"
pageTitle: "首页/健身打卡页"
route: "/"
description: "应用的核心功能页面，用户进行健身打卡记录的主要界面"
dataDependencies: ["用户登录状态", "今日打卡状态", "运动类型列表"]
components:
  - componentId: "welcomeHeader"
    type: "Header"
    label: "欢迎回来，开始今天的健身吧！"
    properties:
      variant: "h2"
      color: "text-primary"
      visualStyle: "primary"
    dataBinding: "user.nickname"
  - componentId: "startWorkoutButton"
    type: "Button"
    label: "开始打卡"
    properties:
      variant: "primary"
      size: "large"
      icon: "plus"
      borderRadius: "8px"
      visualStyle: "primary"
      gradient: true
    dataBinding: "N/A"
  - componentId: "dateSelector"
    type: "DatePicker"
    label: "打卡日期"
    properties:
      defaultValue: "today"
      visualStyle: "primary"
      borderRadius: "6px"
    dataBinding: "workoutForm.date"
  - componentId: "workoutTypeSelector"
    type: "Select"
    label: "运动类型"
    properties:
      placeholder: "请选择运动类型"
      options: ["力量训练", "有氧运动", "拉伸", "瑜伽"]
      visualStyle: "primary"
      borderRadius: "6px"
    dataBinding: "workoutForm.type"
  - componentId: "workoutContentInput"
    type: "Textarea"
    label: "运动内容"
    properties:
      placeholder: "例如：卧推 5组x10次，跑步 5公里"
      rows: 3
      visualStyle: "primary"
      borderRadius: "6px"
    dataBinding: "workoutForm.content"
  - componentId: "durationSelector"
    type: "DurationPicker"
    label: "运动时长（分钟）"
    properties:
      quickOptions: [15, 30, 45, 60]
      allowCustom: true
      visualStyle: "primary"
      borderRadius: "6px"
    dataBinding: "workoutForm.duration"
  - componentId: "notesInput"
    type: "Textarea"
    label: "心得备注"
    properties:
      placeholder: "记录今天的感受或下次计划（选填）"
      rows: 2
      optional: true
      visualStyle: "primary"
      borderRadius: "6px"
    dataBinding: "workoutForm.notes"
  - componentId: "photoUpload"
    type: "ImageUpload"
    label: "上传照片"
    properties:
      maxCount: 3
      optional: true
      visualStyle: "primary"
      borderRadius: "8px"
    dataBinding: "workoutForm.photos"
  - componentId: "submitButton"
    type: "Button"
    label: "完成打卡"
    properties:
      variant: "primary"
      size: "large"
      borderRadius: "8px"
      visualStyle: "primary"
      gradient: true
    dataBinding: "N/A"
interactions:
  - trigger: "用户点击startWorkoutButton"
    action: "展开打卡表单"
    feedback: "平滑展开动画"
  - trigger: "用户选择workoutTypeSelector"
    action: "更新运动类型"
    feedback: "选项高亮显示"
  - trigger: "用户点击durationSelector快捷选项"
    action: "设置运动时长"
    feedback: "按钮激活状态"
  - trigger: "用户点击submitButton"
    action: "提交打卡数据"
    feedback: "显示成功动画"
states:
  - name: "initial"
    condition: "页面初始加载"
    uiChanges:
      - "显示欢迎信息和开始打卡按钮"
      - "隐藏打卡表单"
  - name: "form_expanded"
    condition: "用户点击开始打卡"
    uiChanges:
      - "展开完整的打卡表单"
      - "开始打卡按钮变为收起按钮"
  - name: "submitting"
    condition: "提交打卡数据中"
    uiChanges:
      - "submitButton显示加载状态并禁用"
      - "表单所有输入框禁用"
  - name: "success"
    condition: "打卡提交成功"
    uiChanges:
      - "显示成功动画和激励文字"
      - "自动跳转到历史记录页"
---

# 页面规格说明：首页/健身打卡页

## 1. 基础信息 (Basic Information)

* **页面名称 (ID)**: `HomePage`
* **页面路由 (Route)**: `/`
* **核心功能描述**: 应用的核心功能页面，用户进行健身打卡记录的主要界面
* **初始数据依赖**: 
    * `用户登录状态`
    * `今日打卡状态`
    * `运动类型列表`

## 2. 元素信息 (Element Information)

此页面包含以下核心UI组件：

| 组件ID (Component ID) | 组件类型 (Type) | 标签/内容 (Label/Content) | 属性/配置 (Properties/Config) | 数据绑定 (Data Binding) |
| :-------------------- | :---------------- | :------------------------ | :------------------------------ | :-------------------- |
| `welcomeHeader` | `Header` | `欢迎回来，开始今天的健身吧！` | `variant: "h2", color: "text-primary"` | `user.nickname` |
| `startWorkoutButton` | `Button` | `开始打卡` | `variant: "primary", size: "large", icon: "plus", gradient: true` | `N/A` |
| `dateSelector` | `DatePicker` | `打卡日期` | `defaultValue: "today", borderRadius: "6px"` | `workoutForm.date` |
| `workoutTypeSelector` | `Select` | `运动类型` | `options: ["力量训练", "有氧运动", "拉伸", "瑜伽"]` | `workoutForm.type` |
| `workoutContentInput` | `Textarea` | `运动内容` | `placeholder: "例如：卧推 5组x10次", rows: 3` | `workoutForm.content` |
| `durationSelector` | `DurationPicker` | `运动时长（分钟）` | `quickOptions: [15, 30, 45, 60], allowCustom: true` | `workoutForm.duration` |
| `notesInput` | `Textarea` | `心得备注` | `placeholder: "记录今天的感受", optional: true` | `workoutForm.notes` |
| `photoUpload` | `ImageUpload` | `上传照片` | `maxCount: 3, optional: true` | `workoutForm.photos` |
| `submitButton` | `Button` | `完成打卡` | `variant: "primary", size: "large", gradient: true` | `N/A` |

## 3. 布局设计 (Layout Design)

**页面结构**: 采用移动端优先的卡片式布局，分为欢迎区域和打卡表单区域两个主要部分。

**具体布局方案**:
- **整体容器**: 
  - 使用全屏高度，顶部预留状态栏安全区域
  - 底部预留导航栏空间(64px + 安全区域)
  - 主内容区域可滚动
- **欢迎区域**:
  - 顶部卡片：白色背景，圆角12px，16px内边距
  - 包含个性化问候语和大尺寸的"开始打卡"按钮
  - 按钮使用活力橙色渐变，具有强烈的视觉吸引力
- **打卡表单区域**:
  - 初始状态隐藏，点击"开始打卡"后展开
  - 使用白色卡片容器，圆角12px，20px内边距
  - 表单元素垂直排列，每个元素间距16px
  - 快捷时长选项使用水平排列的按钮组
  - 照片上传区域使用网格布局，支持最多3张图片

**视觉层次**:
- 主操作按钮使用主色(#FF6B35)渐变，最高优先级
- 必填字段使用清晰的标签和边框样式
- 选填字段使用较轻的视觉权重
- 成功状态使用成功色(#4CAF50)提供积极反馈

## 4. 交互 (Interactions)

### 4.1 用户操作 (User Actions)

定义了用户与组件交互后触发的行为。

* **当用户点击 `startWorkoutButton` 时**:
    * **触发动作**: 展开打卡表单，初始化表单数据
    * **UI反馈**: 平滑的展开动画(300ms)，按钮文字变为"收起"
* **当用户选择 `workoutTypeSelector` 时**:
    * **触发动作**: 更新运动类型，可能触发内容建议
    * **UI反馈**: 选中选项高亮显示，下拉菜单收起
* **当用户点击 `durationSelector` 快捷选项时**:
    * **触发动作**: 设置对应的运动时长
    * **UI反馈**: 选中按钮激活状态，其他按钮恢复默认状态
* **当用户点击 `submitButton` 时**:
    * **触发动作**: 验证表单并提交打卡数据
    * **UI反馈**: 显示加载状态和成功动画

### 4.2 页面状态 (Page States)

定义了页面在不同条件下的视觉和行为表现。

* **初始状态 (initial)**:
    * **触发条件**: 页面首次加载或重置时
    * **UI变化**:
        * 显示欢迎信息和醒目的"开始打卡"按钮
        * 隐藏打卡表单区域
        * 检查今日是否已打卡，显示相应提示
* **表单展开 (form_expanded)**:
    * **触发条件**: 用户点击"开始打卡"按钮
    * **UI变化**:
        * 平滑展开完整的打卡表单
        * "开始打卡"按钮变为"收起表单"按钮
        * 日期选择器默认选中今天
* **提交中 (submitting)**:
    * **触发条件**: 用户点击"完成打卡"且表单验证通过
    * **UI变化**:
        * `submitButton` 显示加载动画并禁用
        * 所有表单输入组件禁用
        * 显示全局加载遮罩
* **成功状态 (success)**:
    * **触发条件**: 打卡数据提交成功
    * **UI变化**:
        * 显示成功动画(弹性缩放效果)
        * 显示激励文字："打卡成功！你真棒！"
        * 3秒后自动跳转到历史记录页或首页重置
