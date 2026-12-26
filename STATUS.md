# STATUS

- 更新时间：2026-12-26
- 当前文档：`docs/05-校园外卖双配送系统技术设计方案 V1.9.3.md`（1397 行，含二轮审查 T13 修正注）
- 验收报告：`from-muse/V1.9.2→V1.9.3 文档修订验收报告.md`（49 行，
  含修改对照表、四项决策逐项验收、一致性检查、剩余待决策清单）
- GPT 审查意见存档：`from-gpt/2026-12-26-V1.9.1审查意见.md`（57 行；
  GPT 审查结论与 P1 三项由 CHEN 转发、Muse 据任务书整理存档，
  GPT 原文未直接写入仓库）
- 写入方：Muse
- 状态：CHEN 四项业务决策已确认并落地，形成 V1.9.3；
  ChatGPT 第二轮审查发现 T13 attempts 表述歧义，已修正
  （见 `from-muse/V1.9.3-T13修正说明.md`），
  **待 CHEN 与 ChatGPT 再次审核**。不宣布设计方案通过。
- 四项决策：①审计方案 A 独立追加式表 pre_waimai_notify_admin_log
  定版，第八张表业务方案已批准、仅改文档不建表，八表全归 B1，
  六字段废止；②已确认未取餐解绑保留配送权，商家可改派并记录
  操作人/原因/时间、通知相关人员；③本人解绑不能单方面放弃
  已确认订单，须商家改派后释放；④清理定版已发送 90 天、
  明确放弃 180 天、UNKNOWN/待核实/未明确放弃禁止自动清理、
  不得仅凭 status=3 删除。另补充管理员全局停用跨商家规则，
  与商家解绑边界分开（新增 T37/T38）。
- 剩余待 CHEN 决策：abandon 后再操作/误放弃纠正、审计表保留期、
  本人解绑申诉升级时限、全局停用安全档标准等
  （见验收报告第五节）。
- B1 前置只读核查 V1.0 已完成（2026-12-26，报告在
  `from-muse/b1-precheck/01–09`，含 V1.1 补充修订）：结论**不具备进入 B1 的条件，
  继续保持 BLOCKED**。U8 PASS，U2 PARTIAL（代码入口已证、非代码入口未验证），
  U5 核查完成但代码不兼容需改造（见 08），U1/U9 PARTIAL，
  U3/U4/U7 BLOCKED，U6 NOT VERIFIED；生产代码与基底 md5 一致，
  但生产 DB 无只读通道（免密被拒）、U7 硬门槛未过、
  Cron 阶段 A 未实测。APP A 盘点完成（无外卖页/接口/身份入口），
  待 CHEN 确认。待 CHEN 决策：DB 只读通道、独立测试环境、
  U3 分类、APP 盘点确认与 B/C/D 授权等（见 06 阻断清单）。
  核查不构成 B1 授权，未启动 B1、未碰生产写入。
- SQL 条件修正（2026-12-26）：补查 SQL 与 V1.9.3 统计口径中
  `uniq_key LIKE 'settle_m_%'/'settle_r_%'` 已改
  `LEFT(uniq_key, 9) = 'settle_m_'/'settle_r_'`
  （见 `from-muse/b1-precheck/10-SQL条件修正对照与验收.md`）；
  U7/Cron 仍 BLOCKED，未取得新生产证据，B1 仍不具备启动条件。
- 生产 DB 只读访问准备（2026-12-26）：MariaDB 10.11.14 active、
  仅监听 127.0.0.1:3306、11 张外卖表文件存在；独立只读账号方案
  见 `from-muse/b1-precheck/11-生产数据库只读访问现状与安全方案.md`，
  待 CHEN 批准，未建账号。U7/Cron 仍 BLOCKED，B1 不启动。
- 只读账号最小权限修订 V1.1（2026-12-26）：11 号报告改字段级
  最小授权（8 表，config 移出，排除表结构改管理员代跑），
  对照验收见 `from-muse/b1-precheck/12-最小权限修订V1.1对照与验收.md`；
  未建账号，U7/Cron 仍 BLOCKED，不代表批准建号/访问生产/B1。
- 只读访问方案 V1.2 严格修订（2026-12-26）：现行口径
  `from-muse/b1-precheck/11-生产数据库只读访问现状与安全方案V1.2.md`
  取代 V1.1（旧 11/12 存档）；U3 JOIN 修正 `o.merchant_id=m.id`
  （静态证据，生产 NOT VERIFIED）、删除一切生产写操作试探只认
  SHOW GRANTS、八表逐项审核删 dish_id 多余授权、06 补查 SQL
  改 Q1–Q12 只引用授权列；对照验收见
  `from-muse/b1-precheck/12-V1.2修订对照与验收报告.md`。
  未建账号、未执行 SQL，U7/Cron 仍 BLOCKED，B1 不具备启动条件。
- 只读访问方案 V1.3 技术安全修订（2026-12-26）：现行口径
  `from-muse/b1-precheck/11-生产数据库只读访问现状与安全方案V1.3.md`
  取代 V1.2；取消钱包/流水字段级直读为默认（字段级 SELECT 不能
  强制聚合），优先方案 A 管理员代执行审核过的聚合 SQL，
  方案 B 只读账号须单独论证；pre_common_cron 移出授权主清单
  标 NOT VERIFIED、Q1 降级；Q11 静态证据查明 order_item.price
  整数元、goods_fen 分，06 公式改 SUM(price*qty)*100
  （生产 NOT VERIFIED）；对照验收见
  `from-muse/b1-precheck/13-V1.3技术安全修订对照与验收报告.md`。
  未建账号/视图、未执行 SQL，U7/Cron 仍 BLOCKED，B1 不具备启动条件。
