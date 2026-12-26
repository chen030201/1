# 16-方案 A 待批准 SQL 执行清单

- 日期：2026-12-26
- 状态：**待 CHEN 逐条批准，未执行；2026-12-26 安全修订版**
  （SSH root 盘点后，见 17 号报告）。本清单以
  `06-B1开发阻断问题清单.md` 第四节 Q1–Q12 为基线，
  本轮对 Q3/Q4/Q7/Q8/Q9/Q10/Q11/Q12 做了 NULL/异常/小样本
  分类修订，**新增输出列与子查询不在 06 原文本内，
  统一列入文末「新增列待批准清单」，逐条批准后才可执行，
  未批准前不得以本清单文本直接执行**；06 外不新增查询主题，
  缺口在文末标「待补充批准」。
- 执行方式：CHEN 已选由 Muse 通过 SSH 代执行（2026-12-26），
  但盘点实测 SSH 即 root、无 OS 级隔离，**A1 当前 BLOCKED、
  不默认通过**（15 号第三节）；A2 CHEN 本人备选，
  A3 只读账号单独授权。方式重新确认、未逐条批准前
  不执行任何一条。脚本白名单/哈希/只读事务不等于
  数据库只读权限，不得声称无法接触凭据。
- 通用口径（每条适用）：涉及表/字段、预期输出列、隐私风险
  见各条；**全部 SQL 生产未验证**（表/列/类型/口径以生产
  结构代跑为准，静态证据不等于生产实测）；NULL/重复/异常
  处理见各条补充行，未单列者不得默认按正常计；
  **不预设 PASS**——计数为零、合计相等均不自动认定正确，
  结论待执行后按证据与 CHEN 确认判定；每条独立勾选批准，
  批准一条不授权其余。
- 敏感口径沿用 11 号 V1.3.1：不输出完整 UID、个人余额、单笔流水、
  完整 uniq_key、姓名电话证件收款信息；Q7 HMAC 脱敏清单
  未单独批准不生成。
- 每条执行后记录：执行时间、退出状态、输出行数、实际 SQL 文本
  与本清单是否一致（见 15 号第七节操作记录要求）。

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
  备份不替代生产 DDL。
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
- 预期输出列：status, settle_status, c, mf, rf（聚合行）
- 个人信息风险：低：纯聚合，无个人字段
- 对应 U 项：U5/U3/U7 背景
- NULL/重复/异常处理：status/settle_status 为 NULL 的行自成一组回传、不得并入正常状态；SUM 忽略 NULL 金额，mf/rf 合计不含 NULL 行，须结合 Q4 NULL 计数判断；重复订单行本条不判定。生产未验证，不预设 PASS。
- CHEN 批准：☐ 批准执行

```sql
-- Q2 订单状态/结算状态分布
SELECT status, settle_status, COUNT(orderid) c, SUM(merchant_fen) mf,
  SUM(rider_fen) rf FROM pre_waimai_order GROUP BY status, settle_status;
```


## Q3 U3 未结算商家归属分类+商家开业分布

- 目的：U3 未结算商家归属分类+商家开业分布
- 涉及表/字段：pre_waimai_order: settle_status/merchant_id/orderid/merchant_fen；pre_waimai_merchant: id/uid/is_open
- 预期输出列：settle_status, k（merchant_id_null/
  merchant_id_zero/merchant_row_missing/uid_null/
  sample_merchant_uid0/normal）, c, mf；is_open, c（聚合）
  （merchant_missing 三拆为新增分类，见文末待批准清单）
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
  SUM(merchant_fen) 忽略 NULL 金额，mf 不含 NULL 行；
  小分组 mf 可能接近单商家金额，回传前人工复核。
  新增 uid_null 分类见文末待批准清单。生产未验证，不预设 PASS。
- CHEN 批准：☐ 批准执行

```sql
-- Q3 U3 未结算商家归属分类（merchant_id 关联商家主键 id；
-- 修订：uid NULL 独立分类，merchant_missing 三拆为
-- merchant_id NULL/0/非零未匹配商家行，不输出原始 UID；
-- 新增分类待批准；COUNT(o.orderid) 漏计 orderid NULL 行
-- 风险见上，主键非空待结构代跑证实 NOT VERIFIED）
SELECT o.settle_status,
  CASE WHEN o.merchant_id IS NULL THEN 'merchant_id_null'
       WHEN o.merchant_id=0 THEN 'merchant_id_zero'
       WHEN m.id IS NULL THEN 'merchant_row_missing'
       WHEN m.uid IS NULL THEN 'uid_null'
       WHEN m.uid=0 THEN 'sample_merchant_uid0' ELSE 'normal' END k,
  COUNT(o.orderid) c, SUM(o.merchant_fen) mf
  FROM pre_waimai_order o LEFT JOIN pre_waimai_merchant m
  ON o.merchant_id=m.id WHERE o.settle_status=0
  GROUP BY o.settle_status, k;
SELECT is_open, COUNT(id) c FROM pre_waimai_merchant GROUP BY is_open;
```


