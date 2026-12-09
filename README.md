# Grand Luxury Tree v17.6.7 · 视觉增强版

一个单文件、零构建的 3D 粒子圣诞树。基于 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6) 做**视觉与交互细节打磨**，保留上游全部能力：Three.js 粒子树、Bloom 泛光、MediaPipe 手势控制、照片挂饰、背景音乐、桌面/手机自适应。

打开网址即可玩，桌面可用手势或键盘，手机可触控。

<p align="center">
  <img src="shots/classic.svg" width="200" alt="经典金绿">
  <img src="shots/aurora.svg" width="200" alt="冰蓝极光">
  <img src="shots/rose.svg" width="200" alt="香槟玫瑰">
  <img src="shots/cyber.svg" width="200" alt="赛博霓虹">
</p>

<p align="center">经典金绿 / 冰蓝极光 / 香槟玫瑰 / 赛博霓虹</p>

---

## 来源与致谢

- 上游仓库：[Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)（Grand Luxury Tree v17.6.5）
- 上游代码最初整理自飞书文档《12.13号圣诞树代码V17.6版本》，上游 README 详细记录了「飞书吞换行」的 5 处修复、照片色彩修复（v17.6.5-c）与手机端改造（v17.6.5-m）。

本仓库**不是重写**，而是在上游 `index.html` 上做增量改动。原项目代码版权归原作者所有；若原作者不希望本衍生版本公开，请提 issue，我会立即下架。本仓库新增与修改的部分采用 MIT 许可，见 [LICENSE](LICENSE)。

---

## 这次改了什么

### 视觉与构图（v17.6.7 重点）

| 问题 | 上游行为 | 本版 |
| --- | --- | --- |
| 标题字体全部失效 | `@import` 写在 `body` 规则之后。按 CSS 规范，`@import` 必须在所有规则之前，否则**整条被忽略**，五种字体一个都没加载，全部回退到系统宋体/Comic Sans | 改成 `<head>` 里的 `<link rel="stylesheet">`，并在 `document.fonts.ready` 后重排一次，避免用回退字体量出的字重与间距 |
| 标题不好看 | 默认字体是中文毛笔字 `Ma Shan Zheng`，对英文 `Merry Christmas` 只能回退 | 默认改为 `Cinzel` 罗马衬线（圣诞卡片最常用的字体），叠加金属烫金渐变：`background-clip:text` + 三层 `drop-shadow`，有明暗金的反光过渡 |
| `Merry` 与 `Christmas` 断成两行 | 拆成两个 `<h1>` 竖排，视觉上像金字塔 | 改为 `display:flex` 并排 + `align-items:baseline` 基线对齐，词距 0.28em，一次显示成 `MERRY CHRISTMAS`；字号用 `min(滑杆值, 7vw)` 兜底，任意屏宽下都居中且不会出框 |
| 树太小、上下留白多 | 相机固定 `z=50`，可视高 38.4，树只有 24 高，占屏约 62% | 相机按窗口宽高比自适应：`hVis = max(30.6, 18.6/aspect)`，树占屏高 80% 以上，宽度也撑满，同时保证手机窄屏不横向出框 |
| 树身偏瘦、看不出锥形 | 高度参数按 `t = u^0.8` 取样，粒子被压向轴心，平均半径只有 3.5（最大 8） | 改为按**锥面面积**取样 `t = 1-(1-u)^0.82`，底部铺开、逐层收窄，形成清晰的圆锥剪影 |
| 树顶星像漂浮的方块 | 半径 1.2、位置在树尖上方 1.2，与树冠之间有明显空隙 | 缩到 0.85、下沉到树尖内部，与粒子咬合 |
| 上传的照片过曝发白 | 相框是 `metalness:0.35` 的高光金属，照片材质亮度 0.85；Bloom 阈值仅 0.86，照片亮部直接被提取并叠加泛光，白底照片糊成一片 | 相框改哑光深金并 `toneMapped:false`；Bloom 阈值提到 0.92；照片按**平均亮度自适应压暗**（`lum>0.58` 时按 `0.52/lum` 收缩），白底不再发白、彩色不发灰 |

实测数据（720×1280 视口）：树的世界包围盒 `y ∈ [-12.13, 13.90]`、`x ∈ [-8.52, 8.85]`，相机 `z≈41.3 / y≈2.74`，树占屏高 82%、宽 93%。

### 交互与体验细节

| 问题 | 上游行为 | 本版 |
| --- | --- | --- |
| CDN 加载失败 | ES module 加载失败时脚本根本不执行，loader 无限转圈 | 普通脚本做 12 秒看门狗，给出「资源加载超时 + 重新加载」入口 |
| 音量不一致 | 滑块显示 50，`Audio.volume` 实际为 1.0，只有拖动后才对得上 | 启动时同步滑块值，并写入 `localStorage` 记忆 |
| 音乐状态错乱 | `play()` 的 Promise 未处理，被浏览器拦截时抛出未处理异常且按钮显示错误 | 完整处理 Promise，由 `play`/`pause`/`ended` 事件驱动按钮，失败给 toast 提示 |
| 抓照片太难 | 判定半径 0.25，没命中就静默切到散开态 | 半径放宽到 0.38，并明确提示「画面中央没有照片」 |
| 手势画面闪烁 | 捏合时每帧都调用 `triggerPhotoGrab`，`focusType` 连续重随机导致反复跳变 | 650 ms 去抖 |
| 标题拖不动 | 把 `pointerleave` 当结束条件，指针一离开标题就中断拖动 | 改用 pointer capture + `pointerup`/`pointercancel`，按元素实际尺寸约束边界 |
| 跨屏变模糊 | `resize` 未重算 `devicePixelRatio` | 统一 `onResize()`，重算 pixelRatio、相机、renderer 与 composer |
| 提示打断体验 | 多处使用 `alert` | 新增轻量 toast 组件，非阻断提示 |

