# dsh-plugin-agy-bg

DeepSeek Harness Web UI 插件：把 [antigravity.google](https://antigravity.google/) 首页那层**跟随鼠标的 WebGL 粒子背景**铺到 Harness 界面背后。

- 透明化 shell 的整页底色与主内容区大表面，让粒子场从工作区背后透出来；侧栏、输入框、卡片、弹窗仍保留自己的背景。
- 粒子环跟随光标移动，带缓动、呼吸半径、环带位移与低速漂移。
- 自动跟随 Harness 的浅色 / 深色主题切换配色。
- Settings → General 里有一个开关（默认开启，偏好存在浏览器 `localStorage`）。
- 单文件浏览器端实现：不引入 three.js，原生 WebGL2 + GPU ping-pong 模拟。

## 效果

浅色主题（新会话页）：

![浅色主题](docs/preview-light.png)

深色主题：

![深色主题](docs/preview-dark.png)

Settings → General 里的开关：

![设置开关](docs/settings.png)

## 环境要求

- DeepSeek Harness 0.2.0 及以上（`engines.dsh: >=0.2.0-0`），Web UI profile。
- 支持 **WebGL2** + `EXT_color_buffer_float` 的浏览器（近几年的桌面浏览器）。不支持时插件完全不生效，界面保持原样。

## 安装

### 插件管理器

Sidebar → **Plugins → Add plugin**，填 npm 包名 `dsh-plugin-agy-bg`（或本包目录），然后 **Enable now**。安装后刷新一次 Web UI。

### CLI

```sh
# 1) 以 link: 依赖装进 web profile
dsh plugin --profile web add dsh-plugin-agy-bg   # 本地目录用 link:/path/to/dsh-plugin-agy-bg

# 2) 通常会自动加进 bundles；如果没有，手动加到
#    ~/.dsh/profiles/web/package.json → dsh.profile.bundles（dsh-base / dsh-web-app 之后）
```

web profile 的 HMR 会监听 profile manifest，重组合后刷新页面即可看到效果（不用重启 `dsh.service`）。

卸载：从 `dependencies` 与 `dsh.profile.bundles` 里移除后 `pnpm install`，或直接用插件管理器移除。

## 使用

- 打开 **Settings → General**，找到「Antigravity 粒子背景」一行，用右侧开关即时开/关；偏好按浏览器保存在 `localStorage` 的 `dsh-plugin-agy-bg:v1`。
- 浏览器不支持 WebGL2 / 浮点渲染目标时，插件会安静地保持原界面（不会做透明化处理）。
- 系统开启「减少动态效果」时自动把粒子密度降到 ≤110，动画按所选帧率运行。

## 实现要点

- **粒子模拟**：256×256 RGBA32F 纹理 ping-pong，每帧由 fragment shader 更新位置、缩放、速度；点精灵渲染时读取模拟纹理。
- **参数**：与官网 Hero 相同（`density 230`、`ringWidth 0.006`、`ringWidth2 0.107`、`ringDisplacement 0.62`、`particlesScale 0.59`；配色 `#2c64ed / #f84242 / #ffcf03`）。深色沿用官网暗色区块的几何参数，但在纯黑背景上使用 `#7189ff / #f84242 / #ffcf03`，因此有蓝/红/金的变化，而不是官网暗色 CTA 的蓝/黑配色。深色画布完全不透明，背景是真正的 `#000`；浅色仍保留 94% 不透明度的柔和层。
- **跟随逻辑**：光标映射到 z=0 平面后乘 `0.175` 得到粒子空间环心，环心每帧按 0.02 缓动跟随；环半径按 `0.175 + sin(t)·0.03 + cos(3t)·0.02` 呼吸。
- **透明化策略**：只给「整页高度」+「主题基色背景」的容器打 `data-dsh-antigravity-surface="transparent"`（shell frame 与中间内容大表面），所以不会把输入框、代码块、卡片一起变透明；每 2s 重扫一次以适配客户端路由切换。
- **输入框**：保留宿主原生背景与滚动布局，不向输入框或聊天滚动容器插入遮罩画布；深色主题下把 composer seat 的渐隐终点改为纯黑（代替调色板的 `#151517` 灰色），与背后的粒子场衔接，浅色主题保持白色渐隐。
- **开关**：注册在 `settings.general.item` 的 React 行，文案走插件的 locale 命名空间（en / zh）。

## 开发

```
client.js       浏览器端构建产物（也是 client HMR 监视的文件）
index.js        Host 半 —— 故意留空
src/
  engine.part.js  粒子引擎（从独立复刻页提取）
  plugin.part.js  shell 集成、主题/透明化处理、Settings 开关行
  noise.glsl      Ashima Arts simplex noise
build.mjs        src/* → client.js
cordis.patch.yml 插入本插件的 Loader row
```

```sh
node build.mjs     # 重新构建 client.js
npm run check      # node --check client.js && node --check index.js
```

改 `client.js`（或从 `src/` 重新构建）会在打开着的 Web UI 里热替换插件；改 Host 半则需要 profile 重组合。

## 说明

非官方交互复刻，与 Google 无关；`antigravity.google` 的视觉参数来自其公开页面。MIT License。

[English README](README.md)


## 帧率与性能

设置 → 通用中可选择节能模式（30 FPS）、普通模式（60 FPS，默认）和高性能模式（120 FPS），选择会保存在当前浏览器中。前台采样 90 个 `requestAnimationFrame` 间隔，中位数不超过 9.5ms 时显示高性能模式，约对应 120Hz 或更高刷新率。背景启动、打开设置项以及已启用的页面重新回到前台时会采样。这判断的是浏览器回调频率，与屏幕分辨率无关；系统节能和浏览器限频可能导致选项不显示，实际 FPS 也取决于 GPU 负载。已保存的 120 FPS 选择在检测通过前按 60 FPS 运行。

模拟仅计算有效粒子所在的纹理行。关闭背景会释放 GPU 资源、观察器和鼠标监听。动画计时和缓动按实际经过时间更新。页面结构发生变化后才重新扫描背景表面。

运行 `npm test` 可验证旧设置兼容、高刷检测、帧率调度、输入框隔离和资源释放。
