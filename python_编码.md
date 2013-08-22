***

> 在系统变量加入PYTHONIOENCODING，值填写utf-8

```
# -*- coding: utf-8 -*- 

# windows下需要gbk显示（'中文'.decode('utf-8').encode('gbk'),设置环境变量后不需要再如此显示中文）

print '中文'
print '看看直接有没有问题乱码'
```

sublime text2里ctrl+b正常显示中文