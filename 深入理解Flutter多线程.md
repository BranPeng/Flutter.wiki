`Flutter`默认是单线程任务处理的，如果不开启新的线程，任务默认在主线程中处理。

### 事件队列

和iOS应用很像，在`Dart`的线程中也存在事件循环和消息队列的概念，但在`Dart`中线程叫做`isolate`。应用程序启动后，开始执行`main`函数并运行`main isolate`。

每个`isolate`包含一个事件循环以及两个事件队列，`event loop`事件循环，以及`event queue`和`microtask queue`事件队列，`event`和`microtask`队列有点类似iOS的`source0`和`source1`。

*   event queue：负责处理I/O事件、绘制事件、手势事件、接收其他`isolate`消息等外部事件。
*   microtask queue：可以自己向`isolate`内部添加事件，事件的优先级比`event queue`高。

