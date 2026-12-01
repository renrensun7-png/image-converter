# 🖼️ 图片格式转换器 · Image Format Converter

> 免费、开源的图片格式转换工具，**全部在浏览器本地完成，不上传任何图片**。
> Free & open source — converts images entirely in your browser. No uploads, no server, no watermark.

**👉 在线试用：https://renrensun7-png.github.io/image-converter/** — 打开就能用，不用下载、不用注册。

![License](https://img.shields.io/badge/license-MIT-green)
![No dependencies](https://img.shields.io/badge/dependencies-zero-blue)
![Privacy](https://img.shields.io/badge/privacy-100%25%20local-brightgreen)

## ✨ 功能 Features

- **格式互转**：PNG、JPG/JPEG、WebP、AVIF 之间自由转换（输入还支持 GIF、BMP）
- **批量处理**：一次拖入多张图片，逐个或一键全部转换、全部下载
- **画质调节**：JPEG / WebP / AVIF 支持 10%–100% 画质滑杆，PNG 无损
- **调整尺寸**：按像素改宽高、按百分比缩放、保持长宽比
- **背景填充**：PNG 转 JPEG 时，可选背景色填充透明区域（默认白色）
- **体积对比**：每张图显示转换前后大小和节省比例
- **完全免费**：无水印、无次数限制、无需注册
- **隐私安全**：图片只在你的设备上处理，关闭页面即清除

## 🚀 使用方法 How to Use

1. 在线用：直接打开 https://renrensun7-png.github.io/image-converter/ ；本地用：双击 `index.html` 即可。
2. 把图片拖到页面上，或点击「选择图片」（支持多选）。
3. 每张图可单独设置：输出格式、画质、尺寸、背景色；改动后自动重新转换。
4. 点单张「下载」或「全部下载」保存转换后的图片。

> 💡 浏览器弹出“允许多次下载”提示时，点「允许」，「全部下载」才能一次下完。

## 🌐 自己部署到 GitHub Pages（可选）

在线版已经部署好了（见上方链接）。想自己搭一份，再按下面来：

1. 在 GitHub 新建一个公开仓库（例如 `image-converter`），把 `index.html` 传上去。
2. 打开仓库 **Settings → Pages**。
3. **Build and deployment → Source** 选择 **Deploy from a branch**，分支选 `main`，文件夹选 `/ (root)`，点 **Save**。
4. 等一两分钟，访问 `https://你的用户名.github.io/image-converter/` 即可使用。

## 🔒 隐私 Privacy

- 所有图片解码、转换、下载都在浏览器本地完成，**不上传到任何服务器**。
- 本页面没有任何统计、广告或外部请求（零依赖，离线也能用）。

## ⚠️ 已知限制 Limitations

- **AVIF 输出**：只有较新的 Chrome / Edge 支持；不支持的浏览器会自动隐藏该选项。
- **GIF 输入**：只转换第一帧（不支持动图完整转换）。
- **超大图片**：几千万像素的图片转换时可能较慢或占用较多内存，建议先缩小尺寸。
- **全部下载**：部分浏览器会拦截连续多次下载，需在地址栏允许本站自动下载多个文件。
- **HEIC / HEIF**：iPhone 的 HEIC 照片多数浏览器无法直接解码，请先在手机上转为 JPG 再使用。

## 📄 开源协议 License

MIT License — Copyright (c) 2026 GeHongXi。详见 [LICENSE](LICENSE)。

---

## English

A free, dependency-free, single-file image format converter. Drag & drop images, convert between PNG / JPEG / WebP / AVIF, adjust quality and size, and download — everything runs locally in the browser.

**Features:** batch conversion · quality slider · resize by pixels or percentage (keeps aspect ratio) · background fill colour for JPEG · per-file and batch download · original vs converted size comparison · no uploads, no server, no watermark.

**Publish on GitHub Pages:** upload `index.html` to a public repo → Settings → Pages → Source: Deploy from a branch (`main`, `/ (root)`) → Save → visit `https://<username>.github.io/<repo>/`.

**Limitations:** AVIF output only in newer Chrome/Edge (hidden otherwise) · GIF input converts the first frame only · very large images may be slow · browsers may block rapid multi-downloads (allow the site to download multiple files) · HEIC/HEIF is not decodable in most browsers.

**License:** MIT — Copyright (c) 2026 GeHongXi. See [LICENSE](LICENSE).
