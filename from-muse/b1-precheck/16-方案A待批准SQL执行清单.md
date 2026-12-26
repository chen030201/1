# 16-方案 A 待批准 SQL 执行清单

- 日期：2026-12-26
- **同步修订注（2026-12-26）**：本清单已按
  `06-B1开发阻断问题清单.md` V1.4（GPT 独立审核修订，
  P1-02/P1-03/P2-1~4）已修订口径逐条同步 Q1–Q12：
  SQL 文本与 06 第四节一致（编号、字段、分类口径相同），
  各条说明、文末「新增/变更列待批准清单」与自检表同步更新。
  **本轮只改 MD 文档，未执行任何 SQL，未连生产，
  未生成脚本/密钥/清单。同步不等于批准**：下列 SQL 仍须
  CHEN 逐条批准（含新增/变更列与 Q12 阈值）后才可执行，
  不得以同步后的文本直接执行。
- 状态：**待 CHEN 逐条批准，未执行**。执行方式未重新确认前
  不执行任何一条：盘点实测 SSH 即 root、无 OS 级隔离，
  **A1 当前 BLOCKED、不默认通过**（15/17 号）；A2 CHEN 本人
  备选，A3 只读账号单独授权，最小权限方案仅设计、
  实施须单独批准。脚本白名单/哈希/只读事务不等于
  数据库只读权限，不得声称无法接触凭据。06 外不新增
  查询主题，缺口在文末标「待补充批准」。
- 通用口径（每条适用）：涉及表/字段、预期输出列、隐私风险
  见各条；**全部 SQL 生产未验证**（表/列/类型/可空性/口径
  以生产结构证据为准，静态证据不等于生产实测，
  未验证的生产字段不作确认）；NULL/重复/异常处理见各条，
  未单列者不得默认按正常计；**不预设 PASS**——计数为零、
  合计相等均不自动认定正确，结论待执行后按证据与 CHEN
  确认判定；每条独立勾选批准，批准一条不授权其余。
- **结构证据前置（每条适用，依赖未满足即 BLOCKED）**：
  表/列是否存在、类型与可空性以 06 所称 S2/S3 结构核查
  证据为准，不假设字段存在、不假设字段可空。文中
  `IS NULL` 分类（商家 uid、流水 uid、骑手 uid、金额列等）
  只在对应列确实存在时成立；若结构证据证实该列 NOT NULL，
  该分类预期恒为 0、保留作校验；若列不存在、类型或口径
  与文本不符，立即停止该条、修订 SQL 后重新送审，
  不得猜测替代列名硬跑。Q11 另有 orderid 主键非空
  硬前置（见 Q11），不满足整条不执行。
- **空集与 NULL 语义（Q2–Q12 通用，与 06 一致）**：
  无 GROUP BY 的单行聚合中，需「数值零」语义的计数一律
  `COALESCE(SUM(...),0)`，空集输出 0 表示无符合行；
  `COUNT(...)`/`COUNT(DISTINCT ...)` 空集本就返回 0。
  GROUP BY 分组查询空集返回零行（无记录），不产生 NULL 行，
  不得把「无行」读成某组为 0，也不得自行补 0 行；
  Q12 被抑制的组同样无行，与无记录不可区分。
  金额合计 `SUM(金额)` 与 `MIN/MAX(时间)` 不做 COALESCE：
  返回 NULL 表示无非 NULL 值（空集或该组全为 NULL），
  是「未知」不是 0，须与同式 `*_null_c` 及行数一起读；
  把金额 NULL 当 0 会掩盖缺失，禁止。差额类
  `COALESCE(SUM(CASE...),0)`（Q10 diff、Q11 abs_diff）
  为 0 可能表示无可比订单，也可能表示差额为零，
  须与可比计数一起读。Q12 钱包抑制输出的 NULL 是主动
  抑制标记（suppressed=1），既不是 0 也不是未知，
  与金额 NULL 语义分开，不得混读。
- **计数口径区分（每条适用）**：订单数、流水记录数
  （行数）、分组数是三种不同计数，不得混用或互替：
  如 Q7 dup_groups 为重复分组数、dup_records 为流水
  记录数；Q9 每类订单数 `COUNT(DISTINCT orderid)` 与
  流水行数分开；Q11 orphan_orderid_groups 为分组数、
  orphan_item_c 为明细记录数；Q12 c 为行数/记录数、
  非不同人数。各条已按此标注。
- 敏感口径沿用 11 号 V1.3.1 与 06：不输出完整 UID、
  个人余额、单笔流水、完整 uniq_key、姓名电话证件
  收款信息；Q7 HMAC 脱敏清单保持 BLOCKED（见 Q7），
  未单独授权不生成、不运行，不写已授权。
- 每条执行后记录：执行时间、退出状态、输出行数、实际
  SQL 文本与本清单是否一致（见 15 号第七节操作记录要求）。

## 结构代跑（06 口径，非 Q 编号）

06 清单口径与 11 号 V1.3.1 2.2/第三节已定：结构核查由管理员
代跑脱敏提供。本项与 Q1–Q12 分开批准。

- 目的：确认 11 张外卖表真实列/索引（U6）、佣金实列
  commission 还是 commission_fen（U1）、pre_common_cron 字段
  （Q1 降级前置）。
- 内容：`SHOW CREATE TABLE` 11 张外卖表 + `pre_common_cron`，
  脱敏回传（去 AUTO_INCREMENT 当前值等非结构信息），
  不回传业务记录。
- 涉及表：merchant/dish/order/order_item/merchant_apply/
  credential_view_log/rider/wallet/wallet_log/withdraw/config
  （pre_waimai_ 前缀）+ pre_common_cron。排除表只看结构、
  不读业务记录与证件数据。
- 预期输出列：建表 DDL 文本（脱敏后，无业务数据列）。
- 个人信息风险：低（结构文本；默认值中如含敏感字面量须脱敏）。
- 对应 U 项：U6、U1、U4/Q1 前置、U2 cron 行前置。
- NULL/重复/异常处理：结构文本不含业务行；默认值含敏感字面量须脱敏后回传。生产未验证，不预设 PASS。
- 结构代跑须明确核实项（GPT P1/P4）：pre_waimai_order.orderid
  是否 NOT NULL 主键（决定 Q3/Q4/Q11 等 COUNT(orderid)
  能否作订单行数）、各表主键/唯一索引、merchant_id/
  orderid/withdraw_id 类型与可空性、rider/wallet/withdraw
  人员标识字段与一人多行约束（决定 Q12 去重人数口径）。
  代跑结果回传前，上述均 NOT VERIFIED，本地代码/历史
  备份不替代生产 DDL。此即 06 所称 S2/S3 结构核查证据，
  是 Q2–Q12 字段存在性/可空性判断与 Q11 orderid 主键
  非空硬前置的依赖：证据未取得或与 SQL 文本不符的条目
  保持 BLOCKED，停下修订后重新送审，不猜测替代列名。
- CHEN 批准：☐ 批准执行


## Q1 Cron 清单（降级待确认）

- 目的：Cron 清单（降级待确认）
- 涉及表/字段：pre_common_cron（字段 NOT VERIFIED）
- 预期输出列：无（本条不执行）
- 个人信息风险：低（不执行）
- 对应 U 项：U4/U2
- NULL/重复/异常处理：本条不执行，无输出。生产未验证，不预设 PASS。
- CHEN 批准：☐ 不执行（仅结构确认后另行提交）

```sql
-- Q1【降级待确认，不执行】Cron 清单：pre_common_cron 生产字段
-- NOT VERIFIED，已移出授权主清单；管理员先代跑 SHOW CREATE TABLE
-- pre_common_cron 脱敏确认字段后，另行提交查询方案待 CHEN 审核。
```


## Q2 订单状态/结算状态分布

- 目的：订单状态/结算状态分布
- 涉及表/字段：pre_waimai_order: status/settle_status/orderid/merchant_fen/rider_fen
- 预期输出列：status, settle_status, c（订单行数，依赖
  orderid 非空，见下）, mf, mf_null_c, rf, rf_null_c（聚合行；
  mf_null_c/rf_null_c 为 V1.4 同步新增列，见文末待批准清单）
- 个人信息风险：低：纯聚合，无个人字段
- 对应 U 项：U5/U3/U7 背景
- NULL/重复/异常处理：status/settle_status 为 NULL 的行自成一组、不得并入正常状态；mf/rf 为 NULL 表示该组金额全 NULL=未知、不是 0，配 mf_null_c/rf_null_c 区分；COUNT(orderid) 依赖 orderid 非空，S2/S3 结构证据未证实前 NOT VERIFIED（依赖未满足 BLOCKED）；表为空时 GROUP BY 零行返回=无记录，不补 0 行；重复订单行本条不判定。生产未验证，不预设 PASS。
- CHEN 批准：☐ 批准执行

```sql
-- Q2 订单状态/结算状态分布（16 号口径；mf/rf 为 NULL 表示该组
-- 金额全 NULL=未知，不是 0，配 mf_null_c/rf_null_c 区分；
-- status/settle_status 为 NULL 的行自成一组，不得并入正常状态；
-- COUNT(orderid) 依赖 orderid 非空，结构证据未证实前 NOT VERIFIED；
-- 表为空时零行返回=无记录）
SELECT status, settle_status, COUNT(orderid) c,
  SUM(merchant_fen) mf, SUM(merchant_fen IS NULL) mf_null_c,
  SUM(rider_fen) rf, SUM(rider_fen IS NULL) rf_null_c
  FROM pre_waimai_order GROUP BY status, settle_status;
```


