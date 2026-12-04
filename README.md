# AiHD Cover Studio V1.4 · 参数化封面组件库

## 使用
直接下载并在现代 Chrome/Edge 浏览器打开 `standalone.html`，无须安装依赖，不访问网络。设置主题、两项功能、顶部和底部图标，上传已脱敏的真实产品截图，确认脱敏后导出 PNG。支持标准 1080×1440 与高清 2160×2880。保存/导入 JSON 便于复用；自定义截图以 data URL 保存在 JSON 中，请妥善保管。导入截图后必须重新确认脱敏。该确认不是自动脱敏检测。

## 组件与接口
- `src/renderer.js`：唯一 SVG 渲染树，固定画布、背景、品牌、主标题、双功能标签、教程标签、截图窗口、双功能卡。
- `src/assets.js`：固定资产的内联 data URL，由 `build.py` 生成。原始资产在 `assets/`，公开发行包不含内部参考图；V1.3.1 精修图为生成式视觉参考，不是像素级可执行母版。
- `src/editor.js`：参数编辑、校验、本地上传和 PNG/JSON 导出。
- `index.html`：模块化编辑器入口；`standalone.html`：单文件离线版。
- `examples/`：实际 Chromium 渲染样例和可导入配置。

接入帮助中心：加载 assets.js 与 renderer.js，调用浏览器 API，不需要复制编辑器 UI。

```js
const config = AiHDCover.defaults();
config.topic = '收费管理';
config.features = [
  { label: '待收费', topIcon: 'yen', bottomIcon: 'coins' },
  { label: '收费流水', topIcon: 'report', bottomIcon: 'report' }
];
config.screenshot = 'sample'; // 生产替换为已脱敏的 PNG/JPEG/WebP data URL
config.privacyConfirmed = true; // 仅在人工确认后设置
const errors = AiHDCover.validate(config);
if (errors.length) throw new Error(errors.join('；'));
await document.fonts.ready;
const svg = AiHDCover.renderSVG(config); // 1080×1440 SVG 字符串
const png = await AiHDCover.renderPNG(config, 2); // PNG Blob
```

`AiHDCover.icons` 为图标 ID 与中文说明字典（17项）。主题及每项功能1–6字符，禁止换行，文字自动缩放；顶部与底部功能名称同步，图标分别选择。`screenshotAlign` 支持 `top` 与 `center`，保持原图比例不裁切；不同宽高比会留下背景空白。`version` 固定为 `1.4`。不得修改官方素材、固定教程文字、布局及光效。可通过指定外部资产对象进行受控开发，但生产应保留默认固定资产。

## 构建与测试
修改源文件后运行 `python build.py` 生成内联资产与 standalone。测试环境 Python + Pillow + Playwright + Chromium；`python tests/test_render.py`，可设置 `CHROMIUM_PATH`。测试覆盖 1x/2x 输出、参数替换、6字适配、非法主题拦截、截图上传、脱敏确认、JSON 往返及浏览器 JS 异常检查。当前 Chromium 通过。测试环境禁止 file:// 导航，因此采用 set_content 载入同一 HTML；本地文件直接打开未在本环境验证。未测试其他浏览器和实际 Discuz/帮助中心后台。跨系统字体可能存在细微差异；生产服务建议固定 Chromium 及 Noto Sans CJK SC/思源黑体版本。未附字体文件。

## 版本边界
V1.4 基于 V1.3 可执行布局及 V1.2 固定分层资产，保持参考图结构；V1.3.1 生成图作为视觉参考，未作为背景合成，也未宣称像素完全一致。与原参考图的光影细节、字体及截图适配仍有差异。V1.5 再增加批处理、自动截图与帮助中心接口衔接，V2.0 实际插件集成。


## 公开发行说明
保留 V1.4 核心渲染器和官方品牌、光效素材。默认截图已替换为明确标记的模拟界面，不包含真实业务记录；原始参考封面、真实截图及历史渲染成品不随公开包发行。品牌素材不因仓库公开而自动获得再使用授权。本项目尚未指定开源许可证。
