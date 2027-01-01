
> see also: [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Display/Containing_block#identifying_the_containing_block)

元素的位置与大小通常受到它们的containing block的影响。
![[Containing Block 2027-01-01 10.31.42.excalidraw|792]]

一般情况下，element的containing block是*最近的**block-level parent element**的**content box**或者padding box*。




**一个element的containing block完全取决于它的`position`属性。**

1. `position: static | relative | sticky;`
![[Containing Block 2027-01-01 18.40.19.excalidraw|680]]


2. `position: absolute;`
![[Containing Block 2027-01-01 22.36.39.excalidraw|579]]



3. `position: fixed`
![[Containing Block 2027-01-01 22.56.44.excalidraw|631]]



4. [`absolute`与`fixed`的其他情况](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Display/Containing_block#identifying_the_containing_block)


`<html>`位于initial containing block中，该block的尺寸与viewport尺寸相同