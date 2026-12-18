# Swordsman Soul

**本项目使用 OpenAI Codex 进行二次开发。** 本仓库从 [jbang2004/long-wind（长风）](https://github.com/jbang2004/long-wind) 的[提交 `2f0755c`](https://github.com/jbang2004/long-wind/tree/2f0755c275ecfc43472fdcab95c6f30922493926) 起步，游戏的三章场景、战斗系统和触屏操作均来自上游。后续开发在 [arnehuo2/swordsman-soul](https://github.com/arnehuo2/swordsman-soul) 独立进行。

[▶ 在线试玩](https://arnehuo2.github.io/swordsman-soul/) · [操作指南](#操作指南) · [51arena F小游戏](#51arena-f小游戏) · [本地开发](#本地开发) · [加入永久 QQ 群](#社区交流)

从黄昏的草原出发，穿过雨夜竹林，最后在江南长街的戏台前决战。Swordsman Soul 是一款第三人称武侠动作游戏，电脑和手机浏览器都能直接玩。

<img src="docs/media/steppe.jpg" width="100%" alt="第一章长风，剑客站在黄昏的草原上">

<img src="docs/media/bamboo.jpg" width="49.5%" alt="第二章竹林夜雨"> <img src="docs/media/town.jpg" width="49.5%" alt="第三章长街灯火">

## 选择章节

| 试玩入口 | 场景 | 首领 |
| --- | --- | --- |
| [第一章 · 长风](https://arnehuo2.github.io/swordsman-soul/?level=steppe) | 夕阳下的草原、孤树与石碑 | 断刀客 |
| [第二章 · 竹林夜雨](https://arnehuo2.github.io/swordsman-soul/?level=bamboo) | 雷雨中的竹林、水洼与石灯笼 | 会隐身闪现的夜枭 |
| [第三章 · 长街灯火](https://arnehuo2.github.io/swordsman-soul/?level=town) | 灯笼映照的古镇、石桥与戏台 | 寒山客 |

第一次交手时，先锁定对手，观察他出招的节奏。在刀刃即将命中时按下格挡，就能触发弹反。等对手架势崩溃，再抓住机会近身处决。

## 操作指南

| 动作 | 键鼠 | 触屏 |
| --- | --- | --- |
| 移动 / 疾跑 | WASD / 按住 Shift | 左侧摇杆 / 推过外圈 |
| 调整视角 | 移动鼠标 | 滑动右侧空白区域 |
| 轻斩 / 重击 | 点击 / 按住鼠标左键 | 点击 / 按住「斩」 |
| 格挡 / 弹反 | 鼠标右键 | 格 |
| 闪避 | Space | 闪 |
| 锁定 | Q 或 Tab | 锁 |
| 剑气 | E | 气 |
| 拔剑 / 收剑 | F | 剑 |
| 暂停、切换章节或画质 | Esc | 右上角暂停键 |

手机和平板建议横屏游玩。如果画面卡顿，可以在暂停菜单中把画质调到「流畅」。

## 51arena F小游戏

打完长街灯火，想换个节奏？在 [51arena.com · F小游戏](https://www.51arena.com/) 上，你可以去[《四季农场》](https://www.51arena.com/game/967)打理农田，在[《模拟小城市》](https://www.51arena.com/game/966)规划街区，或开一局[《跑跑卡丁车》](https://www.51arena.com/game/956)。这些小游戏都能在浏览器里直接玩，无需下载安装。

[![51arena F小游戏首页，展示游戏搜索、分类、随机来一局和两排热门推荐](docs/media/51arena-home.jpg)](https://www.51arena.com/)

- **找一款新游戏**　按「休闲益智」「复古怀旧」等分类浏览，也可以点「随机来一局」，让平台帮你选。
- **重温经典**　在「模拟器」专区切换 FC 红白机和街机游戏，找找小时候玩过的作品。
- **挑战排行榜**　登录后可以存档、上榜。想刷新纪录时，可以先看游戏视频和攻略，再挑战最高分或通关关卡数。

## 社区交流

欢迎加入永久 QQ 群 **51arena免费游戏**，交流打法、反馈问题，或一起讨论游戏开发。用 QQ 扫描下方二维码，也可以直接搜索群号 **1130184126**。

<img src="docs/media/qq-group.png" alt="51arena免费游戏 QQ 群二维码，群号 1130184126" width="285">

## 本地开发

项目使用 Three.js 和 WebGL 渲染，使用 Vite 构建。建议使用 Node.js 22.12 或更高版本。

```bash
git clone https://github.com/arnehuo2/swordsman-soul.git
cd swordsman-soul
npm ci
npm run dev
```

打开 [本地试玩页](http://127.0.0.1:5173/)。游戏入口在 [src/main.js](src/main.js)，修改系统之间的交互前可查阅[接口约定](CONTRACTS.md)，调整场景或角色时可参考[美术指南](docs/BIBLE.md)。

- `npm test` 运行无头玩法测试，覆盖角色动作、敌人 AI、战斗判定和触屏输入。
- `npm run build` 将静态站点生成到 `dist/`。
- `npm run preview` 在本地预览构建结果。

线上试玩页由本仓库的 [Deploy to GitHub Pages 工作流](https://github.com/arnehuo2/swordsman-soul/actions/workflows/pages.yml) 手动发布。

## 致谢与许可

感谢 [jbang2004](https://github.com/jbang2004) 开源《长风》。本仓库保留了上游提交历史及版权声明。

源码采用 [MIT 许可证](LICENSE)。第三方素材遵循各自的授权条款，Tripo AI 角色模型和 Adobe Mixamo 动画不在 MIT 许可范围内，请勿单独提取或再分发。详见[素材来源与授权说明](CREDITS.md)。
