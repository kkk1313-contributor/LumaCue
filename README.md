# <img src="Icon.png" width="40" alt=""> LumaCue · Mac 中文提词器

**[下载 Mac 版](https://github.com/kkk1313-contributor/LumaCue/releases/latest)**　·　[第一次使用](#第一次使用)　·　[常见问题](#常见问题)　·　[English](#english)

适用于 **Apple 芯片 Mac · macOS 26 及以上**。简体中文界面，支持普通话语音跟读。个人非商业使用免费。

![LumaCue 界面示意图。提词条贴近摄像头，屏幕用暖色为人像补光。](Preview.svg)

我做 LumaCue，最开始是因为拍口播时，老得伸手碰一下触控板。

那会儿我拿大疆拍视频，用 MacBook 的屏幕给自己补光。讲着讲着，屏幕暗了，脸也跟着暗了。换了个提词器，想把稿子往镜头那儿挪一点，窗口又拖不过去。

后来我干脆自己做了一个。现在用相机拍，我就把 Mac 当一盏能看稿的灯。录软件教程，我把稿子放在摄像头下面，一边操作一边讲。回放时，画面里有我的演示和右上角的我，稿子只有我能看见。

— Kinn

## 第一次使用

在 [Releases](https://github.com/kkk1313-contributor/LumaCue/releases/latest) 下载 **LumaCue-1.5.0-macOS-arm64.zip**，解压后把 **LumaCue.app** 拖进「应用程序」。GitHub 自动生成的两个 Source code 压缩包里只有项目介绍和相关文件。

> 这是首个公开预览版，使用本地临时签名，尚未通过 Apple 公证。macOS 可能会阻止首次打开。下载前请确认来源，遇到提示请查看 [Apple 的安全说明](https://support.apple.com/zh-cn/102445)。

### 用相机或手机拍口播

1. 把镜头放在屏幕上方。点「编辑稿件」，粘贴讲稿，把提词框拖到最靠近镜头的位置。
2. 选「语音跟读」，按空格，照平时说话的速度读。想按固定速度排练就选「匀速」。没有稿子、想看自己刚说了什么，可以试试「实时字幕」。
3. 选一个补光色，调一下亮度。按 **F** 进入全屏补光，按 **H** 可以把稿子藏起来。只想用屏幕当灯时，点「开启常亮」。

### 在 Mac 上录屏讲解

1. 按 **⌥⌘N** 进入刘海模式，稿子会贴在摄像头下方。用外接显示器时，先确认提词条在哪块屏幕上。
2. 点「美颜 → 试镜」检查构图。可以分别调小脸、小鼻、鼻翼、下颌和大眼，也可以点「原脸」对比。试镜只预览，点「完成」退出。
3. 收起私人通知，点「录屏」。讲完按 **⌥⌘S**，到「影片 / LumaCue」查看 MOV 文件。

第一次建议先录十秒。回放时看一眼右上角的人像有没有挡住演示内容，再听听麦克风的音量。

## 快捷键

| 操作 | 按键 |
| --- | --- |
| 切换刘海模式 | ⌥⌘N |
| 播放或暂停提词 | ⌥⌘P |
| 隐藏或显示提词条 | ⌥⌘O |
| 从第一行重来 | ⌥⌘R |
| 停止录屏并保存 | ⌥⌘S |

后四组快捷键在刘海模式下使用。⌥ 是 Option，⌘ 是 Command。

## 常见问题

**成片会录到什么？**

内置录屏会录下提词条所在的屏幕、右上角的摄像头人像和麦克风声音。提词条、操作按钮和实时字幕都不会出现在成片里。当前版本不采集电脑内部播放的声音。

**为什么第一次跟读要联网？**

macOS 可能需要下载普通话语音包。识别在本机进行。如果跟读没反应，先检查麦克风权限，再试着从稿子里连续读一整句。

**只想补光，需要给相机权限吗？**

不用。补光和匀速提词都可以单独用。语音跟读和实时字幕需要麦克风，试镜需要摄像头，录屏还需要屏幕录制权限。

**稿件和视频保存在哪里？**

最近使用的稿件和设置保存在这台 Mac 上。录屏保存在 `~/Movies/LumaCue/`。应用不会将稿件、声音或人像上传给开发者。

**能商用吗？**

目前只授权个人非商业使用。仓库用于发布安装包和使用说明，应用源码未公开。详见[个人使用许可](LICENSE.md)。

遇到问题，欢迎[提一个 Issue](https://github.com/kkk1313-contributor/LumaCue/issues/new)。写上 Mac 型号、系统版本和出问题前点了哪个按钮就好。截图记得先遮住自己的稿子。

## English

**LumaCue is a Mandarin teleprompter, screen light and screen recorder for Mac.** I made it to keep my script close to the camera and my MacBook screen awake while filming. When I record a tutorial, the viewer sees my screen and a circular webcam overlay. My notes stay off camera.

[Download for Apple silicon](https://github.com/kkk1313-contributor/LumaCue/releases/latest) · macOS 26 or later · Simplified Chinese interface · [Personal, non-commercial use](LICENSE.md)

Choose the arm64 ZIP under Assets. This preview uses an ad hoc signature and has not been notarized by Apple. See [Apple’s guidance](https://support.apple.com/102445) if macOS blocks launch. The built-in recorder captures microphone audio, not system audio. Speech recognition runs on device and may require a one-time language download.
