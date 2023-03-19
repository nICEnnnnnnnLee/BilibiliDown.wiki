我可能没有解释好怎样抓log，就着这个问题[issues#54](https://github.com/nICEnnnnnnnLee/BilibiliDown/issues/54)，录了一个Windows下抓取log的Gif。  

## 重定向输出
+ 复制`Double-Click-to-Run-for-Win-debug.bat`,并重命名`Double-Click-to-Run-for-Win-debug-o.bat`(名称随意)
+ 编辑`Double-Click-to-Run-for-Win-debug-o.bat`
```
cd /d %~dp0
java -Dfile.encoding=utf-8  -Dhttps.protocols=TLSv1.2 -jar launch.jar >> log.txt 2>&1
pause
```
主要是`>> log.txt`或者`> log.txt`,区别在于追加还是覆盖原log
+ 打开`log.txt`，筛选log。
log内容可参考下一节的gif

## 直接复制命令行输出
![how-to-log.gif](https://gist.github.com/nICEnnnnnnnLee/57a8ecd4c533b28601f18f4fe51c3329/raw/cf8cd4abcd1d95d5296b9042bf3e84e0d5358c76/how-to-log-cut.gif)  
+ Gif中, 原脚本`run-UI-debug.bar`系列替换为了`Double-Click-to-Run-for-Win-debug.bat`
+ 图片大小`3.09MB`，加载不了/加载不全请[下载](https://gist.github.com/nICEnnnnnnnLee/57a8ecd4c533b28601f18f4fe51c3329/raw/cf8cd4abcd1d95d5296b9042bf3e84e0d5358c76/how-to-log-cut.gif)到本地观看
+ Gif以双击`Double-Click-to-Run-for-Win-debug.bat`开头
+ 如何在控制栏选中大量文本
    + 选中开头
    + 将窗口拖拽调整位置，直到末尾的文本出现在窗口内
    + 按中`Shift`键不松手，在文本末尾单击鼠标
+ 在Gif结束，即**选中文本以后**，直接**按`Enter`键复制文本**即可