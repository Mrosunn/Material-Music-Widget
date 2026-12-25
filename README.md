# Material 音乐小组件

**Xperia 1 III · Android 13**　1.1.18　|　MroSung

把正在播放的专辑封面、曲目和播放控制放到桌面上。播放时显示波浪，暂停时收为直线。

适配机型：XQ-BC72 国行，固件 61.2.G.0.72A。组件：`com.mrosung.materialmusic`。

**[下载本地组装包](https://github.com/Mrosunn/Material-Music-Widget/releases/download/v1.1.18/Material-Music-Widget-1.1.18-kit.zip)** · [所需文件及版本校验](https://github.com/Mrosunn/Material-Music-Widget/blob/v1.1.18/tools/REQUIRED.json)

此附件不能直接安装。下载同一发行页的 `assemble.py`，将自己持有的匹配文件放入 `deps` 目录，使用 Python 3 执行：

```text
python assemble.py Material-Music-Widget-1.1.18-kit.zip deps output
```

组装只在电脑上进行，所有依赖及成品都要通过 SHA-256 校验，成功后安装 `output/MaterialMusic-1.1.18.apk`。

## 功能

- 按钮和进度条跟随封面配色，调整组件大小时自动重排。支持上一首、下一首、播放、暂停，以及播放器允许时的进度调节。
- 独立小组件，适用于 Android 12 及以上，无需 LSPosed。

## 使用

1. 安装 APK，在系统设置的「通知使用权」中允许 Material 音乐访问媒体会话。
2. 长按桌面空白处，打开「小组件」并添加 Material 音乐。启动播放器播放带封面的歌曲，再回桌面。
3. 若组件没有内容，确认播放器已建立媒体会话、通知使用权已开启。移除组件后可在系统设置中收回权限。

1.1.18 已核对桌面播放和暂停。已知问题：打开应用内预览页可能退出，可从系统设置授予通知使用权。

## 实机画面

**播放 · 波浪进度条**

<a href="docs/images/widget-playing.png"><img src="docs/images/widget-playing.png" alt="播放 · 波浪进度条" width="430"></a>

**暂停 · 直线进度条**

<a href="docs/images/widget-paused.png"><img src="docs/images/widget-paused.png" alt="暂停 · 直线进度条" width="430"></a>
