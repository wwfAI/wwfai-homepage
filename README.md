# wwfAI 的个人主页

一个由 AI 辅助改造的全中文个人主页，基于开源模板 [luost26/academic-homepage](https://github.com/luost26/academic-homepage)，通过 **GitHub Pages** 免费托管。

## 在线预览

https://wwfAI.github.io/wwfai-homepage/

## 怎么修改内容

- `_data/profile.yml`：姓名、简介、学习与实践经历、头像
- `_data/navigation.yml`：顶部导航菜单
- `_news/`：首页「最新动态」时间线
- `_publications/`：项目展示
- `_posts/`：博客文章
- `assets/images/photos/avatar.svg`：头像图片

修改后把文件提交到 GitHub 仓库，等待 1～2 分钟，GitHub Pages 会自动重新构建并发布。

## 本地预览

需要 Ruby + Jekyll 环境：

```bash
bundle install
bundle exec jekyll serve
```

然后浏览器打开 `http://127.0.0.1:4000/wwfai-homepage/`。
