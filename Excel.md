1. 各种Library中的东西被其它进程占用：可能是EPPlus没有许可证，建议使用4.5.3及以下版本
2. 打包报错：[NotSupportedException: Encoding 437 data could not be found.](https://blog.csdn.net/qq_33789001/article/details/115369284)
3. 其它乱七八糟的报错可以把Library文件夹删除，重新打开项目重新加载一次
4. 获得列/行的数量时，当Excel清空单元格内容依旧查找到的问题

![columnCount](https://user-images.githubusercontent.com/57084810/198955239-53079be0-ff39-49de-9558-41de0cccf230.png)

![判断是否为空单元格](https://user-images.githubusercontent.com/57084810/198955243-29b1b910-aef7-40fc-889d-19647884aa32.png)

如果为null，跳过即可。不知道这种情况是否应该这么解决，目前的处理办法是这样