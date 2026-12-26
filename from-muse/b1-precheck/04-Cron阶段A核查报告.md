# Cron 阶段 A 核查报告

- 日期：2026-12-26
- V1.1 补充修订（2026-12-26，独立复核意见）：U2 状态由 PASS 调整为 PARTIAL（PASS 仅限已取证代码入口范围）；U5 拆分核查完成度与代码兼容性双维度（兼容性结论：不兼容，需改造，见 08 专项）；07 证据索引补强。U7 仍 BLOCKED、Cron 阶段 A 仍 BLOCKED、总结论不变。本轮只改报告，未扩大生产核查、未连生产。
- 设计基线：《校园外卖双配送系统技术设计方案 V1.9.3》（1397 行）
- 任务：《B1 开发前置只读核查任务书 V1.0》
- 边界：全程只读。未修改/创建/删除/移动生产文件，未执行写入或结构变更 SQL，未改代码/模板/API/客户端/配置/计划任务，未部署重启，未触发真实订单或生产任务，未读取密码/Token/密钥/AppSecret，未纳入 2.syz.cab。
- 证据分级：【生产实测】2026-12-26 SSH 只读命令（ls/stat/md5sum/wc/grep/crontab -l/systemctl is-active）；【静态】本地基底代码检查（关键文件已与生产 md5 比对一致，见 07 索引）；【历史】2026-12-20 备份分析，非生产现状。计划、推测、静态结果不写成生产实测。
- 状态标准：PASS / PARTIAL / BLOCKED / NOT VERIFIED / N/A。

## 结论：阶段 A 仍 BLOCKED，未解除

阶段 A 原定义（V1.9.3 第 2.7 节）：B1 前独立测试环境（独立 Discuz 实例+独立数据库、与生产隔离）最小验证——注册每分钟测试 cron、心跳间隔≤70 秒（有访问时）、模拟超时单到期后 2 分钟内推进、页面兜底与 cron 并发只推进一次、停访补触发只推进一次。本次未做该实测，无独立环境验证记录，不得解除 BLOCKED，不得将生产现状推演写成实测通过。

## 生产现状【生产实测 2026-12-26】

- source/include/cron/ 共 22 个 php + index.htm，全部 www-data；含 gradeup 先例 cron_grade_promotion.php（644，mtime 2026-12-04）；**无 waimai 相关 cron 文件**。
- data/cache/ 无 cron 缓存文件（77 文件全 js/css，未读缓存内容）。
- 系统 crontab：root 仅腾讯云 stargate 每 5 分钟一条，无论坛/waimai 任务；www-data 无 crontab；/etc/cron.d 为系统与云厂商项（未读内容）。
- 服务：nginx、php8.3-fpm、mariadb、cron 均 active。
- pre_common_cron 表行数/waimai 相关行：DB 不可达，**未核**（NOT VERIFIED）。waimai 插件 XML 10 模块无 cron 注册【静态】，与文件清单一致，推定无 waimai 计划任务行，但不写成实测。

## 机制与风险

- Discuz 计划任务不是系统定时器：靠页面请求检查 cronnextrun、到期在请求内顺带执行；无人访问不触发；分钟粒度，minute 多值写法未实测（设计 1.4）。核心 cron 源码不在本地基底。
- 接入条件：gradeup 先例证明代码注册 common_cron+脚本放 source/include/cron+刷新 cronnextrun 可行【静态】；双配送超时扫描与 Outbox 调度共用同一业务函数、条件更新防重复（设计 2.7），设计层面具备安全接入条件，**运行层面未验证**。
- 重复/并发/漏执行风险：并发靠 assign_seq/event_key/processing_token 条件更新单赢家（设计）；漏执行风险真实存在（夜间无人访问超时不推进、通知不发出），靠页面惰性兜底；重复执行靠唯一键与条件更新。以上均为设计推演，阶段 A 实测前不作保证。
- 本次未新增计划任务、未改 crontab、未触发生产任务。

## 解除 BLOCKED 的路径（待 CHEN 批准）

1. CHEN 批准独立测试环境方案（隔离实例+独立库，不接触生产）。
2. 按 2.7 阶段 A 五步实测并记录心跳/推进/并发/补触发证据。
3. 通过后阶段 B（B1 正式脚本+注册）在测试环境同标准复验（T25/T29）。
4. N1 不变：不加服务器 crontab；变更须 CHEN 重新批准。