- 只读访问方案 V1.3.1 补充修订（2026-12-26）：现行口径
  `from-muse/b1-precheck/11-生产数据库只读访问现状与安全方案V1.3.1.md`
  取代 V1.3；Q11 改逐订单核对（总额相等不证明逐单正确）、
  Q7 不再输出完整 uniq_key（SQL 只出组数/分类，脱敏标识改
  管理员受控密钥 HMAC-SHA256 128 bit，废止无密钥 SHA2 前
  12 位，密钥管理/脚本待批准前清单 BLOCKED）、
  明示 ChatGPT 未独立读取 PHP 源码；对照验收见
  `from-muse/b1-precheck/14-V1.3.1补充修订与验收报告.md`。
  未建账号/视图、未执行 SQL，U7/Cron 仍 BLOCKED，B1 不具备启动条件。
- 全流程复核（2026-12-26）：按十阶段复核 V1.3.1，修正 Q11
  goods_fen NULL 分类、Q9 计数口径等 6 处，14 号升级 22 问验收；
  U7/Cron 仍 BLOCKED，B1 不具备启动条件，无生产变更。
- 方案 A 任务书正式版编制（2026-12-26）：CHEN 已选由 Muse
  通过 SSH 代执行，但尚未授权执行。15 号任务书 V1.0 与
  16 号待批准 SQL 执行清单（06 Q1–Q12 原文+结构代跑，
  逐条批准勾选）已编制；编号统一以 06 为准并附草案映射，
  凭据方式 A1 受控脚本/A2 CHEN 本人/A3 只读账号单独授权
  待 CHEN 确认（A1 推荐表述已被下方 SSH 盘点修订取代）。
  未连生产、未执行 SQL，U7/Cron/B1 仍 BLOCKED。
- SSH 只读权限盘点与方案 A 安全修订（2026-12-26）：主代理
  只读盘点实测 SSH 即 root（uid=0、sudo (ALL:ALL) ALL、
  config 目录 777、配置文件 644/666），可读全部配置含
  DB 凭据（权限位推断，未实际打开）、任意命令、无 OS
  级隔离，脚本白名单非真隔离。15 号任务书修订：SSH 权限
  ≠ DB 权限，白名单/哈希/只读事务 ≠ DB 只读权限，不得
  声称无法接触凭据，**A1 当前 BLOCKED 不默认通过**，
  A2 CHEN 本人备选，A3 单独授权，后续最小权限方案
  （低权限 SSH+只读 DB 账号+脚本固定路径）仅设计、
  实施须单独批准，不创建账号/脚本/视图。16 号 SQL 修订
  Q4/Q9/Q10/Q11/Q12 分类与小样本抑制、Q7 HMAC 保持，
  新增列待逐条批准。报告见
  `from-muse/b1-precheck/17-SSH只读权限盘点与方案A安全修订报告.md`；
  06/11/14 同步。未执行 SQL，U7/Cron/B1 仍 BLOCKED。
- PR#1 下一阶段修订（2026-12-26）：16 号 Q3 补 uid_null
  分类、Q8 补 orderid/withdraw_id NULL 单列，Q10/Q11 回归、
  Q12 差分风险与 >=5 待批准口径、Q1–Q12 最终自检表已入
  16 号；只改文档未执行 SQL，Q7 HMAC 与 A1 仍 BLOCKED，
  U7/Cron/B1 仍 BLOCKED，等 CHEN/ChatGPT 复核。
- 下一步：CHEN 与 ChatGPT 审核 V1.3.1 全流程复核、V1.9.3（含 T13 修正）
  与 17 号 SSH 盘点修订；CHEN 重新确认执行方式（A1 BLOCKED /
  A2 本人 / A3 单独授权 / 最小权限方案论证）并逐条批准 16 号 SQL 后才议
  后续批次。未授权建表/SQL，未授权进 B1、未授权碰生产、
  未授权 APP B/C/D。cron 阶段 A 仍 BLOCKED；U1–U9 已核查（结果见 b1-precheck），阻断未解除。


## ChatGPT 独立复核更新（2026-12-26，PR #1）

- GPT 审查意见：`from-gpt/2026-12-26-PR1下一阶段独立审查意见.md`。
- 审查分支：`ssh-permission-audit-v1`；PR #1 保持 Open，未合并。
- 16 号 SQL 清单的 Q3/Q8/Q10/Q11/Q12 已按当前分支原文复核。Q3 的 `uid_null`、Q8 的两个 NULL 计数、Q10 的 amount NULL、Q11 零金额异常分类均已体现在 SQL 文本；新增列仍待 CHEN 逐项批准。
- 独立审查提出待修订项：Q3 订单 merchant_id NULL/0 与非零但无匹配商家行仍被合并；Q12 `COUNT(uid)`/`COUNT(id)` 不等于去重人数；Q8 空表时 SUM 可能返回 NULL；Q4/Q11 的 COUNT(orderid) 依赖生产主键非空约束。
- 下一步由 Muse 仅修订 Markdown 并提交复核，不执行 SQL、不连生产、不建账号/脚本/视图、不改权限/代码、不部署。
- SSH root 导致 A1 仍 BLOCKED；Q7 HMAC、U7、Cron 阶段 A、B1 仍 BLOCKED。所有生产核查及 B1 开发授权继续等待 CHEN 单独确认。
