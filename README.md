# NFC 藏品认证网页

## 目录结构
nfc-art/
├─ index.html   # 网页模板（无需改动）
├─ data.json    # 作品数据（新增/修改作品只改这个）
└─ img/         # 作品图片（命名建议用5位序号，如 00011.jpg，与 data.json 的 img 一致）

## 部署（GitHub Pages，只做一次）
1. GitHub 新建公开仓库 nfc-art
2. 把本文件夹全部内容上传（Add file → Upload files，或直接拖）
3. 仓库 Settings → Pages → Source 选 Deploy from a branch
4. Branch 选 main，目录 / (root)，Save
5. 1~3 分钟后得到网址：https://你的用户名.github.io/nfc-art/

## 访问
https://你的用户名.github.io/nfc-art/?id=作品编号

## 芯片写入
NFC Tools → Write → Add record → URL，填上面带 ?id= 的网址

## 新增作品
复制 data.json 中一段，改编号与字段；图片放进 img/；提交即可自动上线

## 两套“编号”别搞混
1. 作品编号（唯一键）：ZW2026111100011WF = ZW + 日期20261111 + 序号00011 + 标识WF
   -> 写在 data.json 最外层 key，也写在芯片网址的 ?id= 里，必须完全一致、区分大小写
2. 图片文件名：只是网页找图用的文件名，与作品编号无绑定
   -> 建议用 5 位序号命名：00011.jpg，对应 data.json 里的 "img": "img/00011.jpg"
   -> 想叫 001.jpg 也完全没问题，只要 img 字段跟着改
