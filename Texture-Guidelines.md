# Introduction
This document defines the style guide for the Lord of the Rings Middle Earth Mod textures. Our goal with this Texture Styleguide is to achieve a coherent style that looks and feels like minecraft, therefor the following guidelines are based on those provided by [Blockbench](https://www.blockbench.net/wiki/guides/minecraft-style-guide/).
Minecrafts art style is based on simplicity, which can be listed as reason for almost all of the following guidelines.
The following style is centered around the 16x16x16 pixels per minecraft block and only few named exceptions are made. However we do intend to also provide texture packs with a 32x32x32 and a 64x64x64 resolution over the time. Those texture packs will, except for the resolution, also follow these guidelines.

| **Table of Contents** |
|:----------------------|
| [Introduction](#introduction) |
| [Modelling](#modelling) |
| [Texturing](#texturing) |

# Modelling

| Content |
|:------- |
| [Element Count](#element-count) |
| [Shape Depiction](#shape-depiction) |
| [UV Mapping](#uv-mapping) |
| [Mixels](#mixels) |
| [Size and Proportion](#size-and-proportion) |


The Model should describe the overall shape of an object.
## Element Count
Some objects will contain several elements to make them look more recognisable, like the Lectern for example with 3 Elements (the base, the leg and the slab) or the anvil that follows the same concept.
The goal should be to keep the element count low, while depicting the object accurately. However, don´t simplify the shape to much, as it still needs to be recognisable. Not everything should be a full block.

## Shape Depiction
Trying to depict slants and curves by using stairs should be avoided. In the case of a slant, rotating the element should be the prefered way (good examples for this are the lectern and the lever). However the usage of rotation should be well founded, for example trying to form curves by rotating elements, is not approved of. 

Spherical or cylindrical Objects can usually also be depeicted as a full block (Barrel, Pumpkin and Melon for example), without losing recognisability
When you need a round shape and it can not be depicted without that round shape (example would be hobbit windows and doors), than make sure to follow the [Lines and Shapes](#lines-and-shapes) guide.

## UV Mapping
By the UV Map it´s defined how a texture is applied to a model. Within minecraft a pixel in the texture always correlates to one pixel in the model, this is the only ratio we want to use as well, otherwise textures will look off. Blockbench offers helpful features to make sure of this.

## Mixels
Mixels are Elements of mixed resolution and are completely in violation of the minecraft art style. Mixels on models would be elements smaller than 1 pixel or overly inflated elements. They are to be avoided completely. If you really want to make a texture with a "higher" resolution, use a higher resolution and apply the texture for one of the higher resolution texture packs.

## Size and Proportion
Considering a Minecraft block of 16x16x16 pixels being a cubic meter, a pixel is roughly 6.25cm´s long. When creating Models try to use stick to this scale, but recognisability and functionality takes priority over being to scale.
>[!Note]
> An elf in average is taller than a human, the steve model is considered a human model. Making elves taller than steve would make it impossible for them  to walk through 2 Block tall doors. A hobbit, on the other hand, is only 60cm to 1.2m tall, aka around a block in size, which would also not really fit into the world well.


# Texturing

| Content |
|---------|
| [HSV](#hsv) |
| [Color Ramp and Palettes](#color-ramp-and-palettes) |
| [Lines and Shapes](#lines-and-shapes) |
| [Item Textures](#item-textures) |
| [Block Textures](#block-textures) |
| [Entity Textures](#entity-textures) |

The texture of an object adds the details to the shape defined by the model.
## HSV

## Color Ramp and Palettes

## Shading

## Lines and Shapes

## Item Textures

## Block Textures

## Entity Textures