## Q4 订单金额复算与时间范围（pay/commission 逐行不一致计数）

- 目的：订单金额复算与时间范围（pay/commission 逐行不一致计数）
- 涉及表/字段：pre_waimai_order: orderid/dateline/pay_fen/goods_fen/delivery_fen/commission_fen/commission_bp/merchant_fen/rider_fen
- 预期输出列：c, mn, mx, dateline_null_c, pay_mismatch_c, pay_null_c,
  pay_comparable_c, comm_mismatch_c, comm_null_c, comm_comparable_c,
  g/d/p/cm/mf/rf 合计（新增列见文末待批准清单）
- NULL/重复/异常处理：原式 SUM(<> ) 在任一字段 NULL 时比较为 NULL、
  被 SUM 忽略，不一致与缺失混在一起且缺失不可见；修订后不一致、
  NULL 缺失、可比行数三者单列，mismatch+null+match 应等于 c
  （match 不单独输出时以 comparable-mismatch 核对）；合计 SUM 忽略
  NULL，合计相等不证明逐行正确；重复订单行本条不判定。
  生产未验证，不预设 PASS。COUNT(orderid) 作订单总行数
  依赖 orderid 为 NOT NULL 主键：若 orderid 可为 NULL，
  c 及 mismatch+null+match=c 对账均漏计 NULL 行；
  生产 DDL 未代跑证实前 NOT VERIFIED，本地代码/历史备份
  不替代生产 DDL（GPT P4，结构代跑核实项见下）。
- 个人信息风险：低：合计与计数，dateline 仅 min/max
- 对应 U 项：U1 旁证/U7/U8
- CHEN 批准：☐ 批准执行

```sql
-- Q4 订单金额复算与时间范围（修订：NULL 缺失与不一致单列；
-- 新增列待 CHEN 逐条批准，生产未验证）
SELECT COUNT(orderid) c, MIN(dateline) mn, MAX(dateline) mx,
  SUM(dateline IS NULL) dateline_null_c,
  SUM(pay_fen IS NOT NULL AND goods_fen IS NOT NULL
      AND delivery_fen IS NOT NULL
      AND pay_fen<>goods_fen+delivery_fen) pay_mismatch_c,
  SUM(pay_fen IS NULL OR goods_fen IS NULL
      OR delivery_fen IS NULL) pay_null_c,
  SUM(pay_fen IS NOT NULL AND goods_fen IS NOT NULL
      AND delivery_fen IS NOT NULL) pay_comparable_c,
  SUM(commission_fen IS NOT NULL AND goods_fen IS NOT NULL
      AND commission_bp IS NOT NULL
      AND commission_fen<>ROUND(goods_fen*commission_bp/10000))
      comm_mismatch_c,
  SUM(commission_fen IS NULL OR goods_fen IS NULL
      OR commission_bp IS NULL) comm_null_c,
  SUM(commission_fen IS NOT NULL AND goods_fen IS NOT NULL
      AND commission_bp IS NOT NULL) comm_comparable_c,
  SUM(goods_fen) g, SUM(delivery_fen) d, SUM(pay_fen) p,
  SUM(commission_fen) cm, SUM(merchant_fen) mf, SUM(rider_fen) rf
  FROM pre_waimai_order;
-- 注：merchant_fen/rider_fen 为 NULL 的行数本条未单列，
-- 其合计 mf/rf 忽略 NULL，解释时须声明；如需单列，
-- 按新增列待批准清单另行批准，不在本条擅自扩展。
```


## Q5 钱包流水 type 分布

- 目的：钱包流水 type 分布
- 涉及表/字段：pre_waimai_wallet_log: type/id/amount_fen/dateline
- 预期输出列：type, c, amt, mn, mx
- 个人信息风险：低：按类型聚合
- 对应 U 项：U7①②③
- NULL/重复/异常处理：type 为 NULL 自成一组；SUM(amount_fen) 忽略 NULL 金额、MIN/MAX 忽略 NULL 时间，amt 不含 NULL 行；重复流水本条不判定（见 Q7）。生产未验证，不预设 PASS。
- CHEN 批准：☐ 批准执行

```sql
-- Q5 钱包流水类型分布
SELECT type, COUNT(id) c, SUM(amount_fen) amt,
  MIN(dateline) mn, MAX(dateline) mx
  FROM pre_waimai_wallet_log GROUP BY type;
```


## Q6 uniq_key NULL 与空串分开计数

- 目的：uniq_key NULL 与空串分开计数
- 涉及表/字段：pre_waimai_wallet_log: uniq_key/id
- 预期输出列：null_c, empty_c, c
- 个人信息风险：低：计数
- 对应 U 项：U7①
- NULL/重复/异常处理：NULL 与空串已分开；uniq_key 含空格等近空值本条不识别、归 Q7 other 待核实。生产未验证，不预设 PASS。
- CHEN 批准：☐ 批准执行

```sql
-- Q6 uniq_key 空与 NULL 分开计数
SELECT SUM(uniq_key IS NULL) null_c, SUM(uniq_key='') empty_c, COUNT(id) c
  FROM pre_waimai_wallet_log;
```


