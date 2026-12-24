# AI LIMIT v1.2.004 常刻印自选 + 时间无限（三功能精简表） / Extra Seal Picker + Infinite Duration

**简体中文** | [English](#english)

## 中文说明

适用于 64 位 Steam 版 **AI LIMIT v1.2.004（Steam build 25457783）** 的 Cheat Engine 表，仅用于单机 / 离线。

> 游戏更新后模块偏移可能变化，本表不保证适用于其它版本。使用前请备份存档。

### 包含功能（3 个）

1. **消耗品效果无限时间**
2. **BUFF 时间无限（穿刺爪 / 先驱之誓）**
3. **常刻印自选**：让名单中「当前存档已拥有」的常刻印在不占用装备槽的情况下附加生效。

### 文件

| 文件 | 说明 |
|---|---|
| `常刻印与时间无限-精简-v1.2.004.CT` | Cheat Engine 表（公开净化版） |
| `常刻印代码表.md` | 51 个常刻印代码、中文名、编辑方法 |
| `常刻印代码表.csv` | 同一份代码表的 CSV 版本（UTF-8 BOM） |
| `README.md` | 本说明（中文 / English） |

Release 附件只提供最终 CT，因 GitHub 附件命名规则使用 ASCII 文件名 `AI-LIMIT-v1.2.004-seals-time.CT`，与仓库内的 `常刻印与时间无限-精简-v1.2.004.CT` 字节完全相同。

### 使用方法

1. 启动游戏并进入标题画面，用 64 位 Cheat Engine 打开 `.CT` 表并附加到 `AI-LIMIT.exe`。
2. 勾选需要的功能。三个功能相互独立，可只勾选其中一个。
3. **常刻印自选** 的代码名单写在脚本里，公开版默认是空的（`dd #0`）：
   - 右键 `常刻印自选(右键更改脚本编辑代码; 代码见常刻印代码表)` → 修改 / 编辑脚本；
   - 拉到 `[ENABLE]` 末尾找到 `SealPickCodes:`，按代码表把已拥有的代码写成例如 `dd #2001, #2002, #2004, #0`（每项带 `#`，末尾保留 `#0`）；
   - 点确定保存。然后在**标题画面勾选**该条目，再进入游戏 / 读档。若已经在存档中，取消勾选再重新勾选即可。
4. 同一局游戏中可反复修改名单：右键修改脚本 → 确定 → 取消勾选 → 重新勾选。下一次 `Player.OnFixedUpdate` 会卸下旧的额外常刻印，并按新名单重新附加已拥有且被选中的常刻印，无需重启游戏。
5. 已经在 5 个正常装备槽里的常刻印仍按原版逻辑工作；名单只控制**额外的、未装备的**常刻印。未拥有的代码会被自动忽略（不会报错，也不会生效）。

### 已知限制

- **只能激活当前存档已拥有的常刻印**。未拥有 / 未加载的常刻印不会出现在 `AllSealAbilities` 中，写入名单也不会生效。
- 名单中的代码必须是 4 位十进制数字并带 `#` 前缀（CE Auto Assembler 的裸数字是十六进制）；末尾必须有 `#0`。
- 取消勾选会恢复 hook 点的原代码并停止后续附加/保护，但已经被附加到 Player 的额外常刻印不会立刻消失；重新勾选时会对账清理，或重新读档 / 返回标题 / 重启后由游戏恢复为只保留装备槽刻印。
- 传送时脚本会临时卸下额外常刻印并在传送完成后重新附加，以避免把旧场景状态带入加载过程；具体表现仍建议自行先备份存档测试。
- 仅对上述游戏版本与 64 位 CE 制作；不保证其它版本或平台可用。
- 仅用于单机 / 离线修改；请勿在联机或反作弊环境使用。

### 验证范围

- 已在实机存档中核对：被选中的已拥有常刻印全部进入 Player 生效能力列表且无重复，旧名单多余的额外常刻印会被清理。
- 已记录同一游戏会话内多次取消 / 重新勾选。
- 未逐项验证每个常刻印的战斗数值效果；个别常刻印效果请以实际游戏表现为准。

### 致谢与许可

前两个功能的脚本头保留了原脚本作者 `aylz00` 的署名，并注明脚本为本版本进行了扩充 / 重新定位。本发布包没有另外附带 LICENSE 文件，也未另行声明开源许可证。

---

## English

**English** | [简体中文](#中文说明)

A Cheat Engine table for the 64-bit Steam version of **AI LIMIT v1.2.004 (Steam build 25457783)**. For single-player / offline use only.

> Module offsets may change after a game update. This table is not guaranteed to work with other versions. Back up your save files before use.

### Included features (3)

1. **Infinite duration for consumable effects.**
2. **Infinite BUFF duration** for the Piercing Claw and Pioneer's Oath buffs (`穿刺爪 / 先驱之誓`).
3. **Extra Normal Seal picker**: adds Normal Seals that are **already owned by the current save** from a code list, without occupying the five normal equipment slots.

### Files

| File | Purpose |
|---|---|
| `常刻印与时间无限-精简-v1.2.004.CT` | The Cheat Engine table (cleaned public release) |
| `常刻印代码表.md` | Seal code reference: 51 seal codes, Chinese names, and editing instructions |
| `常刻印代码表.csv` | CSV version of the same reference table (UTF-8 with BOM) |
| `README.md` | This guide (Chinese / English) |

The Release contains only the final CT. For GitHub asset naming rules its attachment name is ASCII: `AI-LIMIT-v1.2.004-seals-time.CT`, which is byte-identical to `常刻印与时间无限-精简-v1.2.004.CT` in this repository.

### How to use

1. Start the game and wait for the title screen. In 64-bit Cheat Engine, open the `.CT` table and attach to `AI-LIMIT.exe`.
2. Tick the features you want. The three entries are independent, so you can enable just one of them.
3. The **Extra Normal Seal picker** has its code list embedded in the script. The public release ships with an empty list (`dd #0`):
   - Right-click `常刻印自选(右键更改脚本编辑代码; 代码见常刻印代码表)` → **Change script** / edit the script.
   - Go to the end of `[ENABLE]` and find `SealPickCodes:`. Following the seal code table, list codes you already own in the form `dd #2001, #2002, #2004, #0` (put `#` before every code and keep the final `#0`).
   - Click OK to save. Then **tick the entry on the title screen** before entering the game or loading a save. If you are already inside a loaded save, untick the entry and tick it again.
4. You can edit the list repeatedly in the same session: right-click → edit the script → OK → untick → tick again. On the next `Player.OnFixedUpdate`, the script removes obsolete extra seals and applies the owned seals in the updated list. No game restart is needed.
5. Seals already placed in the five normal equipment slots continue to work as in the original game. The list only controls **extra, unequipped** Normal Seals. Codes for seals you do not own are ignored automatically (no error is raised and they do not take effect).

### Known limitations

- **Only Normal Seals already owned by the current save can be activated.** Unowned or unloaded seals are absent from `AllSealAbilities`, so adding their codes to the list has no effect.
- Every code must be a four-digit decimal number prefixed with `#` (a bare number is hexadecimal in Cheat Engine's Auto Assembler), and the list must end with `#0`.
- Unticking restores the original bytes at the hooked sites and stops further attaching/protection, but extra seals already attached to the Player do not disappear immediately. Tick the entry again to reconcile and clean them, or reload / return to the title / restart the game so that only equipment-slot seals remain.
- The script temporarily removes extra seals before teleporting and reapplies them after the transfer completes, avoiding carrying old scene state into loading. Back up your save and test this behavior yourself.
- This table was made only for the stated game version and 64-bit Cheat Engine. Other versions or platforms are not guaranteed to work.
- For single-player / offline use only. Do not use it online or in an anti-cheat environment.

### Verification scope

- Verified in a live save: selected owned seals entered the Player's active ability list without duplicates, and obsolete extra seals from an old list were cleaned up.
- Multiple untick / re-tick cycles within the same game session were recorded.
- The combat-stat effect of each individual seal was not verified one by one; rely on actual in-game behavior for specific seals.

### Credits and license

The script headers for the first two entries retain the original script author credit to `aylz00`, with a note that the scripts were expanded / re-anchored for this game version. This release package does not include a separate LICENSE file and does not declare an open-source license.
