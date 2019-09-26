## 方法1
通过sys模块，在程序中添加，缺点是程序更改不方便

## 方法2
在`.bashrc`文件中修改`export PYTHONPATH=$PYTHONPATH`，例如 <br>
`export PYTHONPATH=$PYTHONPATH:~/Project/graduate_design/vp_based_control
`<br>

**注意：**添加的路径是包含所要导入的python文件夹的上一层文件夹<br>
即'....../vp_based_control/python_visual_mpc'，要导入的模块是`python_visual_mpc`