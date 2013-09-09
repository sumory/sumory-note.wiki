杀进程
```
#!/bin/bash
kill `ps -ef | grep hudson.war | grep -v grep | awk '{ print $2 }'`
```

查找文件
```
find . -maxdepth 1 -name "@*" 
```

查看文件大小
```
du -h git --max-depth=1|sort -n
```

nohup运行
```
nohup ./<script_name> >/dev/null 2>&1 &
同时，可以通过：ps axl | grep <script_name>来监视程序是否在仍后台运行
```


`awk`执行命令
```
awk '{count++;print count" "$1;cmd="bitcoind addnode "$1" onetry";cmd|getline;}' ip2.txt
```