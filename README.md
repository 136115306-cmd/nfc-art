# NFC 藏品认证页

## 部署
把整个 nfc-art 文件夹上传到 GitHub 仓库（仓库名 nfc-art），开启 GitHub Pages。
访问：https://136115306-cmd.github.io/nfc-art/?id=编号

## 新增作品
1. img 文件夹传入 00012.jpg（方形图，建议 <500KB）
2. data.json 复制一段改编号与图片名，段间加英文逗号，末段不加
3. 芯片写入 URL：136115306-cmd.github.io/nfc-art/?id=新编号

## 样式开关（index.html 顶部 :root）
--fs 字号(三行同步) / --gap-text 三行间距 / --gap-img-text 图与文字距离
--art-max 方块图大小 / --pad-bottom 底部黑场 / --lift 图片上移量
