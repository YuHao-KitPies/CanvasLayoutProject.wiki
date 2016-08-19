#Welcome to the CanvasLayoutProject wiki!

##Description:<br/>
The canvas layout project is a project witch for handling multiple device screen size and density. You can use the canvas layout in your java code or in your xml hierarchy as other layout widget. It will be very simply to create a complex combine UI widget when you work with the canvas layout. There's no limit but your imagination.

##How does it works.
####Let's explain several term first. 
######Design drawing:
The design drawing is the UI looks you want your combine widgets to be.
######Physics window(Stretch window):
The available space for your combine widget is a rectangle area. It's the physics window. The physics window is named stretch window too.
######Virtual window:
The virtual window is a scaled fixed aspect ratio rectangle of the design drawing. The virtual window is fit and inside the physics window. The physics window's width or height will be the limit size for the virtual window.
####The core principle.
The core principle for handling multiple screen size and screen density is: The size and density is various, but the scaling is constant.
####More terms.
<p>We assume that the design diagram's width is <b>Wd</b> with unit pixel and it's height is <b>Hd</b> with unit pixel.
The physics window's width is <b>Wp</b> with unit pixel and it's height is <b>Hp</b> with unit pixel. How we get the virtual window's size?</p>
<p>Assume <b>Wp</b> divided by <b>Wd</b> is <b>Ssx</b> and <b>Hp</b> divided by <b>Hd</b> is <b>Ssy</b>. The minimum value decide the scaling of the virtual window to the design diagram. Two more variables, <b>Svx</b> and <b>Svy</b>. They all are equal to the minimum value. <b>Svx</b> represent the scaling of the virtual window to the design diagram in x-axis. <b>Svy</b> represent the scaling of the virtual window to the design diagram in y-axis.</p>
<p>So the virtual window's width is the result of <b>Svx</b> multiply by <b>Wd</b> and the virtual window's height is the result of <b>Svy</b> multiply by <b>Hd</b>.</p>