## Q7 uniq_key 格式分类+重复组统计（不输出标识）

- 目的：uniq_key 格式分类+重复组统计（不输出标识）
- 涉及表/字段：pre_waimai_wallet_log: uniq_key/id/amount_fen
- 预期输出列：k, c, amt；dup_groups, dup_records, excess_records；分类 dup_groups/dup_records
- 个人信息风险：低：分类聚合，无完整 uniq_key；HMAC 清单另需批准（见 15 号）
- 对应 U 项：U7②⑥
- NULL/重复/异常处理：NULL/空键分类已单列且不进重复分组；
  SUM(amount_fen) 忽略 NULL 金额，amt 不含 NULL 行；
  重复判定按原始 uniq_key 分组、只出组数/记录数/超出数。
  **HMAC 口径保持不变**：本轮不生成脱敏明细、不生成/不输出
  密钥、不输出 uniq_key 原值或任何标识；不退回无密钥
  SHA2 或 SHA2(CONCAT(密钥,...)) 冒充 HMAC。HMAC 清单
  仍须单独批准，批准前 BLOCKED。生产未验证，不预设 PASS。
- CHEN 批准：☐ 批准执行（聚合部分）；☐ HMAC 脱敏清单（单独批准，默认不生成，本轮不生成）

```sql
-- Q7 uniq_key 格式分类与重复（先判 NULL/空，再 LEFT 前缀等值）
SELECT CASE WHEN uniq_key IS NULL THEN 'null_key'
  WHEN uniq_key='' THEN 'empty_key'
  WHEN LEFT(uniq_key,9)='settle_m_' THEN 'settle_m'
  WHEN LEFT(uniq_key,9)='settle_r_' THEN 'settle_r'
  ELSE 'other' END k, COUNT(id) c, SUM(amount_fen) amt
  FROM pre_waimai_wallet_log GROUP BY k;-- Q7 重复流水（脱敏：不输出完整 uniq_key；重复判定在库内按
-- 原始 uniq_key 分组完成；SQL 不输出任何标识，HMAC 脱敏由
-- 管理员受控脚本单独完成）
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
-- 脱敏异常清单：SQL 不输出任何标识（MariaDB 10.11 无内置
-- HMAC【文档知识，未实测】，禁用 SHA2(CONCAT(密钥,...))
-- 冒充 HMAC，禁用无密钥 LEFT(SHA2(uniq_key,256),12)：
-- uniq_key 格式可预测可枚举、48 bit 碰撞无余量）。
-- 由管理员侧脚本在受控环境内按 uniq_key 原值分组后以
-- 受控秘密密钥（≥256 bit 随机生成）计算 HMAC-SHA256，对外只输出分类、重复
-- 次数与脱敏标识（HMAC 十六进制前 32 位=128 bit）。
-- 原始 uniq_key 与密钥只在管理员受控环境内部，绝不进入
-- GitHub/SQL 文件/报告/Muse 可访问内容；密钥管理与脚本
-- 待 CHEN 批准，批准前本项 BLOCKED（见 11 号 P2）。
```


## Q8 无法归类组合计数

- 目的：无法归类组合计数
- 涉及表/字段：pre_waimai_wallet_log: uniq_key/orderid/type/withdraw_id/id
- 预期输出列：unclassifiable_combo_c、orderid_null_c、
  withdraw_id_null_c、orderid_zero_c、withdraw_id_zero_c；
  type, c（新增列见文末待批准清单）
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
  空表语义：本式为无 GROUP BY 的 SUM 聚合，流水表为空
  （无输入行）时各 SUM 返回 NULL 而非 0；结果 NULL 表示
  无输入行/无可计算值，不得自动解释为零异常，也不得
  与「有行但计数为 0」混同。是否改 COALESCE(SUM(...),0)
  口径列为待批准选项（见文末清单），CHEN 批准前不擅自
  改写，执行结果须注明表是否为空（GPT P3）。
  生产未验证，不预设 PASS。
- CHEN 批准：☐ 批准执行

```sql
-- Q8 无法归类组合（单独计数，待人工核实，不自动归类；
-- 修订：orderid/withdraw_id NULL 分别单列，NULL 不等于 0；
-- 各分类可重叠，子类不得相加当总数；新增列待批准；
-- 字段类型/业务含义生产 NOT VERIFIED；空表时 SUM 返回
-- NULL（无输入行），NULL 不等于零异常，COALESCE 口径
-- 待 CHEN 批准选项，未批准不改写）
SELECT
  SUM((LEFT(uniq_key,9) IN ('settle_m_','settle_r_')
        AND orderid=0)
      OR (type LIKE 'withdraw%' AND withdraw_id=0))
      unclassifiable_combo_c,
  SUM(orderid IS NULL) orderid_null_c,
  SUM(withdraw_id IS NULL) withdraw_id_null_c,
  SUM(orderid=0) orderid_zero_c,
  SUM(withdraw_id=0) withdraw_id_zero_c
  FROM pre_waimai_wallet_log;
SELECT type, COUNT(id) c FROM pre_waimai_wallet_log
  WHERE uniq_key IS NOT NULL AND uniq_key<>''
    AND LEFT(uniq_key,9) NOT IN ('settle_m_','settle_r_')
  GROUP BY type;
```


