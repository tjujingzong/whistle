# 口哨识曲

对着麦克风吹一段旋律，浏览器实时识别音高，并从内置曲库中猜出是哪首曲子。

在线体验：https://whistle-song-finder-6qmr9d8h0lr.qoder.zone

## 特性

- 实时调音器：显示音名、唱名、频率与音分偏差
- 音符分段识别：同一音稳定持续后自动记录
- 曲子匹配：滑窗对齐 + 自动移调，不必吹原调
- 旋律回放：正弦波试听识别结果与曲库旋律
- 全程在本机浏览器内完成，不上传任何录音

## 文件结构

```
├── 口哨识曲.html       # 源文件（单文件应用，双击即可离线打开）
└── dist/               # 部署输出目录
    ├── index.html      # 由 口哨识曲.html 同步而来
    ├── songbook.js     # 流行改编扩展曲谱
    └── atlas.js        # 世界曲谱扩展曲谱
```

## 本地运行

直接双击 `口哨识曲.html` 即可离线使用（麦克风需通过 https 或 localhost 打开）。

## 部署

站点通过 Qoder Sites 托管于 https://whistle-song-finder-6qmr9d8h0lr.qoder.zone 。
更新流程：修改 `口哨识曲.html` 后复制到 `dist/index.html`，再重新发布。
