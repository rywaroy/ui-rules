---
pageName: "ProfilePage"
pageTitle: "个人信息页"
route: "/profile"
description: "用户查看和编辑个人基础信息的页面"
dataDependencies: ["用户个人信息", "头像上传服务"]
components:
  - componentId: "avatarDisplay"
    type: "Avatar"
    label: "用户头像"
    properties:
      size: "large"
      editable: true
      borderRadius: "50%"
      visualStyle: "primary"
    dataBinding: "user.avatar"
  - componentId: "avatarUpload"
    type: "ImageUpload"
    label: "更换头像"
    properties:
      accept: "image/*"
      maxSize: "2MB"
      cropEnabled: true
      visualStyle: "primary"
    dataBinding: "user.avatar"
  - componentId: "nicknameInput"
    type: "Input"
    label: "昵称"
    properties:
      placeholder: "请输入昵称"
      maxLength: 15
      required: true
      visualStyle: "primary"
      borderRadius: "6px"
    dataBinding: "user.nickname"
    validation: "2-15个字符"
  - componentId: "genderSelector"
    type: "RadioGroup"
    label: "性别"
    properties:
      options: ["男", "女"]
      optional: true
      visualStyle: "primary"
    dataBinding: "user.gender"
  - componentId: "heightInput"
    type: "Input"
    label: "身高 (cm)"
    properties:
      placeholder: "请输入身高"
      type: "number"
      min: 100
      max: 250
      optional: true
      visualStyle: "primary"
      borderRadius: "6px"
    dataBinding: "user.height"
  - componentId: "weightInput"
    type: "Input"
    label: "体重 (kg)"
    properties:
      placeholder: "请输入体重"
      type: "number"
      min: 30
      max: 200
      optional: true
      visualStyle: "primary"
      borderRadius: "6px"
    dataBinding: "user.weight"
  - componentId: "saveButton"
    type: "Button"
    label: "保存"
    properties:
      variant: "primary"
      size: "large"
      borderRadius: "8px"
      visualStyle: "primary"
      gradient: true
    dataBinding: "N/A"
  - componentId: "logoutButton"
    type: "Button"
    label: "退出登录"
    properties:
      variant: "outline"
      color: "error"
      size: "large"
      borderRadius: "8px"
      visualStyle: "error"
    dataBinding: "N/A"
interactions:
  - trigger: "用户点击avatarDisplay"
    action: "打开头像选择器"
    feedback: "显示头像编辑模态框"
  - trigger: "用户上传新头像"
    action: "预览并裁剪头像"
    feedback: "显示裁剪工具"
  - trigger: "用户修改任意字段"
    action: "标记表单为已修改"
    feedback: "保存按钮变为激活状态"
  - trigger: "用户点击saveButton"
    action: "保存个人信息"
    feedback: "显示保存成功提示"
  - trigger: "用户点击logoutButton"
    action: "显示确认对话框"
    feedback: "弹出确认退出对话框"
states:
  - name: "view_mode"
    condition: "页面初始加载"
    uiChanges:
      - "显示当前用户信息"
      - "所有字段为只读状态"
      - "显示编辑按钮"
  - name: "edit_mode"
    condition: "用户点击编辑"
    uiChanges:
      - "所有字段变为可编辑状态"
      - "显示保存和取消按钮"
  - name: "saving"
    condition: "保存信息中"
    uiChanges:
      - "saveButton显示加载状态并禁用"
      - "所有输入框禁用"
  - name: "logout_confirm"
    condition: "用户点击退出登录"
    uiChanges:
      - "显示确认对话框"
      - "背景添加遮罩"
---

# 页面规格说明：个人信息页

## 1. 基础信息 (Basic Information)

* **页面名称 (ID)**: `ProfilePage`
* **页面路由 (Route)**: `/profile`
* **核心功能描述**: 用户查看和编辑个人基础信息的页面
* **初始数据依赖**: 
    * `用户个人信息`
    * `头像上传服务`

## 2. 元素信息 (Element Information)

此页面包含以下核心UI组件：

