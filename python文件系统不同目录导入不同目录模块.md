参考链接：[python 引用其他目录的文件](https://blog.csdn.net/u012869752/article/details/71192859) <br>
# 方法一：
## 1、引用当前同目录文件 <br>
直接将.py文件名导入即可<br>
## 2、导入当前子目录模块 <br>
`import sub2.test2` 子目录名加模块文件名即可<br>
## 3、导入上级目录/同级子目录中文件 <br>
`import sys <br>
sys.path.append('../')` <br>
例如：
### 导入上级目录<br>
`import sys   
# 上级目录文件    
sys.path.append('../')    
import mtest    
`


