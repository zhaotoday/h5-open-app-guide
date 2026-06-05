# H5 唤醒 APP 技术方案入门级介绍

> 文章来源：https://juejin.cn/post/7594087108594237503

## 什么是 H5 唤醒 App

“唤醒 App”指的是：从「另一个应用 / 系统环境」跳转并打开「你本地已安装的 App」。

典型来源端：浏览器、微信 / QQ 等、其他第三方 App、短信 / 邮件、推送通知、二维码。

目标端：你已经安装在手机里的原生 App，并且能启动 App 并跳到指定页面。

## 唤醒 App 的技术方案

### deep link

deep link 本质上是“让操作系统把一次跳转请求路由给某个 App 处理”。浏览器 / 微信并不是主动打开 App，而是把一个“链接”交给系统，由系统决定谁能处理。这是系统能力，不是 JS 技巧。

### 为什么会有这么多种唤醒方案？

1. iOS 和 Android 的系统模型不同
2. 安全策略不同
3. 浏览器、微信等容器各自加了限制

主流方案分三类：URL Scheme、Universal Link（iOS 官方）、App Link / Chrome Intents（Android 官方）。

### 方案 1：URL Scheme

一个典型的 URL Scheme：myapp://page/detail?id=123

- myapp：协议名（Scheme），App 的唯一标识符
- page/detail：业务路径
- id=123：携带参数

Scheme 生效前提：App 必须提前向系统注册这个协议名。系统维护映射关系，流程为：URL → 操作系统 → 查找注册关系 → 启动对应 App → 传递参数。

#### H5 侧实现方式

① 通过 window.location.href 跳转

window.location.href = 'zhihu://'

会破坏页面状态，在微信中常被拦截，无法判断 App 是否安装。

② 通过隐藏 iframe 触发跳转

const iframe = document.createElement('iframe')
iframe.style.display = 'none'
iframe.src = 'zhihu://'
document.body.appendChild(iframe)

避免页面跳转，但现已被多数浏览器限制。

③ 通过 <a> 标签跳转

<a href="zhihu://">打开知乎 App</a>

依赖用户点击，符合安全模型，成功率较高。

④ 通过 JS Bridge 由原生侧发起（混合开发最推荐）

window.miduBridge.call('openAppByRouter', { url: 'zhihu://' })

不受浏览器策略影响，成功率最高。

#### 实际开发问题：如何判断唤起成功？

前端不存在可靠、100% 准确的方式判断 URL Scheme 是否唤起成功。

目前主流“推测”方案：

方式一：页面可见性变化

let hidden = false
document.addEventListener('visibilitychange', () => {
  if (document.hidden) hidden = true
})
setTimeout(() => {
  if (!hidden) { /* 大概率唤起失败 */ }
}, 1500)

方式二：定时器兜底跳转

location.href = 'zhihu://'
setTimeout(() => {
  location.href = 'https://appstore.xxx.com'
}, 2000)

例外：通过 JS Bridge 由原生发起时，可获得明确回调结果。

#### Scheme 方案的其他缺点

- 协议名可能被重复注册或占用
- 部分 App 或容器主动屏蔽（如微信、QQ）
- 无统一管理和安全约束，易被恶意利用

### 方案 2：Universal Link / App Link

iOS 的 Universal Link 和 Android 的 App Link / Chrome Intents，核心是通过 HTTPS 链接 + 系统校验，让唤醒更安全可靠。

#### 2.1 Universal Link（iOS）

iOS 9+ 功能，通过 HTTPS 链接唤醒 App。

优势：自然降级（未安装则打开网页）、无确认弹窗、安全可靠（域名绑定）。

H5 侧代码（与普通跳转一致）：

window.location.href = 'https://oia.zhihu.com/questions/64966868'

<a href="https://oia.zhihu.com/questions/64966868">打开 App</a>

注意：在微信中仍可能被拦截；须由用户点击触发。

#### 2.2 App Link / Chrome Intents（Android）

H5 侧触发方式：

① 普通 HTTPS 链接触发 App Link

window.location.href = 'https://www.example.com/product/123'

② Intent URL 触发 Chrome Intents

window.location.href = 'intent://product/123#Intent;scheme=myapp;package=com.example.app;end'

#### 2.3 相比 Scheme 的优势

- 安全：域名验证避免劫持或重复注册
- 成功率高：系统直接控制唤醒流程
- 可自然降级：未安装时自动跳网页或商店
- 用户体验好：不弹确认框

#### 2.4 需要注意的点

- 仍会被部分容器拦截（尤其是微信）
- 域名和 App 绑定需服务端 + App 配置同步
- Android 不同浏览器行为可能有差异

### 方案 3：微信环境下的唤醒方案

微信环境下传统方案几乎失效：Scheme 被拦截，Universal Link 成功率有限。

#### 3.1 可行方案

① 跳转到 App Store / 应用商店

window.location.href = 'https://apps.apple.com/cn/app/idxxxxxx'

② 使用中转页 / 提示页

<button id="openAppBtn">打开 App</button>
<script>
document.getElementById('openAppBtn').addEventListener('click', function() {
  window.location.href = 'myapp://page/detail?id=123'
  setTimeout(() => {
    window.location.href = 'https://apps.apple.com/cn/app/idxxxxxx'
  }, 2000)
})
</script>

③ 小程序或企业号协作

通过企业微信 JS-SDK 等接口调起 App，成功率高但仅限特定生态。

④ 微信开放标签 <wx-open-launch-app>（Android）

<wx-open-launch-app
  appid="wx123"
  extinfo="page=home&id=123">
  <script type="text/wxtag-template">
    <button>打开 App</button>
  </script>
</wx-open-launch-app>

前提：公众号需认证，App 需在白名单内。仅适用于 Android。

⑤ 微信环境下 iOS 唤醒：Universal Link

<a href="https://oia.zhihu.com/questions/64966868">打开 App</a>

iOS 微信中唯一可行方案，成功率最高，须确保 Universal Link 配置正确。
