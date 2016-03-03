Scrapy是Python下的爬虫框架（区别于scapy，一个python的网络包程序）

在unbuntu14.04（LTS）的安装步骤如下

1. 安装系统基础包
```
apt-get install libxml2-dev libxslt1-dev python-dev python-lxml
```
2. 安装python 依赖库及 scrapy 
```
pip install w3lib twisted cssselect scrapy
```

3. 创建示范项目 tutorial
```
scrapy startproject tutorial
```
会生成如下的目录结构
```
~/tutorial# tree
.
├── scrapy.cfg
└── tutorial
    ├── __init__.py
    ├── items.py
    ├── pipelines.py
    ├── settings.py
    └── spiders
        └── __init__.py
```

参考：

Python爬虫(六)--Scrapy框架学习: http://www.jianshu.com/p/078ad2067419

http://stackoverflow.com/questions/6504810/how-to-install-lxml-on-ubuntu
