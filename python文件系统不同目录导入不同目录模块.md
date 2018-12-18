
***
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

`sys.path`输出为：<br>
> ['/home/steven/Test/python_package_dir/mypackage/sub1', '/home/steven/Project/server_pad/ViennaCL/code/clCaffe/python', '/opt/movidius/caffe/python', '/home/steven/Project/VP/video_prediction', '/home/steven/Project/VP/visual_mpc', '/home/steven/Test/python_package_dir/mypackage/sub1/~/Project/iQA/nima/image-quality-assessment', '/usr/lib/python35.zip', '/usr/lib/python3.5', '/usr/lib/python3.5/plat-x86_64-linux-gnu', '/usr/lib/python3.5/lib-dynload', '/home/steven/.local/lib/python3.5/site-packages', '/usr/local/lib/python3.5/dist-packages', '/usr/local/lib/python3.5/dist-packages/lockfile-0.12.2-py3.5.egg', '/usr/local/lib/python3.5/dist-packages/cffi-1.11.5-py3.5-linux-x86_64.egg', '/usr/local/lib/python3.5/dist-packages/Cython-0.29-py3.5-linux-x86_64.egg', '/usr/local/lib/python3.5/dist-packages/glfw-1.7.0-py3.5.egg', '/usr/local/lib/python3.5/dist-packages/pycparser-2.19-py3.5.egg', '/usr/local/lib/python3.5/dist-packages/PyOpenGL-3.1.3b2-py3.5.egg', '/home/steven/mujoco-py', '/usr/lib/python3/dist-packages',**'../'**] 

<br>
可见最后`sys.path`加入的是相对路径<br>

### 导入同级目录
`sys.path.append('../sub2')`<br>
`import test2`<br>

结果同上，在`sub1`子目录下正常运行，在`..`上级目录中出错。<br>

## ### 若将`'../sub2'`改为`'./sub2'`即与当前目录对应，则正常运行。<br>
## **说明`sys.path.append()`是影响终端当前工作路径，所以，若直接添加模块所在文件夹的绝对路径，则在任何终端当前路径下均可成功运行**
（亲测成功）