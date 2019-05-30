> Web4Note 是 Web2Note项目(基于PyQt)的FLASK+JQuery（小部分Bootstrap）修订版，以便成为更好地跨平台运行的基础

# 快速使用指南
* wordcloud==1.5.0
* jieba==0.39
* Send2Trash==1.5.0
* numpy==1.16.2
* pandas==0.24.2
* Flask==1.0.2
* lxml==4.3.2
* beautifulsoup4==4.7.1
* matplotlib==3.1.0

***
用pip安装以上python3的模块，然后在web4note文件夹里的——init——.py文件里给NOTEROOT（预备存入笔记的路径）和NEWNOTEDIR（预备导入的笔记的路径）参数附上对应的路径，最后根目录运行run.py跑flask服务就可以了，默认打开localhost：5000应该就可以看到界面
***


分为列表页（采用了[dataTables](https://www.datatables.net)）和笔记单页（参考[深入理解javascript中的富文本编辑](https://www.cnblogs.com/xiaohuochai/p/5884206.html#anchor2)）两部分：
![列表](https://github.com/highwindmx/Web4Note/blob/master/wiki/Snipaste_2019-04-10_12-29-51.PNG)
![单页](https://github.com/highwindmx/Web4Note/blob/master/wiki/Snipaste_2019-04-10_12-30-16.PNG)
因为只是个人爱好拙作，有任何使用疑问可在issue中沟通：）
