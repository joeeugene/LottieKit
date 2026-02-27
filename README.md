# LottieKit

A browser-based tool for converting PNG sequences and video files into optimized Lottie animations. No server required — everything runs locally in your browser.

## Features

**Import**
- Drag & drop PNG image sequences or folders
- Import MP4, WebM, and MOV video files
- Chroma key (green screen) removal with adjustable tolerance, softness, and spill suppression

**Export**
- Lottie JSON (.json)
- dotLottie (.lottie) with binary asset extraction
- PNG sequence with transparency (.zip)
- WebM video with transparency (VP9)

**Optimization**
- Auto PNG/WebP hybrid format selection — picks the smaller format per frame
- Adjustable quality, color quantization, and posterization
- Frame rate resampling (change FPS without re-rendering)
- Duplicate frame deduplication
- Content-aware auto-cropping of transparent borders
- Smart JSON minification with context-aware number precision
- File size estimation before export

**Interface**
- Real-time animation preview with playback controls
- Batch export for multiple sequences
- Accurate progress bars during export
- Save-as dialog (File System Access API) for choosing export location

## Usage

Open `index.html` in a modern browser (Chrome or Edge recommended for full WebM and WebP support). No build step or installation needed.

1. Drop PNG images or a video file onto the drop zone
2. If using video, adjust the chroma key settings and extract frames
3. Tweak optimization settings (format, quality, frame rate, compression)
4. Export as Lottie JSON, dotLottie, PNG sequence, or WebM video

## Dependencies

LottieKit uses two open-source libraries, both loaded from CDN:

- [JSZip](https://stuk.github.io/jszip/) v3.10.1 — ZIP archive creation (MIT License)
- [lottie-web](https://github.com/airbnb/lottie-web) v5.12.2 — Animation preview playback (MIT License)

## License

MIT — see [LICENSE](LICENSE) for details.
