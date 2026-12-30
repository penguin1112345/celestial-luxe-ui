# Celestial Luxe UI · 设计 Token 与双栈实现配方

本手册配合 [SKILL.md](../SKILL.md) 使用，保留《星月二十一点》定稿中已实测验收的精准视觉参数与 Web / 纯 C + Raylib 双技术栈实现要点。

---

## 1. 色彩系统 Token

```css
:root {
  /* 丝绒暗夜皇家靛蓝基底 */
  --bg-velvet: #02030c;
  --bg-abyss: #050a20;
  --sky-top: #0b1140;
  --sky-mid: #050922;
  --sky-low: #02040d;
  --sky-base: #010208;

  /* 主强调色：冰青体积光与深钴蓝 */
  --royal-indigo: #1c2488;
  --deep-cobalt: #112468;
  --ice-cyan: #58b8ff;
  --ice-soft: #b8e4ff;

  /* 文字层级 */
  --pearl: #ffffff;
  --silver-text: rgba(232, 240, 255, 0.88);
  --silver-muted: rgba(186, 204, 240, 0.56);

  /* 纸玉正面牌面与花色 */
  --card-paper-top: #fbfcfd;
  --card-paper-bot: #edebe5;
  --suit-red: #ad2b48;
  --suit-dark: #101836;
  --rose-soft: #ffadc4;

  /* 统一流式缓动 */
  --ease-fluid: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-flip: cubic-bezier(0.2, 0.85, 0.3, 1.04);
}
```

### 终局斜向横幅三套配色（左渐隐透明 → 右饱满色带）

| 结果状态 | 中段过渡色 | 右侧饱满色 | 高光丝线 / 英文副标 |
| :--- | :--- | :--- | :--- |
| 胜利 / Victory | `rgba(22, 46, 132, 0.89)` | `rgba(36, 134, 224, 0.95)` | `rgba(126, 228, 255, 0.94)` |
| 惜败 / Defeat | `rgba(54, 22, 68, 0.89)` | `rgba(168, 46, 86, 0.93)` | `rgba(246, 128, 162, 0.90)` |
| 平局 / Standoff | `rgba(24, 38, 82, 0.87)` | `rgba(74, 108, 160, 0.91)` | `rgba(184, 210, 242, 0.86)` |

---

## 2. 字体与符号栈

### Web 端
```css
--font-script-en: "Pacifico", "Kaushan Script", "Segoe Script", "Brush Script MT", cursive;
--font-script-zh: "Ma Shan Zheng", "STXingkai", "Xingkai SC", "KaiTi", "STKaiti", "Segoe Script", cursive;
--font-body: "Klee One", "KaiTi", "STKaiti", "Segoe Script", "Noto Serif SC", cursive, serif;
```
- 主标题特征：纯白 `#ffffff` + `transform: skewX(-6deg)` 右倾 + 极细手写飞白弧线 + 右上圆标 `®` 平衡视觉重心。
- 数字建议使用 `font-variant-numeric: tabular-nums` 保证滚动/变化时不抖动。

### 纯 C + Raylib 离线端
- 中文主手写体：加载 `C:/Windows/Fonts/simkai.ttf`（备选 `simfang.ttf` / `simhei.ttf`），将界面实际用到的全部字符整理进静态 UTF-8 字符串，`LoadCodepoints` 提取并用 `qsort` 排序去重后传给 `LoadFontEx(..., 64, sorted, uniqueCount)`；
- 英文连笔体：加载 `C:/Windows/Fonts/segoesc.ttf`（备选 `georgiai.ttf`），48px 标准 95 ASCII；
- 倾斜手写标题：在 `rlPushMatrix()` 中乘入 2D 错切矩阵（`shear = tanf(-skewDeg * PI / 180.0f)`）；
- 符号铁律：**黑桃 / 红桃 / 梅花 / 方块、四角星芒、星冠、箭标、关闭叉、书本与播放图标一律使用矢量几何函数绘制**，绝不依赖字体里的特殊 Unicode 符号。

---

## 3. 核心组件双栈实现配方

### 3.1 空间背景与 Blue Dream 星核
- **背景**：垂直分段皇家靛蓝吸光渐变 `#0b1140 -> #050922 -> #02040d -> #010208`，左上深靛蓝、右下冷青蓝大半径呼吸光团缓慢漂移；
- **星夜层**：340 颗 3 层速度缓慢上升并随 `sin()` 闪烁的清透星尘 + 偶发细银冷蓝流星 + 底部 3 层低轮廓半透明深黑蓝远山剪影；
- **星核**：中心多层渐变柔和发光球体（`#14328c -> #58b8ff -> #b8e4ff`）+ 同心极细星轨圆环 + 旋转弧光片段 + 2 颗暗透玻璃珠节点（如 `星`/`月`、`星轨`/`星象`）。
- **C 端细节**：粒子与流星必须使用独立的轻量 Xorshift 伪随机 `FxRand01()`，绝不调用标准库 `rand()`，避免污染业务洗牌序列。

