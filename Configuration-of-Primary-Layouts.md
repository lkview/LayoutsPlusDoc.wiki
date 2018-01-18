The following are the "Primary Layouts", which refer to the overall look of the product presentation. Within a Primary Layout, there is the ability to select and configure SKU and price presentation.

The Primary Layouts available so far are:

[ImageAboveName](#imageabovename)  
[NameWrapAroundImage](#namewraparoundimage)  
[NameAndDescWrapAroundImage](#nameanddescwraparoundimage)  
[NameAndDescWrapAroundImage_v2](#nameanddescwraparoundimage_v2)  
[NameAboveImageOnLeft](#nameaboveimageonleft)  
[AdditionalImagesPlusText](#additionalimagesplustext)  
[None](#none)

## *ImageAboveName*
This layout displays:
* product image
* product name
* SKU number
* price (either simple or superior)


**Example #1: _Image Above Name_ with _simple_ price format**
<img src="http://app.catalog-on-demand.com/images/linden_layouts/linden-image-over-prodname-simple-price.PNG" width="600">


In order to support this layout, the variable.csv file must contain all of the parameter labels shown in this sample csv. The values (to the right of the comma) are the defaults.

Sample csv:

    ImageDesc_LType,ImageAboveName
    FontFamily,HelveticaNeue
    MaxImageHeight,0.5
    MaxNameHeight,0.45
    StyleProdName,none
    NameLRMg,0.1
    NameFontSize,9
    NameLeading,10.8
    DescFontSize,9
    DescLeading,10.8
    MaxDescHeight,1.0


## *NameWrapAroundImage*
This layout displays:
* Product name, wrapped around the product image
* SKU number
* Price (either simple or superior)

**Example #1: _Name Wrap Around Image_ with _superior_ price format**
<img src="http://app.catalog-on-demand.com/images/linden_layouts/linden-prodname-wrap-image-superior-price.PNG" width="600">

In order to support this layout, the variable.csv file must contain all of the parameter labels shown below. The values (to the right of the comma) are the defaults.

    ImageDesc_LType,NameWrapAroundImage
    FontFamily,HelveticaNeue
    StyleProdName,none
    MaxImageHeight,0.5
    MaxImageWidth,1.4
    NameLRMg,0.1
    NameFontSize,9
    NameLeading,10.8

## *NameAndDescWrapAroundImage*
This layout displays:
* Product name and description, wrapped around the product image
* Any of the sub-layouts will appear below the description

**Example #1: _Name and description wrap Around image_ with _Table-A_ sub-layout**
<img src="http://app.catalog-on-demand.com/images/layoutsplus/NameAndDescWrapAroundImage-table.PNG" width="600">

In order to support this layout, the variable.csv file must contain all of the parameter labels shown below. The values (to the right of the comma) are the defaults.

    ImageDesc_LType,NameAndDescWrapAroundImage
    FontFamily,HelveticaNeue
    StyleProdName,none
    MaxImageHeight,0.5
    MaxImageWidth,1.4
    NameLRMg,0.1
    NameFontSize,9
    NameLeading,10.8
    DescFontSize,9
    DescLeading,10.8
    MaxDescHeight,1.0


## *NameAndDescWrapAroundImage_v2*
**IMPORTANT: This has not yet been tested with mfr logo!**

This layout displays:
* Manufacturer logo, product name, and description
* Manufacturer logo appears above the product name on the left if the manufacturer name exists for that product
* Product name and and description are wrapped around the product image
* Any of the sub-layouts will appear below the description

**Example #1: _Name and description wrap Around image_ with _Table-A_ sub-layout**
<img src="http://app.catalog-on-demand.com/images/layoutsplus/NameAndDescWrapAroundImage-table.PNG" width="600">

In order to support this layout, the variable.csv file must contain all of the parameter labels shown below. The values (to the right of the comma) are example values.

    ImageDesc_LType,NameAndDescWrapAroundImage_v2
    FontFamily,HelveticaNeue
    StyleProdName,none
    MaxImageHeight,0.5
    MaxImageWidth,1.4
    NameFontSize,9
    NameLeading,10.8
    DescFontSize,9
    DescLeading,10.8

Advanced settings (if left out of the csv, you'll be ok ... the defaults will kick in)

    MaxDescHeight,1.3
    FixedProdStuffHeight,1.4
    RuleAboveName,1.0
    PointsAfterName,5
    NameLRMg,0.1
    MaxMfrLogoHeight,0.5


## *NameAboveImageOnLeft*

This layout displays:
* *Left side:* Product name above the image
* *Right side:* Description above either (a) the SKU/item info; or (b)&nbsp;a SKU table

**Example #1: _Name above image on left_ with _single SKU_**
<img src="http://app.catalog-on-demand.com/images/layoutsplus/NameAboveImageOnLeft-singlesku.PNG" width="600">

<hr>

**Example #2: _Name above image on left_ with _table_**
<img src="http://app.catalog-on-demand.com/images/layoutsplus/NameAboveImageOnLeft-table.PNG" width="600">

In order to support this layout, the variable.csv file must contain all of the parameter labels shown in this sample csv. The values (to the right of the comma) are the defaults.

Sample csv:

    ImageDesc_LType,NameAboveImageOnLeft
    LayoutWidth,7.3
    FontFamily,HelveticaNeue
    MaxImageHeight,0.5
    MaxImageWidth,1.4
    StyleProdName,none
    NameLRMg,0.1
    NameFontSize,9
    NameLeading,10.8
    DescFontSize,9
    DescLeading,10.8
    MaxDescHeight,1.0

## AdditionalImagesPlusText

This layout displays:
* *Top left:* Product image
* *Top right:*
  * Product name above
  * Bullets below —  split evenly into two columns
* *Middle:* Header and additional images, if more than one image exists for that product.
  * The header and the space allocated to the images is suppressed if there are no images other than the main product image.
  * Parameter to set number of images (see below)
* *Bottom:* Text from a specified attribute field. If the field does not exist or is null, the header and text are suppressed.

**Example #1: _abc_**
<img src="http://app.catalog-on-demand.com/images/layoutsplus/AdditionalImagesPlusText.PNG" width="600">

In order to support this layout, the variable.csv file must contain all of the parameter labels shown in this sample csv. The values (to the right of the comma) are the defaults.

Sample csv:

    ImageDesc_LType,AdditionalImagesPlusText
    LayoutWidth,7.3
    FontFamily,HelveticaNeue
    MaxImageHeight,0.5
    MaxImageWidth,1.4
    StyleProdName,none
    NameLRMg,0.1
    NameFontSize,9
    NameLeading,10.8
    DescFontSize,9
    DescLeading,10.8
    MaxDescHeight,1.0
    ... more to be written



## *None*
Use this if you **do not** need the layout features of LayoutsPlus, but you **do** need the preliminary processing features of LayoutsPlus. For example, you would use this if you simply want the [text replacement functionality](#replacementsdesc).
Sample csv:

    ImageDesc_LType,None
    ReplacementsDesc,cool stuff#$#hot stuff#$$#<h2>Product Description</h2>#$#


# Parameter definitions

#### ImageDesc_LType
The options are:
* [ImageAboveName](#imageabovename)
* [NameWrapAroundImage](#namewraparoundimage)
* [NameAndDescWrapAroundImage](#nameanddescwraparoundimage)
* [NameAboveImageOnLeft](#nameaboveimageonleft)

#### FontFamily
The choices are:
* HelveticaNeue (default)
* HelveticaNeueCondensed
* MyriadPro
* ProximaNova
* Arial

#### StyleProdName
The choices are:
* none — No style will be applied to the product name
* bold — This will cause the product name to appear bold

#### SKU_LType
[See Configuration of SKU/Price Sub-layouts](../wiki/Configuration-of-SKU-Price-Sub-layouts)

#### MaxImageHeight
This is the maximum height of the images in inches. It is also the height of the image box, even if the image is not this tall. (Default is 0.5)

#### MaxImageWidth
This is the maximum width of the product image in inches. (Default is 1.4)

#### MaxMfrLogoHeight
This is the maximum height of the manufacturer logo in inches. If left out of the csv (or if set to false) the manufacturer logo is suppressed. This parameter applies only if there is a manufacturer logo. If no logo, it does nothing.

#### MaxNameHeight
This is the maximum height of the product name in inches. If the text wraps beyond this height, it will be truncated with the ellipsis (...). (Default is 0.45)

#### NameLRMg
The left & right margin of the product name in inches. (Default is 0.1)

#### NameFontSize
The font size of the product name in points. This can be a decimal number. (Default is 9)

#### NameLeading
The leading of the product name in points. This can be a decimal number. (Default is 10.8)

#### RuleAboveName
This is the weight of the horizontal rule appearing above the product layout in points. A typical value is 1.0. If set to 0, or if left out of the csv, no horizontal rule will appear.

#### PointsAfterName
This is the space between the product name and the description in points.  

#### ImageDesc_LType
The value must be set to _NameWrapAroundImage_

#### LayoutWidth
This is the width of the layout in inches. Only full width layouts are supported at this time. (Default is 7.3)

#### MaxImageWidth
This is the maximum width of the product image in inches. (Default is 1.4)

#### DescFontSize
Font size of the description in points. This can be a decimal number. (Default is 9)

#### DescLeading
The leading of the product description in points. This can be a decimal number. (Default is 10.8)

#### MaxDescHeight
This is the maximum height of the product description in inches. If the text wraps beyond this height, it will be truncated with the ellipsis (...).  
Note: If this parameter is not included in the csv, truncation is disabled.

#### FixedProdStuffHeight
Use this parameter if you want a fixed height given to everything above the SKU info (all product elements). If this parameter is not included in the csv, there is no fixed height.

#### ReplacementsDesc
This allows text replacements in the product description. There is one row for each "find" and "replace" pair. Rows are separated by #$$#. The properties are separated by #$#. Here is an example:

    ReplacementsDesc,widget#$#thing#$$#<h1>Product Features</h1>#$##$$#<h2>Product Description</h2>#$#
This will result in the following:

    "widget" is replaced by "thing"
    "<h1>Product Features</h1>" is replaced by nothing (it is stripped out)
    "<h2>Product Description</h2>" is replaced by nothing (it is stripped out)
