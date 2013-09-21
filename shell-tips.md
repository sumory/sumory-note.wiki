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