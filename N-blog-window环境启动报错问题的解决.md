https://github.com/nswbmw/N-blog/wiki/_pages
这是一个不错的教学项目，之前下载下来使用过，隔一段时间因为需要再次搭建时，发现又遇到之前搭建时踩得坑。一个人掉进同样的坑两次就是有问题的，所以有必要把他记录下来，或许也对你也有用。

环境：
mongodb-win32-i386-3.2.8-signed.msi
nodejs
forever
window8/10
步骤：
mongodb 启动
mongod  --dbpath=E:/github/N-blog/data/ --logpath=E:/github/N-blog/data/log   --journal
forever list
forever stopall
cd  E:/github/N-blog/
forever start app.js
意外启动失败故障解决：
    默认的版本有问题，不匹配
    "mongodb": "~2.2.4"
    "koa-mongo": "~0.5.0",
把package.json中的这两个版本修正一下就解决了。原因就是用了比较新的mongodb，而驱动组件不适配导致。