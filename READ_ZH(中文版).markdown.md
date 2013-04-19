# Jekyll

![](https://travis-ci.org/mojombo/jekyll.png?branch=master)

![](https://codeclimate.com/github/mojombo/jekyll.png)

By Tom Preston-Werner, Nick Quaranto, and many awesome contributors!

Jekyll是一个简单的静态网站生成器。

它需要一个模板，也就是说未经过编译的原文件，例如你使用markdown语法来写文档(未编译成html）的源文件

Jekyll使用Textile、Markdown、Liquid converts等编译工具，来生成一个完整的静态网站，可以给Apache、Nginx等的服务器使用。

这就是人家利用`Github Pages`来建立自己的博客是一样的！

## 入门

* [安装](http://wiki.github.com/mojombo/jekyll/install)这个GEM
* 仔细阅读[用法教程](http://wiki.github.com/mojombo/jekyll/usage)和[Configuration](http://wiki.github.com/mojombo/jekyll/configuration)
* 参考一下这个[网站](http://wiki.github.com/mojombo/jekyll/sites)
* 拷贝和[贡献](http://wiki.github.com/mojombo/jekyll/contribute)你的修改
* 如果有问题，可以到[邮件列表](http://groups.google.com/group/jekyll-rb)里提问

## 更深入的了解

* [迁移](http://wiki.github.com/mojombo/jekyll/blog-migrations)你之前的项目
* 学习[YAML Front Matter](http://wiki.github.com/mojombo/jekyll/yaml-front-matter)是怎么工作的
* 使用[Template Data](http://wiki.github.com/mojombo/jekyll/template-data)来发布信息到你的网站上
* 自定义[Permalinks](http://wiki.github.com/mojombo/jekyll/permalinks) your posts are generated with
* 使用嵌入的[Liquid Extensions](http://wiki.github.com/mojombo/jekyll/liquid-extensions)插件来是你的生活更简单
* 使用自定义的[插件](http://wiki.github.com/mojombo/jekyll/Plugins)来生成网站特定的内容

## 运行环境依赖

* Classifier: Generating related posts (Ruby)
* Directory Watcher: Auto-regeneration of sites (Ruby)
* Kramdown: Markdown-superset converter (Ruby)
* Liquid: Templating system (Ruby)
* Maruku: Default markdown engine (Ruby)

## 开发环境依赖

* RDiscount: Discount Markdown Processor (Ruby)
* RedCloth: Textile support (Ruby)
* RedGreen: Nicer test output (Ruby)
* RR: Mocking (Ruby)
* Shoulda: Test framework (Ruby)

## License

See [LICENSE](https://github.com/mojombo/jekyll/blob/master/LICENSE).