| 组件ID (Component ID) | 组件类型 (Type) | 标签/内容 (Label/Content) | 属性/配置 (Properties/Config) | 数据绑定 (Data Binding) |
| :-------------------- | :---------------- | :------------------------ | :------------------------------ | :-------------------- |
| `avatarDisplay` | `Avatar` | `用户头像` | `size: "large", editable: true, borderRadius: "50%"` | `user.avatar` |
| `avatarUpload` | `ImageUpload` | `更换头像` | `accept: "image/*", maxSize: "2MB", cropEnabled: true` | `user.avatar` |
| `nicknameInput` | `Input` | `昵称` | `placeholder: "请输入昵称", maxLength: 15, required: true` | `user.nickname` |
| `genderSelector` | `RadioGroup` | `性别` | `options: ["男", "女"], optional: true` | `user.gender` |
| `heightInput` | `Input` | `身高 (cm)` | `type: "number", min: 100, max: 250, optional: true` | `user.height` |
| `weightInput` | `Input` | `体重 (kg)` | `type: "number", min: 30, max: 200, optional: true` | `user.weight` |
| `saveButton` | `Button` | `保存` | `variant: "primary", size: "large", gradient: true` | `N/A` |
| `logoutButton` | `Button` | `退出登录` | `variant: "outline", color: "error", size: "large"` | `N/A` |

## 3. 布局设计 (Layout Design)

**页面结构**: 采用垂直滚动的单列布局，头像区域突出显示，表单字段分组排列。

**具体布局方案**:
- **整体容器**: 
  - 使用全屏高度，考虑顶部状态栏和底部导航栏
  - 主内容区域可滚动，内边距16px
- **头像区域**:
  - 顶部居中的大尺寸头像(96px × 96px)
  - 头像下方显示"点击更换头像"提示文字
  - 使用白色卡片背景，圆角12px，垂直内边距32px
- **信息表单区域**:
  - 白色卡片容器，圆角12px，内边距20px
  - 表单字段垂直排列，每个字段间距20px
  - 必填字段(昵称)标签带红色星号标记
  - 数值输入框(身高/体重)右侧显示单位文字
- **操作按钮区域**:
  - 底部固定或跟随内容的按钮组
  - "保存"按钮使用主色渐变，"退出登录"使用错误色轮廓样式
  - 按钮间距16px，垂直排列

**视觉层次**:
- 头像作为页面焦点，使用最大的视觉权重
- 必填字段(昵称)使用更强的视觉强调
- 选填字段使用较轻的视觉样式
- 保存按钮使用主色，退出登录使用警告色

## 4. 交互 (Interactions)

### 4.1 用户操作 (User Actions)

定义了用户与组件交互后触发的行为。

* **当用户点击 `avatarDisplay` 时**:
    * **触发动作**: 打开头像选择器，支持拍照或从相册选择
    * **UI反馈**: 显示头像编辑模态框，包含裁剪工具
* **当用户上传新头像时**:
    * **触发动作**: 预览并裁剪头像，支持缩放和旋转
    * **UI反馈**: 实时预览裁剪效果，显示确认和取消按钮
* **当用户修改任意字段时**:
    * **触发动作**: 标记表单为已修改状态
    * **UI反馈**: 保存按钮从禁用变为激活状态，显示未保存提示
* **当用户点击 `saveButton` 时**:
    * **触发动作**: 验证表单数据并保存到服务器
    * **UI反馈**: 显示加载状态，成功后显示保存成功提示
* **当用户点击 `logoutButton` 时**:
    * **触发动作**: 显示确认对话框
    * **UI反馈**: 弹出"确定要退出登录吗？"的确认对话框

### 4.2 页面状态 (Page States)

定义了页面在不同条件下的视觉和行为表现。

* **查看模式 (view_mode)**:
    * **触发条件**: 页面初始加载时
    * **UI变化**:
        * 显示当前用户的所有信息
        * 所有字段为只读状态，显示为文本形式
        * 显示"编辑资料"按钮
* **编辑模式 (edit_mode)**:
    * **触发条件**: 用户点击"编辑资料"按钮
    * **UI变化**:
        * 所有字段变为可编辑的输入框状态
        * 显示"保存"和"取消"按钮
        * 头像显示编辑图标覆盖层
* **保存中 (saving)**:
    * **触发条件**: 用户点击保存且表单验证通过
    * **UI变化**:
        * `saveButton` 显示加载动画并禁用
        * 所有输入框临时禁用
        * 显示"正在保存..."的全局提示
* **退出确认 (logout_confirm)**:
    * **触发条件**: 用户点击"退出登录"按钮
    * **UI变化**:
        * 显示模态确认对话框
        * 背景添加半透明遮罩
        * 对话框包含"取消"和"确定退出"按钮
