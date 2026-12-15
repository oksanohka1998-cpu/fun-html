# 好玩的 HTML 项目合集（AI 模型生成）

整理日期：2026-12-15（北京时间）。打开方式：直接用浏览器（推荐 Chrome / Edge）双击打开各项目的主 HTML 文件。少数项目用了 ES module，双击打不开时，在本目录运行 `python3 -m http.server 8000`，再用浏览器访问 http://localhost:8000/ 。

“验证”一栏说明：✅ = 已在无头 Chrome 里通过本地服务器打开并截图，确认页面正常渲染；⚠️ = 页面没能截到图（超时），未确认能跑。“模型”一栏里的出处，是项目 README、仓库说明或归档记录里的说法；标 **未确认** 的，表示归属说法有冲突或证据不足。

| # | 项目 | 模型（出处） | 内容 | 原始链接 | 主 HTML（相对本目录） | 验证 |
|---|---|---|---|---|---|---|
| 1 | Domino Show | Claude Opus 5.5（仓库 README：“A domino study for Opus 5.5… Made with Opus 5.5 in Claude Code”） | 19400 块多米诺骨牌的真实物理连锁，单文件 | https://github.com/Sam1983Aing/domino-show | opus55-domino-show/index.html | ✅ |
| 2 | 鹈鹕骑自行车 / 穿越火线·运输船 / QQ 飞车 | Claude Opus 5.5（仓库 README：一句话提示词 one-shot 生成） | 三个 3D 网页游戏；仓库只存源码，我已构建出单文件 | https://github.com/riba2534/claude-opus-5-5-demo | opus55-3d-games/pelican-bike/dist/index.html、opus55-3d-games/cf-transport-ship/dist/index.html、opus55-3d-games/qq-speed/dist/index.html | ✅ 三个都渲染出了标题画面 |
| 3 | Opus 5.5 浏览器小游戏（7 个） | Claude Opus 5.5（仓库 README） | Neon Gravity、Doodle Shooter、Toadstool Grand Prix、Bob-omb Battlefield、3 个 Sonic 风关卡 | https://github.com/Takhoffman/release-opus-5.5-demos | opus55-browser-games/games/*.html | ✅ 抽查了 neon-gravity 和 toadstool-grand-prix |
| 4 | Opus 5.5 · 100 HTML Files | Claude Opus 5.5（仓库 README） | 100 个单文件页面：生成艺术、物理模拟、乐器、小游戏等，每个都附提示词 | https://github.com/MiaAI-Lab/Claude-Opus-5.5-100-HTML-Files | opus55-100-html-collection/index.html（画廊入口） | 未逐个截图 |
| 5 | Glasswood 玻璃森林 | Claude Opus 5.5（作者 @DadWhoBuilds 在 X 上自称，见归档 huntingrin/opus56-works-archive 的 README） | 按住吸气、松开后光波穿过玻璃树林的互动场景 | https://superlative-selkie-28ad54.netlify.app/Glasswood.html | opus55-glasswood/index.html | ✅ |
| 6 | Lantern Isle 海岛 | Claude Opus 5.5（作者 @hasibdreamer35 在 X 上自称，见同一归档） | 三维海岛探索小故事 | https://mdhasibul35.github.io/lantern-isle/ ；源码 https://github.com/mdhasibul35/lantern-isle | opus55-lantern-isle/index.html | ✅ |
| 7 | SKYSHARD | Claude Opus 5.5（作者 @hasibdreamer35 在 X 上自称，见同一归档） | 可玩的 3D 游戏 | https://mdhasibul35.github.io/skyshard/ ；源码 https://github.com/mdhasibul35/skyshard | opus55-skyshard/index.html | ✅ |
| 8 | PERIAPSIS 轨道重力解谜 | Opus 5.6 **未确认**（作者称“疑似 Opus 5.6”，见同一归档） | 12 关轨道与引力解谜游戏 | https://periapsis.robustonian.com/ | opus56-periapsis/index.html | ✅ |
| 9 | Pirate Ship Sunset 海盗船 | Opus 5.6 **未确认**（作者自称“自称的 Opus 5.6”，见同一归档） | 可交互的三维海盗船航海场景 | https://claude.ai/artifact/CUv46DXYw81dcotZY317Kv | opus56-pirate-ship-sunset/index.html | ✅ |
| 10 | The Last Boring Slide | Opus 5.6 **未确认**（作者自述 xhigh 路由，见同一归档） | 互动演示网页 | https://claude.ai/artifact/Cy2d8Vn63CnzCtonA1LSah | opus56-last-boring-slide/index.html | ⚠️ 截图超时 |
| 11 | Opus 5.6, in tiles | Opus 5.6（作者 @fluxxrider 称用灰度中的 Opus 5.6 one-shot 生成，见同一归档） | 马赛克瓷砖风的粉丝网站，页面自己注明是粉丝站 | https://opus-56-in-tiles.fluxxrider.chatgpt.site/ | opus56-opus-in-tiles/index.html | ✅ |
| 12 | The Tea Ride | **未确认**：X 帖归于 Opus 5.6，但项目提交的署名是 Opus 5.5（归档说明） | 81.6 秒的浏览器实时 3D 动画短片，带配乐和互动 | https://github.com/ChetasLua/the-tea-ride | opus56-tea-ride/index.html | ⚠️ 截图超时 |
| 13 | Six Paintings 六幅画 | Opus 5.6 **未确认**：只有仓库名 opus-5.6-paintings 和提示词里的目录名提到 5.6，README 没写模型 | 用 JavaScript 实时绘制的 6 幅画（写实、油画、水墨山水、极光、抽象、水彩） | https://github.com/Blueemi/opus-5.6-paintings | opus56-six-paintings/index.html | ✅（已去掉高分辨率 renders/*.png） |
| 14 | Bullet vs. Water Balloon 子弹打水气球 | Claude Fable 5.2（仓库 README） | 光线追踪 + SPH 流体模拟，子弹击穿水气球，单文件、无依赖 | https://github.com/az9713/fable-5.2-demos | fable52-water-balloon/index.html | ✅ |
| 15 | Fable 5.2 solo 测试 | Claude Fable 5.2（仓库 README：5 项测试，每项一个提示词） | 仓鼠鲁布·戈德堡机械、迷你高尔夫、低多边形仓鼠聚落 3D 等 | https://github.com/KostiKoNeuro/fable-5-2-solo | fable52-solo-tests/index.html；2-goldberg/、4-minigolf/、5-hamsters/ 下各有 index.html | ✅ 三个子页面 |
| 16 | Tidebell / 青云宗·御剑采灵 / MOTHLIGHT | Claude Fable 5.2（仓库标题 “Fable 5.2 Demo”） | 水下探索、仙侠御剑、赛博城市驾驶三个 3D 游戏，各为单文件 | https://github.com/hahaliu1029/fable5.2demo | fable52-tidebell-and-games/tidebell/index.html、fable52-tidebell-and-games/game/index.html、fable52-tidebell-and-games/mothlight/index.html | ✅ 三个都渲染出来了 |
| 17 | Ashes of Heaven 攻城战 | Astra 6.3（仓库 README：“Made with: Astra 6.3”） | WebGPU 实时中世纪攻城，约 11000 名士兵，单文件 204KB | https://github.com/rsael/siege | astra63-siege-ashes-of-heaven/index.html | ✅（画面偏暗，是开场画面） |
| 18 | Brokémon · Yellow Version | GPT-6.3 Astra（仓库 README） | Game Boy 风格的山寨宝可梦冒险，单文件 | https://github.com/steviebuilds/brokemon | astra63-brokemon/index.html | ✅ |
| 19 | NEON RIFT | GPT 6.3 Astra（仓库 README，德文：不到 10 分钟、一个提示词生成） | Demoscene 风格的实时演示，自带合成音乐 | https://github.com/dragonito/neon-rift | astra63-neon-rift/index.html | ✅ |
| 20 | Last Train to the Moon | GPT-6.3 Astra（仓库 README） | 可玩的 3D 概念游戏：坐末班车去月球 | https://github.com/bybardia/last-train-to-the-moon | astra63-last-train-to-the-moon/index.html | ✅ |

## 说明
- 用户提到的四个模型都找到了项目：Opus 5.5、Opus 5.6、Fable 5.2、GPT-6.3 Astra。Opus 5.6 的几个项目，模型归属多半只是作者自称，部分有冲突，所以标了未确认。
- Opus 5.6 的项目来自公开归档 https://github.com/huntingrin/opus56-works-archive 里保存的网页快照（原链接见上表）。
- 没有收录：opus56-one-prompt（作者只标了 “Opus-Next”，不能等同于 5.6）。
- 打包时去掉了：.git、node_modules、视频、音频（wav/mp3）、Fable 5.2 演示仓库里的宣传图和截图、Six Paintings 的高分辨率渲染图、MISREMEMBER（该仓库 README 说它的贴图是 Codex 生成的图片）。
- 需要联网的：Domino Show 从 jsDelivr 加载 three.js 和 Rapier；Fable solo 的鲁布·戈德堡页面从 jsDelivr 加载 planck.js；小游戏的字体来自 Google Fonts（加载不到会退回默认字体）。
