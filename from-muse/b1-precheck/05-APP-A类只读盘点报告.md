# APP A 类只读盘点报告

- 日期：2026-12-26
- V1.1 补充修订（2026-12-26，独立复核意见）：U2 状态由 PASS 调整为 PARTIAL（PASS 仅限已取证代码入口范围）；U5 拆分核查完成度与代码兼容性双维度（兼容性结论：不兼容，需改造，见 08 专项）；07 证据索引补强。U7 仍 BLOCKED、Cron 阶段 A 仍 BLOCKED、总结论不变。本轮只改报告，未扩大生产核查、未连生产。
- 设计基线：《校园外卖双配送系统技术设计方案 V1.9.3》（1397 行）
- 任务：《B1 开发前置只读核查任务书 V1.0》
- 边界：全程只读。未修改/创建/删除/移动生产文件，未执行写入或结构变更 SQL，未改代码/模板/API/客户端/配置/计划任务，未部署重启，未触发真实订单或生产任务，未读取密码/Token/密钥/AppSecret，未纳入 2.syz.cab。
- 证据分级：【生产实测】2026-12-26 SSH 只读命令（ls/stat/md5sum/wc/grep/crontab -l/systemctl is-active）；【静态】本地基底代码检查（关键文件已与生产 md5 比对一致，见 07 索引）；【历史】2026-12-20 备份分析，非生产现状。计划、推测、静态结果不写成生产实测。
- 状态标准：PASS / PARTIAL / BLOCKED / NOT VERIFIED / N/A。

工程：本地基底 uniapp/（uni-app+Vue3+Vite，versionName 1.7.8/versionCode 178）。全程只读，未改客户端代码，未读密钥文件内容。A 类是 APP 后续开发前置输入，不是 B1 交付成果；本报告须 CHEN 审核确认后才定接口形态/复用清单/文件清单/工作量。

## 总括

**APP 无任何外卖页面、无外卖接口调用、无商家/平台骑手/商家配送员身份入口。** 仅占位：功能开关表 waimai 键（featureSwitches.js:25）、菜单默认配置 waimai 项（menuConfig.js:21），但抽屉 SUPPORTED 表（19 项）不含 waimai，入口实际不渲染。历史记录「1.7.8 无外卖页」经代码复核属实。

## 1.7 十项逐项

1. **技术栈/结构**：uni-app 3.0.0-4080520251106001、Vue ^3.4.21、Vite 5.2.8；无 Pinia/Vuex/UI 库/axios，reactive 模块单例+自封装请求；src/pages 38 页、components 10、utils 23；android/ 离线打包工程、scripts/ 单测。
2. **登录/Token**：用户名/学号+密码登录、注册等审核；**无 Token/JWT**，Discuz Cookie 会话（zxxy_cookies/formhash/user 本地非加密存储）；api.js 统一 request(op) 拼 plugin.php?id=miniapp&op=，POST 注入 formhash、ping 刷新、App 端 plus.net 手动带 Cookie。身份字段 uid/username/avatar/grouptitle/verify_status/mod_role/is_admin 等，**无商家/骑手/配送员字段**。
3. **买家外卖**：无。pages.json 38 页无店铺/菜品/购物车/结算/订单页；grep waimai|外卖|商家|骑手|配送员|配送 仅 4 处占位；「订单」仅积分商城 mall_orders。
4. **路由/底栏/UI**：38 页无分包；原生 tabBar 被 hideTabBar，实际自制 TabBar 5 项（首页/圈子/发帖凸起/消息角标/我的）；汉堡抽屉三区由服务端菜单下发、只渲染 SUPPORTED 19 项；主蓝 #0f6bc2、rpx、安全区、夜间胶囊、OrbitLoading、FeatureClosed；色值散落各页无令牌文件。
5. **API 调用**：baseURL 唯一 https://1.syz.cab/；形态只有 plugin.php?id=miniapp&op=<op>（约 105 个 op+6 上传类，清单见证据索引）；例外 version.json、campus_map.php web-view、/chen web-view、默认头像。**无任何 waimai_* op**。
6. **推送/轮询**：无 uni-push/厂商推送（manifest modules 空）；notify_poll 前台 30 秒/后台 60 秒+原生前台服务轮询+本地通知，分类仅私信/回复/点赞/好友/活动/系统；**无订单提醒**。被冻结/杀进程收不到，onShow 补拉。
7. **身份入口**：无商家/骑手/配送员入口；仅论坛角色（普通/已核验/版主超版/admin）；我的页无钱包/订单/商家/骑手入口。
8. **版本/发布**：1.7.8/178，包名 cab.syz.zhangshangxiaoyuan；version.json 应用内升级+md5 校验+原生安装，自有服务器分发未上商店；DCloud 离线 SDK 工程，build.gradle 存在 signing 配置（只报存在性），工程内无 keystore/jks 文件。config.js 有陈旧 version 0.1.0-preview 残留。
9. **与小程序共用**：同后端同 miniapp 插件同 Cookie+formhash 口径；**op=waimai_order 未被 APP 调用**（grep 零命中），外卖契约未共用，需新建（B 类）。
10. **独立接口/数据源**：基本无。业务全走 miniapp 插件，无独立外卖服务/第三方 API/本地 DB；例外导航与后台 web-view、version.json；campusNavData.js 为无引用死文件。

## 三端现状

| 端 | 页面 | 接口 | 身份 | 配送字段 | 结论 |
|---|---|---|---|---|---|
| 买家 | 无 | 无 waimai op | 论坛用户+核验 | 无 | 未做 |
| 商家 | 无 | 无 | 无商家字段 | 无 delivery_mode 等 | 未做 |
| 平台骑手/商家配送员 | 无 | 无 | 无身份/绑定 | 无取送/改派状态 | 未做，两者均不存在 |

U2 关联说明（V1.1）：APP 现行无外卖入口已静态证实，属 U2 已取证范围；APP 未来买家入口属 B/C 类未开发、未验证，不计入 U2 已查入口。

可复用地基：登录态封装、waimai 开关已注册、菜单下发机制、轮询通知引擎、图片上传、定位权限、admin 判断、升级链路。

## 待适配清单（分批标注）

**需 B1 服务端支持（APP B 类另行授权，客户端前置）**：me/身份接口下发外卖角色（商家店铺/骑手/配送员绑定）；买家 op 契约（店铺/菜品/下单幂等/订单状态与 delivery_mode 快照）；商家 op 契约（接单选模式锁定/出餐/配送员邀请绑定解绑/改派/钱包）；骑手配送员 op 契约（大厅仅平台单/任务/取送/收入）；notify_poll 扩展订单增量；菜单下发 waimai 项口径。

**B2（商家侧+小程序买家兼容）APP 部分**：商家页（接单/选模式/出餐/配送员管理/营业开关）、角色入口显隐。

**B3（骑手配送员+结算）**：骑手大厅/取送/收入、配送员任务页（身份隔离）、订单提醒分类与跳转、结算流水页。

**B4（买家完善+收尾三端验收）**：买家全链路、抽屉 SUPPORTED 补 waimai+开关门禁、管理入口口径、三端真机验收与升级发布。

**风险**：无离线推送，提醒靠 30/60 秒轮询+前台服务，锁屏冻结延迟不可控；时效敏感环节不能假设 APP 实时到达。
