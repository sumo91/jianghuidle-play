# 江湖挂机录 · JianghuIdle Playable Releases

- **Web 在线试玩（GitHub Pages）**：https://sumo91.github.io/jianghuidle-play/
- **macOS 桌面试玩版（Universal，v0.3.0）**：https://github.com/sumo91/jianghuidle-play/releases/tag/v0.3.0-preview.20261210

## Web 最新更新（v0.5.0-preview.20261212 · 源码 `056c6c9`）
- **次世代像素管线与生态光影（#16）**：全图 `64³` Oklab LUT + 世界锚定 Bayer4 抖动 + Landed Bloom、双通道法线/AO/边缘光建筑与场景物件、闭合波浪战旗/店招、无撕裂水面倒影与灯笼光纹、声明式 `FeelTable` 打击与里程碑反馈（`F8` 可切换 6 通道调试视图）。
- **平滑遮挡光照与五生态法线地表（#26–#27）**：二次平滑点光源消除靶环，临江城楼阁/黑风寨堡垒/山崖全面接入 `LightOccluder2D` 真遮光投影；五区 20 张 `64×64` 无缝法线地面与侵蚀车辙土路让地表平坦占比从最高 `69.6%` 降至 `2.24%–11.43%`。
- **有机侵蚀山崖与破损城垛（#28）**：20 处野外矩形岩块重构为多柱侵蚀丹霞/青岩轮廓，黑风寨新增破损城垛与转角石，搭配双层半透明投影保留地表肌理。
- **全角色与纸娃娃像素精修（#29）**：重绘全部 72 张角色/肖像/立绘 PNG（苍狼、7 类野怪、4 位区域首领、4 位城中 NPC、4 套主角），静态主角与六部位换装纸娃娃字节级统一。
- **江湖微景簇与画质锁档（#30）**：五区 95 处非通行边缘新增 9 组双通道像素小景（草丛野花、苔石、落竹/落枫叶、封口酒坛、木箱、发光炭火盆、断旌旗架），五区严格调色板与像素门禁全绿通过。

## macOS 首次启动说明
本包为内部试玩版（ad-hoc 签名，未做 Apple 公证，`publishReady: false`）。解压 `JianghuIdle.zip` 后如遇系统拦截，可右键 `JianghuIdle.app` →「打开」，或在终端执行：
```bash
xattr -dr com.apple.quarantine JianghuIdle.app
```
