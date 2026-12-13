# 不问凡尘 · 护肝修改器 GUI 版 / WorldApart GUI Trainer

[![Version](https://img.shields.io/badge/version-3.3.0-green)]() [![Game](https://img.shields.io/badge/game-%E4%B8%8D%E9%97%AE%E5%87%A1%E5%B0%98-orange)]() [![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue)]() [![Free](https://img.shields.io/badge/%E6%B0%B8%E4%B9%85%E5%85%8D%E8%B4%B9-yes-brightgreen)]()

**中文** | [English](#english)

《不问凡尘》（WorldApart）的修改器，**永久免费**，禁止倒卖。双击就能用，不用装 Python / .NET / VC++ 运行库。

下载：见右侧 Releases。

---

## 3.3.0 更新（2026-12-13）

### 新增

- **时间消耗归零**：走路 / 闭关 / 修炼不再推进日期
- **拍卖报名免费**、**突破必成功**、**突破材料一键备齐**
- **丹方手册全收齐** / **全部功法直接解锁** / **全部声望拉满** / **全部 NPC 好感拉满**
- **NPC 复活（全部陨落）**：寿元 +50、回原场景、状态置存活

### 修复

- 游戏 Steam 更新后固定地址补丁失效 → 连接时自动重新解析 RVA 并校验入口字节
- 经验倍率改到函数入口打补丁；无限生命战斗内不回满；时间归零残留补丁误判

### 移除

- 采集倍率（当前构建尾跳转结构，硬替换会崩）、战斗直接获胜（需 Update 级 hook）、宗门贡献（写入不生效）

## 3.2.0 更新（2026-12-12）

### 修复（游戏更新后失效的部分）

- **采集倍率 / 经验倍率**：游戏换了函数序言、跳转桩层数也变了，全部按当前版本重抓重写。
  采集倍率顺带修了一个老 bug —— 写回结果被 `pop rax` 覆盖，之前其实从未真正生效过。
- **炼丹天赋（7 项）**：以前点「执行」直接报参数不匹配，现在改成配置面板，
  下拉选天赋（带当前 N/5）+ 填等级，写入走游戏原生 `SetTalentRank` 并读回确认。
- **寿元**：角色年龄大于填写值时游戏会拒绝，现在提示改成中文并带实际年龄，默认值 9999。
- **背包数量批量修改**：不再动灵石、宗门/城镇贡献、修为经验、任务道具、功法书、法宝与器胚，
  只改普通可堆叠道具，并在结果里说明跳过多少项。
- **NPC 属性**：下拉只列游戏支持的 9 项（生命上限 / 灵力上限 / 攻击 / 防御 / 速度 /
  暴击率 / 暴击伤害 / 抗暴 / 暴伤减免），百分比项带标注。
- **留影「阶段 subId」**：从手填数字改成按角色联动的下拉。subId 是配置键，
  每个角色不同（苏倾盏 11/12/13、咪咪 1/2/3、多数 10/11/12），手填必然报错。
- 状态栏不再把上一次会话的「已生效」当新消息重播；报错统一转中文短句。

### 新增

- **境界突破解锁（实验）**：进阶功能页左栅一个开关。实测游戏拦「更高境界暂未开放」
  不是靠 `CombatModel` 上的封锁布尔，而是靠 `TbCultivateLayer.version_required`（结丹中期往后要
  版本 4，当前是 3），所以这个开关打开也不一定能突破，留着仅供后续定位闸门。
- 默认值固定：背包 99 / 寿元 9999 / 善恶 9999 / 炼器经验 9999 / 炼器天赋点 999 /
  炼丹经验 9999 / 两个倍率 10。
- 标题栏标注「永久免费」。

### 页面

```
基础功能   左 11 项开关 + 右 9 项数值（含炼丹天赋配置面板）
进阶功能   状态 / 结算+小游戏 / 法宝与NPC 三组 30 项
物品添加   1053 条物品，8 个分类，可按名字或 ID 搜，填数量一键添加
人物属性   42 项属性，三列分页，改完批量保存
法宝与NPC  左法宝（实例属性/词条/品质）右 NPC（属性/好感/功法）
```

## 使用

1. 先开游戏，进到存档里（别停在主菜单）
2. 双击 exe，UAC 点「是」（必须管理员，否则读不到内存）
3. 等顶部出现「已连接角色：xxx」
4. 切到想用的页面

单文件 exe，第一次运行解压组件约半分钟，之后几秒。配置写在 `%LOCALAPPDATA%\BWFMod`。

### 换新电脑

- Windows 10 / 11 64 位；不支持 Win7、32 位、ARM
- SmartScreen 会拦（未签名）→「更多信息」→「仍要运行」
- 360 / 火绒大概率报毒，加白名单即可
- 游戏以管理员运行时，修改器也要管理员
- 游戏更新后：反射类功能会自动重新扫描；倍率 hook 与固定地址补丁可能需要重新适配

---

## 免责声明

1. 本修改器仅供个人学习、研究交流使用，请勿用于任何商业用途。
2. 使用本工具产生的一切后果（包括但不限于游戏账号封禁、数据异常）由使用者自行承担。
3. 请在下载后 24 小时内删除本程序，支持正版游戏。
4. 本程序不收集任何个人信息，所有数据均保留在本地。
5. 基础功能与进阶功能借鉴自 B 站 UP 主「筑基蛋」「铁胆龟龟侠」，特此致谢，相关实现与创意归原作者所有。
6. 使用中如遇问题欢迎反馈：B 站搜索「筑基蛋」或「铁胆龟龟侠」，可在视频评论区留言或私信。
7. 继续使用即表示您已阅读并同意以上条款。

---

## English

GUI trainer for WorldApart. **Free forever**, do not resell. Single exe, no Python / .NET / VC++ runtime needed.

**3.2.0 (2026-12-12):** gathering & EXP multiplier hooks rebuilt against the current game build (and a long-standing EAX overwrite bug fixed), alchemy talent editor, photo-stage picker, bag batch-edit now skips currency / virtual items / quest items / skill books / artifacts, NPC attribute list restricted to the 9 supported stats, Chinese error messages, new default values.

Run the game, enter a save, then launch the exe as administrator.

For personal study only.
