# 16-方案 A 待批准 SQL 执行清单

- 日期：2026-12-26
- 状态：**待 CHEN 逐条批准，未执行**。本清单 SQL 全部引自
  `06-B1开发阻断问题清单.md` 第四节 Q1–Q12 现行文本（原文嵌入，
  未增删改）；06 清单之外不新增查询，缺口在文末标「待补充批准」。
- 执行人：CHEN 已选由 Muse 通过 SSH 代执行（2026-12-26），
  但**凭据方式待 CHEN 确认**（见 15 号任务书第三节），
  未确认、未逐条批准前不执行任何一条。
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
- 预期输出：建表 DDL 文本（脱敏后）。
- 个人信息风险：低（结构文本；默认值中如含敏感字面量须脱敏）。
- 对应 U 项：U6、U1、U4/Q1 前置、U2 cron 行前置。
- CHEN 批准：☐ 批准执行


## Q1 Cron 清单（降级待确认）

- 目的：Cron 清单（降级待确认）
- 涉及表/字段：pre_common_cron（字段 NOT VERIFIED）
- 预期输出列：无（本条不执行）
- 个人信息风险：低（不执行）
- 对应 U 项：U4/U2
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
- CHEN 批准：☐ 批准执行

```sql
-- Q2 订单状态/结算状态分布
SELECT status, settle_status, COUNT(orderid) c, SUM(merchant_fen) mf,
  SUM(rider_fen) rf FROM pre_waimai_order GROUP BY status, settle_status;
```


## Q3 U3 未结算商家归属分类+商家开业分布

- 目的：U3 未结算商家归属分类+商家开业分布
- 涉及表/字段：pre_waimai_order: settle_status/merchant_id/orderid/merchant_fen；pre_waimai_merchant: id/uid/is_open
- 预期输出列：settle_status, k, c, mf；is_open, c（聚合）
- 个人信息风险：低：uid 仅作 =0 判断不输出原值
- 对应 U 项：U3
- CHEN 批准：☐ 批准执行

```sql
-- Q3 U3 未结算商家归属分类（merchant_id 关联商家主键 id）
SELECT o.settle_status,
  CASE WHEN m.id IS NULL THEN 'merchant_missing'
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
- 预期输出列：c, mn, mx, pay_mismatch, comm_mismatch, g/d/p/cm/mf/rf 合计
- 个人信息风险：低：合计与计数，dateline 仅 min/max
- 对应 U 项：U1 旁证/U7/U8
- CHEN 批准：☐ 批准执行

```sql
-- Q4 订单金额复算与时间范围
SELECT COUNT(orderid) c, MIN(dateline) mn, MAX(dateline) mx,
  SUM(pay_fen<>goods_fen+delivery_fen) pay_mismatch,
  SUM(commission_fen<>ROUND(goods_fen*commission_bp/10000)) comm_mismatch,
  SUM(goods_fen) g, SUM(delivery_fen) d, SUM(pay_fen) p,
  SUM(commission_fen) cm, SUM(merchant_fen) mf, SUM(rider_fen) rf
  FROM pre_waimai_order;
```


## Q5 钱包流水 type 分布

- 目的：钱包流水 type 分布
- 涉及表/字段：pre_waimai_wallet_log: type/id/amount_fen/dateline
- 预期输出列：type, c, amt, mn, mx
- 个人信息风险：低：按类型聚合
- 对应 U 项：U7①②③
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
- CHEN 批准：☐ 批准执行（聚合部分）；☐ HMAC 脱敏清单（单独批准，默认不生成）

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
- 预期输出列：c；type, c
- 个人信息风险：低：计数与类型分布
- 对应 U 项：U7⑥
- CHEN 批准：☐ 批准执行

```sql
-- Q8 无法归类组合（单独计数，待人工核实，不自动归类）
SELECT COUNT(id) c FROM pre_waimai_wallet_log
  WHERE (LEFT(uniq_key,9) IN ('settle_m_','settle_r_') AND orderid=0)
     OR (type LIKE 'withdraw%' AND withdraw_id=0);
SELECT type, COUNT(id) c FROM pre_waimai_wallet_log
  WHERE uniq_key IS NOT NULL AND uniq_key<>''
    AND LEFT(uniq_key,9) NOT IN ('settle_m_','settle_r_')
  GROUP BY type;
```


## Q9 流水与订单双向缺失及归属聚合核对

- 目的：流水与订单双向缺失及归属聚合核对
- 涉及表/字段：pre_waimai_order: orderid/settle_status/merchant_id/rider_uid；pre_waimai_wallet_log: orderid/uniq_key/id/uid；pre_waimai_merchant: id/uid
- 预期输出列：四项计数（订单数/行数分开）
- 个人信息风险：低：uid 仅作不等比较不输出原值
- 对应 U 项：U7④⑤/U3
- CHEN 批准：☐ 批准执行

```sql
-- Q9 流水与订单双向缺失及归属聚合核对
SELECT COUNT(o.orderid) c FROM pre_waimai_order o
  LEFT JOIN pre_waimai_wallet_log w
  ON w.orderid=o.orderid AND LEFT(w.uniq_key,9)='settle_m_'
  WHERE o.settle_status=1 AND w.id IS NULL;
