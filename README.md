# Yinhao Feng 的个人网站

基于 [Jon Barron 的官方源码](https://github.com/jonbarron/jonbarron.github.io)，保留简洁的简介、头像、研究与项目布局。当前为本地骨架，个人资料待填写，尚未发布。

## 本地查看

直接双击 `index.html` 即可查看，无需安装依赖或构建。

也可以在此文件夹打开终端：

```powershell
py -3.12 -m http.server 8000 --bind 127.0.0.1
```

在浏览器访问 http://127.0.0.1:8000 ，修改文件后刷新即可；终端按 Ctrl+C 停止。

## 以后修改哪些文件

| 文件 | 用途 |
| --- | --- |
| `index.html` | 姓名、简介、研究兴趣、论文、项目、经历和联系方式 |
| `images/avatar.svg` | 当前占位头像；添加自己的照片后修改 HTML 的图片路径 |
| `images/` | 头像、论文缩略图与项目截图 |
| `data/` | 可新建此文件夹存放简历与论文 PDF |
| `custom.css` | 本站字体、字号、间距与手机布局调整 |
| `stylesheet.css` | 下载的 Jon Barron 原版样式 |

页面中展示了明确标注为待填写的论文、项目、经历和奖励条目，HTML 注释标明了修改位置。没有资料的栏目可以直接删掉；不要将占位内容当成正式个人资料发布。

## 发布到 GitHub Pages

1. 要使用 `https://yinhaofeng.github.io/`，必须先拥有用户名为 `yinhaofeng` 的 GitHub 账号，并在该账号下创建仓库 `yinhaofeng.github.io`。当前已连接的账号是 `neutrino890`，本次仅修改本地目录和显示名，未修改账号名；仅重命名仓库不能获得该根域名。如果已经存在该仓库，先检查原有内容再决定如何合并，不要覆盖已有网站。
2. 将**此文件夹里面的文件**放在仓库根目录，确保根目录直接有 `index.html`。不要上传外层文件夹或旁边的 `jonbarron-original`。
3. 在仓库 `Settings → Pages` 中，将发布来源设为 `Deploy from a branch`，选择实际上传的分支（通常为 `main`）和 `/ (root)`，保存。
4. 等待 Pages 部署成功后，在设置页面点击 `Visit site`。预期地址为 `https://yinhaofeng.github.io/`；当前尚未部署。

普通 GitHub Free 账号请使用公开仓库。官方说明：https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

本站没有复制原作者的 `CNAME`，因此不会绑定他的域名。只有购买并配置自己的域名后才需要添加此文件。

## 模板来源

- 来源：https://github.com/jonbarron/jonbarron.github.io
- 下载日期：2026-11-27
- 原始提交：`9ade9b001943171e9b45c209efc4c2057382d365`
- 官方 README 说明允许个人克隆使用，原文保存在 `TEMPLATE-README.md`。
- 完整的最新版本源码保存在同级 `../jonbarron-original/`；使用浅克隆，未下载全部历史提交。
- 保留页脚模板来源署名。

## Jianuo Cao 风格调整（2026-11-27）

参考：https://github.com/JianuoCao/JianuoCao.github.io/tree/main

布局改为：左侧简介和研究兴趣、右侧照片，下方依次是 Recent News、Academic Papers、Research Projects、Experience、Honors and Awards。使用横线分隔、蓝色链接、橙色日期，以及带轻阴影的机构标志区域，并适配手机窄屏。

个人资料仍为占位内容。论文、成果、照片、机构标志需要替换为你自己的资料；未添加参考作者的个人履历、音频或访客统计代码。没有内容的栏目可以删除。

- 新增动态：复制 news-list 中的一条 li。
- 新增论文或项目：复制 publication-entry 对应的 article。
- 新增经历：复制 experience-entry 对应的 article。
- 新增奖励：复制 awards-list 中的一条 li。
- 替换图片：参考对应 HTML 注释，将占位 div 换成 img。
- 配色与间距：修改 custom.css。

修改前的 index.html、custom.css 和 README.md 已备份在上一级 backup-before-jianuo-日期时间 文件夹。仍未上传或发布。
原目录被占用，已复制到新的 yinhaofeng.github.io 目录。以后请修改此目录；同级 neutrino890.github.io 仅保留为旧版备份。
