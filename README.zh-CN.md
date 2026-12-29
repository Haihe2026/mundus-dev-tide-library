# 潮汐图书馆

![穿过暖灯照亮的书架，在拱窗外发现第二只蝠鲼](preview.gif)

[观看十秒短片](demo.mp4) · [English](README.md) · [场景提示词](prompts.md)

桌上的图鉴画着一只蝠鲼，窗外也游过一只。它有同伴吗？

[下载 ZIP](https://github.com/Haihe2026/mundus-dev-tide-library/archive/refs/heads/main.zip)，解压后用支持 WebGL 2 的浏览器打开 [index.html](index.html)。无需服务器、登录或模型。设备不支持 WebGL 2 时可直接看短片与对照图。

1. 在门口拖动画面环顾四周。点 **Face window** 转回拱窗。
2. 连按两次 **Near / far**。两张图都停在 2.4 秒。推动滑块往前走，看右侧书架后面有什么。
3. 点 **Reset**，再点 **Play tour** 看完整动效。**Freeze sea** 能单独冻结海水和鱼群。暂停后看图鉴、绿灯和地面倒影。选中画面后用方向键转头或移动。
4. 用 **Save view** 导出当前机位的 1280 × 720 PNG。

| 门口 | 窗边 |
| --- | --- |
| ![从门口只能看到一只](before.png) | ![走近后能看到两只](after.png) |

[在 Teruns 试做双图对比](https://teruns.com/before-after-studio?utm_source=github&utm_medium=tide_library&utm_campaign=before-after-studio)。按顺序放入两张图，选 **Side by side**，展开 **Adjust individual images**，设置完整显示。在线工具制作双图对比，走动和转头由离线示例实现。也可在自家门边和屋内各拍一张照片，再比较被挡住的细节。

[更多可运行的动效作品](https://github.com/Haihe2026/awesome-ai-motion-examples)

[Speridlabs Mundus Dev](https://huggingface.co/speridlabs/mundus-dev) 的 Fast 适合起点环视，Dev 可探索换位置后出现的空间。本练习用同一时刻的两个视点展示这一区别。原创 WebGL 代码以带纹理的平面、透视相机和镜面地板搭建书房，书桌采用平面布景，水下动画画在远端。视角可水平转一周，行走范围限于书架间的路线。

本作品没有调用或测试模型。原创代码和媒体使用 [MIT 许可](LICENSE)。[上游代码](https://github.com/speridlabs/mundus-dev)及[模型权重](https://huggingface.co/speridlabs/mundus-dev/blob/main/LICENSE.md)另有各自条款。