## Q3 U3 未结算商家归属分类+商家开业分布

- 目的：U3 未结算商家归属分类+商家开业分布
- 涉及表/字段：pre_waimai_order: settle_status/merchant_id/orderid/merchant_fen；pre_waimai_merchant: id/uid/is_open
- 预期输出列：settle_status, k（merchant_id_null/
  merchant_id_zero/merchant_row_missing/uid_null/
  sample_merchant_uid0/normal）, c（订单行数）, mf, mf_null_c；
  is_open, c（商家行数）（merchant_missing 三拆、uid_null
  与 mf_null_c 为新增/变更列，见文末待批准清单）
- 个人信息风险：低：uid 仅作 NULL/=0 判断不输出原值
- 对应 U 项：U3
- NULL/重复/异常处理：修订后 m.uid IS NULL 独立归 uid_null，
  不再落入 normal；normal 仅表示商家记录存在且 uid 非 NULL、
  非 0；原 merchant_missing 已三拆：订单 merchant_id
  IS NULL（merchant_id_null）、merchant_id=0
  （merchant_id_zero）、非零但未匹配商家行
  （merchant_row_missing），三者成因不同不得合并解释、
  不得直接认定商家不存在（GPT P1 修订，新增分类待批准）；
  COUNT(o.orderid) 只计 orderid 非 NULL 行，若 orderid
  可为 NULL 会漏计订单行，c 不等于订单行数；orderid
  是否 NOT NULL 主键须结构代跑 DDL 证实，证实前
  NOT VERIFIED，不得把 c 当无条件可靠订单数（见 P4）；
  mf 为 NULL 表示该组金额全 NULL=未知、不是 0，配
  mf_null_c 读；无未结算单时 GROUP BY 零行=无记录，
  不补 0 行；小分组 mf 可能接近单商家金额，回传前
  人工复核。新增分类与 mf_null_c 见文末待批准清单。
  生产未验证，不预设 PASS。
- CHEN 批准：☐ 批准执行

```sql
-- Q3 U3 未结算商家归属分类（merchant_id 关联商家主键 id；
-- 16 号口径：merchant_missing 三拆 merchant_id_null/
-- merchant_id_zero/merchant_row_missing + uid_null 独立分类，
-- normal 仅指商家行存在且 uid 非 NULL 非 0；不输出原始 UID；
-- mf 为 NULL=该组金额全 NULL 未知，配 mf_null_c 读；
-- COUNT(o.orderid) 漏计 orderid NULL 行风险，主键非空待
-- S2/S3 结构证据 NOT VERIFIED；无未结算单时零行=无记录）
SELECT o.settle_status,
  CASE WHEN o.merchant_id IS NULL THEN 'merchant_id_null'
       WHEN o.merchant_id=0 THEN 'merchant_id_zero'
       WHEN m.id IS NULL THEN 'merchant_row_missing'
       WHEN m.uid IS NULL THEN 'uid_null'
       WHEN m.uid=0 THEN 'sample_merchant_uid0' ELSE 'normal' END k,
  COUNT(o.orderid) c, SUM(o.merchant_fen) mf,
  SUM(o.merchant_fen IS NULL) mf_null_c
  FROM pre_waimai_order o LEFT JOIN pre_waimai_merchant m
  ON o.merchant_id=m.id WHERE o.settle_status=0
  GROUP BY o.settle_status, k;
SELECT is_open, COUNT(id) c FROM pre_waimai_merchant GROUP BY is_open;
```


## Q4 订单金额复算与时间范围（pay/commission 逐行不一致计数）

- 目的：订单金额复算与时间范围（pay/commission 逐行不一致计数）
- 涉及表/字段：pre_waimai_order: orderid/dateline/pay_fen/goods_fen/delivery_fen/commission_fen/commission_bp/merchant_fen/rider_fen
- 预期输出列：c（订单行数）, mn, mx, dateline_null_c,
  pay_mismatch_c, pay_uncomparable_c, pay_comparable_c,
  comm_mismatch_c, comm_uncomparable_c, comm_comparable_c,
  g/g_null_c, d/d_null_c, p/p_null_c, cm/cm_null_c,
  mf/mf_null_c, rf/rf_null_c（金额合计+各自 NULL 计数；
  uncomparable 更名与各 *_null_c、COALESCE 口径为
  V1.4 同步变更，见文末待批准清单）
- NULL/重复/异常处理：金额 NULL 无法比较单列
  （pay_uncomparable_c/comm_uncomparable_c，任一相关金额
  为 NULL 即归此类），不计入 mismatch、也不计入一致；
  不一致/无法比较/可比三者单列，match=comparable-mismatch
  核对，mismatch+uncomparable+match=c；计数一律
  COALESCE 空集归 0，金额合计与 mn/mx 保持 NULL=
  无非 NULL 值未知，配各 *_null_c 区分空集与全 NULL，
  禁止把金额 NULL 当 0；合计相等不证明逐行正确；
  重复订单行本条不判定。
  生产未验证，不预设 PASS。COUNT(orderid) 作订单总行数
  依赖 orderid 为 NOT NULL 主键：若 orderid 可为 NULL，
  c 及 mismatch+null+match=c 对账均漏计 NULL 行；
  生产 DDL 未代跑证实前 NOT VERIFIED，本地代码/历史备份
  不替代生产 DDL（GPT P4，结构代跑核实项见下）。
- 个人信息风险：低：合计与计数，dateline 仅 min/max
- 对应 U 项：U1 旁证/U7/U8
- CHEN 批准：☐ 批准执行

```sql
-- Q4 订单金额复算与时间范围（16 号口径 + P2-1/P2-2：不一致/
-- 无法比较（任一金额 NULL）/可比三者单列，无法比较不计入
-- mismatch 也不计入一致；match=comparable-mismatch 核对；
-- 计数 COALESCE 空集归 0，合计与 mn/mx 保持 NULL=无非 NULL
-- 值未知，配各 *_null_c 区分空集与全 NULL；合计相等不证明
-- 逐行正确；COUNT(orderid) 依赖 orderid NOT NULL 主键，
-- S2/S3 未证实前 NOT VERIFIED）
SELECT COUNT(orderid) c, MIN(dateline) mn, MAX(dateline) mx,
  COALESCE(SUM(dateline IS NULL),0) dateline_null_c,
  COALESCE(SUM(pay_fen IS NOT NULL AND goods_fen IS NOT NULL
      AND delivery_fen IS NOT NULL
      AND pay_fen<>goods_fen+delivery_fen),0) pay_mismatch_c,
  COALESCE(SUM(pay_fen IS NULL OR goods_fen IS NULL
      OR delivery_fen IS NULL),0) pay_uncomparable_c,
  COALESCE(SUM(pay_fen IS NOT NULL AND goods_fen IS NOT NULL
      AND delivery_fen IS NOT NULL),0) pay_comparable_c,
  COALESCE(SUM(commission_fen IS NOT NULL AND goods_fen IS NOT NULL
      AND commission_bp IS NOT NULL
      AND commission_fen<>ROUND(goods_fen*commission_bp/10000)),0)
      comm_mismatch_c,
  COALESCE(SUM(commission_fen IS NULL OR goods_fen IS NULL
      OR commission_bp IS NULL),0) comm_uncomparable_c,
  COALESCE(SUM(commission_fen IS NOT NULL AND goods_fen IS NOT NULL
      AND commission_bp IS NOT NULL),0) comm_comparable_c,
  SUM(goods_fen) g, COALESCE(SUM(goods_fen IS NULL),0) g_null_c,
  SUM(delivery_fen) d, COALESCE(SUM(delivery_fen IS NULL),0) d_null_c,
  SUM(pay_fen) p, COALESCE(SUM(pay_fen IS NULL),0) p_null_c,
  SUM(commission_fen) cm,
  COALESCE(SUM(commission_fen IS NULL),0) cm_null_c,
  SUM(merchant_fen) mf,
  COALESCE(SUM(merchant_fen IS NULL),0) mf_null_c,
  SUM(rider_fen) rf, COALESCE(SUM(rider_fen IS NULL),0) rf_null_c
  FROM pre_waimai_order;
```


## Q5 钱包流水 type 分布

- 目的：钱包流水 type 分布
- 涉及表/字段：pre_waimai_wallet_log: type/id/amount_fen/dateline
- 预期输出列：type, c（流水记录数）, amt, amt_null_c, mn, mx,
  dateline_null_c（*_null_c 为 V1.4 同步新增列，见文末清单）
- 个人信息风险：低：按类型聚合
- 对应 U 项：U7①②③
- NULL/重复/异常处理：type 为 NULL 自成一组；amt/mn/mx 为 NULL 表示该组无非 NULL 值=未知、不是 0，配 amt_null_c/dateline_null_c 区分；表为空时 GROUP BY 零行=无记录，不补 0 行；重复流水本条不判定（见 Q7）。生产未验证，不预设 PASS。
- CHEN 批准：☐ 批准执行

