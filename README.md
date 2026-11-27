# 灰木

**心如已灰之木，身似不系之舟。**

个人博客的源码仓库 → <https://liubai190.github.io>

这个仓库里只有文章和版式。另外两个项目各自独立成仓：四个象棋变体的网页版、极雀待办 App。

整站纯静态：没有后端、没有数据库、没有框架，也没有第三方脚本。

## 这里有什么

### 一、博客

按四类归档：**星辰大海**（读书观影、折腾记录）、**奇思妙想**（没忍住动手做的东西）、**十年一日**（日常）、**其他**。

首页有个骰子按钮，不知道看哪篇就点它，随机跳一篇。

文章底部接 giscus 评论，评论存在 GitHub Discussions 里，零后端，留言需要 GitHub 账号。

写作流程是先纸后电：软面抄上写初稿 → 语音转文字 → AI 助手排版上线。正文不用 AI 生成的文字，AI 只做错别字一类的技术性校对，且逐条人工核实。

### 二、象棋四种

线上玩：<https://liubai190.github.io/chess/>
源码：<https://github.com/liubai190/chess>

| 变体 | 规则 |
| --- | --- |
| [四界大战](https://liubai190.github.io/chess/chess4/) | 四方混战，四方各带一个九宫，逆时针轮流走子。除将帅外，没走动过的棋子不能被吃，想活命得先走出去。0～3 方交给电脑，1～4 人同机可玩 |
| [翻翻棋](https://liubai190.github.io/chess/DarkChess/) | 4×8 半盘，三十二子全扣着。帅 › 仕 › 相 › 车 › 马 › 炮 › 兵 等级大吃小，例外是兵能吃帅、帅不能吃兵 |
| [串串香](https://liubai190.github.io/chess/ChessChess/) | 同一副牌，改到线的交点上。吃子看走法不看大小，翻开的子能顺线一路串着吃，还可以拐弯 |
| [中国象棋](https://liubai190.github.io/chess/ChineseChess/) | 标准规则，红先。自写 Alpha-Beta 引擎，三档难度，着法生成过了 perft 校验 |

四个页面互相独立，纯静态 HTML + canvas，引擎和音效都是自己搓的。共同的一点：电脑只知道你也能看到的东西，它不会偷看你扣着的子是什么。

翻翻棋、串串香、中国象棋还带一个**墨水屏模式**（地址栏加 `?ink=1`）：白底细线，红方实心字、黑方空心字，脏区重绘只刷变化的那一小块，为刷新慢、闪得厉害的电子墨水屏省刷。

### 三、极雀待办

单独一个仓库：<https://github.com/liubai190/chirrup-todo>

适配 Zectrix 墨水屏设备的 Android 待办 App，Kotlin + Jetpack Compose。按住说话、松手入库，录音走 ASR 转成一句话标题，再同步到设备上。基于 [passheep/android_sticky_note](https://github.com/passheep/android_sticky_note) 二次开发，MIT 协议。

## 仓库结构

```
_posts/          文章，一篇一个 Markdown 文件
_layouts/        页面骨架
_includes/       局部模板（日期、评论、搜索框）
assets/ images/  样式、字体、图片
index.md         首页
about.md         关于
```

## 本地运行

```bash
bundle install
bundle exec jekyll serve
```

浏览器打开 <http://localhost:4000>。

## 版权

文章版权归作者所有，转载先打个招呼。

## 联系

邮箱：<buyirat@qq.com>

彩蛋：[/soul.html](https://liubai190.github.io/soul.html)
