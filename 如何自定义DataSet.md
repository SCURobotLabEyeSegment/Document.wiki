# Pytorch如何自定义DataSet
参考网页：
https://www.jianshu.com/p/2d9927a70594
https://zhuanlan.zhihu.com/p/30385675
https://ptorch.com/news/215.html
## 一、引言
为什么要自定义DataSet？因为我们不可能一直使用Pytorch自带的数据集，要加载我们自己的数据集，就必须自定义DataSet。
## 二、如何自定义DataSet?
自定义的DataSet类需要继承自torch原本的DataSet类，并重写其中的三个函数
* __init__:用于处理输入的参数
* __len__:返回值是数据集的总长度、
* __getitem__：对于给定的数据序号，能够返回相应的数据
## 三、如何使用自定义的Dataset
