# Bangumi 友邻 RSS

## RSS 封面

书籍和游戏共用同一套封面处理逻辑。GitHub Actions 使用 Pillow 将封面等比例缩放为 320 像素宽的 JPEG，不裁切。封面居中，窄屏自动缩小。阅读器可以自行调整列表缩略图和正文布局。

图片按来源地址去重并保存在 `feeds/covers/320/`，由 GitHub Pages 提供。已生成的图片保留给历史条目使用。无法获取封面时暂用原链接，下次刷新会重试。

本地运行需要 Python 3.12 和 `python -m pip install "Pillow>=12,<14"`。用 `python -m unittest discover -s tools` 运行测试。
