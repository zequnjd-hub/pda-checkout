# PDA Checkout & Return / PDA 领用与回收

**Live site / 在线地址:** https://zequnjd-hub.github.io/pda-checkout/

A single-file, bilingual (中 / EN) web app for warehouse shift leads to hand out and collect PDAs.

面向仓库 Lead 的单文件双语网页：开班时一次选好日期和部门，批量录入 ~20 组「领取人 + PDA #」（Pick 可另填 key #），一次提交全部保存；下班在「回收闭环」里勾选并提交回收；历史留痕可导出 CSV 或一键复制到 Lark / Google Sheets。

## Sample data / 示例数据

This public site is pre-loaded with **10 sample employees only** (e.g. Alex Rivera). No real employee data is included.
本公开站点只预置 **10 个示例员工**，不包含任何真实员工信息。

You can load your own staff list with **Upload Staff (Excel / CSV) / 上传名单** — the file is read inside your own browser and stored in your browser's localStorage; nothing is uploaded to any server.
你可以用 **上传名单 (Excel / CSV)** 导入自己的名单：文件只在你自己的浏览器里读取并保存在本地，不会上传到任何服务器。

## Cloud sync (Google Sheets) / 云端同步

Optional: records can be synced live across phones and computers through a free Google Apps Script Web App that writes to a Google Sheet (columns: record_id, date, department, staff_name, staff_id, pda_number, key_number, issued_by, issued_at, status, returned_at, returned_by). Click the sync pill (top bar) to paste your Web App URL, test it, and copy a share link that connects other Leads automatically. Without it, data stays only in the browser.
可选：通过免费的 Google Apps Script 网页应用把记录实时同步到 Google Sheet，多台手机/电脑共享借出与回收状态。点击顶部同步标签粘贴 Web App 网址、测试连接，并复制分享链接，其他 Lead 打开即自动连接。未连接时数据只保存在本机浏览器。

The staff list syncs too: with sync connected, uploading / adding / deleting staff writes to the sheet's Staff tab, and every Lead who opens the share link pulls it automatically — so real staff names live only in your own Google Sheet, never in this public repo.
连接同步后，上传 / 添加 / 删除人员会写入 Google Sheet 的 Staff 标签页，所有打开分享链接的 Lead 会自动拉取最新名单——真实员工名单只保存在你自己的 Google Sheet 里，不会出现在这个公开仓库。

## Files

- `index.html` — the whole app (no build step).
