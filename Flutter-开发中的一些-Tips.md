学习Flutter也有一阵子了。闲着没事，用了公司一个已经凉凉的App设计图来练手。当然了接口不可能用的了，所以都是些死数据，实现效果可以说是很完美了（得到了设计的认可。。。）。当然自己也是边查边写，也借鉴了许多Github上优秀的Flutter项目。现在开源出来（附带设计图），供大家交流学习。希望多多Star、Fork支持，有问题可以Issue。附上链接：https://github.com/simplezhli/flutter_deer

本篇主要分享一下自己在此项目中遇到的问题及心得，希望对你有所帮助！

1.部件溢出

异常大致如下：
```
A RenderFlex overflowed by 22 pixels on the bottom.
```

导致的原因就是在水平或者垂直方向上的内容超过了父部件的大小。一般来说我们的页面不存在这样的问题，因为根据页面的设计，事先可以预料到是否超出。不过要注意到有输入法弹出的页面。比如我下面的这个例子：

![](https://github.com/BranPeng/Flutter/blob/master/FlutterTips/tips.png)