---
# ===============================================================
# This YAML frontmatter will be automatically populated by the agent.
# Do not edit this section manually in this template file.
# ===============================================================
---

# 页面规格说明：{{ pageTitle }}

## 1. 基础信息 (Basic Information)

* **页面名称 (ID)**: `{{ pageName }}`
* **页面路由 (Route)**: `{{ route }}`
* **核心功能描述**: {{ description }}
* **初始数据依赖**: 
    * `{{ dataDependencies }}`

## 2. 元素信息 (Element Information)

此页面包含以下核心UI组件：

| 组件ID (Component ID) | 组件类型 (Type) | 标签/内容 (Label/Content) | 属性/配置 (Properties/Config) | 数据绑定 (Data Binding) |
| :-------------------- | :---------------- | :------------------------ | :------------------------------ | :-------------------- |
| | | | | |
| `emailInput` | `Input` | `邮箱地址` | `placeholder: "请输入您的邮箱"` | `loginForm.email` |
| `submitButton` | `Button` | `登录` | `variant: primary` | `N/A` |

## 3. 布局设计 (Layout Design)

{{ agent生成的页面布局方案 }}

## 4. 交互 (Interactions)

### 4.1 用户操作 (User Actions)

定义了用户与组件交互后触发的行为。

* **当用户点击 `{{ submitButton.componentId }}` 时**:
    * **触发动作**: `{{ interactions[0].action }}` (例如: 调用登录API)
* **当用户在 `{{ emailInput.componentId }}` 中输入时**:
    * **触发动作**: 更新 `{{ emailInput.dataBinding }}` 的值。

### 4.2 页面状态 (Page States)

定义了页面在不同条件下的视觉和行为表现。

* **加载中 (loading)**:
    * **触发条件**: {{ states[0].condition }} (例如: 登录API正在请求时)
    * **UI变化**:
        * {{ states[0].uiChanges[0] }} (例如: `submitButton` 组件被禁用)
        * {{ states[0].uiChanges[1] }} (例如: 显示加载指示器)
* **错误状态 (error)**:
    * **触发条件**: API请求失败或表单验证失败时。
    * **UI变化**:
        * 在表单下方显示错误信息提示。
        * 相关的输入框（如`emailInput`）边框变红。