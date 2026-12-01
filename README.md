# 首都高 · Corus Z 的网页游戏

直接用浏览器打开链接就能玩（电脑和手机都可以）。前两个在同一个首都高夜景世界里。A GAME BY Corus Z。

| 游戏 | 在线游玩 |
|---|---|
| 首都高 Night Drift（漂移） | https://corustheartisan.github.io/night-drift/ |
| SHUTOKO PULSE（节奏 × 首都高） | https://corustheartisan.github.io/night-drift/pulse/ |
| NULL · 霓都（赛博动作 RPG · alpha 测试版） | https://corustheartisan.github.io/night-drift/null/ |

## 首都高 Night Drift

车会自动加速。按住屏幕左半边或右半边转向，一直按着就会甩尾漂移，漂移越久倍率越高；贴着路人车高速超过能得分并获得氮气加速。追尾三次结束。电脑用 ← → 或 A D，空格暂停。

## SHUTOKO PULSE

点屏幕左半边 / 右半边换道，车流按歌曲的节拍生成：车下圆圈满格的一瞬间换道就是 PERFECT，正好卡在鼓点上。间奏里有漂移弯：在粉色光带按住弯道一侧，到金色光带松手。三种难度：简单、普通、NEON DRIVE（路线锁死，平均每秒 3 下）。

- 内置 4 首 Corus 用 Suno 做的歌（She Moves Like Me、Said She、Night Drift、Signal Ghost）和 3 首合成器电台。
- 选完歌和难度后进入车库：四台原创车（紫電 SHIDEN、雷神 RAIJIN GT、疾風 HAYATE、FALKE 9）和六种车漆，外观不同，操控和判定完全一样。
- 收音机顶上的碟口可以放入你自己的 MP3：在浏览器里分析节拍、自动生成赛道，文件只存在你自己的设备上，不会上传，别人也看不到。
- 开始页面的「设置」里可以调音量、节拍延迟（带校准）、画质和特效，并有实时帧率指示。
- 电脑用 ← → 或 A D，空格暂停。

## NULL · 霓都（超级 alpha 测试版）

横屏赛博动作 RPG 的机制测试版，画面只用几何图形，用来验证战斗机制、数值、配装搭配和地图设计。

- 手机横屏：左半屏拖动移动；右下角是攻击（长按重击）、闪避、射击、强化技、大招。电脑：WASD 移动，J 攻击（按住重击），K 闪避，L 射击，U 强化技，I 大招，Esc 暂停。
- 战斗：普攻连段、重击、完美闪避（子弹时间 + 反击）、弹反（金色攻击和子弹）、失衡处决、6 种属性异常。
- 6 个流派（刃 / 雷 / 焰 / 霜 / 蚀 / 码）加隐藏流派 NULL，每个流派 3 个大招、3 个强化技、5 个星象；42 个碎片跨流派通用；38 条越权协议；7 个装备部位，白到金加异域，10 套套装、25 件异域；天赋树。
- 城市地图 8 个区域，每个区域有主线、2 个委托和可重复刷的 Boss 副本，任务由分支路线组成。
- 训练场（DPS 计）、图鉴（全部数值和公式）、开发者面板（无敌、全解锁、生成异域 / 套装）。存档在浏览器里，可以导出 / 导入存档码。

## 说明

每个游戏都是单个 `index.html`（Night Drift 和 PULSE 用 three.js r128 + Web Audio，NULL 用 Canvas 2D），不需要构建。PULSE 的歌在 `pulse/songs/`，NULL 在 `null/`。推送到 `main` 或 `claude/game-upload-deploy-77f8xg` 分支后，`.github/workflows/pages.yml` 会自动把所有游戏一起发布到 GitHub Pages。
