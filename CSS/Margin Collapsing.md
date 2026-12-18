在**垂直方向**上，元素的`margin-top`与`margin-bottom`可能会发生collapsing。最终collapsing元素间的距离为两个margin中较大的那一个。

1. 相邻两个sibling元素的top与bottom的margin会发生collapsing：
	![[Margin Collapsing 2026-12-19 01.07.53.excalidraw|939]]

2. 父元素与子元素间会发生collapsing
	如果在父元素的`margin-top`与子元素的`margin-top`间**没有border，padding，inline以及blocking formatting context的建立，或者clear的元素**，那么两个`margin-top`会发生collapsing。
	![[Margin Collapsing 2026-12-19 01.37.30.excalidraw|1101]]
	同样，对于父子元素的`margin-bottom`，除了以上情况外，若指定了父元素的`height`或`min-height`，也会发生collapsing（此时子元素的`margin-bottom`不会**对与父元素同级的其他元素**起作用，仅父元素自身的`margin-bottom`起作用）。

	即使父元素无`margin-top`或`margin-bottom`也会发生collapsing,此时子元素的margin位于父元素外，**并影响与父元素同级的其他元素。**


> 创建新的Blocking Formatting Context会避免margin collapsing.