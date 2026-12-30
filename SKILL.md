---
name: celestial-luxe-ui
description: >-
  【星月蓝梦高定UI设计系统】融合 Blue Dream 光学玻璃星核、Easyfast 流式手写排版、
  液态玻璃旋转等离子按钮、三段式手写光刃划走转场与非对称破框横幅结算页的深色高级 UI 规范。
  当用户要求用「星月二十一点风格 / 蓝梦高级风 / 光学玻璃塔罗风 / 之前喂的 Dribbble 高级前端参考 / celestial-luxe-ui」
  设计、构建或重构 Web（HTML/CSS/JS/React/Vue）或原生桌面（C + Raylib）前端界面时激活。
---

# Celestial Luxe UI · 星月蓝梦高定设计系统

一套经过完整实测与打磨的深色高级感 UI 视觉规范，源自《星月二十一点》定稿前端交互设计稿与纯 C11 + Raylib 5.5 桌面端实现。适用于卡牌/游戏界面、概念落地页、高颜值交互原型与桌面展示应用。

> 详细色值 Token、字体栈、组件配方与 Web / Raylib 双栈实现代码见：[design-tokens-and-recipes.md](./references/design-tokens-and-recipes.md)。

## 一、灵感基因库（用户喂入的 11 份参考来源与提取要素）

| 维度 | 参考来源 | 提炼并保留的核心要素 |
| :--- | :--- | :--- |
| 整体构图与高级留白 | [AmazingUI Flight Booking](https://dribbble.com/shots/28008321-Flight-Booking-App-Plan-Selection-by-AmazingUI)、[Realbow Smart Wellness](https://dribbble.com/shots/28014098-Realbow-Smart-Wellness-App-Branding-Visual-Identity-Design) | 克制的呼吸感留白、胶囊层级、卡片聚焦与高端品牌质感 |
| 空间氛围与光学玻璃卡片 | [Blue Dream UI](https://dribbble.com/shots/26722658-Blue-Dream-UI-for-Natural) | 丝绒皇家靛蓝吸光基底、中景冰青体积光星核球、同心极细星轨与玻璃珠节点、光学玻璃封装卡片 |
| 流式手写字体体系 | [Easyfast](https://dribbble.com/shots/27693908-Easyfast) | 高反差纯白右倾连笔手写大标（`skewX(-6deg)`）、极细飞白流线弧线、英文字体连笔呼应 |
| 液态玻璃与微交互按钮三件套 | [Glass Button](https://dribbble.com/shots/26363056-Glass-Button)、[Button Animation](https://dribbble.com/shots/26181802-Button-Animation)、[Button Micro-Interaction](https://dribbble.com/shots/25437263-Button-Micro-Interaction) | 高通透暗透液态玻璃胶囊、光标追踪微光、左凹槽旋转等离子色散星核、双轨滚动文字、`↗ →` 脉冲箭标圆徽、点击波纹与暗曜石高能唤醒 |
| 三段式文字显露与划走转场 | [text reveal sandbox](https://dribbble.com/shots/28006243-text-reveal-sandbox)、[Motion Typography](https://dribbble.com/shots/26893688-Text-Reveal-Animation-Motion-Typography)、[Text Reveal on Scroll](https://dribbble.com/shots/5488119-Text-Reveal-on-Scroll) | 磨砂帷幕 + 倾斜冰青白光刃线（`slash wiper`）+ `显露 → 短暂定格呼吸 → 右上方动态划走揭幕` 三段节奏 |
| 终局非对称破框横幅 | [Game UI Database · Darksburg 胜利页](https://www.gameuidatabase.com/index.php?scrn=52&scroll=300&autoload=16536) | 暗化模糊终局实机底图 + 微倾 `-2.8deg` 撕裂流光横幅（左透明渐入右饱满）+ 右侧破出上沿的主视觉卡阵与圣轮 + 下沿 3 项滚动统计 + 角落快捷键/淡水印 |
| 桌面端可选启动彩蛋 | 实测反馈偏好 | 黑框纯 ASCII 极客终端加载进度条约 `2.3s` 蓄力 → 满格短暂停顿 → 骤然弹开高定星空窗口并一闪而过揭幕（极强反差爽感） |

## 二、6 条不可违背的审美红线（血泪避坑清单）

1. **严禁塑料感**：禁止在卡片外围画整圈亮白/彩虹粗硬旋转边框，禁止实心亮蓝果冻按钮，禁止厚重粗白按钮外框。所有高光边保持 `1px` 非均匀菲涅尔发丝光（受光左上微亮，背光右下隐入暗夜）。
2. **严禁浮层/选牌展台透底鬼影**：展开三选一、弹窗或聚焦展台时，**必须主动把底层主舞台元素平滑淡出至完全透明**，不得靠半透黑膜硬盖导致隐约透出脏轮廓。
3. **严禁加回已否决效果**：此前实测的「首页鼠标星空滑动模糊拖尾」与「480px 柔焦大圆透镜」已被明确否决并彻底移除，**任何项目中都不要重新添加**。
4. **翻牌掠光严格裁切**：高光扫掠层必须置于带圆角裁切（`overflow: hidden` / 矩形边界约束）的正面或背面容器内部，静止时透明度为 `0`，仅在翻牌动画瞬间掠过。
5. **保护辅助按钮文本严格居中**：绝对定位的微光/波纹层绝不能被 `.pill-ghost > span` 之类通配选择器误覆盖 `position`，确保按钮文案居中零偏移。
6. **3D 翻牌防镜像穿帮**：
   - Web 端使用 `transform-style: preserve-3d` + `backface-visibility: hidden`；
   - 2D 引擎 / 纯 C + Raylib 使用 `scaleX = fabsf(cosf(progress * PI))`，在 `progress > 0.5f`（缩成细线的瞬间）切换正背面贴图。

## 三、标准执行流程（Design → Build → Verify）

1. **定调与基准舞台**：确立固定参考比例舞台（推荐 `1152 × 720` 等比居中缩放），加载色彩 Token 与离线/在线字体栈；先阅读 [design-tokens-and-recipes.md](./references/design-tokens-and-recipes.md) 对齐精准参数。
2. **画家算法分层搭建**：
   - 第 1 层：丝绒暗夜皇家靛蓝渐变基底 + 双大半径呼吸光团 + 3 层缓慢上升闪烁星尘 + 偶发流星 + 低轮廓半透明远山剪影；
   - 第 2 层：中景 Blue Dream 体积光星核 + 同心极细星轨 + 玻璃珠节点；
   - 第 3 层：主体光学玻璃卡片/内容区（纯矢量图标/花色/星冠/箭头，零乱码字体依赖）；
   - 第 4 层：高通透液态玻璃星核按钮与微交互反馈；
   - 第 5 层：模态磨砂弹窗与三段式光刃文字划走转场（按需在桌面端前置黑框极客终端加载序列）。
3. **验证与自查清单**：
   - [ ] 对照 6 条审美红线逐项排查（无粗白边、无鬼影、无滑动模糊、无掠光溢出、无居中偏移、无翻牌穿帮）；
   - [ ] 窗口缩放或不同分辨率下布局与鼠标点击命中 100% 精准；
   - [ ] 中文字体零缺字/零方框（离线 Raylib 项目务必用 `qsort` 对实际字符码点去重打包 `LoadFontEx`）；
   - [ ] 动效统一使用指数阻尼或 `cubic-bezier(0.16, 1, 0.3, 1)`，杜绝僵硬匀速移动与瞬间跳变。
