# None
Set SKU_LType to None if you do not want any SKU-level info to appear below the product level information.
If you do not have SKU_LType in your csv, its value defaults to None.
If you want to explicitly set this parameter, you need the following in your csv:

    SKU_LType,None


# Sub-layout "A"
Features:
* SKU number on the left
* Price on the right

Options:
* Price can be any of the [StylePrice](../wiki/Configuration-of-SKU-Price-Sub-layouts) options

**Example #1: Sub-layout A**
<img src="http://app.catalog-on-demand.com/images/layoutsplus/sub-layout-a.PNG" width="600">

You need these parameters in your csv:

    SKU_LType,A
    SKUPriceLRMg,0
    SKUWidth,0.8
    PriceWidth,0.8
    SKUFontSize,9
    PriceFontSize,9
    Currency,$
    SpaceCurrency,false
    PriceFormat,"#,###.##"
    PriceColor,FF0000
    TextBeforeItemNum,Part #
    StyleItemNumber,bold
    StylePrice,simple

# Sub-layout "B"
Features:
* Shopping cart icon on the left — linked to the corresponding product page on the e-commerce site
* SKU number in the middle
* Price on the right

Options:
* Price can be any of the [StylePrice](../wiki/Configuration-of-SKU-Price-Sub-layouts) options

You need these parameters in your csv:

    SKU_LType,B
    Other parameters are the same as Layout A

# Sub-layout "Table"
Features:
* SKU table, one row per SKU
* Uses column hide/show settings from the configuration
* Uses column size settings from the configuration

You need these parameters in your csv:

    SKU_LType,Table
    TableHeaderFontSize,8  
    TableHeaderLeading,9  
    TableDataFontSize,8  

# Sub-layout "Table-A" (legacy only - use Table-B)
Features:
* SKU table, one row per SKU
* Control font color and background color per data cells
* Control relative column width
* Does NOT use these settings from the UI:
  * Column hide/show settings
  * Column sizing settings

**Example #1: Sub-layout Table-A**
<img src="http://app.catalog-on-demand.com/images/layoutsplus/table-a.PNG" width="600">


You need these parameters in your csv:
```
    SKU_LType,Table-A  
    TableHeaderFontSize,8  
    TableHeaderLeading,9  
    TableDataFontSize,8  
    CustomTable,Widget No.#$#_ItemNum#$#25#$#left#$#FFFF00#$#FFFFFF#$$#Colour#$#Color#$#50#$#left#$#000000#$#FFFFFF#$$#Biomass#$#Weight#$#25#$#center#$#00ffff#$#FFFFFF
    AdditionalAttrMap,pprofit_sale#$#_Sale#$$#xyz#$#_xyz
```

# Sub-layout "Table-B"
Table-B handles both variable columns and specified columns.

Table-B should work for anything currently handled by "Table" and "Table-A". However, more testing is required before we know if that is true.

Features:
* SKU table, one row per SKU
* Control header font size & leading
* Control top & bottom margin
* Control left & right indentation
* Alternate row shading (optional)
* Bottom border on data row (optional) (not intended to be used with row shading)
* Option to suppress the table header (such as for Ingram Micro catalog)
* Option to suppress the SKU number
* Support for item images
* Support for price formatting and currency symbol
* For variable columns, it works the same as "Table":
  * Control data font size
  * Uses column hide/show settings from the configuration
  * Uses column size settings from the configuration

* For specified columns, it works similarly, but not the same as "Table-A":
  * Control font color and background color per data cells
  * Control absolute column width (not relative column width)
  * Control alignment
  * Control left margin and right margin

You need these parameters in your csv:
```
    SKU_LType,Table-B
    TableHeaderFontSize,10
    TableHeaderLeading,11.5
    TableDataFontSize,10
    TableTopMargin,0.15
    TableBottomMargin,0.5
    TableLeftIndent,0.0
    TableRightIndent,0.0
    TableApplyRowShading,true
    TableRowBottomBorder,None
    TableVariableColumns,false
    HideSKUNumber,false
    ShowItemImage,false
    MaxItemImageHeight,0.5
    MaxItemImageWidth,0.5
    CustomTable,Test Price#$#Base Price#$#0.65#$#0.0#$#0.1#$#right#$#FF0000#$#none#$$#
```


# Parameter definitions for all sub-layouts

#### SKUWidth
The width of the box containing the SKU number, in inches. The SKU number is left-aligned. (Default is 0.8)

#### PriceWidth
The width of the box containing the price, in inches. The price is right-aligned. (Default is 0.8) (This applies to stand-alone prices only - not prices in tables.)

#### SKUPriceLRMg
The margin on both the left and right side, in inches. (Default is 0.1)

#### SKUFontSize
Font size of the SKU number. (Default is 9) (This applies to stand-alone prices only - not prices in tables.)

#### PriceFontSize
Font size of the price. (Default is 9) (This applies to stand-alone prices only - not prices in tables.)

#### Currency
Currency symbol (Default is $)

#### SpaceCurrency
If there should be a space after the currency symbol and before the price, this value must be true. (Default is false)

