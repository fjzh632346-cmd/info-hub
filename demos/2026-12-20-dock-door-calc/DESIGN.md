# Design System: 月台小算盘（Dock Door Calculator）

> 按 google-labs-code/stitch-skills 的 taste-design Skill 生成。先写本文件，再按它实现 index.html。

## 0. Dials
Creativity 7 · Density 6 · Variance 6 · Motion 5（课程/学习用的计算小工具：要清楚、可信，不要表演）。

## 1. Visual Theme & Atmosphere
像一张干净的现场作业单：浅灰纸面、深炭色文字、一种绿色只给"可用产能"。布局左对齐、非对称；动效只用来提示状态（数值变化、正在作业的月台门轻微呼吸），不做花哨转场。

## 2. Color Palette & Roles
- **Canvas Zinc** (#F7F7F8) — 页面底色
- **Pure Surface** (#FFFFFF) — 需要抬高层级的面板
- **Charcoal Ink** (#18181B) — 主文字（不用纯黑）
- **Muted Steel** (#63636B) — 说明文字、元数据
- **Whisper Border** (rgba(24,24,27,0.10)) — 1px 结构线
- **Dock Green** (#1F8A6A) — 唯一强调色：作业中的车次、主按钮、焦点环（饱和度约 63%，低于 80%）
- 损失时段用 Charcoal 的 8% 透明度斜纹表示，不再引入第二种强调色
- 禁止：紫色/霓虹渐变、外发光、纯黑

## 3. Typography Rules
- **Display / Body:** "Geist", "HarmonyOS Sans SC", "PingFang SC", "Microsoft YaHei", system-ui（不加载任何外部字体；Inter 禁用）
- **Mono:** "Geist Mono", "JetBrains Mono", ui-monospace, Menlo, Consolas —— 所有数字一律等宽
- 标题 clamp(2rem, 4.6vw, 3.4rem)，字距 -0.02em，行高 1.15；正文 1rem/1.7，最长 65 字符
- 不用衬线字体

## 4. Component Stylings
- **Buttons：** 平面、无发光；按下 translateY(1px)；最小点击区 44px
- **Inputs：** 标签在上、说明在下；range 滑块 + 等宽数值
- **Panels：** 圆角 1.25rem，白底 + 1px 细线 + 很淡的阴影，只用在计算器这一个层级上；其余区块用 border-top 分隔
- **Empty / Loading：** 时间轴初次渲染前显示与其同尺寸的骨架条，不用转圈

## 5. Layout Principles
- Hero 左对齐、标题里嵌两个与字高相同的小 SVG（月台门、货车）——Skill 的"行内图片排版"
- 不用"三张等宽卡片"；场景对比用左右错位的两栏（zig-zag）
- 容器最大宽 1180px；< 768px 全部单列；页面不允许横向滚动
- 区块间距 clamp(3rem, 8vw, 6rem)；整屏区块用 min-height: 100dvh 而非 100vh

## 6. Motion & Interaction
- 弹簧感缓动 cubic-bezier(.2,.8,.2,1)，只动 transform 和 opacity
- 列表首屏错峰出现（stagger 60ms）
- 常驻微动效：时间轴上"现在"所在的车次块轻微呼吸（opacity 0.75↔1）
- prefers-reduced-motion 时全部关闭

## 7. Anti-Patterns (Banned)
- 不用表情符号；不用 Inter；不用纯黑；不发光
- 不编造数据：页面上所有默认数字都来自 ARC 文章里的"假设算例"，并在页面上写明；不放"关键指标""BY THE NUMBERS"之类的假数据卡
- 不用"Elevate / Seamless / 赋能 / 全面升级"之类空话
- 不放"向下滚动"提示和跳动箭头
- 不冒充真实公司，不写"张三/Acme"之类占位名
