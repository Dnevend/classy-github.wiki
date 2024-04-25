Welcome to the github-profile wiki!

## 定位：
基于Github开放接口，定制Github可配置的个人主页。

## 仓库：
https://github.com/Dnevend/github-profile

## 域名：
[githubprofile.xyz](http://githubprofile.xyz/)（未定）

## 功能介绍：

### 基础：

用户访问 [[githubprofile.xyz/username](http://githubprofile.xyz/username)] 即可进入默认个性页面，页面展示内容（基本信息、仓库、关注者，活跃度）
 多主题： 
访问 [githubprofile.xyz/win95/username](http://githubprofile.xyz/win95/username)  进入windows95主题页面，以此类推访问 …/nes/username 进入像素主题风格页面。后期逐步完善主题规则，使得可以让更多开发者按照规则提交主题页面，提交PR可收录进项目。

### 博客/随笔：

基于 gists(https://gist.github.com/Dnevend) ，按照规则过滤gists内容显示到页面，例如gists标题以profile-blog开头则展示到blog博客TAB，标题以profile-note开头则展示到note随笔TAB，TAB数量根据用户gists中所定义的profile-开头的所有数据进行分类。

### 自定义配置（这一块可以展开想象）：

* 方式一：URL参数

* 方式二：frok项目，用户将生成一个[github.com/username/github-profile](http://github.com/username/github-profile)，按照此规则，可以根据用户名访问到仓库中的profile.config.json（https://raw.githubusercontent.com/Dnevend/github-profile/main/profile.config.json） 配置文件，获取灵活的配置项。

### 扩展：
开放生态： 开发者可以提交个性组件，个性页面。

## 技术栈：
React + Tailwind

## 使用组件库：

https://ui.aceternity.com/

https://ui.shadcn.com/

落地页：
https://floatui.com/components

…待补充