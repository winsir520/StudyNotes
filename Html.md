## 📝技术文档生成技术

## HTML学习网站 [W3school](https://www.w3school.com.cn/html/html_headings.asp)

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>我的笔记</title>
  <!-- 引入 Docsify 的核心 JS（自动扫描 MD + 生成导航 + 渲染） -->
  <script src="//cdn.jsdelivr.net/npm/docsify/lib/docsify.min.js"></script>
</head>
<body>
  <!-- 空的！Docsify 会自动在这里生成左侧导航 + 右侧内容 -->
  <div id="app"></div>
</body>
</html>
```

```html
<!DOCTYPE html>
告诉浏览器：这是一个 HTML5 文档,HTML 必须的声明
<html lang="zh-CN">
定义页面的语言是「简体中文」

<head>
HTML 头部开始标签,头部用来放页面的 “元信息”
  <meta charset="UTF-8">
  解决中文乱码的核心！没有这行，MD 里的中文会显示成 “？？？” 或乱码
  <title>我的笔记</title>
  设置浏览器标签页的标题,显示在页面左上角的名字

  <!-- 引入 Docsify 的核心 JS（自动扫描 MD + 生成导航 + 渲染） -->
  <script src="//cdn.jsdelivr.net/npm/docsify/lib/docsify.min.js"></script>
  script src="xxx"：引入外部 JS 文件，不用下载到本地，直接用 CDN 上的现成文件；
</head>
HTML 头部结束标签


<body>
  <!-- 空的！Docsify 会自动在这里生成左侧导航 + 右侧内容 -->
  <div id="app"></div>
</body>
</html>
```

测试一下更新网站