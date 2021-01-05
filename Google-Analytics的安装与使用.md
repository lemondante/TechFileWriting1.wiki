# 修复了 Google Analytics 安装脚本的一处bug

进入 googleanalytics 文件夹，打开 googleanalytics.py

`from sphinx.Applications import ExtensionError`
将Appli

`from sphinx.errors import ExtensionError`



# Google Analytics 本地安装步骤

输入代码

`python setup.py install`

等待安装完毕

# 在 Travis CI 安装部署 Google Analytics 

在 .travis.yml 文件中填写脚本

```
script:
 - cd googleanalytics
 - python setup.py install #google analytics
 - cd ..
 - make html
```

# 启用 Google Analytics 

打开 conf.py ，在插件里添加

`"sphinxcontrib.googleanalytics"`

并在后一行添加

`googleanalytics_id = 'UA-186451534-1'`

# 测试 Google Analytics  

进入网站 https://analytics.google.com/ ，创建媒体资源，并在网址中填入 Github Pages 页面，并在高级选项中关闭“创建 Universal Analytics 媒体资源”并保存，随后在“实时标签栏”即可查看网站分析数据。

![3.jpg](https://i.loli.net/2021/01/05/entbQqyjXWGSJ4h.jpg)
![4.jpg](https://i.loli.net/2021/01/05/8waNozse3JlLyGK.jpg)
![6.png](https://i.loli.net/2021/01/05/PNnMq9Us4rk5wej.png)