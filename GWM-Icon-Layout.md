The **GWM Icon Layout** is a system for specifying different icon sizes on the same surface (or in a single image file). GWM defines the following "entries" in an icon surface:

* Entry 0: 16x16
* Entry 1: 24x24
* Entry 2: 32x32
* Entry 3: 48x48
* Entry 4: 64x64

The surface is then layed out such that the top-left corner contains the 16x16 icon (entry 0), and all subsequent entries are directly to the right of it. The width of the surface defines how many entries there are. So for example, if there are only 2 entries (16x16 and 24x24), the surface has a width of 40 (16+24). An application which needs to display an icon will choose the appropriate size from the icon surface, and if not available, will scale the the closest matching entry to the appropriate size.