## Q9 流水与订单双向缺失及归属聚合核对

- 目的：流水与订单双向缺失及归属聚合核对
- 涉及表/字段：pre_waimai_order: orderid/settle_status/merchant_id/rider_uid；pre_waimai_wallet_log: orderid/uniq_key/id/uid；pre_waimai_merchant: id/uid
- 预期输出列：已结算缺商家流水订单数、孤儿结算流水行数、
  商家缺失/商家 UID NULL/商家 UID 不一致、骑手缺失/
  骑手 UID NULL/骑手 UID 不一致（各分订单数与流水行数；
  新增列见文末待批准清单）。**不输出任何原始 UID**，
  UID 只在库内作 NULL/相等比较。
- NULL/重复/异常处理：原式 w.uid<>m.uid 在任一 UID 为 NULL
  时比较为 NULL 被忽略，NULL 与不一致混杂；修订后商家
  缺失（无商家行）、UID NULL、UID 不一致三者单列，
  骑手同理（骑手缺失指订单 rider_uid 为 NULL 或 0，
  骑手表行是否存在本条不查、属 06 外查询待补充批准）；
  重复流水会放大行数，故订单数与行数分开、不得只看行数；
  uniq_key/orderid 为 NULL 的流水不进本条分类，规模以
  Q6/Q8 口径声明。生产未验证，不预设 PASS。
- 个人信息风险：低：uid 仅作不等比较不输出原值
- 对应 U 项：U7④⑤/U3
- CHEN 批准：☐ 批准执行

```sql
-- Q9 流水与订单双向缺失及归属聚合核对（修订：UID NULL 单列，
-- 商家/骑手缺失与不一致分开；不输出原始 UID；
-- 新增列待 CHEN 逐条批准，生产未验证）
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
-- 商家侧：缺失 / UID NULL / UID 不一致（订单数与行数分开）
SELECT
  COUNT(DISTINCT CASE WHEN m.id IS NULL THEN o.orderid END)
    merchant_missing_orders,
  SUM(m.id IS NULL) merchant_missing_rows,
  COUNT(DISTINCT CASE WHEN m.id IS NOT NULL
      AND (w.uid IS NULL OR m.uid IS NULL) THEN o.orderid END)
    merchant_uid_null_orders,
  SUM(m.id IS NOT NULL AND (w.uid IS NULL OR m.uid IS NULL))
    merchant_uid_null_rows,
  COUNT(DISTINCT CASE WHEN m.id IS NOT NULL
      AND w.uid IS NOT NULL AND m.uid IS NOT NULL
      AND w.uid<>m.uid THEN o.orderid END)
    merchant_uid_mismatch_orders,
  SUM(m.id IS NOT NULL AND w.uid IS NOT NULL
      AND m.uid IS NOT NULL AND w.uid<>m.uid)
    merchant_uid_mismatch_rows
  FROM pre_waimai_wallet_log w
  JOIN pre_waimai_order o ON o.orderid=w.orderid
  LEFT JOIN pre_waimai_merchant m ON m.id=o.merchant_id
  WHERE LEFT(w.uniq_key,9)='settle_m_';
-- 骑手侧：缺失（rider_uid NULL/0）/ UID NULL / UID 不一致
SELECT
  COUNT(DISTINCT CASE WHEN o.rider_uid IS NULL
      OR o.rider_uid=0 THEN o.orderid END) rider_missing_orders,
  SUM(o.rider_uid IS NULL OR o.rider_uid=0) rider_missing_rows,
  COUNT(DISTINCT CASE WHEN o.rider_uid IS NOT NULL
      AND o.rider_uid<>0 AND w.uid IS NULL THEN o.orderid END)
    rider_uid_null_orders,
  SUM(o.rider_uid IS NOT NULL AND o.rider_uid<>0
      AND w.uid IS NULL) rider_uid_null_rows,
  COUNT(DISTINCT CASE WHEN o.rider_uid IS NOT NULL
      AND o.rider_uid<>0 AND w.uid IS NOT NULL
      AND w.uid<>o.rider_uid THEN o.orderid END)
    rider_uid_mismatch_orders,
  SUM(o.rider_uid IS NOT NULL AND o.rider_uid<>0
      AND w.uid IS NOT NULL AND w.uid<>o.rider_uid)
    rider_uid_mismatch_rows
  FROM pre_waimai_wallet_log w
  JOIN pre_waimai_order o ON o.orderid=w.orderid
  WHERE LEFT(w.uniq_key,9)='settle_r_';
```


## Q10 应结合计与实际到账合计分开报告

