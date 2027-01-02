ux> 注意：`z-index`属性用于设置**positioned element**的z轴顺序。对于non-positioned element无效。

在同一stacking context下，html element的z轴绘制顺序：
![[Stacking Context 2026-12-20 06.42.09.excalidraw|921]]

由于stacking context由某些元素创建，因此多个stacking context构成一棵类似于DOM的树：
![[Stacking Context 2026-12-20 07.49.24.excalidraw]]
在树中同层级中各stacking context的z轴顺序如下：
![[Stacking Context 2026-12-20 04.25.21.excalidraw|937]]
每个创建stacking context的element作为**一个整体**参与parent stacking context中的z轴绘制顺序。

