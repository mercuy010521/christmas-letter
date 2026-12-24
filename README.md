# 2026 圣诞快乐 · 3D 星鲸来信与银河圣诞树

一个**纯静态、零构建、零外链依赖**的 3D 交互式圣诞来信网页项目，基于原生 HTML / CSS / JavaScript + Three.js + 自定义 GLSL 着色器 + Web Audio API + MediaPipe 手势识别打造，全面适配桌面端、iPhone 与 iPad（横竖屏）。

- **在线体验（Cloudflare Pages · 国内直连 · 支持摄像头手势）**：https://christmas-2026-3qb.pages.dev/
- **GitHub Pages 预览**：https://mercuy010521.github.io/christmas-letter/

---

## 项目体验与亮点

1. **五幕一镜到底叙事演出**
   - **第一幕 · 皇家紫立体信封**：可 360° 旋转缩放赏鉴，含烫金冬青纹、圣诞邮票与邮戳、可裂开的 3D 紫晶雪花火漆与微粒子星轨；点击或张掌保持即可物理撕开封条、裂开火漆、翻开信盖并滑出立体信笺。
   - **第二幕 · 星夜序语**：柔和暗幕与焦距渐清诗句过渡。
   - **第三～四幕 · 紫韵星鲸游弋与尾迹消散**：数万颗发光星尘构筑的 3D 座头鲸在仙女座星系（M31）与银河拱桥间连续游弋，随后由尾及首自然剥离星尘、旋转汇聚成圣诞树。
   - **第五幕 · 紫晶星海圣诞树**：圆润饱满的 360° 粒子树冠、64 颗金属水晶彩球、双层皇家紫金雕塑底座与底面星盘封印、12 个立体蝴蝶结礼盒与镂空月光树顶星。
2. **电影级多层 3D 烟花**
   - 5 种真实礼花形态（锦冠金柳、双层重瓣菊花、星环土星、二次子母裂变、多层次瀑布）与瞬时爆闪光晕；360° 任意角度轻点夜空即可实时发射烟花。
3. **跨端隔空手势交互（桌面 / iPad / iPhone Safari）**
   - 本地化 MediaPipe `HandLandmarker`（支持 WASM SIMD / No-SIMD 自动降级与 iPadOS Safari Canvas 抓帧兼容）；
   - 按掌长与画面比例归一化，支持：**张掌拆信**、**握拳聚树 / 张掌炸星海**、**挥手旋转**、**双手拉开相册环**、**OK 捏合打开与翻转回忆卡片**。
4. **回忆相册与单文件打包分享**
   - 相册支持一键添加/拖拽上传本地照片、自动居中裁切压缩、3D 环绕轨道展示与一键 **3D 幻灯片自动放映**；
   - 支持自定义收信人、署名、星夜金句与长祝福信，一键打包导出独立可双击打开的 `.html` 专属圣诞来信。
5. **零体积 Web Audio 八音盒 & 同步双语歌词**
   - 内置 4 首经典圣诞曲目合成八音盒（默认《We Wish You a Merry Christmas》）与实时频谱联动，支持树下随旋律同步切换双语歌词，也可导入本地 MP3/M4A 原唱歌曲。

---

## 目录结构

```text
.
├── index.html                  # 完整单页源码（内联样式、3D 场景、着色器、音频、手势与相册）
├── hand_landmarker.task        # MediaPipe 手势识别离线模型（7.45 MB）
├── vendor/
│   ├── GreatVibes.woff2        # 自托管手写花体字体（全端一致，零外链）
│   ├── three/                  # Three.js r160 核心与 EffectComposer / UnrealBloomPass 插件
│   └── mediapipe/              # @mediapipe/tasks-vision JS 打包文件与 SIMD/No-SIMD WASM
├── .nojekyll                   # 禁用 GitHub Pages Jekyll 解析
└── README.md
```

---

## 本地运行与学习

无需 Node.js、无需 `npm install` 或打包工具，克隆后起一个本地静态服务器即可直接运行：

```bash
git clone https://github.com/mercuy010521/christmas-letter.git
cd christmas-letter
python -m http.server 8080
```

浏览器访问 `http://localhost:8080` 即可完整体验（`localhost` 下支持开启摄像头手势）。

---

## 核心技术要点（推荐阅读 `index.html`）

- **后期辉光与性能控制**：`EffectComposer` + `RenderPass` + 半分辨率 `UnrealBloomPass`；所有自定义粒子 `ShaderMaterial` 均加入 `gl_PointSize` 上限钳制以防近景过绘掉帧。
- **实时程序化星空背景**：单球体片元着色器内以 5-Octave 3D fBM 渲染带暗尘带的银河拱桥、倾斜对数螺旋仙女座星系（M31 + M110/M32）与无缝 360° 远山剪影。
- **GPU 形态插值与星爆**：单份 `BufferGeometry` 同时承载鲸鱼姿态坐标 `aWhale` 与树体坐标 `position`，在顶点着色器内实时完成游泳摆尾、按尾部顺序渐进消散与握拳/张掌星爆聚散。
- **零依赖 Web Audio 合成与防卡顿音效**：纯振荡器 + 混响延迟网络实时演奏多声部八音盒与和弦铺底，预烘焙白噪声 `AudioBuffer` 驱动烟花低频炸响与撕纸音效。
- **单文件自导出**：通过将 `window.__TREE_DATA__` 序列化回写 HTML 模板占位符，生成可脱离服务器独立打开的个人礼物文件。
