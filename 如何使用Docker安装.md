# 方法一：命令行
```
docker pull gaubee/jh
```
然后看官方教程启动~

# 方法二：图形界面Kitematic

1. 搜索`gaubee jh`，点击create
![搜索](https://cloud.githubusercontent.com/assets/2151644/13838154/9f8cfc48-ec4c-11e5-8976-2bef7d2bda9f.png)


2. 创建后，的默认界面
![image](https://cloud.githubusercontent.com/assets/2151644/13838224/43ac8816-ec4d-11e5-8139-4c602fdda81d.png)


3. 点击右上角的Setting，在General面板中，有一个环境变量选项
![image](https://cloud.githubusercontent.com/assets/2151644/13838257/84e499b8-ec4d-11e5-9def-adade18a1d4f.png)


4. 加入以下配置：
```shell
JHS_ROOT=http://your-http-static-file-server-ip:port #你的静态文件服务地址，使用 ; 来分割多层，实现文件继承
JHS_SILENCE_LOG=true #关闭日志打印，提升访问速度
```
![image](https://cloud.githubusercontent.com/assets/2151644/13838345/2db27984-ec4e-11e5-95d3-573f9ad18746.png)


5. 点击左上角RESTART，容器重启后看到网站
![image](https://cloud.githubusercontent.com/assets/2151644/13838369/5b345292-ec4e-11e5-8496-1663f9ea38f8.png)
> PS: 这里JHS是代理了本地的静态文件服务器。从而提供了es7代码编译、sass代码编译、less代码编译的功能
> 目前sass编译享有JHS系统的继承功能，在多层ROOT中，你可以直接import子目录的文件