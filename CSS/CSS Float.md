float元素会浮在其父元素的左侧或右侧。并使**其他元素的inline内容**环绕这个float。
![[CSS Float 2026-12-20 23.01.15.excalidraw]]
创建Blocking Format Context的元素会包含内部的float元素，未创建的则不会包含float元素：
![[CSS Float 2026-12-22 08.22.48.excalidraw|1120]]
所以，如果没有创建blocking format context的父元素仅包含float元素时，父元素的高度为0。

`position: absolute`以及`float`元素的区别：
- absolute元素从默认的web布局流程中移除，它的位置不会被其他元素影响也不会影响其他元素的位置。
- float元素**未完全从web布局流程中移除**，仍然会影响其他元素的inline内容。