- 目的：应结合计与实际到账合计分开报告
- 涉及表/字段：pre_waimai_order: merchant_fen/rider_fen/settle_status；pre_waimai_wallet_log: uniq_key/id/amount_fen
- 预期输出列：应结合计与到账合计（原两式保留）；
  逐单差额分类计数（正差/负差/相等/缺流水/重复流水/
  无法归类，商家与骑手分开）；无法归类流水总行数/
  金额 NULL 行数/无订单号行数/孤儿行数/非 NULL 金额
  合计（新增子查询与列见文末待批准清单）。
- NULL/重复/异常处理：应结 ≠ 到账须分开报告；**合计相等
  不认定正确**，正负差可抵消、重复流水可与缺失抵消；
  修订后先按订单聚合流水再逐单比差额，正差（到账>应结）、
  负差（到账<应结）、相等、缺流水单列，重复流水
  （同单同前缀多行）与无法归类（应结 NULL、流水金额
  NULL、孤儿/无订单号流水）另行计数；无法归类流水式
  总行数按行计一次，金额 NULL/无订单号/孤儿三子类可
  重叠、子类和可大于总行数，金额合计忽略 NULL 须与
  NULL 行数一起读；逐单分类可重叠、
  不得强行加总为总订单数。生产未验证，不预设 PASS。
- 个人信息风险：低：合计
- 对应 U 项：U7④⑤
- CHEN 批准：☐ 批准执行

