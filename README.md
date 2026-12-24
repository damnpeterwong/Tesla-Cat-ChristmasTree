# Aurora Noël · 四猫圣诞夜

[打开体验页](https://damnpeterwong.github.io/Tesla-Cat-ChristmasTree/) · [四猫舞团](https://damnpeterwong.github.io/Tesla-Cat-ChristmasTree/?dance) · [轻量模式](https://damnpeterwong.github.io/Tesla-Cat-ChristmasTree/?lite) · [圣诞开场](https://damnpeterwong.github.io/Tesla-Cat-ChristmasTree/?intro)

基于 [@wdaaaa 的 Aurora Noël 极光圣诞树](https://github.com/wdaaaa/aurora-noel) 改编。个人非商业作品，车机请在驻车时使用。

## 四猫玩法

- 轻触树上的单猫照片看大图，滑动旋转，双指缩放。按住空白处让星光散开。
- 猫猫雨有三档密度，点一下接住照片。
- 四节黄车厢沿螺旋灯带运行，逐节判断前后位置。转到树背后时隐藏车厢、连杆和尾迹，绕回正面再从树边露出。触碰车速按钮换挡。
- 四猫群舞以竖屏双人舞的走位和节奏为主，结合横屏版的推掌与贴脸。根据视频手工标注姿势，用三维关节驱动头部、肩肘、前爪、身体和脚步。音轨来自原视频的 16.99 秒节选。支持暂停、继续、重跳、静音和起拍微调。可在设置中另选本地音视频。
- 通过 ?dance 直接打开舞台，点「开始跳舞」播放。浏览器不支持 WebGL 2 或三维舞台初始化失败时会回退至轻量画布。

## 原版功能

首页的「经典场景」进入原版环绕相机、金属相框、悬停翻转和抓取交互。右上角的调节图标打开场景工具。

- 圣诞布置可在四猫圣诞树、经典圣诞树和星光漂浮之间切换。可调粒子数量和颜色、礼盒与彩球数量及配色。
- 回忆相册可增删 JPG、PNG、WebP。用户照片保存在本机 IndexedDB，经典场景读取此相册。新玩法里的四只猫保持固定。
- 手势控制复用上游识别逻辑。首次启用时通过 jsDelivr 加载 MediaPipe Hands 0.4.1675469240，需要安全上下文、相机和网络。食指移动光标，捏合抓取照片，张开手掌绽放星光。视频在本机处理。没有可用相机时请使用触屏。
- 音乐律动由 Web Audio 实时分析音频频谱。可上传本地背景音乐。默认使用提供的参考视频节选，不请求上游外链歌曲，不合成替代曲目。
- 姓名、祝福、倒计时、开场贺卡、祝福链接和本机贺卡导出均可使用。文字链接通过 URL 片段携带名字、祝福、显示偏好。照片和自选背景音乐可以随整张离线 HTML 贺卡保存。收到的贺卡不覆盖本地相册。
- GitHub Pages 为静态网站，不提供云端相册和音频存储。项目保留原版 Cloudflare Pages Functions 与 Netlify Functions 的 /api/gift 接口和 ?gift= 读取逻辑。如需原版媒体短链，可在 Cloudflare Pages 绑定 GIFTS_KV，或在 Netlify 启用 Functions 和 Blobs。此时点击生成云端链接会上传祝福和所选素材，背景音乐限 5 MB，接口按 30 天检查过期。不同部署的分享存储互相独立。

## 运行与维护

无需打包，在仓库根目录启动静态 HTTP 服务即可。入口 index.html 内嵌 Three.js r181、上游 ES 模块和交互代码。assets 存放照片与音轨。?lite 减少装饰并关闭辉光，?canvas 强制使用无 WebGL 的 2D 降级画面。按数字 1 到 4 切换模式，空格暂停，Esc 关闭弹层。

## 署名

上游场景、画廊、极光、圣诞树、手势、存储及分享代码来自 [wdaaaa/aurora-noel](https://github.com/wdaaaa/aurora-noel)。本版改造了渲染循环和相机，增加四猫互动及离线贺卡。请保留 [原版许可](LICENSE) 与署名，仅供非商业使用。Three.js 的 MIT 许可见 [THREE-LICENSE.txt](THREE-LICENSE.txt)。写实素材以用户提供的四猫照片为参考生成。影像和音频等素材权利归各自权利人所有，不包含再授权。
