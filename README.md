# Universal 4K Stock Code-to-MP4 Renderer

Browser-based offline 4K UHD (`3840×2160` 16:9 / `2160×3840` 9:16) procedural stock video renderer built with HTML5 Canvas, **WebCodecs (`VideoEncoder` H.264)**, and **`mp4-muxer`**.

- **Live Web App:** https://iksbal.github.io/4k-stock-renderer/
- **Output:** Silent H.264 `.mp4` (30 fps, frame-by-frame offline render, zero frame drops) + Adobe Stock bulk SEO `.csv` (`Filename,Title,Keywords,Category,Releases`).
- **Browser Requirement:** Google Chrome / Microsoft Edge (latest version, HTTPS secure context for WebCodecs).

## Quick Usage
1. Open the live web app in Chrome.
2. Paste your JavaScript animation snippet defining `window.STOCK_META` and `window.drawFrame(ctx, W, H, frame, totalFrames)`.
3. Click **Apply & Preview Code**, choose Aspect Ratio (`16:9` or `9:16`) and Duration, then click **Render & Download 4K MP4** and **Download Adobe Stock CSV**.