```sql
-- Q5 钱包流水类型分布（type 为 NULL 自成一组；amt/mn/mx 为
-- NULL=该组无非 NULL 值未知，配 amt_null_c/dateline_null_c；
-- 表为空时零行=无记录；重复流水本条不判定，见 Q7）
SELECT type, COUNT(id) c, SUM(amount_fen) amt,
  SUM(amount_fen IS NULL) amt_null_c,
  MIN(dateline) mn, MAX(dateline) mx,
  SUM(dateline IS NULL) dateline_null_c
  FROM pre_waimai_wallet_log GROUP BY type;
```


## Q6 uniq_key NULL 与空串分开计数

- 目的：uniq_key NULL 与空串分开计数
- 涉及表/字段：pre_waimai_wallet_log: uniq_key/id
- 预期输出列：null_c, empty_c, c
- 个人信息风险：低：计数
- 对应 U 项：U7①
- NULL/重复/异常处理：NULL 与空串分开计数，计数 COALESCE：空表输出 0/0/0 表示无记录，不再返回 NULL（COALESCE 口径为 V1.4 同步变更，见文末清单）；uniq_key 含空格等近空值本条不识别、归 Q7 other 待人工核实。生产未验证，不预设 PASS。
- CHEN 批准：☐ 批准执行

```sql
-- Q6 uniq_key 空与 NULL 分开计数（计数 COALESCE，空表输出
-- 0/0/0 表示无记录，不再返回 NULL）
SELECT COALESCE(SUM(uniq_key IS NULL),0) null_c,
  COALESCE(SUM(uniq_key=''),0) empty_c, COUNT(id) c
  FROM pre_waimai_wallet_log;
```


## Q7 uniq_key 格式分类+重复组统计（不输出标识）

- 目的：uniq_key 格式分类+重复组统计（不输出标识）
- 涉及表/字段：pre_waimai_wallet_log: uniq_key/id/amount_fen
- 预期输出列：k, c（流水记录数）, amt, amt_null_c；
  dup_groups（重复分组数）, dup_records（重复流水记录数）,
  excess_records（超出记录数）；分类 k 的 dup_groups/
  dup_records（分组数与记录数分开，不得混用；amt_null_c
  为 V1.4 同步新增列，见文末清单）
- 个人信息风险：低：分类聚合，无完整 uniq_key；HMAC 清单另需批准（见 15 号）
- 对应 U 项：U7②⑥
- NULL/重复/异常处理：第一式按全部流水行分类，含
  null_key/empty_key/other（other=非空且非 settle 前缀的
  全部行，近空值如空格不识别为空、归 other 待人工核实）；
  amt 为 NULL 表示该类金额全 NULL=未知，配 amt_null_c；
  表为空时零行=无记录。第二、三式重复统计先排除
  NULL/空串再按原始 uniq_key 分组，NULL/空键再多也不
  形成重复组，其规模只看 Q6 与第一式，不得与重复组
  混谈；第三式 other 只是 other 类中的重复组，与第一式
  other 行数不是同一口径，不可直接相减或相等对账。
  可对账关系只有：第三式各 k 的 dup_groups 之和=
  第二式 dup_groups、各 k 的 dup_records 之和=第二式
  dup_records，且 dup_records 不超过第一式
  settle_m+settle_r+other 行数之和。第三式无行返回=
  无重复组（无记录），不是 NULL；第二式空集计数
  COALESCE 输出 0/0/0。只出分组数/记录数/超出数，
  不输出完整 uniq_key 或任何标识。
  **HMAC 保持 BLOCKED，不写已授权**：脚本设计审核材料
  见 06 第五节；脚本设计、脚本生成、密钥生成、脚本运行、
  清单流转各自单独授权，任一未获 CHEN 单独批准前
  不生成脚本、不生成密钥、不运行、不产出清单；
  批准本条聚合部分不授权 HMAC 清单。本轮不生成脱敏
  明细、不生成/不输出密钥、不输出 uniq_key 原值；
  不退回无密钥 SHA2 或 SHA2(CONCAT(密钥,...)) 冒充
  HMAC。生产未验证，不预设 PASS。
- CHEN 批准：☐ 批准执行（仅聚合部分）；HMAC 脱敏清单
  保持 BLOCKED，不在本清单批准范围，须按 06 第五节
  各自单独授权（未授权）

```sql
-- Q7 uniq_key 格式分类与重复（先判 NULL/空，再 LEFT 前缀等值；
-- amt 为 NULL=该类金额全 NULL 未知，配 amt_null_c；
-- 表为空时零行=无记录）
SELECT CASE WHEN uniq_key IS NULL THEN 'null_key'
  WHEN uniq_key='' THEN 'empty_key'
  WHEN LEFT(uniq_key,9)='settle_m_' THEN 'settle_m'
  WHEN LEFT(uniq_key,9)='settle_r_' THEN 'settle_r'
  ELSE 'other' END k, COUNT(id) c, SUM(amount_fen) amt,
  SUM(amount_fen IS NULL) amt_null_c
  FROM pre_waimai_wallet_log GROUP BY k;
-- Q7 重复流水（脱敏：不输出完整 uniq_key；重复判定在库内按
-- 原始 uniq_key 分组完成；SQL 不输出任何标识，HMAC 脱敏标识
-- 由管理员受控脚本单独完成，设计审核材料见第五节，BLOCKED）
SELECT COUNT(*) dup_groups, COALESCE(SUM(c),0) dup_records,
  COALESCE(SUM(c-1),0) excess_records FROM (
  SELECT COUNT(id) c FROM pre_waimai_wallet_log
  WHERE uniq_key IS NOT NULL AND uniq_key<>''
  GROUP BY uniq_key HAVING c>1) t;
SELECT k, COUNT(*) dup_groups, SUM(c) dup_records FROM (
  SELECT CASE WHEN LEFT(uniq_key,9)='settle_m_' THEN 'settle_m'
    WHEN LEFT(uniq_key,9)='settle_r_' THEN 'settle_r'
    ELSE 'other' END k, COUNT(id) c FROM pre_waimai_wallet_log
  WHERE uniq_key IS NOT NULL AND uniq_key<>''
  GROUP BY uniq_key, k HAVING c>1) t GROUP BY k;
-- Q7 分类对账说明（P2-4）：第一式按全部流水行分类，含
-- null_key/empty_key/other（other=非空且非 settle 前缀的全部行）；
-- 第二、三式重复统计先排除 NULL/空串再分组，NULL/空键再多也
-- 不形成重复组，其规模只看 Q6 与第一式，不得与重复组混谈。
-- 第三式 other 只是 other 类中的重复组，与第一式 other 行数
-- 不是同一口径，不可直接相减或相等对账；可对账关系只有：
-- 第三式各 k 的 dup_groups 之和=第二式 dup_groups、各 k 的
-- dup_records 之和=第二式 dup_records，且 dup_records 不超过
-- 第一式 settle_m+settle_r+other 行数之和。第三式无行返回=
-- 无重复组（无记录），不是 NULL；第二式空集输出 0/0/0。
-- 近空值（空格等）不识别为空，归 other 待人工核实。
-- 脱敏异常清单：SQL 不输出任何标识（MariaDB 10.11 无内置
-- HMAC【文档知识，未实测】，禁用 SHA2(CONCAT(密钥,...))
-- 冒充 HMAC，禁用无密钥 LEFT(SHA2(uniq_key,256),12)：
-- uniq_key 格式可预测可枚举、48 bit 碰撞无余量）。
-- HMAC 清单的脚本设计审核材料见第五节；脚本设计、生成、
-- 密钥生成、运行、清单流转各自单独授权，未批不生成不运行，
-- 本项保持 BLOCKED。
```


## Q8 无法归类组合计数

- 目的：无法归类组合计数
- 涉及表/字段：pre_waimai_wallet_log: uniq_key/orderid/type/withdraw_id/id
- 预期输出列：unclassifiable_combo_c、orderid_null_c、
  withdraw_id_null_c、orderid_zero_c、withdraw_id_zero_c；
  type, c（流水记录数；新增列见文末待批准清单）
- 个人信息风险：低：计数与类型分布
- 对应 U 项：U7⑥
- NULL/重复/异常处理：修订后 orderid IS NULL、withdraw_id
  IS NULL 分别单列，NULL 不等于 0、不当正常值忽略；原
  orderid=0/withdraw_id=0 组合与无法归类组合计数保留。
  各分类可能重叠（如同一流水 orderid 与 withdraw_id 同时
  NULL，或同时命中无法归类组合），子类不得相加当总数，
  总数以 unclassifiable_combo_c 原口径为准且不含纯 NULL
  情形，解释时须与 NULL 单列一起读。uniq_key 为 NULL 时
  LEFT 为 NULL、组合式不计入，NULL 键规模以 Q6 为准、
  不得把 Q8 计数当全部无法归类。orderid/withdraw_id 字段
  实际类型与业务含义生产未核实，标 NOT VERIFIED，
  不推断 NULL 的业务成因。不输出 UID/完整 uniq_key。
  空集语义（V1.4 已同步采用 COALESCE 口径，仍待 CHEN
  批准后执行）：计数一律 COALESCE(SUM(...),0)，空表
  输出全 0 表示无记录，不再返回 NULL；第二式 GROUP BY
  空集零行=无记录。COALESCE 口径见文末待批准清单，
  同步不等于批准。
  生产未验证，不预设 PASS。
