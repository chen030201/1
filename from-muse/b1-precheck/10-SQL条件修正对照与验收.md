# B1 前置核查报告 SQL 条件修正验收（V1.0）

- 日期：2026-12-26
- 范围：只改 GitHub 文档；未连接生产服务器/数据库，未执行任何 SQL，未改生产，未启动 B1

## 修改前后对照

| 文件 | 修改前 | 修改后 |
|---|---|---|
| `from-muse/b1-precheck/06-B1开发阻断问题清单.md` 补查 SQL | `uniq_key LIKE 'settle_m_%'` | `LEFT(uniq_key, 9) = 'settle_m_'` |
| 同上 | `uniq_key LIKE 'settle_r_%'` | `LEFT(uniq_key, 9) = 'settle_r_'` |
| `docs/05-校园外卖双配送系统技术设计方案 V1.9.3.md` 骑手收入统计口径 | `uniq_key LIKE 'settle_r_%'` | `LEFT(uniq_key, 9) = 'settle_r_'` |

原因：LIKE 中 `_` 是单字符通配符，`settle_m_%` 会误匹配 `settleXm...` 等非字面下划线键；LEFT 前缀等值比较按字面匹配。前缀 `settle_m_`/`settle_r_` 均为 9 字符。

## 全仓相关 SQL 示例检查

- `STATUS.md`、`from-muse/b1-precheck/01–09`：除 06 两处外无其他 `LIKE '...'` 条件；其余 uniq_key 提及为字段/格式文字说明，非 SQL 条件。
- 现行设计 `docs/...V1.9.3.md`：发现同类 1 处，已一并修正。
- 历史版本 `docs/...V1.9.1.md`、`docs/...V1.9.2.md` 各有同类 1 处，属历史存档未改动、不作现行口径；如需同步修正历史存档待 CHEN 指示。
- 修正后复查：b1-precheck、V1.9.3、STATUS 中无残留 `LIKE 'settle...'` 条件。

## 状态保持不变

- U7 历史钱包流水：仍 **BLOCKED / NOT VERIFIED**，本次修正不代表完成历史流水核查。
- Cron 阶段 A：仍 **BLOCKED**。
- 未取得新的生产数据库证据；数据库仍不可达。
- B1：仍不具备启动条件。
- 本次无任何生产环境操作，未执行 SQL。

等待 CHEN 审核，不得自行启动 B1。
