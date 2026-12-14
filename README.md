# 诡味 · 林中小屋早期原型

[查看迭代版 Triple-J](https://github.com/jasmine453/Triple-J) · [试玩商场篇](https://jasmine453.github.io/guiwei/)

玩家需要在林中小屋活过 48 小时。每次离开小屋的时间都有限制，屋里的人和气味也会提供相互矛盾的线索。

这份原型保留了规则笔记、嗅觉观察和屏息自救的早期实现。想看一条观察记录如何进入笔记，可以在[主入口](./index.html)里查找 `Notebook.addObservation`，再和 `Notebook.addRule` 对照。

## 本地运行

在仓库根目录运行 `python3 -m http.server 8000 --bind 127.0.0.1`，打开 [根目录入口](http://127.0.0.1:8000/)。

仓库还保留了[另一份入口](./images/index.html)及其相对路径下的图片和声音。两个 HTML 文件有差异，请从根目录开始阅读。后续的 [Triple-J](https://github.com/jasmine453/Triple-J) 集中了场景资源，并调整了预加载和音效触发。