- CHEN 批准：☐ 批准执行

```sql
-- Q8 无法归类组合（16 号口径：orderid/withdraw_id 的 NULL 与
-- 0 分别单列，NULL 不等于 0；各分类可重叠，子类不得相加当
-- 总数，unclassifiable_combo_c 不含纯 NULL 情形须与 NULL
-- 单列合并读；uniq_key 为 NULL 时组合式不计入，NULL 键规模
-- 以 Q6 为准；计数 COALESCE，空表输出全 0=无记录，解决
-- 16 号 Q8 空表 SUM=NULL 的待批准选项，本轮采用 COALESCE
-- 口径、仍待 CHEN 批准后执行；字段类型/业务含义 NOT VERIFIED）
SELECT
  COALESCE(SUM((LEFT(uniq_key,9) IN ('settle_m_','settle_r_')
        AND orderid=0)
      OR (type LIKE 'withdraw%' AND withdraw_id=0)),0)
      unclassifiable_combo_c,
  COALESCE(SUM(orderid IS NULL),0) orderid_null_c,
  COALESCE(SUM(withdraw_id IS NULL),0) withdraw_id_null_c,
  COALESCE(SUM(orderid=0),0) orderid_zero_c,
  COALESCE(SUM(withdraw_id=0),0) withdraw_id_zero_c
  FROM pre_waimai_wallet_log;
SELECT type, COUNT(id) c FROM pre_waimai_wallet_log
  WHERE uniq_key IS NOT NULL AND uniq_key<>''
    AND LEFT(uniq_key,9) NOT IN ('settle_m_','settle_r_')
  GROUP BY type;
```


## Q9 流水与订单双向缺失及归属聚合核对

- 目的：流水与订单双向缺失及归属聚合核对
- 涉及表/字段：pre_waimai_order: orderid/settle_status/merchant_id/rider_uid；pre_waimai_wallet_log: orderid/uniq_key/id/uid；pre_waimai_merchant: id/uid
- 预期输出列：settled_no_merchant_flow_orders（已结算缺
  商家流水订单数）、orphan_settle_flow_rows（孤儿结算
  流水行数）；商家侧 total_orders/total_rows 及八类互斥
  分类各分订单数与流水行数：merchant_id_null、
  merchant_id_zero、merchant_row_missing（商家不存在
  三拆）、merchant_uid_null（商家 uid NULL，若列允许）、
  merchant_uid_zero（uid=0 示例商家）、
  merchant_flow_uid_null（流水 uid NULL）、
  merchant_uid_mismatch（流水 uid 与商家 uid 不一致）、
  merchant_uid_match（一致）；骑手侧 total_orders/
  total_rows 及五类互斥分类各分订单数与流水行数：
  rider_uid_null、rider_uid_zero、rider_flow_uid_null、
  rider_uid_mismatch、rider_uid_match（V1.4 同步新增/
  变更列见文末待批准清单）。**不输出任何原始 UID**，
  UID 只在库内作 NULL/=0/相等比较。
- NULL/重复/异常处理：商家侧改 LEFT JOIN
  pre_waimai_merchant，商家不存在三拆+商家 uid NULL+
  uid=0+流水 uid NULL+不一致+一致互斥分类不漏数；
  uid=0 分类优先于不一致，示例商家流水即使 uid 不一致
  也只计 merchant_uid_zero，读 mismatch 须与 uid_zero
  合并看；骑手侧同样 NULL 分类（骑手表行是否存在本条
  不查、属 06 外查询待补充批准）。每类订单数
  COUNT(DISTINCT orderid) 与流水行数分开，一单多条流水
  不放大订单数；分类按流水行互斥，行数各类之和=
  total_rows，同一订单多条流水可落入不同类，订单数
  各分类之和可大于 total_orders，不得强行加总。
  归属两式只覆盖能关联到订单的 settle 前缀流水：
  orderid 为 NULL/0 或订单不存在的流水进孤儿式，
  uniq_key 为 NULL/空的流水不进本条（规模见 Q6/Q8），
  不得把归属分类当全部流水。空集计数 COALESCE 输出 0。
  商家/流水/骑手 uid 列存在性与可空性以 S2/S3 结构
  证据为准，未证实前 NOT VERIFIED、依赖未满足 BLOCKED。
  生产未验证，不预设 PASS。
- 个人信息风险：低：uid 仅作 NULL/=0/相等比较不输出原值
- 对应 U 项：U7④⑤/U3
- CHEN 批准：☐ 批准执行

```sql
-- Q9 流水与订单双向缺失及归属聚合核对（P1-02 修订：商家侧
-- 改 LEFT JOIN pre_waimai_merchant，商家不存在三拆+商家
-- uid NULL（若列允许）+uid=0 示例商家+流水 uid NULL+流水
-- uid 不一致+一致，互斥分类不漏数；骑手侧同样 NULL 分类；
-- 每类订单数 COUNT(DISTINCT orderid) 与流水行数分开，
-- 一单多条流水不放大订单数；不输出任何原始 UID；
-- 空集计数输出 0。归属两式只覆盖能关联到订单的 settle
-- 前缀流水：orderid 为 NULL/0 或订单不存在的流水进孤儿式、
-- uniq_key 为 NULL/空的流水不进本条（规模见 Q6/Q8），
-- 不得把归属分类当全部流水。分类按流水行互斥，行数各
-- 类之和=total_rows；同一订单多条流水可落入不同类，
-- 订单数各分类之和可大于 total_orders，不得强行加总。
-- uid=0 分类优先于不一致：示例商家流水即使 uid 不一致
-- 也只计 uid_zero，读 mismatch 时须与 uid_zero 合并看）
SELECT COUNT(o.orderid) settled_no_merchant_flow_orders
  FROM pre_waimai_order o
  LEFT JOIN pre_waimai_wallet_log w
  ON w.orderid=o.orderid AND LEFT(w.uniq_key,9)='settle_m_'
  WHERE o.settle_status=1 AND w.id IS NULL;
SELECT COUNT(w.id) orphan_settle_flow_rows
  FROM pre_waimai_wallet_log w
  LEFT JOIN pre_waimai_order o ON o.orderid=w.orderid
  WHERE LEFT(w.uniq_key,9) IN ('settle_m_','settle_r_')
    AND o.orderid IS NULL;
-- 商家侧归属（settle_m_ 流水 × 订单 LEFT JOIN 商家）
SELECT COUNT(DISTINCT orderid) total_orders, COUNT(*) total_rows,
  COUNT(DISTINCT CASE WHEN k='merchant_id_null' THEN orderid END)
    merchant_id_null_orders,
  COALESCE(SUM(k='merchant_id_null'),0) merchant_id_null_rows,
  COUNT(DISTINCT CASE WHEN k='merchant_id_zero' THEN orderid END)
    merchant_id_zero_orders,
  COALESCE(SUM(k='merchant_id_zero'),0) merchant_id_zero_rows,
  COUNT(DISTINCT CASE WHEN k='merchant_row_missing' THEN orderid END)
    merchant_row_missing_orders,
  COALESCE(SUM(k='merchant_row_missing'),0) merchant_row_missing_rows,
  COUNT(DISTINCT CASE WHEN k='merchant_uid_null' THEN orderid END)
    merchant_uid_null_orders,
  COALESCE(SUM(k='merchant_uid_null'),0) merchant_uid_null_rows,
  COUNT(DISTINCT CASE WHEN k='merchant_uid_zero' THEN orderid END)
    merchant_uid_zero_orders,
  COALESCE(SUM(k='merchant_uid_zero'),0) merchant_uid_zero_rows,
  COUNT(DISTINCT CASE WHEN k='flow_uid_null' THEN orderid END)
    merchant_flow_uid_null_orders,
  COALESCE(SUM(k='flow_uid_null'),0) merchant_flow_uid_null_rows,
  COUNT(DISTINCT CASE WHEN k='uid_mismatch' THEN orderid END)
    merchant_uid_mismatch_orders,
  COALESCE(SUM(k='uid_mismatch'),0) merchant_uid_mismatch_rows,
  COUNT(DISTINCT CASE WHEN k='uid_match' THEN orderid END)
    merchant_uid_match_orders,
  COALESCE(SUM(k='uid_match'),0) merchant_uid_match_rows
  FROM (
    SELECT o.orderid,
      CASE WHEN o.merchant_id IS NULL THEN 'merchant_id_null'
           WHEN o.merchant_id=0 THEN 'merchant_id_zero'
           WHEN m.id IS NULL THEN 'merchant_row_missing'
           WHEN m.uid IS NULL THEN 'merchant_uid_null'
           WHEN m.uid=0 THEN 'merchant_uid_zero'
           WHEN w.uid IS NULL THEN 'flow_uid_null'
           WHEN w.uid<>m.uid THEN 'uid_mismatch'
           ELSE 'uid_match' END k
      FROM pre_waimai_wallet_log w
      JOIN pre_waimai_order o ON o.orderid=w.orderid
      LEFT JOIN pre_waimai_merchant m ON m.id=o.merchant_id
      WHERE LEFT(w.uniq_key,9)='settle_m_') t;
-- 骑手侧归属（settle_r_ 流水 × 订单 rider_uid；骑手表行
-- 是否存在本条不查，属 06 外查询待补充批准）
SELECT COUNT(DISTINCT orderid) total_orders, COUNT(*) total_rows,
  COUNT(DISTINCT CASE WHEN k='rider_uid_null' THEN orderid END)
    rider_uid_null_orders,
  COALESCE(SUM(k='rider_uid_null'),0) rider_uid_null_rows,
  COUNT(DISTINCT CASE WHEN k='rider_uid_zero' THEN orderid END)
    rider_uid_zero_orders,
  COALESCE(SUM(k='rider_uid_zero'),0) rider_uid_zero_rows,
  COUNT(DISTINCT CASE WHEN k='flow_uid_null' THEN orderid END)
    rider_flow_uid_null_orders,
  COALESCE(SUM(k='flow_uid_null'),0) rider_flow_uid_null_rows,
  COUNT(DISTINCT CASE WHEN k='uid_mismatch' THEN orderid END)
    rider_uid_mismatch_orders,
  COALESCE(SUM(k='uid_mismatch'),0) rider_uid_mismatch_rows,
  COUNT(DISTINCT CASE WHEN k='uid_match' THEN orderid END)
    rider_uid_match_orders,
  COALESCE(SUM(k='uid_match'),0) rider_uid_match_rows
  FROM (
    SELECT o.orderid,
      CASE WHEN o.rider_uid IS NULL THEN 'rider_uid_null'
           WHEN o.rider_uid=0 THEN 'rider_uid_zero'
           WHEN w.uid IS NULL THEN 'flow_uid_null'
           WHEN w.uid<>o.rider_uid THEN 'uid_mismatch'
           ELSE 'uid_match' END k
      FROM pre_waimai_wallet_log w
      JOIN pre_waimai_order o ON o.orderid=w.orderid
      WHERE LEFT(w.uniq_key,9)='settle_r_') t;
```


