 - rsync
```
#运行这个命令以后，foo bar 这两个文件夹的内容就递归神同步了，内容没有变化的文件不会被同步，bar 里多余的文件会删除
#可以支持在后台默默运行或者在本地和远程机器上做同步
rsync -rc --delete foo/. bar/. 
```
 - date
```
date --date="1 hours ago" +%Y.%m.%d.%H
```

 - 杀进程
```
#!/bin/bash
kill `ps -ef | grep hudson.war | grep -v grep | awk '{ print $2 }'`
```

 - 查找文件
```
find . -maxdepth 1 -name "@*" 
```

 - 查看文件大小
```
du -h git --max-depth=1|sort -n
```

 - nohup运行
```
nohup ./<script_name> >/dev/null 2>&1 &
同时，可以通过：ps axl | grep <script_name>来监视程序是否在仍后台运行
```


 - `awk`执行命令
```
awk '{count++;print count" "$1;cmd="bitcoind addnode "$1" onetry";cmd|getline;}' ip2.txt
```


 - 当前目录下每个文本文件的第1-3列内容，输入到上层文件夹的同名文件
```
ls *.txt | xargs -i -n 1 sh -c "cut -f 1-3 {} > ../{}"
```

 - 生成序列
```
for i in `seq 1 5`; do echo $i; done
```

 - 查找目录下大文件
```
du -sk * .??* | sort -rn | head
```

 - lsof
```
lsof是linux最常用的命令之一，通常的输出格式为：
 
引用
COMMAND     PID   USER   FD      TYPE     DEVICE     SIZE       NODE NAME
 
常见包括如下几个字段：更多的可见manual。
> COMMAND
默认以9个字符长度显示的命令名称。可使用+c参数指定显示的宽度，若+c后跟的参数为零，则显示命令的全名
> PID：进程的ID号
> PPID
父进程的IP号，默认不显示，当使用-R参数可打开。
> PGID
进程组的ID编号，默认也不会显示，当使用-g参数时可打开。
> USER
命令的执行UID或系统中登陆的用户名称。默认显示为用户名，当使用-l参数时，可显示UID。
> FD
是文件的File Descriptor number  

lsof -i #用以显示符合条件的进程情况，语法: lsof -i[46] [protocol][@hostname|hostaddr][:service|port]
lsof -i :22 #查看22端口

lsof -p 1 #看进程号为1的进程打开了哪些文件

lsof +d /home/oracle #依照文件夹/home/oracle来搜寻，但不会打开子目录，用来显示目录下被进程开启的文件
```