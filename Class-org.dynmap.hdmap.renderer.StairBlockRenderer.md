The StairBlockRender class defines a renderer for rendering standard stair blocks.  When used, it should be set to handle all metadata values for the given stair blocks.  The renderer handles all stair connection behaviors for corners, and all orientations (inverted and otherwise).

The render can select the textures to use for each surface of the stairs in one of two ways:
* For normal (non-TileEntity blocks), by the patch textures provided by the (one for the sides, on for the top, and one for the bottom faces)
* For TileEntity based blocks, by reading a specified field in the TileEntity and doing a map lookup to see which of the provided patch textures to use for all faces of the given block.

###Attributes
* *textureindex* - This optional parameter is used to specify the name of a TileEntity attribute defined for the block that contains a value (number or string) that can be used to select which patch textures to use for rendering the block.  