```sql
-- Q10 应结合计与实际到账合计分开报告（差额为发现项，
-- 不预设相等；合计相等不认定逐单正确）
SELECT SUM(merchant_fen) merchant_due, SUM(rider_fen) rider_due
  FROM pre_waimai_order WHERE settle_status=1;
SELECT LEFT(uniq_key,9) prefix, COUNT(id) c, SUM(amount_fen) paid
  FROM pre_waimai_wallet_log
  WHERE LEFT(uniq_key,9) IN ('settle_m_','settle_r_')
  GROUP BY prefix;
-- 逐单差额分类（修订新增，待逐条批准）：先按订单聚合流水，
-- 再与已结算订单应结逐单比较。商家侧：
SELECT
  SUM(a.orderid IS NULL) merchant_no_flow_orders,
  SUM(a.flow_c>1) merchant_dup_flow_orders,
  SUM(a.orderid IS NOT NULL AND (o.merchant_fen IS NULL
      OR a.null_amt_c>0)) merchant_unclassifiable_orders,
  SUM(a.orderid IS NOT NULL AND o.merchant_fen IS NOT NULL
      AND a.null_amt_c=0 AND a.paid>o.merchant_fen)
      merchant_positive_diff_orders,
  SUM(a.orderid IS NOT NULL AND o.merchant_fen IS NOT NULL
      AND a.null_amt_c=0 AND a.paid<o.merchant_fen)
      merchant_negative_diff_orders,
  SUM(a.orderid IS NOT NULL AND o.merchant_fen IS NOT NULL
      AND a.null_amt_c=0 AND a.paid=o.merchant_fen)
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
-- 骑手侧同口径（rider_fen 对 settle_r_）：
SELECT
  SUM(a.orderid IS NULL) rider_no_flow_orders,
  SUM(a.flow_c>1) rider_dup_flow_orders,
  SUM(a.orderid IS NOT NULL AND (o.rider_fen IS NULL
      OR a.null_amt_c>0)) rider_unclassifiable_orders,
  SUM(a.orderid IS NOT NULL AND o.rider_fen IS NOT NULL
      AND a.null_amt_c=0 AND a.paid>o.rider_fen)
      rider_positive_diff_orders,
  SUM(a.orderid IS NOT NULL AND o.rider_fen IS NOT NULL
      AND a.null_amt_c=0 AND a.paid<o.rider_fen)
      rider_negative_diff_orders,
  SUM(a.orderid IS NOT NULL AND o.rider_fen IS NOT NULL
      AND a.null_amt_c=0 AND a.paid=o.rider_fen)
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
-- 无法归类流水（孤儿/无订单号/金额 NULL；PR#1 修订纳入
-- amount_fen IS NULL）。总行数按流水行计一次；三个子类
-- 可重叠（如金额 NULL 且无订单号同时计入两子类），子类
-- 之和可大于总行数，不得相加当总数。用 NOT EXISTS 判
-- 孤儿，避免 JOIN 订单表重复行放大计数。
-- 金额合计 SUM 忽略 NULL 行：unclassifiable_flow_fen 只是
-- 非 NULL 金额合计，不代表无法归类流水的完整金额，
-- 必须与 unclassifiable_null_amt_rows 一起读。
SELECT COUNT(w.id) unclassifiable_flow_rows,
  SUM(w.amount_fen IS NULL) unclassifiable_null_amt_rows,
  SUM(w.orderid IS NULL OR w.orderid=0)
    unclassifiable_no_orderid_rows,
  SUM(w.orderid IS NOT NULL AND w.orderid<>0 AND NOT EXISTS (
    SELECT 1 FROM pre_waimai_order o
    WHERE o.orderid=w.orderid)) unclassifiable_orphan_rows,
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
- 预期输出列：total_orders 及各分类计数（含零金额异常
  子分类）、abs_diff 合计/最大；orphan 分组/行数；
  明细异常计数（NULL/负价/零价/qty 异常/异常行合计）
  与 price/qty 最大值（新增列见文末待批准清单）。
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
  COUNT(o.orderid) total_orders 及分区对账依赖 orderid
  NOT NULL 主键：orderid 为 NULL 的订单行不计入
  total_orders、分区和亦漏计，对账相等不证明无 NULL
  订单行；生产 DDL 未证实前 NOT VERIFIED（GPT P4）。
  生产未验证，
  不预设 PASS。
- 个人信息风险：低：计数与差额聚合，无个人字段；金额口径静态证据、生产 NOT VERIFIED
- 对应 U 项：U7④/U8 旁证
- CHEN 批准：☐ 批准执行

```sql
-- Q11 逐订单金额核对（静态口径：price 整数元、qty 份数、
-- goods_fen 分，见 11 号 V1.3.1 第四节；生产 NOT VERIFIED。
-- 先按订单聚合明细子查询再逐单比较，避免 JOIN 明细行导致
-- 订单金额重复累计；总额相等不证明逐单正确，禁止只看合计）
SELECT COUNT(o.orderid) total_orders,
  SUM(o.goods_fen IS NULL) goods_null_c,
  SUM(a.orderid IS NULL AND o.goods_fen IS NOT NULL) no_item_c,
  SUM(a.orderid IS NOT NULL AND o.goods_fen=0) goods_zero_with_item_c,
  SUM(a.orderid IS NULL AND o.goods_fen=0) goods_zero_no_item_c,
  SUM(a.orderid IS NOT NULL AND o.goods_fen=0
      AND a.null_c=0 AND a.bad_c=0 AND a.item_fen>0)
      goods_zero_item_positive_c,
  SUM(a.orderid IS NOT NULL AND o.goods_fen=0
      AND a.null_c=0 AND a.bad_c=0 AND a.item_fen=0)
      goods_zero_item_zero_c,
  SUM(a.orderid IS NOT NULL AND o.goods_fen=0
      AND (a.null_c>0 OR a.bad_c>0))
      goods_zero_abnormal_item_c,
  SUM(a.orderid IS NOT NULL AND o.goods_fen>0
      AND a.null_c=0 AND a.bad_c=0 AND a.item_fen=0)
      goods_positive_item_zero_c,
  SUM(a.orderid IS NOT NULL AND o.goods_fen<>0
      AND (a.null_c>0 OR a.bad_c>0)) abnormal_item_c,
  SUM(a.orderid IS NOT NULL AND o.goods_fen<>0
      AND a.null_c=0 AND a.bad_c=0
      AND a.item_fen=o.goods_fen) match_c,
  SUM(a.orderid IS NOT NULL AND o.goods_fen<>0
      AND a.null_c=0 AND a.bad_c=0
      AND a.item_fen<>o.goods_fen) mismatch_c,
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
-- 分类对账（互斥分区）：goods_null_c + no_item_c（goods 非 NULL
-- 且无明细，含 goods_zero_no_item_c）+ goods_zero_item_positive_c
-- + goods_zero_item_zero_c + goods_zero_abnormal_item_c
-- + abnormal_item_c + match_c + mismatch_c = total_orders；
-- goods_zero_with_item_c = 上述零金额有明细三子类之和（校验式，
-- 不再重复计入分区）。goods_fen 为 NULL 的订单不计入一致/
-- 不一致/零金额，单独报告待人工核实。
-- 孤儿明细（明细 orderid 在订单表不存在；按订单号分组与记录数分开）
SELECT COUNT(*) orphan_orderid_groups,
  COALESCE(SUM(item_c),0) orphan_item_c FROM (
  SELECT i.orderid, COUNT(i.id) item_c
  FROM pre_waimai_order_item i
  LEFT JOIN pre_waimai_order o ON o.orderid=i.orderid
  WHERE o.orderid IS NULL GROUP BY i.orderid) t;
-- 明细异常行汇总（NULL/异常 qty/负价；SUM 会忽略 NULL，
-- 故异常单已在上式单列、不计入 match/mismatch）
SELECT COUNT(id) item_c,
  SUM(price IS NULL) price_null_c, SUM(qty IS NULL) qty_null_c,
  SUM(qty<=0) qty_nonpos_c, SUM(qty>99) qty_over99_c,
  SUM(price<0) price_neg_c, SUM(price=0) price_zero_c,
  SUM(orderid IS NULL OR orderid=0) item_orderid_missing_c,
  SUM(price IS NULL OR qty IS NULL OR price<0
      OR qty<=0 OR qty>99) abnormal_row_c,
  MAX(price) price_max, MAX(qty) qty_max
  FROM pre_waimai_order_item;
