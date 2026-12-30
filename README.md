# Celestial Luxe UI · 星月蓝梦高定 UI 设计系统

一套经过完整实测与打磨的深色高级感 UI 设计规范与 AI Agent Skill，融合 **Blue Dream 光学玻璃星核、Easyfast 流式手写排版、液态玻璃旋转等离子按钮、三段式光刃划走转场与非对称破框横幅结算页**。

源自《星月二十一点》（*Starlit Blackjack*）定稿前端交互设计稿与纯 C11 + Raylib 5.5 原生桌面端实现，同时适用于 **Web 前端（HTML / CSS / JS / React / Vue）** 与 **原生桌面端（C + Raylib）**。

---

## 一、仓库结构

```text
celestial-luxe-ui/
├── README.md                                  # 项目说明、参考索引与安装使用方法
├── SKILL.md                                   # Agent Skill 主规范（11 份参考基因库、6 条审美红线、标准流程）
└── references/
    └── design-tokens-and-recipes.md           # 色彩 Token、字体栈与 Web / Raylib 双栈实现配方
```

---

## 二、11 份核心 UI 参考来源与对应功能

| 维度 | 参考来源 | 提取并落地的功能 |
| :--- | :--- | :--- |
| 整体版式与高级留白 | [AmazingUI Flight Booking](https://dribbble.com/shots/28008321-Flight-Booking-App-Plan-Selection-by-AmazingUI) | 卡片聚焦层次、呼吸感大留白、胶囊按钮比例与克制构图 |
| 整体视觉统一性 | [Realbow Smart Wellness](https://dribbble.com/shots/28014098-Realbow-Smart-Wellness-App-Branding-Visual-Identity-Design) | 品牌级深色氛围层次与细腻的信息层级排布 |
| 空间氛围与光学玻璃 | [Blue Dream UI](https://dribbble.com/shots/26722658-Blue-Dream-UI-for-Natural) | 丝绒皇家靛蓝吸光基底、中景冰青体积光星核球、同心星轨玻璃珠节点、光学玻璃卡片 |
| 流式手写字体体系 | [Easyfast](https://dribbble.com/shots/27693908-Easyfast) | 纯白右倾（`skewX(-6deg)`）连笔手写大标、极细飞白流线弧线与英文字体连笔呼应 |
| 液态玻璃按钮基底 | [Glass Button](https://dribbble.com/shots/26363056-Glass-Button) | 高通透暗透液态玻璃胶囊（主按钮 / 暗曜石独立按钮 / 轻盈水滴辅助按钮） |
| 旋转等离子星核动效 | [Button Animation](https://dribbble.com/shots/26181802-Button-Animation) | 左侧凹槽旋转等离子色散圆珠，关键条件达成或悬停时唤醒高能彩色脉冲 |
| 按钮微交互反馈 | [Button Micro-Interaction](https://dribbble.com/shots/25437263-Button-Micro-Interaction) | 光标追踪微光、双轨滚动文字、`↗ →` 脉冲箭标圆徽、点击扩散波纹与辅助图标微动效 |
| 转场裁切遮罩质感 | [text reveal sandbox](https://dribbble.com/shots/28006243-text-reveal-sandbox) | 转场文字裁切遮罩进出与动态模糊滑入/滑出 |
| 斜切光刃扫屏线 | [Motion Typography](https://dribbble.com/shots/26893688-Text-Reveal-Animation-Motion-Typography) | 倾斜冰青白光刃线（`16° slash wiper`）劈开帷幕切换场景 |
| 三段式转场节奏 | [Text Reveal on Scroll](https://dribbble.com/shots/5488119-Text-Reveal-on-Scroll) | `显露 → 短暂定格呼吸 → 右上方动态划走揭幕` 三段式控制 |
| 终局破框横幅结算页 | [Game UI Database · Darksburg 胜利页](https://www.gameuidatabase.com/index.php?scrn=52&scroll=300&autoload=16536) | 暗化模糊终局底图 + 微倾 `-2.8deg` 撕裂流光横幅 + 破框主卡阵与圣轮 + 3 项滚动战绩 + 快捷键/淡水印 |

> 桌面端可选彩蛋：启动图形窗口前先在黑框控制台播放约 `2.3s` 纯 ASCII 极客进度条加载序列，随后骤然弹开高定星空大窗口并接 `1.20s` 光刃闪现揭幕。

---

## 三、6 条不可违背的审美红线

1. **严禁塑料感**：拒绝亮白/彩虹粗硬边框与实心亮蓝果冻按钮，统一使用 `1px` 非均匀菲涅尔发丝光边。
2. **严禁浮层透底鬼影**：展开聚焦展台/选牌蒙层时，必须主动将底层主舞台元素淡出至透明。
3. **严禁加回已否决效果**：不包含「首页鼠标星空滑动模糊拖尾」与「480px 柔焦大圆透镜」。
4. **翻牌掠光严格裁切**：扫光层仅在翻牌瞬间掠过并严格限制在卡牌圆角容器内部，静止时完全透明。
5. **辅助按钮严格居中**：绝对定位光效/波纹层不能破坏文本居中布局。
6. **3D 翻牌防镜像穿帮**：Web 用 `preserve-3d` + `backface-visibility: hidden`；2D 引擎 / Raylib 用 `fabsf(cosf(p * PI))` 水平压扁并在过半瞬间切图。

---

## 四、安装与使用

### 1. 在 Antigravity 中作为全局 Skill 安装

将本仓库克隆或复制到全局 Skills 目录：

```powershell
git clone https://github.com/penguin1112345/celestial-luxe-ui.git "$env:USERPROFILE\.gemini\config\skills\celestial-luxe-ui"
```

安装完成后，在任意对话中说出以下任一关键词即可自动激活：
- 「用 **星月二十一点风格** 设计……」
- 「按 **蓝梦高级风 / 光学玻璃塔罗风** 做界面……」
- 「使用 **`celestial-luxe-ui`**……」

### 2. 在 DeepSeek 或其他 AI 工具中使用

直接将 `SKILL.md` 与 `references/design-tokens-and-recipes.md` 的内容作为提示词发给 AI 即可复用整套设计系统与审美红线。

---

## 五、许可与说明

本仓库整理自个人学习与课程实践项目《星月二十一点》的界面设计规范，参考链接版权归原作者所有，仅供学习与设计灵感交流。
