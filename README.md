# 军棋 TV 版（遥控器 + 智能提醒）

基于 [jinkdx/junqi-android](https://github.com/jinkdx/junqi-android)（v1.3，MIT）的**电视适配改造版**。
原项目是纯 Java + 自定义 View 的离线军棋（陆战棋 / 翻棋），无 Gradle、无第三方依赖、零权限、规则完整。
本仓库在原版基础上补充遥控器操作、智能提醒、难度扩展和横屏适配。

## 改动清单

### 1. 遥控器支持（电视核心）

原版只有 `onTouchEvent`，电视遥控器**完全无法操作**。

- `BoardView.onKeyDown`：方向键移动金色光标，OK（`DPAD_CENTER` / `ENTER`）确认
- `MainActivity.dispatchKeyEvent`：在 Activity 层拦截方向键/OK 转发给棋盘——电视上 View 的焦点机制不可靠（`requestFocus()` 常被系统抢走）
- 光标四角加粗 + 呼吸动画，远距离可见

### 2. 智能提醒

光标停在哪一格，棋盘下方显示该格可执行的操作或攻防结论（**不读取暗子真实兵种**，不泄密）：

| 光标所在 | 提示 |
|---|---|
| 暗子 | 蓝「暗子 · OK 翻开」 |
| 己方明子 | 绿「己方 · OK 选中」 |
| 空位（已选中己方子） | 黄「落点 · OK 移动」 |
| 敌方明子 · 能赢 | 绿「能赢 · OK 进攻」 |
| 敌方明子 · 必败 | 红「必败 · 不建议」 |
| 敌方明子 · 同归 | 橙「同归于尽」 |

预判复用 `Board.predictOutcome()`，与原著 v1.3 的「胜负分色提示」同一套规则。

### 3. 菜单可聚焦

原版 `menuBig` / `menuRow` 返回的是 `LinearLayout`，默认 `focusable=false`，遥控器方向键跳不进去——
所以「人机对战」「双人对战」在电视上永远选不中。已加 `setFocusable(true)` 和金色焦点边框。

### 4. 难度扩展

原 5 档不变，新增第 6 档：

| 档位 | level | 同级候选 | 特性 |
|---|---|---|---|
| 入门 | 0 | 8 | 纯随机（70% 翻子） |
| 初级 | 1 | 8 | 评分 + 大扰动 |
| 中级 | 2 | 12 | 评分 + 小扰动 |
| 高级 | 3 | 18 | 一层对手应手推演 |
| 大师 | 4 | 26 | 更宽候选 + 应手推演 |
| **地狱** | **5** | **32** | 最宽候选 + 应手推演 + 无扰动 |

底部新增「**难度**」按钮直接弹列表（原入口只有顶部 `⚙` 小图标，电视上不显眼）。

### 5. AI 吃子倾向

原评分中吃子权重 `gain × 1.6`，而翻子基准约 18.7 分——吃一个排长只有 8 分，
AI 算下来永远「翻子更划算」，导致**只翻不吃**。现在战斗（`dk != 0`）权重提到 `2.6`，纯移动仍是 `1.6`。

### 6. 横屏适配

`screenOrientation` 由 `portrait` 改为 `sensor`：横屏电视上棋盘铺满、无两侧黑边。
（军棋棋盘是 12 行 × 5 列的竖长形，竖屏同样可用。）

## 构建

无 Gradle，直接调 Android SDK 命令行工具（aapt2 → javac → d8 → zipalign → apksigner）：

```bash
# 需要：JDK 11+、build-tools 34.0.0、platforms/android-34、一个签名 keystore
# 编辑 build.sh 顶部的 SDK 路径、工程路径和签名口令
bash build.sh
# 产物：junqi-pure.apk（已 zipalign，v1+v2+v3 签名）
```

`build.sh` 里保留的路径是开发机绝对路径，clone 后需要改。

## 许可

代码继承上游 **MIT License**（见 `LICENSE`，原版权 jinkdx）。本改造同样以 MIT 发布。

## 上游

- 原项目：<https://github.com/jinkdx/junqi-android>（jinkdx，v1.3，MIT）
- 本仓库只做电视适配与 AI 调参，不改变游戏规则实现。