### 3.2 光学玻璃塔罗牌与 3D 翻牌
- 舒展大圆角：`cardWidth × 0.105`（Raylib `DrawRectangleRounded` roundness 约 `0.16f`）；
- 牌背：深海暗蓝底 + 高清塔罗纹理 + 顶部冰青折射暗晕 + `1px` 非均匀菲涅尔发丝边；
- 牌面：黑桃 A（或主视觉王牌）走高清原图；其余普通牌走暖白纸玉渐变 `#fbfcfd -> #edebe5` + 细金蓝内框 + 酒红 `#ad2b48` / 深蓝黑 `#101836` 矢量花色，J/Q/K 加星冠徽章框；
- 3D 翻牌：
  - Web：`perspective` + `preserve-3d` + `backface-visibility: hidden` + `--ease-flip`；
  - Raylib：`scaleX = fabsf(cosf(flipAnim * PI))`（最小值钳到 `0.03f`），`flipAnim > 0.5f` 瞬间切换正背面；翻牌进行中随 `sinf(flipAnim * PI)` 掠过冰青白光带。

### 3.3 高通透液态玻璃星核按钮
- **主按钮**：暗透玻璃底 `rgba(12, 24, 68, 0.26)`（悬停 `0.38`），Web 加 `backdrop-filter: blur(18px)`；
- **独立待命按钮（如「开牌！」）**：暗曜石玻璃 `rgba(6, 10, 26, 0.42)`，左侧星核平时为冷月银暗核，**悬停或达成关键条件（如恰好 21 点）时唤醒为彩色满能流转脉冲**；
- **左侧等离子圆珠**：深黑微凹槽内嵌旋转色散球（冰青蓝 / 电光靛 / 星紫 / 暖星琥珀 + 顶部锐利弧形高光 + 居中白线图标）；
- **双轨滚动文字 + 右侧箭标圆徽**：悬停时文案在裁切槽内上下平滑滚动切换；主行动按钮右侧圆徽内的 `↗` 旋正为 `→`、亮起电光蓝并做轻盈前冲脉冲；
- **辅助按钮**：轻盈水滴玻璃 `rgba(8, 14, 34, 0.24)`，图标微交互（返回左弹、规则微浮、关闭 `×` 旋 90°），文本严格居中。

### 3.4 三段式光刃划走转场 & 桌面端反差启动
- **局内标准节奏（约 `0.96s`）**：
  1. `0%–35%`：光刃斜扫、手写主副标上滑清晰显露；
  2. `35%–62%`：极轻微右移呼吸定格（中点切换页面状态）；
  3. `62%–100%`：二次急扫、文字向右上方划走揭幕。
- **桌面端可选极客启动**：先用纯标准 C `<stdio.h>` + `<time.h>` 的 `clock()`（避免引入 `<windows.h>` 与 Raylib 符号冲突）在控制台播放约 `2.3s` 的纯 ASCII 进度条加载仪式，满格蓄力 `350ms` 后弹开窗口，再接 `1.20s` 一闪而过 + 冰青白爆发闪光脉冲揭幕首页。

### 3.5 非对称破框横幅结算页
- 底层保留终局实机画面做景深暗化遮罩（零生硬黑屏）；
- 宽 `1236px`、高 `228px`、倾角 `-2.8deg`，左侧透明渐入右侧饱满流光色，Raylib 中可用 20 条竖直双三角形条带搭配 `sinf + cosf` 生成笔刷撕裂上下缘；
- 左侧：倾斜手写大标（`胜利` / `惜败` / `平局`）+ 英文连笔（`Victory` / `Defeat` / `Standoff`）+ 双段主副贺词；
- 右侧：底层慢旋冰青星盘圣轮 + 向上破出横幅上沿的主视觉王牌与两侧牌背，胜利态顶部加悬空呼吸星冠；
- 横幅下沿 3 项从 `0` 滚动定格的战绩统计 + 操作按钮 + 左下快捷键提示（`[Enter]` 重开 / `[Esc]` 返回）+ 右下淡水印。

---

## 4. 本机标杆范例位置（可供后续开发直接对照）

- **Web HTML 定稿蓝图**：`D:\抖音科普视频\星月二十一点_界面设计稿\星月二十一点 · 高级风交互设计稿.html`
- **纯 C11 + Raylib 5.5 桌面实现**：`D:\企鹅代码c语言初步\Mstarlit21\Mstarlit21\ui_render.c`
