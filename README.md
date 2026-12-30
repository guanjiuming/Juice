![Juice · 让每一次心动都有迹可循](media/juice-hero.png)

# Juice for Mac

Juice 是一款为设计师打造的 Mac 素材库。收藏网页上的参考图，圈出打动你的细节，再用这些收藏寻找相似的作品。

**下载 Juice 1.0.96**　[Apple 芯片（M 系列）](https://github.com/guanjiuming/Juice/releases/download/v1.0.96/Juice-1.0.96-macOS-Apple-Silicon.pkg)　[Intel](https://github.com/guanjiuming/Juice/releases/download/v1.0.96/Juice-1.0.96-macOS-Intel.pkg)　[所有版本](https://github.com/guanjiuming/Juice/releases)　[反馈问题](https://github.com/guanjiuming/Juice/issues)

在苹果菜单的「关于本机」查看芯片，只需下载对应的安装包。安装器最低要求 macOS 11，Safari 扩展需要 macOS 14 或更高版本。

> [!IMPORTANT]
> 这是公开试用版。应用只有本机签名，安装包没有 Apple 开发者签名，尚未通过 Apple 公证。macOS 可能阻止安装或打开。请确认下载来源并核对[文件校验值](https://github.com/guanjiuming/Juice/releases/download/v1.0.96/SHA256SUMS.txt)，无需关闭系统安全保护。

## 如何升级

**使用 1.0.93 或更早版本**　1.0.92 和 1.0.93 的更新器仅识别通用包，这次请手动选择芯片版本。　先备份重要图库，按 ⌘Q 退出 Juice，下载上面的 .pkg 并覆盖安装。无需卸载旧版或逐个版本升级。

**从 1.0.94 起**　启动后和每隔 4 小时，Juice 会向 GitHub 查询最新正式版。也可以在 Mac 菜单栏点「Juice → 检查软件更新…」。收到提醒后，保存工作，点「下载并安装」。校验通过后，Juice 会打开 macOS 安装器并退出。请按系统提示完成安装，再打开 Juice。

更新检查无需登录 GitHub，不上传图库内容。Juice 会验证发布者提供的 .sig 签名和安装包的 SHA-256，手动安装只需下载 .pkg。「检查界面更新…」仅用于界面文件。浏览器扩展仍需单独更新或重新加载。

## 让每一次心动都有迹可循

<table>
<tr>
<td width="39%"><a href="media/juice-poster.png"><img src="media/juice-poster.png" alt="Juice 宣传海报，玻璃花瓣上的光影被框选并标记"></a></td>
<td valign="middle">

### 留下喜欢的理由

看到一张蓝色花朵海报，你想留住的也许只是花瓣边缘那道透亮的光。右键打开「审美标记」，圈出那一小块，写下「玻璃边缘的高光」。

### 下次需要时，找得到

从网页右键保存图片、GIF 和 MP4，或直接拖进图库。框选多张素材拖到左侧文件夹，用标签、颜色和关键词找回它们。

### 从收藏里，找到下一张

在「每日推荐」里选定参考文件夹，从花瓣、Pinterest 和 Behance 发现相似设计。想沿着某张图继续找，也可以右键在浏览器里以图搜图。

</td>
</tr>
</table>

## 安装和网页采集

已安装 Chrome 扩展 1.7.29 的用户可继续使用。旧版扩展如由 Juice 更新，请在 `chrome://extensions/` 重新加载「Juice 网页采集」，再刷新采集网页。手动安装的扩展请先将新版解压到原来的扩展目录，确保 manifest.json 位于该目录顶层。

先退出正在运行的 Juice，双击下载的 `.pkg`，安装后从「应用程序」打开 Juice。升级前建议备份重要图库。只整理本地素材时可以跳过浏览器扩展。

| 浏览器 | 下载 | 连接方式 |
| --- | --- | --- |
| Chrome | [网页采集 1.7.29](https://github.com/guanjiuming/Juice/releases/download/v1.0.96/Juice-Chrome-1.7.29.zip) | 桌面端已内置同版扩展，也可单独下载。两种方式任选一种。 |
| Safari | [网页采集 1.7.29](https://github.com/guanjiuming/Juice/releases/download/v1.0.96/Juice-Safari-1.7.29.zip) | 需要单独安装辅助应用。扩展为开发版本，Safari 可能限制加载。 |

[查看 Chrome 和 Safari 安装视频](https://github.com/guanjiuming/Juice/releases/download/v1.0.96/Juice-Browser-Setup.mp4) · 视频以 1.7.16 演示，请下载上表中的 1.7.29。

<details>
<summary>Chrome 设置步骤</summary>

1. 在 Juice 左下角打开「网页采集」，在桌面创建扩展入口。也可以把单独下载的 ZIP 解压到固定位置。
2. 在 Chrome 地址栏输入 `chrome://extensions/`，开启开发者模式，选择「加载未打包的扩展程序」，选中包含 `manifest.json` 的文件夹。
3. 在普通网页打开「Juice 网页采集」扩展，在 Juice 中确认自己发起的连接。刷新网页，右键图片选择「保存到 Juice」。

</details>

<details>
<summary>Safari 设置步骤</summary>

1. 解压后把 Juice Safari 放到「应用程序」，打开它并前往 Safari 扩展设置。
2. 如果 Safari 支持并允许加载此扩展，启用「Juice 网页采集」，只授予所需的网站权限。
3. 在 Juice 的「网页采集 → 手动连接」复制连接码，粘贴到本机 Safari 扩展并连接。若系统限制加载，可改用 Chrome 或直接导入素材。

</details>

## 使用前了解数据去向

- 个人图库保存在本机。浏览器扩展会请求网页访问权限，以支持拖拽、右键采集和搜图。请勿公开连接码或把它发给他人。
- 每日推荐通过已连接的浏览器在独立标签页访问所选网站。优先使用 Chrome，未安装 Chrome 时使用 Safari。浏览器关闭后暂停。**Pinterest 和花瓣识图默认开启**，会向对应网站发送所选范围内的参考图缩略图，长边不超过 640 像素。有局部标记时只发送选区。处理保密素材前，请在偏好设置关闭对应识图选项。Behance 项目搜索会发送搜索词。
- 右键以图搜图会将所选图片的缩略图发给对应网站。网站登录、访问限制、图片质量和相似度都会影响结果。
- 使用 Codex 辅助审美标记时，缩略图或选区会发给 OpenAI 并消耗本人账户额度。普通整理无需 Codex。使用团队空间或主动开启偏好同步时，相应内容或统计会发送到服务端。

## 更新与反馈

[查看最新版](https://github.com/guanjiuming/Juice/releases/latest) · [报告问题](https://github.com/guanjiuming/Juice/issues/new) · [Electron 许可](ELECTRON-LICENSE.txt) · [Chromium 第三方声明](CHROMIUM-LICENSES.html)

反馈时请附上 macOS 版本、Juice 版本和复现步骤。这里的反馈公开可见，请遮挡账号、连接码和私人素材。

此仓库用于发布安装包和使用说明。GitHub 自动生成的 Source code 压缩包只包含本页和仓库文档，安装请下载上方的 `.pkg`。
