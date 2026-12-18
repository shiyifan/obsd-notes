在**垂直方向**上，元素的`margin-top`与`margin-bottom`可能会发生collapsing。最终collapsing元素间的距离为两个margin中较大的那一个。


1. 相邻两个sibling元素的top与bottom的margin会发生collapsing：
![[Margin Collapsing 2026-12-19 01.07.53.excalidraw|939]]
## Parent and Descendants Collapsing
2. 父元素与子元素间会发生collapsing
	如果在父元素的`margin-top`与子元素的`margin-top`间没有border，padding，inline以及blocking formatting context的