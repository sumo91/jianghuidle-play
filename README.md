# 江湖挂机录 · JianghuIdle Playable Releases

- **Web 在线试玩（GitHub Pages）**：https://sumo91.github.io/jianghuidle-play/
- **macOS 桌面试玩版（Universal）**：https://github.com/sumo91/jianghuidle-play/releases/tag/v0.3.0-preview.20261210

## 本版更新（v0.3.0-preview.20261210）
- 全新 **布衣散人** 开局与 2 式起始 **江湖散手**（解除首帧强制择派弹窗）。
- 纯 JSON 剧情包驱动的五幕经典武侠渐进式新手主线（序章·布衣初来 → 一幕·东郊试手 → 二幕·临江铸兵 → 三幕·行策破敌 → 四幕·择师入派）及后期 **无尘子·散功重修** 引导。
- 适配竖屏全屏像素视口与 3× 清晰像素呈现；兼容旧版 v2 存档自动迁移。

## macOS 首次启动说明
本包为内部试玩版（ad-hoc 签名，未做 Apple 公证，`publishReady: false`）。解压 `JianghuIdle.zip` 后如遇系统拦截，可右键 `JianghuIdle.app` →「打开」，或在终端执行：
```bash
xattr -dr com.apple.quarantine JianghuIdle.app
```
