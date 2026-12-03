# Color lyric （原TerraMoor）

Color lyric 能够在 ColorOS 17/16 的原生流体云中显示歌词歌词。

模块开源地址：

[https://github.com/Luckyumimi/Color-lyric](https://github.com/Luckyumimi/Color-lyric)


## 预览

| 双排歌词 + 翻译 | 单行歌词 |
| --- | --- |
| ![双排歌词 + 翻译](https://raw.githubusercontent.com/Luckyumimi/Color-lyric/main/docs/previews/capsule-preview.webp) | ![单行歌词](https://raw.githubusercontent.com/Luckyumimi/Color-lyric/main/docs/previews/capsule-preview-single-line.webp) |

| 双排原文（当前句 + 下一句） | 关闭着色（双排翻译） |
| --- | --- |
| ![双排原文（当前句 + 下一句）](https://raw.githubusercontent.com/Luckyumimi/Color-lyric/main/docs/previews/capsule-preview-two-line-lyrics.webp) | ![关闭着色（双排翻译）](https://raw.githubusercontent.com/Luckyumimi/Color-lyric/main/docs/previews/capsule-preview-tint-off.webp) |


## 使用方法

1. 安装模块，在 LSPosed 启用 Color lyric，作用域勾选「系统界面」。重新启动 SystemUI 以加载模块。
2. 打开 Color lyric，启用「流体云歌词」。可通过歌词页面自由设置网络获取歌词，或者通过 SuperLyric 或**内置词幕插件（ 由HyperLyrics-Enhanced 提供）** 获取歌词，亦或通过支持发布 LyricInfo 格式的歌词模块读取歌词
3. 「调整」页面中，拖动滑块时（一般都会）在原生流体云实时生效，如果没效果就重启一下系统界面吧。

Root 仅用于应用内的「重启系统界面」按钮，执行前会弹出确认。歌词和配置在本机处理。

源码与反馈见 [Luckyumimi/Color-lyric](https://github.com/Luckyumimi/Color-lyric)，QQ 群 `1102727864`。