-- 注：price=0 单列待核实，不自动认定异常或正常；
-- abnormal_row_c 为行级去重计数，与各单项计数可重叠，
-- 不得相加。异常订单已排除出 match/mismatch，
-- 异常非零时不得宣称 Q11 全部通过。
```


## Q12 骑手/钱包/提现聚合

- 目的：骑手/钱包/提现聚合
- 涉及表/字段：pre_waimai_rider: status/uid/done_count/dateline；pre_waimai_wallet: uid/balance_fen/frozen_fen/total_income_fen/total_withdraw_fen/updated_at；pre_waimai_withdraw: role/status/id/amount_fen/dateline
- 预期输出列：status 分布（仅行数阈值达标组）；钱包合计
  bal/frz/inc/wd 或 suppressed 标记；role/status 分布
  （仅记录数阈值达标组）（HAVING 阈值与新增列见文末
  待批准清单）。注意：现行 COUNT(uid)/COUNT(id) 为
  行数/记录数口径，不是不同人数，>=5 不证明至少五人
  （见下 P2 修订）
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
  整组不回传（含金额与时间极值）；钱包全表行数未达
  阈值时金额列回 NULL 并标 suppressed，不回精确行数；
  SUM 忽略 NULL 金额，合计不含 NULL 行。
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
-- Q12 骑手/钱包/提现聚合（修订：小样本抑制，暂拟阈值
-- >=5 待 CHEN 批准；COUNT(uid)/COUNT(id) 为行数/记录数
-- 口径非不同人数，>=5 不证明至少五人，去重人数口径
-- COUNT(DISTINCT uid) 待结构确认与 CHEN 批准后另行修订；
-- 抑制后聚合仍可能经差分等方式泄露，不认定零风险；
-- 生产未验证）
SELECT status, COUNT(uid) c, SUM(done_count) done_sum,
  MIN(dateline) mn, MAX(dateline) mx
  FROM pre_waimai_rider GROUP BY status
  HAVING COUNT(uid)>=5;
SELECT CASE WHEN COUNT(uid)>=5 THEN COUNT(uid) END c,
  CASE WHEN COUNT(uid)>=5 THEN SUM(balance_fen) END bal,
  CASE WHEN COUNT(uid)>=5 THEN SUM(frozen_fen) END frz,
  CASE WHEN COUNT(uid)>=5 THEN SUM(total_income_fen) END inc,
  CASE WHEN COUNT(uid)>=5 THEN SUM(total_withdraw_fen) END wd,
  CASE WHEN COUNT(uid)>=5 THEN MAX(updated_at) END last_upd,
  CASE WHEN COUNT(uid)>=5 THEN 0 ELSE 1 END suppressed
  FROM pre_waimai_wallet;
SELECT role, status, COUNT(id) c, SUM(amount_fen) amt,
  MIN(dateline) mn, MAX(dateline) mx
  FROM pre_waimai_withdraw GROUP BY role, status
  HAVING COUNT(id)>=5;
-- 注：被抑制组不回传组名/行数/金额；回传方须声明
-- 「存在被抑制组」与否亦可能泄露小样本存在性，
-- 是否声明待 CHEN 批准时一并定。阈值 5 为暂拟行数/
-- 记录数阈值，非五人保证、非行业保证；行数恰在阈值
-- 附近时合计仍可能接近
-- 个人值，执行后回传前人工复核。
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
4. Q7 HMAC 脱敏异常清单：密钥管理与管理员脚本待批准，
   批准前 BLOCKED（11 号 V1.3.1 P2）。

## 新增列待批准清单（06 原文本外，逐条批准后才可执行）

本轮修订新增以下输出列/子查询，均不在 06 Q1–Q12
原文本内；未逐条批准前不得执行，批准时须确认列名、
口径与隐私风险。不新增 06 外查询主题。

| 编号 | 新增列/子查询 | 原因 |
|---|---|---|
| Q4 | dateline_null_c、pay_mismatch_c/pay_null_c/pay_comparable_c、comm_mismatch_c/comm_null_c/comm_comparable_c | NULL 缺失与不一致单列，原 SUM(<> ) 忽略 NULL |
| Q9 | merchant_missing/uid_null/uid_mismatch、rider_missing/uid_null/uid_mismatch（订单数+行数）、LEFT JOIN 商家 | UID NULL 单列，缺失与不一致分开，不输出原始 UID |
| Q10 | 逐单差额分类两组子查询（正/负/相等/缺流水/重复/无法归类/diff 合计）+无法归类流水式 | 合计相等不认定正确，正负重复无法归类分开 |
| Q11 | goods_zero_item_positive_c、goods_zero_item_zero_c、goods_zero_abnormal_item_c、goods_positive_item_zero_c、price_zero_c、item_orderid_missing_c、abnormal_row_c | 零金额异常明细与 NULL/负价/qty 异常单列 |
| Q12 | HAVING COUNT>=5、钱包 CASE 抑制与 suppressed 列 | 小样本行数/记录数抑制（非五人证明），防合计推断个人金额 |
| Q3 | uid_null 分类；merchant_missing 三拆（merchant_id_null/merchant_id_zero/merchant_row_missing） | m.uid NULL 原落 normal 掩盖异常；订单关联键 NULL/0/非零未匹配原合并一类无法区分（GPT P1） |
| Q8 | COALESCE(SUM(...),0) 空表口径（选项，未改写） | 空表 SUM 返回 NULL 非 0，是否改 COALESCE 待 CHEN 批准（GPT P3） |
| Q12 | COUNT(DISTINCT uid) 去重人数口径（候选，未改写） | 现行 COUNT(uid)/COUNT(id) 为行数/记录数非不同人数；去重口径待结构确认人员标识与一人多行后 CHEN 批准（GPT P2） |
| Q8 | orderid_null_c、withdraw_id_null_c、orderid_zero_c、withdraw_id_zero_c | NULL 不等于 0，分别单列，分类可重叠不相加 |

## 16 号清单最终自检（2026-12-26，Q1–Q12+结构代跑）

逐项核对：表字段明确/输出列与 SQL 一致/NULL 处理/重复放大/
异常掩盖/子类重叠/SUM 忽略 NULL/隐私/新查询主题/静态冒充
实测/待批准冒充已批准。结论均为文档层面自检，SQL 未执行、
生产未验证，不构成 PASS 判定。

| 编号 | 自检结论 | 残留问题/待批准 |
|---|---|---|
| 结构代跑 | 表清单与脱敏口径明确，不读业务记录 | DDL 默认值敏感字面量须脱敏；待批准 |
| Q1 | 降级不执行，字段 NOT VERIFIED 明示 | 结构确认后另行方案 |
| Q2 | NULL 状态自成组、SUM 忽略 NULL 已声明 | 重复订单行不判定（背景项） |
| Q3 | uid_null 独立分类，merchant_missing 三拆（关联键 NULL/0/非零未匹配），normal 口径收紧，不输出 UID | COUNT(o.orderid) 漏计 NULL 风险，主键非空待结构代跑 NOT VERIFIED；小分组 mf 复核；新增分类待批准 |
| Q4 | 不一致/NULL/可比三列单列，对账关系写明 | COUNT(orderid) 依赖主键 NOT NULL，生产 DDL 未证实 NOT VERIFIED；merchant_fen/rider_fen NULL 行数未单列（已声明，扩展待批准） |
| Q5 | type NULL 自成组，SUM/MIN/MAX 忽略 NULL 已声明 | 重复流水见 Q7 |
| Q6 | NULL 与空串分开 | 近空值（空格）不识别，归 Q7 other 待核实 |
| Q7 | 不输出完整 uniq_key/任何标识，HMAC BLOCKED 保持 | HMAC 清单待单独批准；amt 忽略 NULL 已声明 |
| Q8 | orderid/withdraw_id NULL 已单列，重叠不相加明示；空表 SUM=NULL 语义明示 | 字段类型/含义 NOT VERIFIED；组合总数不含纯 NULL 须合并读；COALESCE 口径待批准选项 |
| Q9 | 缺失/UID NULL/不一致分开，订单数行数分开，不输出 UID | 骑手表行存在性不查（06 外待补充批准） |
| Q10 | amount NULL 已纳入无法归类，总行数不重复，NOT EXISTS 判孤儿，SUM 忽略 NULL 明示，逐单差额不被总额掩盖 | 逐单分类可重叠不加总；新增子查询待批准 |
| Q11 | 零金额异常不入正常，price/qty NULL/负/零/qty 异常分类清楚，异常不入 match/mismatch，分区对账=total_orders，孤儿明细单列，异常非零不宣称通过 | COUNT(o.orderid) 依赖主键 NOT NULL 未证实 NOT VERIFIED；price=0 待核实；金额口径生产 NOT VERIFIED；goods_positive_item_zero_c 为 mismatch 子集不重复计入分区 |
| Q12 | >=5 为行数/记录数阈值暂拟待批准，非不同人数证明、非绝对保证，差分风险明示，被抑制组不回传组名行数金额，suppressed 非零风险，阈值未改 | COUNT(DISTINCT uid) 去重口径待结构确认+CHEN 批准；是否声明被抑制组待 CHEN 决策；同 uid 多行不判定 |

其他问题只记录不扩大范围：Q4 merchant/rider 金额 NULL
行数单列、Q9 骑手表行存在性、Q6 近空 uniq_key 识别，
均属新增列/查询，须 CHEN 批准后另行修订，本轮不改 SQL。
Q7 HMAC 与 SSH root A1 阻断表述未弱化，U7/Cron/B1
仍 BLOCKED。

## 批准汇总（CHEN 填写）

- 执行方式（15 号第三节：A1 当前 BLOCKED / A2 本人备选 /
  A3 单独授权；如选 A1 须另附知悉 root 风险的单独批准）：____
- 新增列待批准清单是否批准（逐编号）：____
- Q12 小样本阈值（暂拟行数/记录数 >=5，非五人证明）是否批准；是否改 COUNT(DISTINCT uid) 去重人数口径：____
- Q8 空表 COALESCE 口径是否批准：____
- 批准执行的编号：____
- 不批准/暂缓的编号：____
- 批准日期与方式：____
