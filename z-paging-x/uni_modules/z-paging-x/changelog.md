## 1.0.2 (2026-12-27)
1. `新增` `#cell` 行插槽，默认渲染 `v-model` 绑定的数据，也可通过 `cell-data` 传入分组或筛选后的数据。App 蒸汽模式下使用 `list-view` 和 `#cell` 可复用列表项，旧版默认插槽写法仍可使用。
2. `新增` `z-paging-x-swiper` 组件，支持横滑切换选项卡、标签栏吸顶和独立分页。每个选项卡保留滚动位置，下拉刷新头显示在 banner 上方。
3. `新增` `refresher-only` 仅启用下拉刷新，`hide-empty-view` 可隐藏空数据和加载失败视图。
4. `新增` 点击返回顶部演示 `back-to-top-demo`，普通模式演示改用 `#cell` 和 `cell-data` 展示双列图片。
5. `优化` 下拉进入二楼时，预览内容随下拉距离渐显，达到阈值后松手从当前位置展开，避免先回弹再进入二楼。
6. `优化` App 端 `refresher-complete-duration` 默认值调整为 250ms。Android 松手后更快显示刷新状态，修复 iOS 下拉到一定距离后无法继续拖动的问题。
7. `优化` 聊天模式开启 `auto-hide-keyboard-when-chat` 后，触摸列表时即使系统键盘已隐藏也会触发 `@hidedKeyboard`，方便收起表情面板。修复聊天记录加载动画不转和底部误显示刷新头的问题。
8. `修复` 加载更多失败后页脚停留在加载中、重试跳页的问题（[#6](https://github.com/SmileZXLee/uni-z-paging-x/issues/6)），以及下拉刷新完成后无法继续加载的问题（[#7](https://github.com/SmileZXLee/uni-z-paging-x/issues/7)）。
9. `修复` `refresh()` 刷新多页数据后触底重复请求的问题。`completeByTotal()` 按剩余条数截取数据，正确处理总数为 0 的情况，保留调用方传入的原数组。
10. `修复` 蒸汽模式下空数据图偶发贴顶、VDOM 模式下空列表下拉刷新可能崩溃，以及鸿蒙端空数据内容被刷新头截断的问题（[#9](https://github.com/SmileZXLee/uni-z-paging-x/issues/9)）。
11. `修复` iOS 和鸿蒙端 banner 无法随列表收起、标签栏无法吸顶的问题。修复鸿蒙端选项卡指示线偏移及蒸汽模式下列表滚动后无法横滑切页的问题。
12. `修复` 鸿蒙端刷新图标缺失、同步调用 `complete()` 后刷新头未收回，以及 VDOM 模式下未绑定 `v-model` 时空数据视图不显示的问题。
13. `修复` 快速上下滚动时返回顶部按钮意外消失的问题。
## 1.0.1（2026-09-14）
1.`新增` 适配蒸汽模式(Vapor)：全局配置`setZPXConfig`在蒸汽模式下生效；空数据图在蒸汽模式及web端正确铺满居中；修复蒸汽模式下下拉刷新箭头与loading动画失效的问题；移除蒸汽模式已废弃的`rebound`、`custom-nested-scroll`、`space`等属性的使用。  
2.`新增` 聊天记录模式：props：`use-chat-record-mode`、`auto-hide-keyboard-when-chat`、`auto-adjust-position-when-chat`、`chat-adjust-position-offset`、`auto-to-bottom-when-chat`、`show-chat-loading-when-reload`、`chat-loading-more-default-as-loading`；方法：`addChatRecordData`、`doChatRecordLoadMore`；events：`@cellStyleChange`、`@keyboardHeightChange`、`@hidedKeyboard`；slots：`chatLoading`、`chatNoMore`。  
3.`新增` props：`default-theme-style`、`refresher-theme-style`、`loading-more-theme-style`，支持black、white主题。  
4.`新增` props：`refresher-default-img`、`refresher-pulling-img`、`refresher-refreshing-img`、`refresher-complete-img`、`refresher-refreshing-animated`，支持自定义下拉刷新各状态图片。  
5.`新增` props：`refresher-img-style`、`refresher-title-style`、`refresher-update-time-style`，支持自定义下拉刷新图标及文字样式。  
6.`新增` props：`safe-area-inset-bottom`、`bottom-bg-color`，支持底部安全区域适配及`slot="bottom"`容器背景色。  
7.`新增` props：`associative-container`，蒸汽模式下用于替代`custom-nested-scroll`与外层滚动容器开启嵌套模式。  
8.`新增` 下拉进入二楼：props：`refresher-f2-enabled`、`refresher-f2-threshold`、`refresher-f2-duration`、`show-refresher-f2`、`refresher-go-f2-text`；方法：`goF2`、`closeF2`；events：`@refresherF2Change`；slots：`f2`、`refresherF2`。  
9.`新增` demo：`chat-demo`聊天记录模式演示、`f2-demo`下拉进入二楼演示。  
10.`优化` 下拉刷新箭头、成功图标及loading改为svg绘制，颜色随主题变化。  
11.`优化` demo全部改为组合式API写法，移除`common-setup-demo`。  
12.`优化` 底部加载更多在没有内容时不再渲染，修复web端列表底部多出空白的问题。  
13.`优化` 事件`@refresh`与`@onRefresh`等价，修复蒸汽模式下事件名大小写警告。
## 0.4.0（2026-06-11）
1.`新增` props：`refresher-complete-text`、`refresher-complete-delay`、`refresher-complete-duration`，支持下拉刷新结束状态(complete状态)。  
2.`新增` props：`layout-only`，是否只使用基础布局，设置为true后将关闭mounted自动请求数据、关闭下拉刷新和滚动到底部加载更多，强制隐藏空数据图。  
3.`新增` 方法：`refresh`，刷新列表数据，pageNo和pageSize不会重置，列表数据会重新从服务端获取。  
4.`新增` 方法：`endRefresh`，直接结束下拉刷新状态。  
5.`新增` events：`@onRefresh`，自定义下拉刷新被触发。  
6.`新增` demo：`common-setup-demo`，普通模式演示(组合式API写法)。  
7.`优化` props注释统一为JSDoc格式。
## 0.3.6（2025-08-07）
1.`新增` 添加编译到鸿蒙Next的支持。  
2.`新增` `@query`新增`from`(触发来源)参数。  
3.`新增` `slot=loading`加载中插槽。  
4.`修复` 在部分安卓平台数据为空时可能出现的Java数组越界的报错。  
5.`修复` 在iOS平台下拉刷新箭头未变化的问题。  
6.`修复` `refresherEnabled=false`时下拉刷新报错的问题。  
7.`优化` 修改下拉刷新和底部加载更多状态枚举类型为字符串类型。  
8.`优化` 下拉刷新显示最后更新时间高度判断逻辑。  
## 0.3.2（2025-02-13）
1.`新增` 添加编译到微信小程序的支持。  
2.`优化` 在web平台刷新列表是【点击加载更多】闪动然后消失的问题。  
3.`优化` 其他细节调整。
## 0.3.1（2024-12-03）
1.`新增` events：`@refresherpulling`、`@refresherrefresh`、`@refresherrestore`、`@refresherabort`、`@scrolltolower`、`@scrolltoupper`、`@refresherStatusChange`、`@loadMoreStatusChange`。  
2.`新增` slot="empty"。  
3.`新增` `scrollToTop`、`scrollToBottom`、`scrollToY`添加是否展示滚动动画参数。  
## 0.3.0（2024-10-13）
1.`新增` 添加编译到web的支持。  
2.`优化` 布局方式，使布局更灵活。  
3.`优化` 插件细节调整。  
## 0.2.2（2024-07-08）
增加对iOS的支持
## 0.2.1（2024-03-10）
1.`新增` `scroll-to-top-when-reload`和`clean-list-when-reload`，支持控制reload时是否自动滚动到顶部&reload时是否立即自动清空原list。  
2.`修复` 在HBuilderX4.0+ 中loading动画失效的问题。  
3.`修复` 分页加载到没有更多数据后下拉刷新，底部依然为没有更多状态的问题。  
4.`修复` 在HBuilderX4.0+ 中点击返回顶部按钮展示异常的问题。  
5.`优化` reload自动清空列表；滑动切换选项卡支持下拉刷新。  
## 0.2.0（2024-02-02）
支持HBuilder X 4.0
## 0.1.5（2024-01-22）
1.`新增` 方法：`completeByTotal`，支持通过total判断是否有更多数据。  
2.`新增` 方法：`completeByNoMore`，支持自行判断是否有更多数据。  
3.`新增` demo：空数据图&加载失败。  
4.`新增` `z-paging-x` logo&更新首页导航栏。  
## 0.1.4（2024-01-17）
1.`新增` 一些demo演示。  
2`优化` 更新内置的空数据图&加载失败图。   
## 0.1.3（2024-01-11）
1.`新增` 支持全局配置。  
2.`新增` 支持滚动到底部&滚动到指定位置。  
3.`优化` 更新空数据图默认图片。  
## 0.1.2（2024-01-03）
1.`新增` 滑动切换选项卡+吸顶演示 & list相关配置。  
2.`新增` props `empty-error-text` & `empty-error-img`，支持配置空数据图加载失败文字&图片。  
3.`新增` 方法 `completeByError`，在请求结束(失败)调用此方法，将自动展示失败页面 。  
4.`新增` slots `loadMore`，支持自定义底部加载更多view。  
5.`新增` event `refresh`，支持监听用户下拉刷新。  
6.`修复` 下拉刷新显示最后更新时间时，时间更新可能不及时的问题。  
7.`修复` 下拉刷新和底部加载更多loading动画未持续执行的问题。  
## 0.1.1（2023-12-26）
1.`新增` 支持下拉刷新view自定义各种状态文字&下拉刷新背景色。  
2.`新增` 支持底部加载更多view配置自定义状态文字。  
3.`新增` 支持自定义`z-paging-x`的style。  
4.`新增` 支持自定义空数据图文字和图片。  
5.`新增` 支持列表刷新时自动显示下拉刷新view。  
6.`新增` 点击滚动到顶部按钮。  
7.`新增` 支持配置下拉刷新显示最后刷新时间。  
## 0.1.0（2023-12-23）
首次发布