## Q10 应结合计与实际到账合计分开报告

- 目的：应结合计与实际到账合计分开报告
- 涉及表/字段：pre_waimai_order: orderid/merchant_fen/rider_fen/settle_status；pre_waimai_wallet_log: uniq_key/id/amount_fen
- 预期输出列：settled_orders（已结算订单数）、
  merchant_due/merchant_due_null_c、rider_due/
  rider_due_null_c；prefix, c（流水记录数）, paid,
  paid_null_c；逐单差额分类（商家/骑手分开）：缺流水、
  重复流水、应结 NULL、流水金额 NULL、无法比较
  （uncomparable）、正差/负差/相等、diff 合计；
  无法归类流水总行数/金额 NULL 行数/无订单号行数/
  孤儿行数/金额合计（新增/变更列见文末待批准清单）。
- NULL/重复/异常处理：应结 ≠ 到账须分开报告；**合计相等
  不认定逐单正确**，正负差与重复/缺失可抵消。金额 NULL
  归无法比较单列（uncomparable_orders），不计入正/负/
  相等；应结 NULL 与流水金额 NULL 两子类可重叠、不得
  相加当无法比较总数。先按订单聚合流水再逐单比较：
  no_flow+uncomparable+positive+negative+equal=
  已结算订单数（互斥分区），dup_flow 为重叠子集另计、
  不得再加进分区。无法归类流水式总行数按流水行计一次，
  金额 NULL/无订单号/孤儿三子类可重叠、子类和可大于
  总行数，NOT EXISTS 判孤儿防 JOIN 重复放大。计数
  COALESCE 空集归 0；金额合计保持 NULL=无非 NULL 值
  未知，配 *_null_c 读；diff 合计 0 须与正/负/相等
  计数一起读。生产未验证，不预设 PASS。
- 个人信息风险：低：合计
- 对应 U 项：U7④⑤
- CHEN 批准：☐ 批准执行

```sql
-- Q10 应结合计与实际到账合计分开报告（16 号口径 + P2-2：
-- 金额 NULL 归无法比较单列，不计入正/负/相等；应结 NULL
-- 与流水金额 NULL 两子类可重叠、不得相加当无法比较总数；
-- 合计相等不认定逐单正确，正负差与重复/缺失可抵消；
-- 计数 COALESCE 空集归 0，金额合计保持 NULL=无非 NULL
-- 值未知，配 *_null_c 读；diff 合计 0 须与正/负/相等
-- 计数一起读）
SELECT COUNT(orderid) settled_orders,
  SUM(merchant_fen) merchant_due,
  COALESCE(SUM(merchant_fen IS NULL),0) merchant_due_null_c,
  SUM(rider_fen) rider_due,
  COALESCE(SUM(rider_fen IS NULL),0) rider_due_null_c
  FROM pre_waimai_order WHERE settle_status=1;
SELECT LEFT(uniq_key,9) prefix, COUNT(id) c, SUM(amount_fen) paid,
  SUM(amount_fen IS NULL) paid_null_c
  FROM pre_waimai_wallet_log
  WHERE LEFT(uniq_key,9) IN ('settle_m_','settle_r_')
  GROUP BY prefix;
-- 逐单差额分类（16 号新增口径）：先按订单聚合流水，再与
-- 已结算订单应结逐单比较。商家侧（rider 侧同口径）：
-- no_flow+unclassifiable+positive+negative+equal
-- =已结算订单数（互斥分区）；dup_flow 为重叠子集另计，
-- 不得再加进分区。
SELECT
  COALESCE(SUM(a.orderid IS NULL),0) merchant_no_flow_orders,
  COALESCE(SUM(a.flow_c>1),0) merchant_dup_flow_orders,
  COALESCE(SUM(a.orderid IS NOT NULL AND o.merchant_fen IS NULL),0)
      merchant_due_null_orders,
  COALESCE(SUM(a.orderid IS NOT NULL AND a.null_amt_c>0),0)
      merchant_flow_amt_null_orders,
  COALESCE(SUM(a.orderid IS NOT NULL AND (o.merchant_fen IS NULL
      OR a.null_amt_c>0)),0) merchant_uncomparable_orders,
  COALESCE(SUM(a.orderid IS NOT NULL AND o.merchant_fen IS NOT NULL
      AND a.null_amt_c=0 AND a.paid>o.merchant_fen),0)
      merchant_positive_diff_orders,
  COALESCE(SUM(a.orderid IS NOT NULL AND o.merchant_fen IS NOT NULL
      AND a.null_amt_c=0 AND a.paid<o.merchant_fen),0)
      merchant_negative_diff_orders,
  COALESCE(SUM(a.orderid IS NOT NULL AND o.merchant_fen IS NOT NULL
      AND a.null_amt_c=0 AND a.paid=o.merchant_fen),0)
      merchant_equal_orders,
  COALESCE(SUM(CASE WHEN a.orderid IS NOT NULL
      AND o.merchant_fen IS NOT NULL AND a.null_amt_c=0
      THEN a.paid-o.merchant_fen END),0) merchant_diff_fen_sum
  FROM pre_waimai_order o LEFT JOIN (
    SELECT orderid, COUNT(id) flow_c, SUM(amount_fen) paid,
      SUM(amount_fen IS NULL) null_amt_c
      FROM pre_waimai_wallet_log
      WHERE LEFT(uniq_key,9)='settle_m_'
        AND orderid IS NOT NULL AND orderid<>0
      GROUP BY orderid) a ON a.orderid=o.orderid
  WHERE o.settle_status=1;
SELECT
  COALESCE(SUM(a.orderid IS NULL),0) rider_no_flow_orders,
  COALESCE(SUM(a.flow_c>1),0) rider_dup_flow_orders,
  COALESCE(SUM(a.orderid IS NOT NULL AND o.rider_fen IS NULL),0)
      rider_due_null_orders,
  COALESCE(SUM(a.orderid IS NOT NULL AND a.null_amt_c>0),0)
      rider_flow_amt_null_orders,
  COALESCE(SUM(a.orderid IS NOT NULL AND (o.rider_fen IS NULL
      OR a.null_amt_c>0)),0) rider_uncomparable_orders,
  COALESCE(SUM(a.orderid IS NOT NULL AND o.rider_fen IS NOT NULL
      AND a.null_amt_c=0 AND a.paid>o.rider_fen),0)
      rider_positive_diff_orders,
  COALESCE(SUM(a.orderid IS NOT NULL AND o.rider_fen IS NOT NULL
      AND a.null_amt_c=0 AND a.paid<o.rider_fen),0)
      rider_negative_diff_orders,
  COALESCE(SUM(a.orderid IS NOT NULL AND o.rider_fen IS NOT NULL
      AND a.null_amt_c=0 AND a.paid=o.rider_fen),0)
      rider_equal_orders,
  COALESCE(SUM(CASE WHEN a.orderid IS NOT NULL
      AND o.rider_fen IS NOT NULL AND a.null_amt_c=0
      THEN a.paid-o.rider_fen END),0) rider_diff_fen_sum
  FROM pre_waimai_order o LEFT JOIN (
    SELECT orderid, COUNT(id) flow_c, SUM(amount_fen) paid,
      SUM(amount_fen IS NULL) null_amt_c
      FROM pre_waimai_wallet_log
      WHERE LEFT(uniq_key,9)='settle_r_'
        AND orderid IS NOT NULL AND orderid<>0
      GROUP BY orderid) a ON a.orderid=o.orderid
  WHERE o.settle_status=1;
-- 无法归类流水（16 号口径：孤儿/无订单号/金额 NULL；
-- 总行数按流水行计一次，三子类可重叠、子类和可大于
-- 总行数；NOT EXISTS 判孤儿防 JOIN 重复放大；计数
-- COALESCE 空集归 0，金额合计 NULL=无非 NULL 金额未知，
-- 须与 null_amt 行数一起读）
SELECT COUNT(w.id) unclassifiable_flow_rows,
  COALESCE(SUM(w.amount_fen IS NULL),0)
    unclassifiable_null_amt_rows,
  COALESCE(SUM(w.orderid IS NULL OR w.orderid=0),0)
    unclassifiable_no_orderid_rows,
  COALESCE(SUM(w.orderid IS NOT NULL AND w.orderid<>0
    AND NOT EXISTS (SELECT 1 FROM pre_waimai_order o
    WHERE o.orderid=w.orderid)),0) unclassifiable_orphan_rows,
  SUM(w.amount_fen) unclassifiable_flow_fen
  FROM pre_waimai_wallet_log w
  WHERE LEFT(w.uniq_key,9) IN ('settle_m_','settle_r_')
    AND (w.amount_fen IS NULL
      OR w.orderid IS NULL OR w.orderid=0
      OR NOT EXISTS (SELECT 1 FROM pre_waimai_order o
        WHERE o.orderid=w.orderid));
```


