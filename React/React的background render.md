See Also：[https://web.dev/articles/optimize-long-tasks?utm_source=devtools&utm_campaign=stable](https://web.dev/articles/optimize-long-tasks?utm_source=devtools&utm_campaign=stable)


![[React的background render 2026-12-05 13.09.14.excalidraw|1007]]

React中，在action之外、直接由`setState()`，`dispatchReducer()`等触发的render为**blocking render**，该render(React render)以及commit(React commit)在一个完整的browser task内，_因此如果render耗时较长那么很可能引起卡顿，**浏览器无法及时响应render期间的ui event。**_

而对于由`startTransition()`, `useDeferredValue()`触发的background render，React将某些component的render以**单独的Task** schedule至event queue中，这样当component render结束之后，browser有机会处理其他更高优先级的ui event。处理结束之后再重新开始render（而不是从上一次中断的地方继续开始）。

![[React的background render 2026-12-05 13.10.32.excalidraw|843]]