#### PriceFormat
Default is "#,###.##"
**IMPORTANT: Be sure to put quotes around the desired format string.** This is necessary because the format string contains commas, which are delimiters in a CSV file.
The [choices](http://www.thefinancials.com/Default.aspx?SubSectionID=curformat) are:

    "#,###.##"
    "#.###,##"
    "# ###.##"
    "# ###,##"
    "#'###.##"
    "#,##,###.##"
    "#.###"
    "#,###.###"

#### PriceColor
Express as RGB hex. Default is FF0000. (This applies to stand-alone prices only - not prices in tables.)

#### PriceLabel
The label of the price column that appears in the table header. The default for this value is false. This means that built-in price processing will kick in if this value is not set. If this value is set, then an item attribute is created from the price, and the built-in price is set to null. (This applies to tables only. There is no label for stand-alone prices.) The following is an example of settings if you want a price attribute to be generated:
```
PriceLabel,Preis
Currency,€
SpaceCurrency,false
PriceFormat,"#.###,##"
```

#### TextBeforeItemNum
Any text you want to appear before the item number (SKU number), such as _Part #_. Default is null.

#### StyleItemNumber
The choices are:
* none — No style will be applied to the item number
* bold — This will cause the item number to appear bold

#### StylePrice
The choices are:
* Simple — The symbol, left side of the price, and right side of the price are all the same size
* Simple-bold —  Same as Simple, except the symbol and price (both left and right sides) are bolded
* Superior — The symbol and the right side are half size, and top aligned

#### TableTopMargin
Enter a decimal number (e.g., 1.0). 0.0 is ok
The units are inches.

#### TableBottomMargin
Enter a decimal number (e.g., 0.5). 0.0 is ok
The units are inches.

#### TableLeftIndent
Enter a decimal number (e.g., 1.0). 0.0 is ok
The units are inches.

#### TableRightIndent
Enter a decimal number (e.g., 1.0). 0.0 is ok
The units are inches.

#### TableApplyRowShading
Must enter either _true_ or _false_ (lower case required!). The color is taken from the color palette of the configuration.

#### TableRowBottomBorder
Must enter either _none_ (case insensitive) or a decimal number (e.g., 0.5). The units are points.

#### TableVariableColumns
Set to false if there are no variable columns in the table. Default is true.

#### TableHideSKUNumber
Set to true to suppress the SKU number from the variable columns. Default is false.

#### ShowItemImage,false
Set to true to display the item image as one of the variable columns. Default is false. This setting has no effect if there is no item image. Notes:
* The name of the attribute is fixed at "img99". By default, this is what will appear in the table header for the image column.
* As with any other attribute label, you can change this in your configuration. Go to Layout Options > SKU Table > Column Setup. Set the Column width as "Fixed". Enter a Column width that is the same as (or larger than) MaxItemImageWidth.
* If you do not want any heading at all for the image in your item table, enter ```&nbsp;``` in the Substitution field.

#### MaxItemImageHeight,0.5
Enter a decimal number greater than 0.1 (e.g., 0.5).
The units are inches. The resolution is 150 dpi for non press-ready publications; 300 dpi for press-ready.

#### MaxItemImageWidth,0.5
Enter a decimal number greater than 0.1 (e.g., 0.5).
The units are inches. The resolution is 150 dpi for non press-ready publications; 300 dpi for press-ready.

#### CustomTable (Table-A) (retired)
This specifies the properties of the table. There is one row for each table column. Rows are separated by #$$#. The properties are separated by #$#. Here is an example:
```
    CustomTable,Part No.#$#_ItemNum#$#25#$#left#$#FFFF00#$#FFFFFF#$$#Colour#$#Color#$#50#$#left#$#000000#$#FFFFFF#$$#Biomass#$#Weight#$#25#$#center#$#00ffff#$#FFFFFF
```
1. **Column label** — The label that will appear for that column in the table header.  
1. **Attribute name** — The name of the attribute as it comes from the database.  
1. **Column width** — The percentage width of the column. The percentages for all columns must add up to 100.  
1. **Data cell alignment** — The alignment of the data cell. Must be *left*, *right*, or *center*.  
1. **Data cell font color** — The RGB hex value of the color of the font that appears in the data cell.  
1. **Data cell background color** — The RGB hex value of the color of the background of the data cell.  

#### CustomTable (Table-B)
The CustomTable attribute is only for the specified columns.  There is one row for each table column. Rows are separated by #$$#. The properties are separated by #$#. Here is an example:
```
    CustomTable,Test Price#$#Base Price#$#0.65#$#0.0#$#0.1#$#right#$#FF0000#$#D4FE3E#$$#
```
1. **Column label** — The label that will appear for that column in the table header.  
1. **Attribute name** — The name of the attribute as it comes from the database.  
1. **Column width** — The width of the column in inches.
1. **Column left margin** — The left margin of the column in inches.  
1. **Column right margin** — The right margin of the column in inches.  
1. **Data cell alignment** — The alignment of the data cell. Must be *left*, *right*, or *center*. NOTE: If the header alignment needs to be different than the data alignment (such as for price columns), then enter both alignment values, separated by the hyphen (e.g., center-right).
1. **Data cell font color** — The RGB hex value of the color of the font that appears in the data cell.  
1. **Data cell background color** — The RGB hex value of the color of the background of the data cell. Enter _none_ for no background color.

#### AdditionalAttrMap
(not yet implemented) This is to convert "additional attributes" (which come from FJF files) into regular item attributes so that they can be used in the HTML table. This value consists of rows of two values. Each row requires:  
1. **Additional attribute name** — e.g., ```pprofit_sale```  
1. **Regular attribute name** — e.g., ```_Sale```  

Rows are separated by #$$#. The values are separated by #$#. An example value is:

    pprofit_sale#$#_Sale#$$#xyz#$#_xyz
