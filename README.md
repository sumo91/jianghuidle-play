# 江湖挂机录 · JianghuIdle Playable Releases

- **Web 在线试玩（GitHub Pages）**：https://sumo91.github.io/jianghuidle-play/
- **macOS 桌面试玩版（Universal，v0.3.0）**：https://github.com/sumo91/jianghuidle-play/releases/tag/v0.3.0-preview.20261210

## Web 最新更新（v0.4.0-preview.20261211 · 源码 `e9b7e8e`）
- **四图战斗数值重锚定与出招节拍（#11）**：消除早期装备膨胀秒怪与技能连发堆叠，重锚定四张野外地图小怪/首领与自动挑战战力阈值。
- **六拍武侠遇敌节奏与低血张力（#14）**：新增接敌→对峙→交锋→收势拾遗状态机，以及敌人低于 35% 血量时的脉冲破绽警告血条与硬直表现。
- **方向化 3 段普攻刀气与命中斜切光痕（#12）**：移除角色中心半圆刀光，升级为“手部→目标”下劈 / 反撩 / 重刺三段锥形定向刀气与前向火花。
- **主角视觉气场升级（#15）**：四套主角升级至 `28×30` 像素剪影，新增 4 节动态围巾飘带、主角专属脚底定位光环与跑动步尘。
- **六槽分层装备纸娃娃（#13）**：武器、衣甲、头冠、护腕、靴子、玉佩六槽穿戴与强化实时联动世界角色、左上角头像、装备抽屉立绘与对话主角头像（含高品轻功步尘与绕身灵玉微粒）。

## macOS 首次启动说明
本包为内部试玩版（ad-hoc 签名，未做 Apple 公证，`publishReady: false`）。解压 `JianghuIdle.zip` 后如遇系统拦截，可右键 `JianghuIdle.app` →「打开」，或在终端执行：
```bash
xattr -dr com.apple.quarantine JianghuIdle.app
```