## Q11 逐订单金额核对（明细聚合逐单比 goods_fen）+孤儿明细+明细异常汇总

- 目的：逐订单金额核对（明细聚合逐单比 goods_fen）+孤儿明细+明细异常汇总
- 涉及表/字段：pre_waimai_order: orderid/goods_fen；pre_waimai_order_item: id/orderid/price/qty
- 预期输出列：total_orders（订单数）及各分类计数
  （含零金额异常子分类）、abs_diff 合计/最大；
  orphan_orderid_groups（孤儿订单号分组数）与
  orphan_item_c（孤儿明细记录数）分开；item_c（明细
  记录数）及明细异常计数（NULL/负价/零价/qty 异常/
  异常行合计）与 price/qty 最大值（COALESCE 口径与
  孤儿边界为 V1.4 同步变更，见文末待批准清单）。
- NULL/重复/异常处理：先按订单聚合明细再逐单比较，
  防 JOIN 重复累计；含 NULL/负价/qty 异常明细的订单
  归 abnormal、**排除在 match/mismatch 之外**，异常、
  无明细、NULL、孤儿任一非零时**不得宣称全部通过**，
  只能报告可比子集结论；零金额单分四类：明细正常金额零
  （goods_zero_item_zero_c）、明细正常金额正
  （goods_zero_item_positive_c）、存在异常明细
  （goods_zero_abnormal_item_c，price/qty NULL、负价、
  qty<=0 或 >99 任一）、无明细
  （goods_zero_no_item_c）；异常零金额单不算正常零金额
  单，零金额不直接认定错误（可能为未补齐存量单）
  也不认定正常。price=0 明细不自动判异常，单列待核实。
  **硬前置（BLOCKED 依赖）**：本式 COUNT(o.orderid)
  total_orders、分区对账与 LEFT JOIN 的 orderid NULL
  判断全部依赖 pre_waimai_order.orderid 为主键且
  NOT NULL，须先由 S2/S3 结构证据证实；未证实或证实
  不满足（可空/非主键/有重复）时本式整条不执行、
  不用此计数公式，停下修订计数口径并重新送审，不得把
  对账相等当无 NULL 订单行的证明。计数 COALESCE
  空集归 0，abs_diff 0 须与 match/mismatch 计数一起读。
  孤儿明细只计 orderid 非空非零但订单表不存在者，
  按订单号分组数与记录数分开；orderid 为 NULL/0 的
  明细不计入孤儿分组，规模见 item_orderid_missing_c，
  避免把 NULL 当一个孤儿订单号分组。明细异常计数
  COALESCE 空表归 0，price_max/qty_max 为 NULL=
  无非 NULL 值未知、不是 0。生产未验证，不预设 PASS。
- 个人信息风险：低：计数与差额聚合，无个人字段；金额口径静态证据、生产 NOT VERIFIED
- 对应 U 项：U7④/U8 旁证
- CHEN 批准：☐ 批准执行

```sql
-- Q11 逐订单金额核对（静态口径：price 整数元、qty 份数、
-- goods_fen 分，见 11 号 V1.3.1 第四节；生产 NOT VERIFIED。
-- 【硬前置 P2-3】本式 COUNT(o.orderid) total_orders、分区
-- 对账与 LEFT JOIN 的 orderid NULL 判断全部依赖
-- pre_waimai_order.orderid 为主键且 NOT NULL，须先由
-- S2/S3 结构证据证实；未证实或证实不满足（可空/非主键/
-- 有重复）时本式整条不执行、不用此计数公式，停下修订
-- 计数口径并重新送审，不得把对账相等当无 NULL 订单行
-- 的证明。先按订单聚合明细子查询再逐单比较，避免 JOIN
-- 明细行导致订单金额重复累计；总额相等不证明逐单正确，
-- 禁止只看合计；计数 COALESCE 空集归 0，abs_diff 0 须与
-- match/mismatch 计数一起读）
SELECT COUNT(o.orderid) total_orders,
  COALESCE(SUM(o.goods_fen IS NULL),0) goods_null_c,
  COALESCE(SUM(a.orderid IS NULL AND o.goods_fen IS NOT NULL),0)
    no_item_c,
  COALESCE(SUM(a.orderid IS NOT NULL AND o.goods_fen=0),0)
    goods_zero_with_item_c,
  COALESCE(SUM(a.orderid IS NULL AND o.goods_fen=0),0)
    goods_zero_no_item_c,
  COALESCE(SUM(a.orderid IS NOT NULL AND o.goods_fen=0
      AND a.null_c=0 AND a.bad_c=0 AND a.item_fen>0),0)
      goods_zero_item_positive_c,
  COALESCE(SUM(a.orderid IS NOT NULL AND o.goods_fen=0
      AND a.null_c=0 AND a.bad_c=0 AND a.item_fen=0),0)
      goods_zero_item_zero_c,
  COALESCE(SUM(a.orderid IS NOT NULL AND o.goods_fen=0
      AND (a.null_c>0 OR a.bad_c>0)),0)
      goods_zero_abnormal_item_c,
  COALESCE(SUM(a.orderid IS NOT NULL AND o.goods_fen>0
      AND a.null_c=0 AND a.bad_c=0 AND a.item_fen=0),0)
      goods_positive_item_zero_c,
  COALESCE(SUM(a.orderid IS NOT NULL AND o.goods_fen<>0
      AND (a.null_c>0 OR a.bad_c>0)),0) abnormal_item_c,
  COALESCE(SUM(a.orderid IS NOT NULL AND o.goods_fen<>0
      AND a.null_c=0 AND a.bad_c=0
      AND a.item_fen=o.goods_fen),0) match_c,
  COALESCE(SUM(a.orderid IS NOT NULL AND o.goods_fen<>0
      AND a.null_c=0 AND a.bad_c=0
      AND a.item_fen<>o.goods_fen),0) mismatch_c,
  COALESCE(SUM(CASE WHEN a.orderid IS NOT NULL AND o.goods_fen<>0
      AND a.null_c=0 AND a.bad_c=0
      THEN ABS(a.item_fen-o.goods_fen) END),0) abs_diff_fen_sum,
  COALESCE(MAX(CASE WHEN a.orderid IS NOT NULL AND o.goods_fen<>0
      AND a.null_c=0 AND a.bad_c=0
      THEN ABS(a.item_fen-o.goods_fen) END),0) abs_diff_fen_max
  FROM pre_waimai_order o LEFT JOIN (
    SELECT orderid, COUNT(id) item_c,
      SUM(price*qty)*100 item_fen,
      SUM(price IS NULL OR qty IS NULL) null_c,
      SUM(qty<=0 OR qty>99 OR price<0) bad_c
      FROM pre_waimai_order_item GROUP BY orderid) a
  ON a.orderid=o.orderid;
-- 分类对账（16 号互斥分区）：goods_null_c + no_item_c
-- （goods 非 NULL 且无明细，含 goods_zero_no_item_c）
-- + goods_zero_item_positive_c + goods_zero_item_zero_c
-- + goods_zero_abnormal_item_c + abnormal_item_c
-- + match_c + mismatch_c = total_orders；
-- goods_zero_with_item_c=零金额有明细三子类之和（校验式，
-- 不再重复计入分区）；goods_positive_item_zero_c 为
-- mismatch 子集不重复计入。goods_fen 为 NULL 的订单不计入
-- 一致/不一致/零金额，单独报告待人工核实。含异常明细的
-- 订单排除在 match/mismatch 之外；异常/无明细/NULL/孤儿
-- 任一非零不得宣称全部通过，只能报告可比子集结论。
-- 孤儿明细（明细 orderid 非空非零但订单表不存在；按订单号
-- 分组数与记录数分开。orderid 为 NULL/0 的明细不计入孤儿
-- 分组，规模见下式 item_orderid_missing_c，避免把 NULL
-- 当一个孤儿订单号分组）
SELECT COUNT(*) orphan_orderid_groups,
  COALESCE(SUM(item_c),0) orphan_item_c FROM (
  SELECT i.orderid, COUNT(i.id) item_c
  FROM pre_waimai_order_item i
  LEFT JOIN pre_waimai_order o ON o.orderid=i.orderid
  WHERE o.orderid IS NULL
    AND i.orderid IS NOT NULL AND i.orderid<>0
  GROUP BY i.orderid) t;
-- 明细异常行汇总（16 号口径：NULL/异常 qty/负价/零价单列；
-- 计数 COALESCE 空表归 0；price_max/qty_max 为 NULL=
-- 无非 NULL 值未知，不是 0）
SELECT COUNT(id) item_c,
  COALESCE(SUM(price IS NULL),0) price_null_c,
  COALESCE(SUM(qty IS NULL),0) qty_null_c,
  COALESCE(SUM(qty<=0),0) qty_nonpos_c,
  COALESCE(SUM(qty>99),0) qty_over99_c,
  COALESCE(SUM(price<0),0) price_neg_c,
  COALESCE(SUM(price=0),0) price_zero_c,
  COALESCE(SUM(orderid IS NULL OR orderid=0),0)
    item_orderid_missing_c,
  COALESCE(SUM(price IS NULL OR qty IS NULL OR price<0
      OR qty<=0 OR qty>99),0) abnormal_row_c,
  MAX(price) price_max, MAX(qty) qty_max
  FROM pre_waimai_order_item;
-- 注：price=0 单列待核实，不自动认定异常或正常；
-- abnormal_row_c 为行级去重计数，与各单项计数可重叠，
-- 不得相加。
```


