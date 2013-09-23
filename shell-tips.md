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
lsof -i #用以显示符合条件的进程情况，语法: lsof -i[46] [protocol][@hostname|hostaddr][:service|port]
lsof -i :22 #查看22端口

lsof -p 1 #看进程号为1的进程打开了哪些文件

lsof +d /home/oracle #依照文件夹/home/oracle来搜寻，但不会打开子目录，用来显示目录下被进程开启的文件
```