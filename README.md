# PDA Checkout Demo / PDA 领取发放 Demo

**Live demo / 在线演示:** https://zequnjd-hub.github.io/pda-checkout-demo/

A single-file, bilingual (中 / EN) web app for warehouse shift leads to hand out and collect PDAs.

面向仓库 Lead 的单文件双语网页：开班时一次选好日期和部门，批量录入 ~20 组「领取人 + PDA #」（Pick 可另填 key #），一次提交全部保存；下班在「回收闭环」里勾选并提交回收；历史留痕可导出 CSV 或一键复制到 Lark / Google Sheets。

## Sample data / 示例数据

This public demo is pre-loaded with **10 sample employees only** (e.g. Alex Rivera). No real employee data is included.
本公开演示只预置 **10 个示例员工**，不包含任何真实员工信息。

You can load your own staff list with **Upload Staff (Excel / CSV) / 上传名单** — the file is read inside your own browser and stored in your browser's localStorage; nothing is uploaded to any server.
你可以用 **上传名单 (Excel / CSV)** 导入自己的名单：文件只在你自己的浏览器里读取并保存在本地，不会上传到任何服务器。

## Files

- `index.html` — the whole app (no build step).
