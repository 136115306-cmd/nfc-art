# NFC 藏品认证页（极简版）

## 页面结构（从上到下，全部居中）
1. 细金线
2. 作品图片
3. 有幸与你相遇（开场语）
4. 编号（整串一行，不分段）
5. 让美好一直都在（slogan）

已删除：NO. 标签、系列/日期/序号/标识小字、作品名/日期/材质/尺寸、底部版权行。

## 文件
- index.html  页面模板（不用改）
- data.json   作品数据（新增作品只改这个）
- img/        作品图片

## data.json 字段
    "ZW2026111100011WF": {      <- 作品编号（唯一键，也写进芯片网址 ?id=）
      "lines": "有幸与你相遇",   <- 开场语，可用 \n 换行
      "slogan": "让美好一直都在",
      "img": "img/00011.jpg"    <- 图片路径，与 img 文件夹内文件名一致
    }

## 部署（GitHub Pages）
1. 新建公开仓库 nfc-art
2. 把本文件夹内容（index.html、data.json、img/）上传
3. Settings -> Pages -> Source: Deploy from a branch -> main / (root) -> Save
4. 1~3 分钟后得到 https://用户名.github.io/nfc-art/

## 芯片写入
NFC Tools -> Write -> Add record -> URL(URI)
    https://用户名.github.io/nfc-art/?id=ZW2026111100011WF

## 新增作品
1. data.json 复制一段，改编号 key / lines / slogan / img
2. 图片按 5 位序号命名丢进 img/（如 00012.jpg）
3. Commit 后自动上线，芯片写新 ?id=

## 注意
- ?id= 的编号必须与 data.json 最外层 key 一字不差（区分大小写）
- 图片名与编号无绑定，只要和 img 字段一致即可
- 改了 data.json 网页没变 = 浏览器缓存，强制刷新
- 不要锁定 NFC 标签
