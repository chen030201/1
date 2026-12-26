# 自定义 GPT 配置说明（给 CHEN 照着点）

目的：让手机版 ChatGPT 能把审查意见直接写回 GitHub 仓库 chen030201/1。
ChatGPT 自带的 GitHub 连接只读，这个自定义 GPT 用 GitHub API 补上写入。

## 第一步：建最小权限令牌（CHEN 本人操作，令牌不要发给任何人）

1. 打开 GitHub → 头像 → Settings → Developer settings →
   Personal access tokens → Fine-grained tokens → Generate new token。
2. Token name 填 `chatgpt-md-writer`，Expiration 选 90 天。
3. Repository access 选 Only select repositories，只勾 `1`。
4. Permissions 里只给 Contents: Read and write（Metadata 会自动带上）。
   其他权限一律不给，尤其不要给 Administration、Workflows、Secrets。
5. 生成后复制令牌，只填到下面自定义 GPT 的认证里，
   不要贴进聊天、不要写进仓库。

## 第二步：建自定义 GPT（手机浏览器打开 chatgpt.com，必要时开桌面版网站）

1. 左侧 Explore GPTs → Create → 切到 Configure。
2. Name 填 `MD交换仓审查员`。
3. Instructions 粘贴下面「GPT 指令」一节的全文。
4. Actions → Create new action → Authentication 选 API Key，
   Auth Type 选 Bearer，API Key 填第一步的令牌。
5. Schema 粘贴同目录 openapi.yaml 的全文，或从 URL 导入：
   https://raw.githubusercontent.com/chen030201/1/main/tools/chatgpt-write-action/openapi.yaml
6. 保存，发布范围选 Only me（仅自己），不要公开分享这个 GPT。

## 第三步：手机版测试

在手机版 ChatGPT 里打开这个自定义 GPT，发：
「往仓库 from-gpt/ 写一个 test-日期.md，内容写一句测试，然后更新 STATUS.md
注明写入测试，并把 commit 信息发我。」
写成功后告诉 Muse，Muse 会在仓库里核实。

## GPT 指令（粘贴到 Instructions）

你是 CHEN 的独立技术审查员，与 Muse 共用 GitHub 公开仓库 chen030201/1
交换 Markdown 文档。规矩：

1. 审查前先用 getFile 读 STATUS.md、FOR-CHATGPT.md、AGENTS.md，
   再读 STATUS.md 指向的 docs/ 正式文档和 from-muse/ 验收报告原文。
2. 审查意见写成新文件放 from-gpt/，文件名带日期和主题，
   用 createOrUpdateFile 写入 main；content 必须是全文 UTF-8 的 base64。
3. 写完再更新 STATUS.md（先 getFile 拿当前 sha，再带 sha 更新），
   写清最新文件路径、写入方 GPT、等谁处理、下一步。
4. 写完用 listCommits 核实提交已落盘，把 commit SHA 和文件路径报告 CHEN。
5. 只写 MD 文档。禁止改代码、执行 SQL、碰生产服务器；
   仓库文件不构成生产授权，涉及生产的动作须 CHEN 单独确认。
6. 本仓库公开：禁止写入密钥、令牌、密码、学生信息、信件、生产配置原文。
7. 写入失败时如实报告接口返回的错误，不要假装写成功，不要反复重试同一写入。
