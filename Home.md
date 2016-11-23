# Python基础学习
## OS模块总结
Python os模块提供了访问操作系统服务的功能。
常用函数：

os.sep() 
取代操作系统特定的路径分隔符。
os.getcwd() 
获得当前工作目录，即当前Python脚本工作的目录路径。
os.listdir(path) 
以列表的形式返回指定目录下的所有文件和目录名。
os.mkdir(path,mode) 
在path路径下创建一个目录，并指定文件夹类型。
os.rmdir(path) 
删除path路径对应的目录。
os.chdir(path) 
改变当前目录，到指定目录中。
os.remove(path) 
删除一个文件。
os.rename(“原文件名”, “修改后的文件名”) 
修改文件名。
os.system(command) 
os.system(‘dir’)#可以运行shell命令。 
os.system(‘cmd’) #也可以启动dos。
os.path.split(path) 
函数返回一个路径的目录名和文件名
os.path.isfile()和os.path.isdir() 
分别检验给出的路径是一个文件还是目录。
os.path.exists(path) 
用来检验给出的路径是否真地存在.
os.path.getsize(name) 
获得文件大小，如果name是目录返回0L