## Q12 骑手/钱包/提现聚合

- 目的：骑手/钱包/提现聚合
- 涉及表/字段：pre_waimai_rider: status/uid/done_count/dateline；pre_waimai_wallet: uid/balance_fen/frozen_fen/total_income_fen/total_withdraw_fen/updated_at；pre_waimai_withdraw: role/status/id/amount_fen/dateline
- 预期输出列：status, c（行数）, done_sum, done_null_c,
  mn, mx（仅行数阈值达标组）；钱包 c、bal/bal_null_c、
  frz/frz_null_c、inc/inc_null_c、wd/wd_null_c、last_upd
  或 suppressed 标记；role, status, c（记录数）, amt,
  amt_null_c, mn, mx（仅记录数阈值达标组）（HAVING
  阈值与 *_null_c 新增列见文末待批准清单）。注意：
  现行 COUNT(uid)/COUNT(id) 为行数/记录数口径，不是
  不同人数，>=5 不证明至少五人（见下）
- 个人信息风险：中。仅聚合不输出个人余额，但小样本
  合计可推断个人金额；小样本行数/记录数阈值暂拟 >=5，**只是待
  CHEN 批准的暂拟阈值，不是绝对隐私保证**，本轮不自行
  提高或降低；**抑制/suppressed 标记不等于零风险**：
  多次查询、差分比较、已知总人数/历史合计仍可能反推出
  个人金额，聚合本身仍可能泄露，须明示并限制查询频次
  与回传范围。被抑制组不回传组名、行数、金额；是否对
  外声明存在被抑制组，留 CHEN 决策（声明本身可能泄露
  小样本存在性）。
- NULL/重复/异常处理：分组行数/记录数未达阈值的组
  整组不回传组名/行数/金额/时间极值，无行返回与
  无记录不可区分，是否对外声明存在被抑制组待 CHEN 定；
  钱包全表行数未达阈值时金额列回 NULL 并标
  suppressed=1，不回精确行数——该 NULL 是主动抑制
  标记，既不是 0 也不是未知，与金额 NULL 语义分开；
  达标组内金额合计为 NULL 表示该组金额全 NULL=未知，
  配 *_null_c 读。
  人数口径（GPT P2 修订）：COUNT(uid) 统计非 NULL uid
  行数、COUNT(id) 统计提现记录数，均不保证不同人数；
  同一 uid 多行时行数可达 5 而实际人数少于 5，故现行
  >=5 只是行数/记录数阈值，不得宣称已实现「至少五人」
  阈值。若 CHEN 要求不同人数口径，候选改法为
  COUNT(DISTINCT uid)（提现表须先确认人员标识字段），
  但一人多行情况、人员标识可用性须生产结构代跑确认，
  且属口径变更须 CHEN 批准后另行修订，本轮不擅自改写
  SQL、不宣称五人阈值已实现。差分推断风险保留（见上）。
  生产未验证，不预设 PASS。
- 对应 U 项：U7⑥（异常提现/余额变动背景）
- CHEN 批准：☐ 批准执行

```sql
-- Q12 骑手/钱包/提现聚合（16 号口径：小样本抑制暂拟阈值
-- >=5 待 CHEN 批准；COUNT(uid)/COUNT(id) 为行数/记录数
-- 非不同人数，>=5 不证明至少五人，去重口径待结构确认+
-- CHEN 批准；被抑制组整组不回传组名/行数/金额/时间极值，
-- 无行返回与无记录不可区分，是否对外声明存在被抑制组待
-- CHEN 定；钱包 suppressed=1 时金额 NULL 是抑制标记不是
-- 0 也不是未知；达标组内金额合计为 NULL=该组金额全 NULL
-- 未知，配 *_null_c 读；抑制后聚合仍可能经差分等方式
-- 泄露，不认定零风险，限制查询频次与回传范围）
SELECT status, COUNT(uid) c, SUM(done_count) done_sum,
  SUM(done_count IS NULL) done_null_c,
  MIN(dateline) mn, MAX(dateline) mx
  FROM pre_waimai_rider GROUP BY status
  HAVING COUNT(uid)>=5;
SELECT CASE WHEN COUNT(uid)>=5 THEN COUNT(uid) END c,
  CASE WHEN COUNT(uid)>=5 THEN SUM(balance_fen) END bal,
  CASE WHEN COUNT(uid)>=5
    THEN COALESCE(SUM(balance_fen IS NULL),0) END bal_null_c,
  CASE WHEN COUNT(uid)>=5 THEN SUM(frozen_fen) END frz,
  CASE WHEN COUNT(uid)>=5
    THEN COALESCE(SUM(frozen_fen IS NULL),0) END frz_null_c,
  CASE WHEN COUNT(uid)>=5 THEN SUM(total_income_fen) END inc,
  CASE WHEN COUNT(uid)>=5
    THEN COALESCE(SUM(total_income_fen IS NULL),0) END inc_null_c,
  CASE WHEN COUNT(uid)>=5 THEN SUM(total_withdraw_fen) END wd,
  CASE WHEN COUNT(uid)>=5
    THEN COALESCE(SUM(total_withdraw_fen IS NULL),0) END wd_null_c,
  CASE WHEN COUNT(uid)>=5 THEN MAX(updated_at) END last_upd,
  CASE WHEN COUNT(uid)>=5 THEN 0 ELSE 1 END suppressed
  FROM pre_waimai_wallet;
SELECT role, status, COUNT(id) c, SUM(amount_fen) amt,
  SUM(amount_fen IS NULL) amt_null_c,
  MIN(dateline) mn, MAX(dateline) mx
  FROM pre_waimai_withdraw GROUP BY role, status
  HAVING COUNT(id)>=5;
```


## 缺口（06 清单外，待补充批准，本轮不执行）

以下核查不在 06 Q1–Q12 内，未经 CHEN 补充批准并经 ChatGPT
审查不得执行：

1. U2 非代码入口：information_schema 触发器/存储过程/事件清单、
   pre_common_cron 业务行清单（字段确认后另行提交查询文本）；
   后台手动建单功能核查（CHEN 确认或批准登录态只读核查）；
   外部脚本/手工 SQL 直写无 SQL 可查，只能 CHEN 确认。
2. U9 通知返回值：uc_server/model/pm.php 代码只读展开
   （非 SQL，见 15 号第二节）；真实发送语义 B3 T27 实测，
   不在本阶段。
3. U3 未结算逐单清单导出：06 Q3 只做分类聚合；逐单清单
   含订单标识，导出与流转渠道须 CHEN 单独批准，不进公开仓。
4. Q7 HMAC 脱敏异常清单：保持 BLOCKED。设计审核材料见
   06 第五节；脚本设计、脚本生成、密钥生成、脚本运行、
   清单流转各自单独授权，未授权不生成不运行，
   不在本清单批准范围，不写已授权。
5. Q9 骑手表行存在性核查：06 Q9 只查订单 rider_uid 与
   流水 uid 分类，不查骑手表行是否存在；如需核查属
   06 外查询，待补充批准。

## 新增/变更列待批准清单（逐条批准后才可执行）

以下输出列/分类/口径为历轮修订（含 2026-12-26 同步
06 V1.4）相对最初 Q 文本的新增或变更，现已与 06 第四节
文本一致；**同步不等于批准**，未逐条批准前不得执行，
批准时须确认列名、口径与隐私风险。不新增 06 外查询主题。

