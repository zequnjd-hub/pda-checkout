# Equipment & Station Log / 设备与工位登记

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

## Return PDA and key separately / PDA 与钥匙可分开归还

PDA # and the optional key # (Pick) are registered together, but returned independently: in the Return tab each outstanding PDA and each outstanding key has its own checkbox — tick any mix, then submit once. History shows PDA and key status / return time / returned-by separately and can revert each one on its own. Requires the Apps Script API v2 (the sync pill warns if the cloud script is outdated; new Records columns key_status, key_returned_at, key_returned_by are appended automatically).
PDA # 与可选的 key #（Pick）一起登记，但可以分开归还：在「回收闭环」里每个未还的 PDA 和每把未还的钥匙都有自己的勾选框，任意组合勾选后一次提交。历史留痕分别显示 PDA 与钥匙的状态 / 回收时间 / 回收人，并可单独撤回。需要 Apps Script API v2（云端脚本过旧时会提示）。

## History sorting, status filter, Pack table # / 历史排序、状态筛选、打包桌号

History: click the PDA #, Borrower, date or Pack table # headers to sort ascending / descending (numeric-aware); the status filter covers any-out, all-returned, PDA out/returned and key out/returned. Pack rows have an optional Pack table # (stored in the Records column pack_table, needs Apps Script API v3; with an older script it is kept on the device only).
历史留痕：点击 PDA #、领取人、日期、打包桌号表头可升序 / 降序（数字感知）；状态筛选支持任一未还、全部已还、PDA 未还 / 已还、钥匙未还 / 已还。Pack 行可选填打包桌号（保存在 Records 的 pack_table 列，需 Apps Script API v3；旧脚本下只保存在本机）。

## Day / Night shifts / 早班、夜班

Shifts are derived from the issue time: Day 06:00–17:59, Night 18:00–05:59 next morning. A night shift belongs to the date it started (issued 02:00 counts as the previous day's night shift), and the date filter uses that shift start date. History and Return have a shift filter (All / Day / Night); Return defaults to the current shift by the device clock. CSV and Copy include a shift column.
班次由发放时间推算：早班 06:00–17:59，夜班 18:00–次日 05:59。夜班归属开始那天（凌晨 02:00 发放算前一天的夜班），日期筛选按班次开始日计算。历史留痕和回收闭环都有班次筛选（全部 / 早班 / 夜班）；回收页默认按设备时间选当前班次。CSV 和复制结果末尾带班次列。

## Pack rows: table # or PDA # / 打包行：桌号或 PDA #

For Pack, each row needs a name plus at least one of Pack table # or PDA #. A Pack record with only a table # has nothing to return and is shown as "无需回收 / No return needed" (not in the unreturned list). Pick and Ship still require a PDA #.
打包部门每行需要姓名，并且「打包桌号」或「PDA #」至少填一个。只填桌号的打包记录无需回收，显示为「无需回收」，不进入待回收列表。Pick 和 Ship 仍必须填 PDA #。

## Files

- `index.html` — the whole app (no build step).


## 从 OBP 更新名单 / Update roster from OBP (backend v4)

- 员工页新增按钮「从 OBP 更新名单」：后台 Apps Script 只读拉取 OBP 在职员工（active 且未离职，默认排除 JDL 岗位），替换 Staff 表，所有设备自动同步。
- Staff tab has an "Update roster from OBP" button. The Apps Script backend (action `refresh_staff_from_obp`, API v4) reads the active roster from OBP (read-only), replaces the Staff sheet, and every device picks it up on the next sync.
- Safety: an empty result, an error, or a list under 30% of the current size never changes the Staff sheet. Password/work-account columns are never read.
- Optional Script Properties: `OBP_EMAIL`, `OBP_PASSWORD` (sign in instead of the public key), `OBP_EXCLUDE_POSITIONS` (default `JDL`), `OBP_SUPABASE_URL`, `OBP_ANON_KEY`. Credentials live only in Script Properties, never in this repo.
- The button is disabled until the backend is redeployed as v4 (Deploy → Manage deployments → Edit → New version).


## 白夜班分开查重 · PDA 转交 · 同人第二台 PDA (frontend only, works with backend v4)

- 领取页新增「班次」切换（早班/夜班，按当前时间自动选择）。重复检查只看同一班次（同一班次日期 + 早/夜班）且尚未归还的 key / 打包桌号；已归还的、另一班次的不再报重复。若手动选的班次与当前时间不符，提交时间后会标注 [早班] / [夜班]，历史记录按此归类。
- Issue tab has a Day/Night shift toggle (defaults by clock). Duplicate checks only look at the same shift (same shift date + Day/Night) and only at items still out.
- PDA # 仍在别人手上：不再阻止提交，行内提示「原由 X 领用，提交时将自动关闭原记录」；提交后原记录的 PDA 部分自动标记为已归还，回收人写「转交 → 新人（发放人）」，原持有人的 key 不受影响。同一批内 PDA # 重复仍会阻止提交。
- Reassigning a PDA to someone else auto-closes only the PDA part of the previous holder's record, using the existing v4 return action with parts ['pda']; no redeploy needed.
- 同一人再领一台不同的 PDA：提示「该员工已有未还 PDA #x，将保留两条记录」，两条记录分别保留、可分别归还。同一人重复登记同一台未还 PDA 时会提示确认。
- Issuing the same person a different PDA keeps both records; re-entering the exact same unreturned PDA for the same person asks for confirmation.