### 新增实用小功能

- **四套主题配色**：经典金绿 / 冰蓝极光 / 香槟玫瑰 / 赛博霓虹。侧栏下拉切换，同时更新背景、雾、粒子材质、四盏灯与树顶星；选择会记入 `localStorage`，也可通过 URL 指定。
- **一键保存画面 PNG**：右上角「保存画面」、键盘 `S`、手机底部「存图」三种入口。在 `composer.render()` 之后同帧读取画布，导出 `christmas-tree-<时间>.png`。
- **分享链接**：右上角「复制分享链接」把主题、两行祝福语、字体、字号、颜色写进 URL hash，对方打开即还原，无需后端。
- **树顶星独立成对象**：主题切换时同步换色，不再随粒子重建被重复叠加。

### 顺带修掉的隐性缺陷

这些会直接影响上面的体验，所以一并处理：

1. **调一次密度滑块，树就变暗**：上游 `applyParticleSettings` 把 `mainGroup.children` 里除照片组外全部移除，其中包含在 `setupLights()` 里挂到 `mainGroup` 的点光源和树顶星，且重建函数不会再补回来。本版改为只回收 `particleSystem` 中登记的装饰粒子，灯光、树顶星、照片组保持不动。
2. **GPU 资源泄漏**：删除/清空照片只从场景移除网格，不释放 geometry/material/texture；反复增删或反复拉滑块会持续增长显存。本版增加 `disposeObject()` 统一回收。
3. **重复定义互相覆盖**：`setupEvents` 与 `toggleFullScreen` 各定义两次，后一次静默覆盖前一次（其中第一份 `setupEvents` 还带 40 行永远不会执行的代码）。本版只保留较完善的一版。

---

## 运行

### 在线体验（推荐）

**直接打开：<https://sciyx.github.io/christmas-tree-v17.6-enhanced/>**

无需安装、无需构建，浏览器打开即玩。该地址由 GitHub Pages 托管，与 `main` 分支同步，每次 `git push origin main` 后约 1 分钟自动更新；Pages 自带 HTTPS，摄像头与手势权限可直接授权。

在自己的仓库开启：仓库 `Settings → Pages → Build and deployment` → Source 选 **`Deploy from a branch`** → Branch 选 **`main` / `(root)`** → **Save**。仓库需为 **Public**，且根目录要直接是 `index.html`。

> 国内访问 `github.io` 及 CDN（jsdelivr / Google Fonts）偶有超时，页面内置 12 秒加载超时提示；换网络或稍后重试即可。

### 本地运行

必须走 `http(s)`，`file://` 下 ES module 与摄像头都不可用。

```bash
cd christmas-tree-v17.6-enhanced
python -m http.server 8123 --bind 127.0.0.1
```

浏览器打开 <http://127.0.0.1:8123/index.html>。

Windows PowerShell 也可以：

```powershell
python -m http.server 8123 --bind 127.0.0.1
start http://127.0.0.1:8123/index.html
```

### 快捷键

| 键 | 作用 |
| --- | --- |
| `空格` | 聚合为圣诞树 |
| `Z` | 散开为星云 |
| `X` | 抓取画面中央的照片 |
| `S` | 保存当前画面为 PNG |
| `H` | 隐藏 / 显示界面 |
| 方向键 | 手动旋转 |

手势：张开手掌散开、握拳聚合、捏合抓照片；手机端单指拖动旋转、双指捏合缩放。

---

## 依赖

全部来自 CDN，无本地构建、无 `package.json`：

- `three@0.160.0`（jsdelivr）
- `three/addons`：`EffectComposer`、`RenderPass`、`UnrealBloomPass`、`RoomEnvironment`
- `@mediapipe/tasks-vision@0.10.3` 与 `hand_landmarker.task` 模型（jsdelivr / storage.googleapis.com）
- Google Fonts：Cinzel、Playfair Display、Cormorant Garamond、Great Vibes、Abril Fatface、Ma Shan Zheng、Marcellus

照片与音乐存在浏览器 IndexedDB，不上传服务器。

---

## 已知限制

- 首次加载依赖 CDN；网络不可达时会走 12 秒超时提示。上游 README 记录的「软件渲染下 `dt` 需限幅 0.05」已保留。
- 手势识别需要摄像头权限，建议距离 20–30 cm、手倾斜约 45°、光线充足。
- **分享链接只携带文字与主题**；照片和音乐存在本机 IndexedDB，不会随链接同步。
- 为保证 PNG 截图可靠，`WebGLRenderer` 开启了 `preserveDrawingBuffer: true`，相比上游有轻微性能开销。
- `shots/` 里的预览图用无头浏览器渲染，截图前把粒子直接放到目标位置，等同于动画稳定后的构图（上游截图是动画早期帧，树会显得偏小偏散）。

---

## 目录

```
index.html      单文件应用（含 CSS / HTML / ES module）
shots/          四套主题预览图
README.md
LICENSE         MIT（仅适用于本仓库新增与修改部分）
.gitignore
```
