---
date:
  created: 2026-12-07
  updated: 2026-12-20
slug: zensical
categories:
  - 技术
links:
  - The Slow Collapse of MkDocs: https://fpgmaas.com/blog/collapse-of-mkdocs/
---
# 2.0.0 - Zensical

本博客的2.0.0时代！

---

<!-- more -->

## 更新内容

首先来看一下更新内容，算是一个不完全详尽的清单。

### Zensical

本人的文档管理经验始于群文档。在群文档[兜兜转转](https://docs.nekoawa.com/docs/about/groupdocs_history)，从一个形态变到另一个形态的过程中，大概也知道了一些方法论。

比如，不要引入过度复杂的东西，不要在自己完全不了解的领域蹦迪。

所以，本博客从一开始就使用了[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)（代码名`mkdocs-material`）。虽然还是需要研究Python Markdown和CommonMark / GFM之间的种种区别、弄清楚到底需要开启哪些「[FEACHER](https://deltarune.wiki/w/Feature_Presentation)」，但它确实在满足我所有需要的同时，又足够简单。

好景不长啊。2025.11.05，squidfunk发了一篇[博客](https://squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/)，发布了[Zensical](https://zensical.org/)，并宣布mkdocs-material进入维护模式。那时我就知道，本博客迟早会迁移过去的。

当然我其实很乐意搞，但问题是，当时发布的版本也太简陋了，甚至连`blog`插件都不支持。于是这事就被搁置了。

最近再查看[插件兼容性](https://zensical.org/docs/compatibility/mkdocs/plugins/)，发现我使用的所有插件都已经有了官方兼容，这件事情才被重新放上案头。其中，最后一个官方兼容的插件是`git-revision-date-localized`。现在，确实可以迁移了。

比起mkdocs-material，Zensical看上去风格更加冷峻一些。标志性的蓝色顶栏被去掉了，暗色模式的背景也更加偏向黑色。其他一些地方确实也看上去更加高级，比如手机版的侧边栏现在像是悬浮在页面上的，并且做了模糊效果。我个人而言还是挺喜欢这次迁移的，虽然也可能是我标准比较低，只要能看就无所谓。

这次迁移中，顺便解决了一些历史遗留问题，并兼容了最新的特性，包括原来的Insiders特性。

之前本博客是有同时使用`categories`和`tags`两套分类系统的，但我逐渐觉得这套并行系统太复杂了，就丢掉了tags，现在只有categories了。能用一个分类系统满足的，为什么需要两个呢？

本博客虽然一直关联了相应的GitHub仓库，但因为仓库没有任何release，所以控制台永远会出现一个`404`错误。不仅如此，本博客的星标也始终维持在小于3的水准。所以干脆把这些花里胡哨的显示也去掉了。一并去掉的还有回顶的按钮，我自己从来没用过这玩意。

虽然本博客之前一直启用了`offline`插件，但同时也开启了`navigation.instant`。根据文档说明，这两个功能不能共存，所以实际上不能真正实现离线运作。于是，本次更新中移除了`offline`插件。如果需要离线构建，可以手动加回来，关闭互斥的功能，并设置环境变量`CI`为`true`。

本博客使用了<https://github.com/lxgw>的字体，但检查日志中发现，构建时仍然会下载默认的Inter / JetBrains Mono。虽然好像无伤大雅，但确实没什么用，就把这个也显式关掉了。

首页的badge也从mkdocs-material换成了Zensical。说真的，我觉得这个主题色放到badge上，不管怎么改都很丑，但我尽量找到了一个让它看上去还能接受的方法。

背景不能像以前那样直接用主题色，因为Shields.io会把文字颜色强制矫正到黑色。也不能用纯黑，因为暗色模式的背景虽然比以前黑，但不是纯黑；如果把纯黑放上去，就几乎融进背景里面了，但还有一点让强迫症发疯的色差。最后从mkdocs-material的暗色模式背景取了色，看上去还好一些。

[For the Badge](https://forthebadge.com/)也要下线了，所以把responsibility换成了Shields.io。forthebadge以后可能只是Shields.io里面的一个风格了吧。

此外，这次更新虽然最初原因是Zensical，却还不止是Zensical。

### uv

在<https://github.com/PumpkinJui/mm_script>开发中，我开始使用[uv](https://docs.astral.sh/uv/)。确实，一用上就回不去了。尤其是在[一定设置](260831_termux_symlink_hardlink.md)后，它可以在Termux里面直接调用虚拟环境。所以顺便就给博客用上了uv。

一并把构建系统升级到了[v3](https://developers.cloudflare.com/pages/configuration/build-image/)，这样我们就拥有了`#!toml requires-python = ">=3.13"`。

### text-autospace

为实现较好的混排视觉效果，本博客之前一直贯彻[盘古之白](https://blog.xiaoquankong.ai/zh/posts/chinese-document-typesetting-specification-spacing-of-pangu/)方案。《[中文排版需求](https://www.w3.org/TR/clreq/#mixed_text_composition_in_horizontal_writing_mode)》对此亦有记载。

在阅读《[移除盘古：为什么你应该停止在中西文间使用空格](https://stblog.penclub.club/posts/StopPanguing/)》后，本博客已启用[`text-autospace`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/text-autospace)，并从本文开始，实验性地不再提供盘古之白。以往内容保持不变，并会在`replace`参数得到浏览器支持后交由浏览器处理。说起来还不太习惯，老想戳两下那个空格键。

有必要承认，「盘古之白」想要解决的问题，本质上是一个样式问题，而不是一个内容问题。它之所以产生，是由于排版引擎未对表意与非表意字符的混排场景进行优化，迫使用户自行优化显示效果。

在实践中，空格大小随字体变化，产生的空白大小也难以符合最佳视觉效果。一般来讲，手动插入的空格比排版引擎加入的空白要略大一些，并会影响排版引擎正常发挥作用。在极端情况下，两端对齐会使空格效果变得异常奇怪。此外，加空格还会引发某些边界情况加不加空格、部分搭配是加SP还是NBSP的问题。本博客这一变化，就是要把样式的事情交给排版引擎去做。

然而，此处不免对「彻底移除空格」作一点质疑。显然，并不是所有排版引擎都支持混排优化，也不是所有的排版引擎都能对同样的内容渲染出相同的结果。即使是微信安卓版，它的聊天消息支持了混排优化，但输入框和其他很多地方都不支持。即使是启用`text-autospace`的浏览器，三大内核的渲染结果也有[不同](https://www.w3.org/International/articles/styling/inline-space.zh-hans)。不说别的，单纯仔细观察本文中的行内代码，就可以注意到Blink好像是前加后不加，Gecko好像是后加前不加。当然，还有一如既往的「机器做的事情和我想象中不一样」环节。

再考虑到为了这么一个空白而进行的若干年斗争史，以致于加空格都已经成为了[某些社区](https://www.zhihu.com/question/19587406)的通习，并进入[某些排版规范](https://manual.sspai.com/rules/manual-of-style/#spacing-between-chinese-and-western-characters)当中。<https://github.com/vinta/pangu.js>这个仓库更是[2012年](https://api.github.com/repos/vinta/pangu.js)创建的。因此，不能指望剩下那些没有加上空白的引擎，会因为浏览器跟进了这个功能就一夜之间加上。

总结下来，我个人的想法是，盘古之白还不能全丢，而变成了一个更加「分场合」的事情。其实「分场合」早已有之，我个人而言，之前只会在正式场合使用盘古之白。但现在可能要更加精细化了，比如博客是HTML，我已经打开了`text-autospace`，就可以不加；在QQ没有这个混排优化，如果发比较正式的内容，像是群公告，就需要加；诸如此类。

### sitespeed.io

一开始我是使用[PageSpeed](https://pagespeed.web.dev/)去测试站点性能的，但鬼知道为什么这个域名也被屏蔽了，所以用着很不爽。

一怒之下去研究了其他的性能评估，就找到了[sitespeed.io](https://www.sitespeed.io/)。虽然我不理解为什么这个服务好像很舍不得自己名字里面的`.io`，但它确实还挺好用的。不过为了用这个东西，我电脑上现在还有[WSL](https://learn.microsoft.com/zh-cn/windows/wsl/about)、[Rancher Desktop](https://rancherdesktop.io/)，和只有半夜才能正常使用的[Docker Hub国内镜像](https://github.com/dongyubin/DockerHub)。

不管如何，托它的福，我觉得我现在终于有资本小小得意一下了。本来就是个静态站点，现在设置了隐私头，又做了一些性能改善，大概效果比原来要好不少。而且，加载速度也是奇快。

顺便说一下，本站没有任何的主动统计，没有Cloudflare Web Analytics，能看到的只有Cloudflare的DNS解析，还有EdgeOne侧收到了多少请求这样的数据，这些算是被动统计，关不掉的。不过我对谁来过我博客并不是很感兴趣，大抵是可以放心我不会监视任何人。

### 自托管

在`privacy`插件的支持下，本站基本上都是第一方资源，但还是有一些第三方资源，比如[MathJax](https://www.mathjax.org/)和字体。这些在CSS里面写了相对路径，不能光把CSS下载成第一方资源，而不下载那些被引用的资源。在性能的驱动下，MathJax首先被换成了[KaTeX](https://katex.org/)，但KaTeX也同样存在这个问题。另外，[ZeoSeven](https://fonts.zeoseven.com/)一直没有提供新版的字体，还要我手动去催。

所以，干脆把这些都自托管了算了，少一方依赖少一方风险。

现在KaTeX是博客自己的副本了，字体也是博客自己用[ZSFT](https://fonts.zeoseven.com/docs/cli/)拆分的了。代价是仓库膨胀了不少……

## 未更新内容

怎么还有未更新内容？

这里主要说一些考虑过或者花了大力气做，但是最后没能上线的功能。

### 缓存安全

sitespeed.io很恳切地跟我讲，要用一个长期缓存来节流，最好是能在文件名里面加上哈希值，实现永久缓存。

于是我就找到了[minify](https://zensical.org/docs/compatibility/mkdocs/plugins/#minify)，结果发现它不能全覆盖。字体是直接覆写模板的，还有KaTeX只在要用到的页面上加载，而这些都不会被覆盖到。

尝试了一堆方法试图绕过这个限制，都不能在完整保留目前运作方式的情况下，达到想要的效果。最后发现原来这个是有单独[issue](https://github.com/zensical/zensical/issues/717)和[backlog](https://github.com/zensical/backlog/issues/139)的，所以就耐心等实现算了，不给自己添麻烦了。

[`Cache-Control`](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Headers/Cache-Control)响应头改了半天，最后也没有动。这些参数一方面是我弄不清楚应该怎么搭配着用，另外一方面，等实现缓存安全了反正都要再改，所以就这样了。

话虽如此，其实还是打开了minify的`minify_html`功能，并且把自定义的JS和CSS做了压缩处理（非缓存安全）。`minify_html`总没有上面的问题了，但……我们后面再说吧。

### CSP

同样是sitespeed.io，恳切地建议要加上[CSP](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Headers/Content-Security-Policy)，但我查了一圈都想不到怎么去算框架的哈希值，再写进响应头里面。话说，响应头难道不会被塞炸吗？

结果反而搜到了之前mkdocs-material时期的[issue](https://github.com/squidfunk/mkdocs-material/issues/859)，里面强调不会支持其他CSP方法，并且与框架理念不兼容。

所以这个就这样了，不管sitespeed.io说什么都不会改了。

### tiqian

在处理盘古之白的时候，其实想到了[losses](https://roriri.one/)最近在参与的项目，叫做[提](https://github.com/tiqian-cjk/tiqian) [椠](https://registry.tiqian.org/ "qiàn")。这个项目致力于实现《中文排版需求》。

但它目前有点难评。虽然我相信losses的开发眼光，但我真的认为这个项目很难用，可能有一部分是vibe的缘故吧。

首先，它甚至不能从CDN调库，而本博客并不在npm生态中，我也无意再维护一套npm依赖，所以需要自己用Vite打包。其次，在装上去以后，还需要去做模板覆写，需要覆写好几种才能全局生效。最后，在生效以后，它把博客的索引页面彻底搞乱了，而且和`navigation.instant`不兼容。

而我不懂它的具体开发流程，只能跟d老师许愿，跟着d老师一起调；d老师调不出来，我就更焦躁。最后干脆决定，为了本人的心理健康，暂时不用也罢。

但我真的很喜欢它控制标点的能力。mkdocs-material / Zensical默认字体全用半宽标点，现在霞鹜都用全宽标点，而提椠能做真正的标点挤压。如果未来有能力，一定要加上。

顺便一提，我还是第一次知道，非严格处理的情况下，破折号和省略号居然[不用避头](https://www.w3.org/TR/clreq/#prohibition_rules_for_line_start_end)。

### llmstxt

很早就听说了[llms.txt](https://llmstxt.org/)这个东西，据说可以让网站对LLM更友好。这个东西在生态内也是被[支持](https://zensical.org/docs/compatibility/mkdocs/plugins/#llmstxt)的，Zensical的官网[就有一个](https://zensical.org/docs/llms.txt)。

但是，我对这个概念有自己的疑虑，所以暂时不会加入。

LLM真的会去访问llms.txt吗？

据我所知，大多数LLM都会通过搜索获取信息，然后抓取搜索到的页面。这个流程有专门的平台去处理，例如[Exa](https://exa.ai/)和[Firecrawl](https://www.firecrawl.dev/)，它们也会清洗格式，使LLM读到Markdown格式的内容。

因此这个流程当中没有llms.txt可以介入的地方。搜索是搜不到的，抓取直接抓网页去了，也不是非得要llms.txt才能拿到Markdown格式。就算说作者提供的Markdown比清洗出来的Markdown噪声更少，这一点点差距也不足以让模型更倾向于去找「原版」。

另外，我其实怀疑LLM在这个方面是风险厌恶的，表现在两个方面。第一，并不是所有网站都提供llms.txt，而LLM不会去「试」这个文件是否存在。第二，假设每搜索或抓取一次，就要付出一定成本（例如重复发送的token和搜索平台的费用），那么顺着llms.txt一路找下去，不一定比先搜索再抓取来得更快，得到的信息更广。

就算我在系统提示词里面告诉我的LLM，要先去读llms.txt再检索互联网，甚至都告诉它[Astral](https://docs.astral.sh/uv/llms.txt)有llms.txt，它也不愿意尝试。这么来看，llms.txt短时间内很难成为通行标准。

## 草台班子大赏

都来技术区了，没点小剧场肯定是不行的。让我们来看看做这么一次迁移和更新，遇到过多少奇奇怪怪的问题。

### Zensical

平心而论，Zensical的[平滑迁移](https://zensical.org/docs/compatibility/mkdocs/migration/)真的做得特别好。在兼容Zensical这方面，基本上一行配置都没有改。

那为什么还有这一节呢？因为bug体质上线了！难道我属于什么很小众的使用群体吗？

首先我们有<https://github.com/zensical/ui/issues/335>，admonition和annotation重叠时有显示问题。这是在阅读官方文档时发现的，老实来讲，我不知道为什么他们自己没有发现这个……

然后在试图做最小复现的时候，发现Zensical不能在Termux运行。幸好我前面迁移是用电脑做的，不然一上来就撞上这个bug。具体来说，Zensical可以通过本地编译成功安装，但不能运行。

``` shell-session
$ zensical --version
Traceback (most recent call last):
  File "/data/data/com.termux/files/home/.local/bin/zensical", line 4, in <module>
    from zensical.main import cli
  File "/data/data/com.termux/files/home/.local/share/uv/tools/zensical/lib/python3.14/site-packages/zensical/__init__.py", line 24, in <module>
    from zensical.zensical import build, serve, version
ImportError: dlopen failed: cannot locate symbol "_Py_NoneStruct" referenced by "/data/data/com.termux/files/home/.local/share/uv/tools/zensical/lib/python3.14/site-packages/zensical/zensical.abi3.so"...
```

但我觉得这个报错莫名眼熟，这样格式的报错，应该是有相关的解决方法。于是搜索发现，可以修补相关的文件。鉴于我不想每次Zensical更新都修一遍文件，d老师给了一个建议是，添加环境变量`#!ini LD_PRELOAD=$PREFIX/lib/libpython3.14.so`。然后它就真的跑起来了。

具体可以看<https://github.com/zensical/zensical/issues/949>，官方的Android支持也已经列入[backlog](https://github.com/zensical/backlog/issues/188)。

之后我们有<https://github.com/zensical/zensical/issues/1249>。起因是我发现切换页面后代码字体不加载了，先怀疑是不是自己把哪里改炸了，但基本上所有的玩法都在框架本身内，我很少做框架的覆写。又怀疑是框架本身的问题，但是最小复现死活做不出来。

所以又怀疑是我自己的问题，决定倒查mkdocs-material时期有没有这个问题，看是不是切换到Zensical新引入的，结果发现没问题。然后直接去看上个版本的构建，发现也一点问题都没有。那就只能是这个版本新引入的了。加过什么呢？用minify插件处理HTML！

我觉得minify插件去做HTML总没有问题，结果真被我碰上一个问题。什么叫同时开启`navigation.instant`和`minify_html`，然后在`extrahead`里面预加载文本字体和代码字体，就会在切换页面时丢失代码字体？

然后又花了一个小时写bug反馈。其实离根本原因很接近了，根本原因就是minify会错误转义一些不应该转义的符号，盯了那处`#!html &lt;`半天总觉得不对劲。但因为时间太晚了脑袋不清醒，所以没能直接发现。还漏掉一堆关键信息忘了说，又另行编辑补上的。幸好squidfunk分析很清楚，直击要害迅速修掉。

最后我们有<https://github.com/zensical/ui/issues/355>，这个也是官方文档上就有的问题，我在查找一个问题时看到了这个bug。annotation加自定义选择器空白过大，其实我自己几百辈子都用不上这玩意，但秉承着看见了就提一下的精神写了反馈。

### uv

之前mkdocs-material的构建命令是：

``` bash
git fetch --unshallow && mkdocs build
```

这里面`#!bash git fetch`是为了[拿到完整的commit列表](250322_pages_fetch_depth.md)。现在迁移到了Zensical，很简单啊，把`mkdocs`改成`zensical`就能跑了：

``` bash
git fetch --unshallow && zensical build
```

这里本来想的是虽然Cloudflare构建系统没有uv，但反正pip也能安装pyproject.toml，无所谓。

但是新版本发了，我本地都没更新uv.lock，远程环境却自己给自己用上了新版本，所以觉得还是得让锁文件发挥一点作用。

那么就要先自己给构建环境装上uv。按照文档的[安装方式](https://docs.astral.sh/uv/getting-started/installation/)，可以使用独立的安装脚本，也可以使用PyPI。我个人觉得最好不要在远程环境执行一个脚本，而且本来这个命令就是用`#!bash &&`拼接的，中间再夹上一些管道，整个命令就只能说看上去非常稳定了。

所以用了PyPI，也就是推荐的pipx去做安装。那么就是`#!bash pipx install uv`。

这里还自己设了一遍PATH，因为d老师说，默认PATH可能没有pipx安装可执行文件的那个目录；并且，目录虽然大部分时候都是`~/.local/bin`，但万一不是呢。于是再加上`#!bash export PATH="$(pipx environment --value PIPX_BIN_DIR):$PATH"`。

后面依赖就不能让Cloudflare插手了，要自己装了，先设置[`#!ini SKIP_DEPENDENCY_INSTALL=1`](https://developers.cloudflare.com/pages/configuration/build-image/#skip-dependency-install)，然后用`#!bash uv sync --frozen`去做依赖安装。

然后现在就变成了：

``` bash
export PATH="$(pipx environment --value PIPX_BIN_DIR):$PATH" && pipx install uv && uv sync --frozen && git fetch --unshallow && uv run zensical build
```

有够长的。

---

然后该测试一下了。结果第一次测试没问题，第二次测试失败了。为什么呢？

``` shell-session
error: Failed to download `zensical==0.1.6`
  cause: Failed to fetch: https://mirror.lzu.edu.cn/pypi/web/packages/32/cb/33f5d9b2a173ac66f1d788be22748df2ebc0aa499c75d6c33c7e04170439/zensical-0.1.6-cp311-abi3-manylinux2014_x86_64.manylinux_2_17_x86_64.whl
  cause: HTTP status client error (403 Forbidden) for url (https://mirrors.tuna.tsinghua.edu.cn/pypi/web/packages/32/cb/33f5d9b2a173ac66f1d788be22748df2ebc0aa499c75d6c33c7e04170439/zensical-0.1.6-cp311-abi3-manylinux2014_x86_64.manylinux_2_17_x86_64.whl)

hint: `zensical` (v0.1.6) was included because `blog` (v2.0.0) depends on `zensical`
Failed: Error while executing user command. Exited with error code: 2
Failed: build command exited with code: 1
Failed: error occurred while running build command
```

这个错误要从我本地配置开始讲起。我本地直接在全局写了：

``` toml title="uv.toml"
[[index]]
url = "https://avoidhust-avoidzju-avoidcqu.mirrors.cernet.edu.cn/pypi/web/simple"
default = true
```

这里用的是[MirrorZ](https://mirrors.cernet.edu.cn/)，但是做了一些调整，避免它把我分到不对校外开放的CQU、公网上行限速的ZJU，还有不知为何唯独PyPI极慢的HUST。要我说，CQU和ZJU就应该默认禁用，显式指定开启。

这个转发会根据我的位置选离我最近的镜像站。我地理位置目前在重庆，之前是NYIST来着，自从LZUOSS接进来以后就去LZUOSS了。所以LZUOSS的地址就这么进了我的uv.lock。

然后戏剧性的来了。第一遍构建没问题，第二遍构建LZUOSS回源TUNA，TUNA可能是判了海外滥用，直接封了Cloudflare CI的IP，依赖没下下来，构建就直接失败了。

至于TUNA是哪里来的，其实是正常现象。LZUOSS[说明](https://mirrors.lzu.edu.cn/pypi/)是：「本站缓存热门文件，其余文件与未同步的项目会重定向到清华大学TUNA镜像。」

这里就得到一个教训，锁文件必须用默认的PyPI，至少不能用国内的。但国内直连PyPI慢死了，本地肯定不能直接用它。

好消息是，还有另一个uv的预览功能，叫[`proxy-index`](https://docs.astral.sh/uv/concepts/indexes/#proxy-indexes)。我原来直接指定默认索引，现在改用`proxy-index`，大概就好了……吧？

还没完。`proxy-index`需要填写`artifact-base-url`，我刚开始直接填了MirrorZ的分流域名。但这个字段必须和索引中返回的下载URL前缀完全一致，据说是因为要做前缀替换。如果按我这么填了，就会出现：

``` shell-session
$ uv lock --upgrade
error: Artifact URL
       `https://mirror.lzu.edu.cn/pypi/web/packages/e6/27/16456314311abac2cedef4527679924e80ac4de19dd926699c1b261e0b9b/mdx_truly_sane_lists-1.3.tar.gz`
       does not match the `artifact-base-url` prefix
       `https://avoidhust-avoidzju-avoidcqu.mirrors.cernet.edu.cn/pypi/web/packages`
```

行。

这个`artifact-base-url`就没办法了，既然我一心要用MirrorZ，那就只能我走到哪改到哪了。就像不知道为什么，这两天又给我分去NYIST了，就又得从LZUOSS改回NYIST。

至于从`index`换成`proxy-index`以后，tools也都要重装一遍刷新索引，都是洒洒水的事情了。毕竟之前，换一遍MirrorZ分流策略就要重装一回，现在换了`proxy-index`，不会再给uv-receipt.toml写索引数据了，反而还算方便了不少。

哦对了，当然，毕竟是预览功能，该加`preview-features`配置还得加，不然每次用都蹦一堆警告出来。所以最后，我的本地`proxy-index`配置（暂时）就改成了这个样子：

``` toml title="uv.toml"
preview-features = ["proxy-index"]

[[proxy-index]]
name = "cernet"
url = "https://avoidhust-avoidzju-avoidcqu.mirrors.cernet.edu.cn/pypi/web/simple"
artifact-base-url = "https://mirror.lzu.edu.cn/pypi/web/packages"
proxy-for = "https://pypi.org/simple"
```

最后`#!bash uv lock --upgrade`刷新一下锁文件，推送上去，构建就没问题了。

顺便一提，就在我写这段的时候发现，MirrorZ的[PyPI帮助文档](https://help.mirrors.cernet.edu.cn/pypi/)悄悄更新了`proxy-index`的说明，可以看<https://github.com/mirrorz-org/mirrorz-docs/commit/419cb3c3a27d33af9af8278014d43a18b9291456>。但是因为他们文档写完大概忘记测试了，没有把上面的坑都踩一遍，所以我又莫名贡献了<https://github.com/mirrorz-org/mirrorz-docs/issues/80>，现在这些文档已经被回退了。

---

让我们再回头看一看那个巨长的构建命令。在几天后，我决定开启[strict mode](https://zensical.org/docs/setup/validation/#strict-mode)。一开始没看文档，是直接写进命令参数里面的。幸好调完构建以后盯了一下日志。

``` shell-session
Resolving despite existing lockfile: Global exclude-newer cutoff removed
```

等等，什么东西刚刚飘过去了？

这就是我不熟悉uv使用方式的地方了。`#!bash uv run`也会自己检查一遍运行环境，所以`#!bash uv run`也要带上`--frozen`。为了避免这种事情，也可以设置环境变量[`#!ini UV_FROZEN=1`](https://docs.astral.sh/uv/reference/environment/#uv_frozen)。

那么既然`#!bash uv run`会检查运行环境，还要`#!bash uv sync`干什么呢？于是这句也可以去掉。

再接下来，既然Cloudflare都说可以用pipx了，那环境变量有没有提前配过呢？当然实际上是配过的。所以也不用自己配一个环境变量。

最后再把Zensical的strict mode塞进`mkdocs.yml`里面，我们就得到了最简单的命令：

``` bash
pipx install uv && git fetch --unshallow && uv run zensical build
```

唉，总算不用被之前写成一坨的构建命令污染我的眼睛了。

### EdgeOne

理论上，在Cloudflare设置的响应头，会原样被EdgeOne转发给客户端才对。

但这时就遇到一个诡异的现象：不知道为什么，加载页面时，浏览器会提示站点搜索使用的资源触犯了[COEP](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Headers/Cross-Origin-Embedder-Policy)规则，然后拒绝加载。

我第一反应又以为是我哪里配错了。但Cloudflare Pages源站没问题，搜索能加载出来。cURL请求同样的资源，也有COEP头。原样从F12复制的cURL请求，也还是这样。于是事情就变得越发诡异起来。

最后发现，cURL和浏览器自身的请求唯一不同的地方，就是浏览器还会发送一个[`Accept-Encoding`](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Headers/Accept-Encoding)请求头。而EdgeOne会对部分文件进行[智能压缩](https://cloud.tencent.com/document/product/1552/70748)，压缩以后就没有源站的响应头了。

解决这个问题也很简单，补上就好了。所以我又把_headers文件里面的所有响应头去EdgeOne复制粘贴了一遍。

顺便说一句，我一直以为sitespeed.io不给我[`Referrer-Policy`](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Headers/Referrer-Policy)计分也是我哪里没配对，结果没想到是个[bug](https://github.com/sitespeedio/sitespeed.io/releases/tag/v44.3.0)。

### 备案图标

最后让我们来看看，我和公安备案图标，谁能赢？

在做公安备案的时候，备案网站上只是说要加上这个图标，但没有给具体的代码，只给了超链接用的代码。所以我只是加了一个非常简单的`#!html <img>`标签，然后用了一点方法把图标缩小到一行高，再垂直对齐。当时是<https://github.com/PumpkinJui/blog/commit/f6feab3a4cd6d13774fce7e4786dea9d56d70c67>，代码长这个样子：

``` html
<img src="/img/mps.png" style="height: 1em; vertical-align: middle;" />
```

看起来很纯真无害的样子。

后来去测我的网站，PageSpeed和sitespeed.io就说，你这有个图片，没有用WEBP，也没有替代文本。虽然我没理解1403 B和1032 B之间的区别，但我也都加上去了。

然后想了一下，这个图片能右键查看多少还是有点诡异了，顺便就让它变得不可交互吧。所以在<https://github.com/PumpkinJui/blog/commit/5af779b72785dd33f550d0d13abe69e110b5adbc>，它就变成了：

``` html
<picture>
  <source srcset="/img/mps.webp" type="image/webp">
  <img src="/img/mps.png" alt="公安备案" draggable="false"
  style="height: 1em; vertical-align: middle; pointer-events: none; -webkit-user-select: none; user-select: none;">
</picture>
```

话说Safari到底在做什么，[`user-select`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/user-select)居然还要加自己的前缀才能识别。（就在撰写这段的前几天，Safari发布了27.3版本，刚刚对无前缀的版本加入支持。）

然后sitespeed.io就说，你这图片要加[`decoding="async"`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/img#decoding)啊。……行。

然后换到实际文章中测试的时候又说，你这图片要加[lazy-loading](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/img#lazy)啊。不是这一共才1032 B……好吧也行，至少也是1032 B。

设完lazy-loading，又要让我设`width`和`height`，避免布局偏移。设完会发生什么呢？这个图标被拉长，成了一个诡异的长方形。因为最早这个地方就有`#!css height: 1em`了，渲染以后把`height`压成了1em，没把`width`跟着调过来。所以还要加`#!css width: auto`。

最后就变成了：

``` html
<picture>
  <source srcset="/img/mps.webp" type="image/webp">
  <img src="/img/mps.png" alt="公安备案" decoding="async" loading="lazy" width="36" height="40"
  draggable="false" style="height: 1em; width: auto; vertical-align: middle; pointer-events: none; -webkit-user-select: none; user-select: none;">
</picture>
```

好吓人。已经力竭了。

没想到最后还有一招。我一直是把这个图标放在`#!html <a>`标签内的，这样点图标也能跳转到备案查询页面。

但到底为什么，把这个图标包裹在`#!html <a>`标签内，就会导致超链接的下划线出现一处极其细微的断裂啊？mkdocs-material没下划线，换到Zensical有了，才发现这个问题。所以又要把`#!html <picture>`丢到`#!html <a>`的外面。

我简直不敢去想这会不会又是Zensical的一个bug。于是既然都写到这了，我又去排查到底是谁的问题。在不断怀疑框架和怀疑自我以后，目前得出来的结论是：如果`#!html </picture>`前有一个换行，且使用的图片宽高比介于1:1和1:2之间（不含两端），就会出现这个问题。断裂前面多出来的那段下划线，是换行换出来的一个空格。

我觉得再查下去我就要疯了，并且这个断裂只有在手动放大到最大才能看见，实在是无伤大雅。所以就先这么放着吧。

## mkdocs-material

作为存档，mkdocs-material时期的博客在[v1](https://github.com/PumpkinJui/blog/tree/v1)分支可用，最后一个commit（<https://github.com/PumpkinJui/blog/commit/f7a9c8aba4454145f6a5adfc519947b36fcbed80>）在[Cloudflare Pages](https://v1.pumpkinjui.pages.dev/)可用。

准确地来讲，这个Cloudflare Pages站点，反映的不是恰好最后一个commit的内容，至少badges是不一样的。因为我忘了先存档再修改了，实际上是在<https://github.com/PumpkinJui/blog/commit/44f696651108f0c12120073cfe0aa1ead11f396b>以后才做的存档，你甚至就能在这个站点上找到上面那个commit修改的内容。

如果要看真正最后一个commit所在时间的站点，需要去`https://ae0d5c86.pumpkinjui.pages.dev`，不过这个再过一段时间估计就失效了。至少v1站点在文本内容和配置上是完全一样的，或许大可不必较这个真吧。

## 结语

> 有的时候你写了100首歌，但你觉得它不是一张唱片。到2013年时候，我突然觉得，噢，这张唱片的歌就都在这儿了。
>
> ⸺[朴](https://weibo.com/1787820695/GupUsq4zh) [树](https://www.bilibili.com/video/BV1ds411T7rG/)

大概就是这样一些内容。

更新日志真是一个说难也难，说简单也简单的事情。刚搞迁移时Zensical才0.1.5，现在0.1.7都发版了，我怎么搞了这么长时间这么多乱七八糟的东西……

其实每次我用uv，最烦人的就是版本号一定要写。即使有[semantic versioning](https://semver.org/lang/zh-CN/)，我也不知道什么情况下才算我改完了，该跳版本号了，尤其是文档类的项目。毕竟你看，一开始我打算的2.0.0只有Zensical迁移，后来却又做了这么多东西。所以我用uv，基本上把版本号都设到了0.0.1固定不动。

这次，我大概可以说，这就是2.0.0。我不敢说会不会有2.0.1或者2.1.0，或许整个博客在用Zensical和这套部署架构的期间，都再也不会换版本号，又或许我们还有见到3.0.0的那天。但现在的这个博客，所有记载在这里的内容，就是2.0.0。

而且我很喜欢它。

本次更新中大量使用了d老师，主要用途是帮助我理解事情是如何运作的。感谢d老师的所有解释与误导（鞠躬
