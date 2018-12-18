参考链接：[python 引用其他目录的文件](https://blog.csdn.net/u012869752/article/details/71192859) <br>
# 方法一：
## 1、引用当前同目录文件 <br>
直接将.py文件名导入即可<br>
## 2、导入当前子目录模块 <br>
`import sub2.test2` 子目录名加模块文件名即可<br>
## 3、导入上级目录/同级子目录中文件 <br>
`import sys` <br>
`sys.path.append('../')` <br>
例如：
### 导入上级目录<br>
`import sys`<br>
`sys.path.append('../')`<br>
`import mtest` <br>
但要注意这种方法的终端运行路径，因为`sys.path`中加的路径是相对路径`'../'`,这个将入进的path受终端路径影响，此时必须`cd`到`sub1`目录下运行。<br>
输出结果为正常运行：<br>
> steven@:~/Test/python_package_dir/mypackage/sub1$python test1.py <br>
> test2 <br>
> run mtest <br>

否则，在上一级中运行的话，就会报错：<br>

> steven@:~/Test/python_package_dir/mypackage$python sub1/test1.py <br>
> Traceback (most recent call last):  <br>
>   File "sub1/test1.py", line 6, in <module>  <br>
>     import mtest<br>
> ImportError: No module named 'mtest'  <br>