SELECT COUNT(w.id) c FROM pre_waimai_wallet_log w
  LEFT JOIN pre_waimai_order o ON o.orderid=w.orderid
  WHERE LEFT(w.uniq_key,9) IN ('settle_m_','settle_r_')
    AND o.orderid IS NULL;
SELECT COUNT(DISTINCT CASE WHEN w.uid<>m.uid THEN o.orderid END) merchant_uid_mismatch_orders,
  SUM(w.uid<>m.uid) merchant_uid_mismatch_rows
  FROM pre_waimai_wallet_log w
  JOIN pre_waimai_order o ON o.orderid=w.orderid
  JOIN pre_waimai_merchant m ON m.id=o.merchant_id
  WHERE LEFT(w.uniq_key,9)='settle_m_';
SELECT COUNT(DISTINCT CASE WHEN w.uid<>o.rider_uid THEN o.orderid END) rider_uid_mismatch_orders,
  SUM(w.uid<>o.rider_uid) rider_uid_mismatch_rows
  FROM pre_waimai_wallet_log w
  JOIN pre_waimai_order o ON o.orderid=w.orderid
  WHERE LEFT(w.uniq_key,9)='settle_r_';
```


## Q10 应结合计与实际到账合计分开报告

- 目的：应结合计与实际到账合计分开报告
- 涉及表/字段：pre_waimai_order: merchant_fen/rider_fen/settle_status；pre_waimai_wallet_log: uniq_key/id/amount_fen
- 预期输出列：merchant_due, rider_due；prefix, c, paid
- 个人信息风险：低：合计
- 对应 U 项：U7④⑤
- CHEN 批准：☐ 批准执行

```sql
-- Q10 应结合计与实际到账合计分开报告（差额为发现项，不预设相等）
SELECT SUM(merchant_fen) merchant_due, SUM(rider_fen) rider_due
  FROM pre_waimai_order WHERE settle_status=1;
SELECT LEFT(uniq_key,9) prefix, COUNT(id) c, SUM(amount_fen) paid
  FROM pre_waimai_wallet_log
  WHERE LEFT(uniq_key,9) IN ('settle_m_','settle_r_')
  GROUP BY prefix;
```


## Q11 逐订单金额核对（明细聚合逐单比 goods_fen）+孤儿明细+明细异常汇总

- 目的：逐订单金额核对（明细聚合逐单比 goods_fen）+孤儿明细+明细异常汇总
- 涉及表/字段：pre_waimai_order: orderid/goods_fen；pre_waimai_order_item: id/orderid/price/qty
- 预期输出列：total_orders 及各分类计数、abs_diff 合计/最大；orphan 分组/行数；明细异常计数与 price/qty 最大值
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
-- 分类对账：goods_null_c+no_item_c(goods 非 NULL 且无明细，含 goods_zero_no_item_c)
-- 与有明细各分类之和应等于 total_orders；goods_fen 为 NULL 的订单
-- 不计入一致/不一致/零金额，单独报告待人工核实。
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
  SUM(price<0) price_neg_c, MAX(price) price_max, MAX(qty) qty_max
  FROM pre_waimai_order_item;
```


## Q12 骑手/钱包/提现聚合

- 目的：骑手/钱包/提现聚合
- 涉及表/字段：pre_waimai_rider: status/uid/done_count/dateline；pre_waimai_wallet: uid/balance_fen/frozen_fen/total_income_fen/total_withdraw_fen/updated_at；pre_waimai_withdraw: role/status/id/amount_fen/dateline
- 预期输出列：status 分布；钱包合计 bal/frz/inc/wd；role/status 分布
- 个人信息风险：中低：仅全表合计不输出个人余额；小样本时合计可能接近个人值，执行后回传前须人工复核
- 对应 U 项：U7⑥（异常提现/余额变动背景）
- CHEN 批准：☐ 批准执行

```sql
-- Q12 骑手/钱包/提现聚合
SELECT status, COUNT(uid) c, SUM(done_count) done_sum,
  MIN(dateline) mn, MAX(dateline) mx
  FROM pre_waimai_rider GROUP BY status;
SELECT COUNT(uid) c, SUM(balance_fen) bal, SUM(frozen_fen) frz,
  SUM(total_income_fen) inc, SUM(total_withdraw_fen) wd,
  MAX(updated_at) last_upd FROM pre_waimai_wallet;
SELECT role, status, COUNT(id) c, SUM(amount_fen) amt,
  MIN(dateline) mn, MAX(dateline) mx
  FROM pre_waimai_withdraw GROUP BY role, status;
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

## 批准汇总（CHEN 填写）

- 凭据方式（15 号第三节 A1/A2/A3）：____
- 批准执行的编号：____
- 不批准/暂缓的编号：____
- 批准日期与方式：____
