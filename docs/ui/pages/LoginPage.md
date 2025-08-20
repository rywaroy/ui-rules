---
pageName: "LoginPage"
pageTitle: "登录/注册页"
route: "/login"
description: "用户通过手机号和短信验证码进行快速登录或注册的页面"
dataDependencies: ["用户登录状态", "短信验证码服务"]
components:
  - componentId: "phoneInput"
    type: "Input"
    label: "手机号码"
    properties:
      placeholder: "请输入手机号"
      type: "tel"
      maxLength: 11
      visualStyle: "primary"
      borderRadius: "6px"
    dataBinding: "loginForm.phone"
    validation: "手机号格式验证"
  - componentId: "codeInput"
    type: "Input"
    label: "验证码"
    properties:
      placeholder: "请输入验证码"
      type: "text"
      maxLength: 6
      visualStyle: "primary"
      borderRadius: "6px"
    dataBinding: "loginForm.code"
    validation: "验证码格式验证"
  - componentId: "sendCodeButton"
    type: "Button"
    label: "获取验证码"
    properties:
      variant: "secondary"
      borderRadius: "6px"
      visualStyle: "secondary"
      countdown: true
    dataBinding: "N/A"
  - componentId: "loginButton"
    type: "Button"
    label: "登录/注册"
    properties:
      variant: "primary"
      size: "large"
      borderRadius: "8px"
      visualStyle: "primary"
      gradient: true
    dataBinding: "N/A"
interactions:
  - trigger: "用户点击sendCodeButton"
    action: "发送短信验证码"
    feedback: "按钮显示倒计时状态"
  - trigger: "用户点击loginButton"
    action: "调用登录API"
    feedback: "显示加载状态"
  - trigger: "登录成功"
    action: "跳转至首页"
    feedback: "显示成功提示"
states:
  - name: "loading"
    condition: "API请求进行中"
    uiChanges: 
      - "loginButton组件显示加载状态并禁用"
      - "显示加载指示器"
  - name: "error"
    condition: "登录失败或验证失败"
    uiChanges:
      - "显示错误提示信息"
      - "相关输入框边框变为错误色"
  - name: "countdown"
    condition: "发送验证码后"
    uiChanges:
      - "sendCodeButton显示倒计时并禁用"
---

# 页面规格说明：登录/注册页

## 1. 基础信息 (Basic Information)

* **页面名称 (ID)**: `LoginPage`
* **页面路由 (Route)**: `/login`
* **核心功能描述**: 用户通过手机号和短信验证码进行快速登录或注册的页面
* **初始数据依赖**: 
    * `用户登录状态`
    * `短信验证码服务`

## 2. 元素信息 (Element Information)

此页面包含以下核心UI组件：

| 组件ID (Component ID) | 组件类型 (Type) | 标签/内容 (Label/Content) | 属性/配置 (Properties/Config) | 数据绑定 (Data Binding) |
| :-------------------- | :---------------- | :------------------------ | :------------------------------ | :-------------------- |
| `phoneInput` | `Input` | `手机号码` | `placeholder: "请输入手机号", type: "tel", maxLength: 11, borderRadius: "6px"` | `loginForm.phone` |
| `codeInput` | `Input` | `验证码` | `placeholder: "请输入验证码", type: "text", maxLength: 6, borderRadius: "6px"` | `loginForm.code` |
| `sendCodeButton` | `Button` | `获取验证码` | `variant: "secondary", borderRadius: "6px", countdown: true` | `N/A` |
| `loginButton` | `Button` | `登录/注册` | `variant: "primary", size: "large", borderRadius: "8px", gradient: true` | `N/A` |

## 3. 布局设计 (Layout Design)

**页面结构**: 采用居中垂直布局的单列卡片设计，符合移动端登录页面的标准模式。

**具体布局方案**:
- **整体容器**: 使用全屏高度的flex布局，内容垂直居中
- **主卡片区域**: 
  - 宽度: 移动端占满屏幕宽度减去32px边距，最大宽度400px
  - 背景: 白色卡片，圆角12px，轻微阴影
  - 内边距: 24px
- **内容排列**: 
  - Logo/标题区域 (顶部)
  - 手机号输入框 (16px间距)
  - 验证码输入框与获取验证码按钮的组合行 (16px间距)
  - 登录按钮 (24px间距)
  - 用户协议文字 (底部)

**视觉层次**: 
- 使用活力橙色(#FF6B35)的主按钮作为视觉焦点
- 输入框采用6px圆角，聚焦时边框变为主色
- 获取验证码按钮使用辅助色样式，与主按钮形成层次对比

## 4. 交互 (Interactions)

### 4.1 用户操作 (User Actions)

定义了用户与组件交互后触发的行为。

* **当用户点击 `sendCodeButton` 时**:
    * **触发动作**: 发送短信验证码
    * **UI反馈**: 按钮显示60秒倒计时并禁用，文字变为"xx秒后重试"
* **当用户点击 `loginButton` 时**:
    * **触发动作**: 调用登录API，验证手机号和验证码
    * **UI反馈**: 按钮显示加载状态，禁用所有交互
* **当用户在输入框中输入时**:
    * **触发动作**: 实时更新对应的表单数据
    * **UI反馈**: 清除之前的错误状态样式

### 4.2 页面状态 (Page States)

定义了页面在不同条件下的视觉和行为表现。

* **加载中 (loading)**:
    * **触发条件**: 登录API请求进行中
    * **UI变化**:
        * `loginButton` 组件显示加载动画并禁用
        * 所有输入框禁用
        * 显示全局加载遮罩
* **错误状态 (error)**:
    * **触发条件**: API请求失败、手机号格式错误或验证码错误
    * **UI变化**:
        * 在表单下方显示错误信息提示
        * 相关的输入框边框变为错误色(#F44336)
        * 错误提示文字使用错误色
* **倒计时状态 (countdown)**:
    * **触发条件**: 成功发送验证码后
    * **UI变化**:
        * `sendCodeButton` 显示倒计时文字并禁用
        * 倒计时结束后恢复正常状态
