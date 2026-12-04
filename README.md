# Personal Toolbox

个人工具站静态网站产物，包含工具页面、版本下载和分类入口。

## 页面

- `/`：首页
- `/share`：资料库
- `/share/hanzi`：汉字查询工具
- `/share/bilibili`：B站视频下载
- `/share/ruanjianjiance`：软件检测
- `/share/duizhang`：对账辅助
- `/share/xuexi`：学习乐园
- `/share/kuaidisaomahedui`：快递扫码核对

## 部署

仓库根目录必须保留：

```text
index.html
assets/
```

目标部署平台为腾讯 EdgeOne Pages。网站使用前端 History API，`/share/*` 需要平台将未知路径回退到 `index.html`。

## 分类

- 办公：对账辅助、快递扫码核对
- 学习：汉字查询工具、学习乐园
- 实用工具：B站视频下载、软件检测

## 文件说明

- B站下载器拆分为三个 `BiliGrab-*.bin` 分片，页面下载时自动合并。
- 汉字查询和对账辅助的网页版通过 iframe 嵌入工具页面。
- 软件检测和 B站下载器需要本机程序，在线页面负责说明和下载。
- 学习乐园当前显示“暂未完工”。
