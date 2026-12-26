# 🎄 Christmas Fireworks · 一棵送给你的圣诞树

一个用 HTML Canvas、CSS 和原生 JavaScript 制作的互动圣诞贺卡。圣诞树由实时计算的彩色烟花组成，搭配自动循环的背景音乐、逐句浮现的歌词以及一封藏在小信封中的圣诞情书。不依赖框架、CDN 或后端。

**在线展示 / Live demo：** [KK × 柚子 · Merry Christmas](https://botkonkord.github.io/christmas-fireworks/)

## 体验 / Features

- 三维透视烟花圣诞树，自动慢速旋转；拖动即可改变角度，轻触画面会绽放独立烟花。
- SwiftUI-inspired 深蓝渐变、系统字体、磨砂玻璃信件。
- 点击摇动的小信封，展开专属情书。
- 单句歌词按音频实际播放时间切换，支持音乐循环。
- 桌面与手机自适应，无需构建步骤。

## 快速开始 / Quick start

下载或克隆仓库，打开 `index.html` 即可预览。也可以在项目根目录运行：

```bash
python -m http.server 8000
```

浏览器打开 http://localhost:8000。无需 npm install。

## 自定义 / Make it yours

打开 `config.js`，修改收信人、署名、信件和歌曲。无需修改烟花粒子代码，圣诞主题保持不变。

```js
window.CHRISTMAS_CONFIG = {
  recipient: "亲爱的你",
  signature: "by Your Name",
  letter: [
    "冬日有长夜，长夜有灯。",
    "愿你在这个冬日，收获许多温暖与快乐。",
    "圣诞快乐。"
  ],
  track: {
    src: "./christmas.mp3",
    loop: true,
    cues: [
      { start: 0, end: 4, text: "愿今夜有光" },
      { start: 4, end: 8, text: "Merry Christmas" }
    ]
  }
};
```

- `recipient`：收信人的称呼。
- `signature`：信件署名。
- `letter`：每个字符串为信件中的一行，支持任意行数。
- `track.src`：自己的音频文件的相对路径，例如 `./christmas.mp3`。留空则不播放音乐。
- `track.cues`：逐句歌词时间轴，`start` 和 `end` 单位为秒，`text` 是这一句文字。按照音频时间由早到晚排列、避免区间重叠。整首歌循环时，字幕也会重新从第一句开始。
- 音频需放在项目根目录，或按相对路径创建子目录。播放会在进入页面时自动尝试；如果浏览器禁止有声音的自动播放，第一次点击/轻触后自动开始，不显示播放控制按钮。
- 要改烟花颜色、密度、旋转速度或重力，请在 `index.html` 内搜索 `const CONFIG`。

### 项目文件

```text
.
├── index.html     # Canvas 动画、交互及页面样式
├── config.js      # 祝福、音频路径及歌词配置
├── christmas.mp3  # 用户提供的录音片段
├── .nojekyll      # 静态文件直接发布
└── README.md      # 使用说明
```

本备份包含 KK 提供的 25 秒音频和歌词。它们不属于代码的复用授权；公开上传前，请自行确认有权分享，或者使用公共模板并替换为自己的音频与歌词。现有歌词时间轴为约每 2.5 秒一行的粗略对齐，可自行调整。

## GitHub Pages 部署

1. 在 GitHub 新建或选择公开仓库，例如 `christmas-fireworks`。
2. 解压，把项目内的文件上传到仓库根目录，确保 `index.html` 与 `config.js` 位于同一级。
3. 打开仓库的 **Settings → Pages**。
4. 在 **Build and deployment** 的 **Source** 选择 **Deploy from a branch**，分支选择 `main`（或实际分支），目录选择 `/(root)`，然后 Save。
5. 待部署完成，打开 Pages 显示的地址并发送给对方。项目网页通常为 `https://<username>.github.io/<repository>/`。

也可以使用任何静态网站托管服务。官方说明：[GitHub Pages publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## English

A build-free, interactive Christmas greeting with a procedural Canvas fireworks tree, a love letter hidden inside an animated envelope, and timestamped single-line captions. Fork or download the project, edit `config.js`, add your own permitted audio file, and publish the root folder with GitHub Pages. The browser may require an initial tap before audible autoplay works.

## About

Original project by **KK**. The source code is provided for learning, reference and adaptation; feel free to make your own Christmas greeting. Please use your own or appropriately authorized audio and lyrics, and do not imply that the project is affiliated with Apple.
