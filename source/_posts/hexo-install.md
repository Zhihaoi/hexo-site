---
title: Hexo和Github Pages搭建博客
date: 2025-02-19 20:36:28
tags:
    - hexo
---

# Hexo安装和配置

<!-- more -->

首先安装nodejs
```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo bash -
sudo apt-get install -y nodejs
```

安装hexo：
```bash
# 安装hexo
sudo npm install -g hexo

```

## 初始化hexo

建立一个文件夹，然后初始化hexo
```bash
mkdir hexo-site && cd hexo-site
hexo init

# 安装相关插件
sudo npm install hexo-word-counter hexo-blog-encrypt hexo-filter-mathjax hexo-deployer-git hexo-generator-searchdb hexo-leancloud-counter-security
# sudo npm install

hexo clean
hexo generate
hexo server -p 23817
```

可以修改`_config.yml`文件
```yaml
deploy:
  type: git
  repo: https://github.com/xxxx/xxxx.github.io.git
  branch: main
```

然后部署到github
```bash
hexo deploy
```

## 更换主题
可以更换主题，例如[`hexo-theme-next`](https://github.com/next-theme/hexo-theme-next)
```bash
# 在hexo-site目录下
git clone https://github.com/next-theme/hexo-theme-next themes/next
```

更改`hexo-site/_config.yml`文件
```yaml
theme: next
```

然后重新生成和部署
```bash
hexo clean
hexo generate
hexo deploy
```

## 增加菜单栏

可以继续更改`hexo-site/themes/next/_config.yml`文件，增加菜单栏
```yaml
menu:
  home: / || fa fa-home
  categories: /categories/ || fa fa-th
  archives: /archives/ || fa fa-archive
  tags: /tags/ || fa fa-tags
  about: /about/ || fa fa-user
  #schedule: /schedule/ || fa fa-calendar
  #sitemap: /sitemap.xml || fa fa-sitemap
  #commonweal: /404/ || fa fa-heartbeat
```

然后需要生成相关page
```bash
hexo new page "tags"
hexo new page "categories"
hexo new page "archives"
hexo new page "about"
```

在相应的`hexo-site/source/tags/index.md`文件中添加
```yaml
---
title: Tags
date: 2025-02-19 19:17:35
type: "tags"
---
```

## 增加文章

也可以生成post
```bash
hexo new "Hello World"
```
并在`hexo-site/source/_posts/`目录下编辑相关文件。

## 主页显示摘要

文章在主页显示摘要，修改`hexo-site/themes/next/_config.yml`文件
```yaml
# Use `description` in front-matter to specify post excerpt.
excerpt_description: true

# Read more button
# If true, the read more button will be displayed in excerpt section.
read_more_btn: true
```

并在文章中使用`<!-- more -->`来分割文章。

## 字数和阅读时间统计

增加文章字数和阅读时间统计，修改`hexo-site/themes/next/_config.yml`文件
```yaml
# 需要安装hexo-word-counter
symbols_count_time:
  separated_meta: true
  item_text_total: false
```

## 文章加密

文章加密，修改`hexo-site/themes/next/_config.yml`文件，可以查看这篇文章[hexo-blog-encrypt](https://www.itfanr.cc/2021/04/16/hexo-blog-article-encryption/)。

## 其他相关配置

可以继续更改`hexo-site/_config.yml`文件
```yaml
# 修改title
title: Hexo
# 修改language
language: zh-CN
# 修改url
url: http://example.com
```

可以继续参考这篇文章[hexo next配置](https://theme-next.js.org/docs/getting-started/)和这篇文章[blog.rexking6](https://blog.rexking6.top/2021/07/10/hexo%E5%8D%87%E7%BA%A7/)，修改`hexo-site/themes/next/_config.yml`文件相关配置。

其中增加数学公式支持，修改`hexo-site/themes/next/_config.yml`文件
```yaml
# 需要安装hexo-filter-mathjax
math:
  mathjax:
    enable: true
    # Available values: none | ams | all
    tags: ams
```

## 图床

可以使用阿里云OSS和[PicGO](https://github.com/Molunerfinn/PicGo)搭建图床。

以下是图床图片测试
![cat gen by AI](https://zzh-blog-data.oss-cn-hangzhou.aliyuncs.com/img/20250220133221268.png)