| 编号 | 新增/变更列/口径 | 原因 |
|---|---|---|
| Q2 | mf_null_c、rf_null_c | 金额合计 NULL=未知须配 NULL 计数区分，状态 NULL 自成组 |
| Q3 | uid_null 分类；merchant_missing 三拆（merchant_id_null/merchant_id_zero/merchant_row_missing）；mf_null_c | m.uid NULL 原落 normal 掩盖异常；关联键 NULL/0/非零未匹配成因不同；金额 NULL 单列 |
| Q4 | dateline_null_c、pay_mismatch_c/pay_uncomparable_c/pay_comparable_c、comm_mismatch_c/comm_uncomparable_c/comm_comparable_c、g/d/p/cm/mf/rf 各 *_null_c；计数 COALESCE | 金额 NULL 无法比较单列，不计入不一致也不计入一致；空集计数归 0、金额合计 NULL 保留未知 |
| Q5 | amt_null_c、dateline_null_c | amt/mn/mx NULL=未知须配 NULL 计数；GROUP BY 空集零行 |
| Q6 | 计数 COALESCE（空表 0/0/0） | 空集不再返回 NULL，0 表示无记录 |
| Q7 | amt_null_c；重复分类对账口径（NULL/空串不进重复组、other 两口径不可相减、分组数/记录数对账式）；第二式 COALESCE 0/0/0 | NULL/空串边界与重复分类分开，防误读对账 |
| Q7 | HMAC 脱敏清单（保持 BLOCKED，不在本清单批准） | 脚本设计/生成/密钥生成/运行/清单流转各自单独授权，未授权不生成 |
| Q8 | orderid_null_c、withdraw_id_null_c、orderid_zero_c、withdraw_id_zero_c；计数 COALESCE（空表全 0） | NULL 不等于 0 分别单列、分类可重叠不相加；COALESCE 口径已同步写入文本，仍待批准后执行 |
| Q9 | 商家侧 LEFT JOIN 商家表+八类互斥分类（merchant_id_null/zero/row_missing、merchant_uid_null/uid_zero、merchant_flow_uid_null、uid_mismatch/match）与骑手侧五类互斥分类（rider_uid_null/zero、rider_flow_uid_null、uid_mismatch/match），每类订单数 COUNT(DISTINCT orderid) 与流水行数分开，含 total_orders/total_rows | 商家不存在/uid NULL/uid=0/流水 uid NULL/不一致分类分开不漏数；订单数与流水记录数不混用；不输出原始 UID |
| Q10 | settled_orders、merchant_due_null_c/rider_due_null_c、paid_null_c；逐单差额分类两组子查询（缺流水/重复/应结 NULL/流水金额 NULL/uncomparable 无法比较/正/负/相等/diff 合计）；无法归类流水式子类 COALESCE | 金额 NULL 无法比较单列；合计相等不认定逐单正确，正负/重复/无法比较分开；空集计数归 0 |
| Q11 | goods_zero_item_positive_c、goods_zero_item_zero_c、goods_zero_abnormal_item_c、goods_positive_item_zero_c、price_zero_c、item_orderid_missing_c、abnormal_row_c；全计数 COALESCE；孤儿明细排除 orderid NULL/0 且分组数/记录数分开；orderid 主键非空硬前置（S2/S3 依赖） | 零金额异常明细与 NULL/负价/qty 异常单列；硬前置不满足整条不执行、不用该计数公式 |
| Q12 | HAVING COUNT>=5、钱包 CASE 抑制与 suppressed 列、done_null_c/bal_null_c/frz_null_c/inc_null_c/wd_null_c/amt_null_c | 小样本行数/记录数抑制（非五人证明）；抑制 NULL 与金额未知 NULL 分开 |
| Q12 | COUNT(DISTINCT uid) 去重人数口径（候选，未改写） | 现行 COUNT(uid)/COUNT(id) 为行数/记录数非不同人数；去重口径待结构确认人员标识与一人多行后 CHEN 批准 |

## 16 号清单最终自检（2026-12-26 同步 06 V1.4 后，Q1–Q12+结构代跑）

逐项核对：编号/字段/分类与 06 一致、输出列与 SQL 一致、
空集 COALESCE 与金额/时间 NULL 语义、订单数/流水记录数/
分组数区分、重复放大、异常掩盖、子类重叠、隐私、
新查询主题、静态冒充实测、待批准冒充已批准、
结构依赖 BLOCKED 标注。结论均为文档层面自检，
SQL 未执行、生产未验证，不构成 PASS 判定。

| 编号 | 自检结论 | 残留问题/待批准 |
|---|---|---|
| 结构代跑 | 表清单与脱敏口径明确，不读业务记录；S2/S3 证据为 Q2–Q12 与 Q11 硬前置依赖，未取得即 BLOCKED | DDL 默认值敏感字面量须脱敏；待批准 |
| Q1 | 降级不执行，字段 NOT VERIFIED 明示 | 结构确认后另行方案 |
| Q2 | NULL 状态自成组，mf/rf NULL=未知配 *_null_c，GROUP BY 空集零行 | COUNT(orderid) 依赖 orderid 非空，S2/S3 未证实 NOT VERIFIED；重复订单行不判定 |
| Q3 | merchant_missing 三拆、uid_null 独立、normal 口径收紧、mf_null_c、不输出 UID、无未结算零行 | COUNT(o.orderid) 漏计 NULL 风险，主键非空待 S2/S3；小分组 mf 复核；新增分类待批准 |
| Q4 | 不一致/无法比较（金额 NULL）/可比三列单列，计数 COALESCE，合计与 mn/mx NULL 保留未知配 *_null_c | COUNT(orderid) 依赖主键 NOT NULL，S2/S3 未证实 NOT VERIFIED；新增/更名列待批准 |
| Q5 | type NULL 自成组，amt/mn/mx NULL=未知配 *_null_c，空集零行，c 为流水记录数 | 重复流水见 Q7；新增列待批准 |
| Q6 | NULL 与空串分开，COALESCE 空表 0/0/0 | 近空值（空格）不识别，归 Q7 other 待核实；口径待批准 |
| Q7 | 不输出完整 uniq_key/任何标识；NULL/空串不进重复组、other 两口径不可相减、分组数/记录数对账式明示；HMAC 保持 BLOCKED 不写已授权 | HMAC 各环节各自单独授权，未授权不生成；amt_null_c 待批准 |
| Q8 | orderid/withdraw_id NULL 与 0 分别单列，重叠不相加，COALESCE 空表全 0 | 字段类型/含义 NOT VERIFIED；组合总数不含纯 NULL 须合并读；口径待批准 |
| Q9 | LEFT JOIN 商家，商家不存在三拆/商家 uid NULL/uid=0/流水 uid NULL/不一致/一致互斥分类，骑手侧同理，每类订单数与流水行数分开，不输出 UID，空集计数 0 | uid 列存在性/可空性待 S2/S3，未证实 BLOCKED；骑手表行存在性不查（06 外待补充批准）；新增分类待批准 |
| Q10 | 金额 NULL 归 uncomparable 单列且两子类重叠不相加，分区对账与 dup 重叠子集分开，无法归类总行数不重复、NOT EXISTS 判孤儿，计数 COALESCE、金额合计 NULL 保留未知，合计相等不认定逐单正确 | 新增子查询与列待批准 |
| Q11 | 零金额异常不入正常，异常不入 match/mismatch，分区对账=total_orders，孤儿分组数/记录数分开且排除 orderid NULL/0，计数 COALESCE，异常非零不宣称通过 | orderid 主键非空硬前置依赖 S2/S3，未证实或不满足整条不执行；price=0 待核实；金额口径生产 NOT VERIFIED |
| Q12 | >=5 为行数/记录数阈值暂拟待批准，非不同人数证明、非绝对保证，差分风险明示，被抑制组整组不回传且与无记录不可区分，suppressed NULL 与金额未知 NULL 分开，*_null_c 配读 | COUNT(DISTINCT uid) 去重口径待结构确认+CHEN 批准；是否声明被抑制组待 CHEN 决策；同 uid 多行不判定 |

其他问题只记录不扩大范围：Q9 骑手表行存在性、
Q6 近空 uniq_key 识别、Q12 去重人数口径，均属新增列/查询，
须 CHEN 批准后另行修订，本轮不改 SQL。
Q7 HMAC 与 SSH root A1 阻断表述未弱化，U7/Cron/B1
仍 BLOCKED。本轮只改 MD，未执行 SQL。

## 批准汇总（CHEN 填写）

- 执行方式（15 号第三节：A1 当前 BLOCKED / A2 本人备选 /
  A3 单独授权；如选 A1 须另附知悉 root 风险的单独批准）：____
- 结构代跑（S2/S3 证据）是否批准；证据未取得前
  Q11 硬前置及各条字段依赖保持 BLOCKED：____
- 新增/变更列待批准清单是否批准（逐编号，含 Q4/Q10
  uncomparable、Q9 新分类、Q2–Q12 COALESCE 口径）：____
- Q12 小样本阈值（暂拟行数/记录数 >=5，非五人证明）是否批准；是否改 COUNT(DISTINCT uid) 去重人数口径：____
- Q7 HMAC：保持 BLOCKED，不在本清单批准；如推进，
  脚本设计/生成/密钥生成/运行/清单流转各自单独授权：____
- 批准执行的编号：____
- 不批准/暂缓的编号：____
- 批准日期与方式：____
