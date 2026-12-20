# NFC 藏品认证页（实时读取版）

本版 index.html 会实时读取 data.json，新增作品只改 data.json，不用动 index.html。

## 注意
必须通过 GitHub Pages（http/https）访问，本地双击 file:// 打开会因浏览器安全策略读不到 data.json，
此时会自动回退到页面内置的 FALLBACK 数据。

## 新增作品
1. img 文件夹传入 00013.jpg（方形图，建议 <500KB）
2. data.json 复制一段改编号与图片名；段间加英文逗号，末段不加逗号
3. 芯片写 URL：136115306-cmd.github.io/nfc-art/?id=新编号

## 改完没生效
等 1~3 分钟，手机关标签重开或电脑 Ctrl+F5。页面已加时间戳防缓存。

## 样式开关（index.html 顶部 :root）
--fs 字号(三行同步) / --gap-text 三行间距 / --gap-img-text 图与文字距离
--art-max 方块图大小 / --pad-bottom 底部黑场 / --lift 图片上移量
