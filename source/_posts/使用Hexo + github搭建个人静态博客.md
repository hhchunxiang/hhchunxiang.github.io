---
title: 使用Hexo + github搭建个人静态博客
---
# 1. 什么是静态博客
静态博客（Static Blog）是指所有文章和页面在发布前就已提前编译成纯 HTML、CSS 和 JavaScript 文件，无需后台数据库和服务器端动态渲染的个人网站。和它对应的是动态博客，WordPress等应用提供了动态博客服务。
静态博客的工作原理：
- 本地生成： 你在本地用 Markdown 写好文章后，通过静态网站生成器（如 Hexo、Hugo）将文章和主题模板“打包”成一堆静态网页文件。
- 直接访问： 访客打开你的网址时，服务器直接把现成的 HTML 文件发给浏览器，中间没有任何查询数据库或计算的过程。
# 2. Hexo是做什么的？
- Hexo 是一款基于 Node.js 的快速、简洁且高效的静态博客框架。
- Hexo 使用 Markdown（或其他渲染引擎）解析文章，安装十分方便，配置简单，自定义功能强大，在几秒内，即可利用靓丽的主题生成静态网页。

使用起来的效果就是：我仍然可以使用 Markdown 写博客内容，然后使用部署在本地的Hexo框架进行解析，生成相应的静态网页，最后一键上传即可。

# 3. 开始搭建自己的静态博客
## 3.1. 安装Hexo
（1）安装`hexo-cli`
```bash
sudo npm install -g hexo-cli
```
查看hexo版本信息，确认是否安装成功：
```bash
hexo -v
```

## 3.2. 创建一个Hexo工作目录
这里把目录名称定为`myblog`:
```bash
hexo init myblog
```
上述指令会新建一个`myblog`工作目录，并在其中创建一个模板页面。
预览模板页面：
```bash
~$ hexo s
INFO  Validating config
INFO  Start processing
INFO  Hexo is running at http://localhost:4000/ . Press Ctrl+C to stop.
```
在本地浏览器访问`http://localhost:4000/`就能够看到一篇标题为`Hello World`的文章页面。

下面简单介绍一下hexo工作目录下各文件和目录的主要职能：
### （1）核心源码与配置
- **_config.yml（站点配置文件）**： Hexo 最重要的全局配置文件，用于设置博客标题、作者、URL、时区、默认主题以及 GitHub 部署（deploy）信息。
- **_config.landscape.yml（主题独立配置文件）**： 默认主题 landscape 的专属配置文件（目前大小为 0，为空文件）。以后你安装新主题时，官方也推荐在根目录创建 _config.<主题名>.yml 来覆盖主题默认设置，方便日后升级主题。
 - **source/（资源与文章目录）**： 存放你所有博客内容的文件夹。其中 source/_posts/ 专门存放你写的 Markdown 文章；你也可以在这里新建 about/、tags/ 等页面或存放图片。
-  **themes/（主题目录）**： 存放下载的第三方主题文件夹（默认自带的 landscape 主题通常在 node_modules 中，第三方主题一般克隆或解压到这里）。
- **scaffolds/（模板脚手架目录）**： 存放文章模板（包含 post.md、page.md、draft.md）。当你运行 hexo new "标题" 时，Hexo 会自动套用这里的模板格式来生成新文件。
### （2）自动生成的缓存和产物
-  public/（生成的静态网页目录）
- .deploy_git/（部署临时仓库）
- db.json（本地缓存数据库）
### （3）依赖与工作流
- package.json（项目依赖清单）
- package-lock.json（依赖版本锁定文件）
- node_modules/（依赖包实体目录）

## 3.3. 在github账户下创建你的个人主页仓库
和创建一个普通仓库一样，不同的是我们需要把仓库名称以`.github.io`结尾。GitHub 仓库名称中的` .github.io` 是 GitHub Pages 服务的官方特定命名规则，用来标识这是一个个人主页（User Site）仓库，并直接决定博客的访问域名。GitHub 规定，每个账号都可以免费拥有一个与账号同名的“个人主页”网站。只有当仓库名严格命名为 `<你的GitHub用户名>.github.io`时，GitHub 才会自动将其识别为你的根域名站点，直接通过 https://github.io 访问。
建立完成个人主页仓库后，我们记下仓库地址: https://github.com/YourgithubName/YourgithubName.github.io.git


## 3.4. 安装git部署工具`hexo-deployer-git `
当前的hexo支持的指令比较少，执行`hexo help`指令看，主要就有 `init`、`version`，只能满足我们在本地创建新的工作目录:
```bash
  help     Get help on a command.
  init     Create a new Hexo folder.
  version  Display version information.
```
hexo提供了`hexo-deployer-git `工具，用于支持把hexo的文章部署到github上。安装方法：
```bash
sudo npm install hexo-deployer-git --save
```
现在执行`hexo help`指令，可以看到现在hexo支持的指令变多了：
```bash
  clean     Remove generated files and cache.
  config    Get or set configurations.
  deploy    Deploy your website.
  generate  Generate static files.
  help      Get help on a command.
  init      Create a new Hexo folder.
  list      List the information of the site
  migrate   Migrate your site from other system to Hexo.
  new       Create a new post.
  publish   Moves a draft post from _drafts to _posts folder.
  render    Render files with renderer plugins.
  server    Start the server.
  version   Display version information.
```
## 3.5. 将本地静态博客页面部署到github上
首先，我们把github上的个人主页仓库url地址填写到本地hexo工作空间下的站点配置文件`_config.yml`中。
在配置文件的最末尾有一个空的`deploy`配置项目，我们完善其配置内容如下：
```yaml
deploy:
  type: git
  # 这里可以根据需要选择http地址或者ssh地址
  repo: https://github.com/YourgithubName/YourgithubName.github.io.git
  # 根据实际的分支写
  branch: main
```

然后依次执行下面的指令就能成功部署静态网页到github上：
```bash
hexo clean #清除之前生成的东西
hexo generate  #生成静态文章
hexo deploy  #部署文章
```
访问github个人主页：
http://yourname.github.io

这时，你应该就能够看到你的博客了！

## 3.6 新增一篇文章
下面我们来在hexo工作目录下新增一篇文章。我们按照下面的流程操作：
1. 将写好的 Markdown 放到`source/_posts`目录；将相应的图片放到`source/images`目录。注意，hexo要求Markdown文章的标题要按下述格式书写，否则静态页面将不会显示文章标题：
```markdown
---
title: Hello World
---
```
2. 本地预览文章：启动 Hexo 服务（如果之前没有关闭，请忽略此步骤），通过浏览器访问博客主页；
3. 部署到github：
```bash
hexo clean
hexo generate
hexo deploy
```