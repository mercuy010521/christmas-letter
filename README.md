# 2026 圣诞快乐 · 3D 星鲸来信与银河圣诞树

一个**纯静态、零构建、零外链依赖**的 3D 交互式圣诞来信网页项目，基于原生 HTML / CSS / JavaScript + Three.js + 自定义 GLSL 着色器 + Web Audio API + MediaPipe 手势识别打造，全面适配桌面端、iPhone 与 iPad（横竖屏）。

- **在线体验（Cloudflare Pages · 国内直连 · 支持摄像头手势）**：https://christmas-2026-3qb.pages.dev/
- **GitHub Pages 预览**：https://mercuy010521.github.io/christmas-letter/

---

## 项目体验与亮点

1. **五幕一镜到底叙事演出**
   - **第一幕 · 皇家紫立体信封与 6 件平铺小物开箱**：可 360° 旋转缩放赏鉴，含烫金冬青纹、圣诞邮票与邮戳、可裂开的 3D 紫晶雪花火漆与真实中空袋腔；点击或张掌保持即可物理撕开封条、无穿模垂直抽出并整齐平铺主贺卡、复古星海观演券、冬夜拍立得、两枚烫金签与雪花书签。
   - **第二幕 · 星夜序语**：柔和暗幕与焦距渐清诗句过渡。
   - **第三～四幕 · 紫韵星鲸游弋与尾迹消散**：数万颗发光星尘构筑的 3D 座头鲸在仙女座星系（M31）与银河拱桥间连续游弋，随后由尾及首自然剥离星尘、旋转汇聚成圣诞树。
   - **第五幕 · 紫晶星海圣诞树**：9 层垂坠松枝轮廓、零硬边深紫柔焦星云树心、2 条香槟银紫银河星尘光丝、64 颗金属水晶彩球、双层皇家紫金雕塑底座与底面星盘封印、26 个双层错落礼盒、8 个金色铃铛、8 盏星芒小灯与漂浮花朵雪花。
2. **仙女座纤细流星雨 + 手动多层 3D 烟花（双系统零冲突）**
   - 自定义 GLSL 等离子尾光着色器渲染纤细银钻针状流星雨（完全静音不干扰 BGM），轻点夜空即可唤起许愿流星并浮现一句不重样诗意寄语；
   - 右下角分别提供独立圆形**「流星雨」**与**「手动烟花」**按钮（5 种真实礼花形态 + 柔和远景绽放声），同时触发零冲突。
3. **48 句高颜值冬夜诗意文案库（随机洗牌不重样）**
   - 黄金留白区优雅轮播，横竖屏自适应零遮挡，连看 48 次不重复，亦支持自定义。
4. **跨端隔空手势交互（桌面 / iPad / iPhone Safari）**
   - 紫金星海魔镜预览框 + 本地化 MediaPipe `HandLandmarker`（支持 WASM SIMD / No-SIMD 自动降级与 iPadOS Safari Canvas 抓帧兼容）；
   - 按掌长与画面比例归一化，支持：**张掌拆信**、**握拳聚树 / 张掌炸星海**、**挥手旋转**、**双手拉开相册环**、**OK 捏合打开与翻转回忆卡片**。
5. **原比例回忆相册、3D 幻灯片放映与单文件打包分享**
   - 保留上传照片原比例自动适配 3D 水晶画框，环绕照片始终柔和面向镜头一眼看清，支持一键添加/拖拽上传与 **3D 幻灯片自动放映**；
   - 支持一键打包导出独立可双击打开的 `.html` 专属圣诞来信。
6. **暖感合成八音盒 & 同步双语歌词**
   - 默认内置暖感 80 年代和弦铺底版《Last Christmas》，并支持切换《We Wish You a Merry Christmas》《Silent Night》《Jingle Bells》、纯交互风铃、静音或导入本地 MP3/M4A 原唱歌曲。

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
