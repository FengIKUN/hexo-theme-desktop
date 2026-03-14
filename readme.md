# Hexo Theme Desktop

一个极简主义、无网格（Gridless）、物理桌面卡片散落风格的 Hexo 主题。

![Preview](preview.png)

## 特性 (Features)
- **无网格物理交互**：首页没有传统排版，文章像卡片一样散落在桌面上，支持鼠标/触屏物理拖拽。
- **丝滑暗黑模式**：原生 CSS 变量支持，跟随系统或手动切换，零闪烁。
- **原生 LaTeX 支持**：深度优化，无需前端加载 JS，服务端直出 KaTeX 渲染引擎。
- **极致轻量**：**0** jQuery, **0** 外部字体, **0** 位图图片，纯原生 CSS + JS，加载速度极快。
- **完美响应式**：移动端底层锁定，防溢出滚动。

## 安装 (Installation)

1. 下载主题并放到 Hexo 的 `themes` 目录下：
\`\`\`bash
git clone https://github.com/your-github-username/hexo-theme-desktop.git themes/desktop
\`\`\`

2. 修改 Hexo 根目录下的 `_config.yml`：
\`\`\`yaml
theme: desktop
\`\`\`

## 依赖项 (Dependencies)
为了完美支持数学公式且实现零前端渲染的极速体验，本主题需要替换 Hexo 默认的 Markdown 引擎：
```bash
npm uninstall hexo-renderer-marked
npm install hexo-renderer-markdown-it @iktakahiro/markdown-it-katex --save
```
并在博客根目录的 `_config.yml` 中添加：
```yaml
markdown:
  render:
    html: true
  plugins:
    - '@iktakahiro/markdown-it-katex'
```

## 配置 (Configuration)
修改主题目录下的 `_config.yml` 来设置你的名言和社交链接：
```yaml
quote:
  text: "Perfection is achieved, not when..."
  author: "Antoine de Saint-Exupéry"

social:
  GitHub: "https://github.com/yourname"
  Twitter: "https://twitter.com/yourname"
  Mail: "mailto:your@email.com"
```

## License
MIT License