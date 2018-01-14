The following are the "Category Styles", which refer to the general look of each level of category headings (Note: Internally, we refer to categories as sections. This is a throwback to our early days. Most customers these days use the term "category".)

Within each Category Style, there is the ability to tweak the appearance of each level.

The Category Styles available so far are:
- [Generic-A](#generic-a) (based on _safetyskills_)
- [Generic-B](#generic-b) (based on _3mib_)

## Generic-A
(based on _safetyskills_)

This Category Style offers the following features:
- Overall
  - Font family selection (same choices as for LayoutsPlus)
- Level 1
  - Image header at top of page (replaces regular page header)
    - Different for left and right pages
    - If do not want image header, use short white image
  - Level 1 name header specifications:
    - Reverse type on fill background
    - Font size
    - Leading
    - Text & fill colors
    - Width
    - Height
    - Outside margin (header is aligned to outside of left & right pages)
    - Margin below
- Levels 2-4 — These specifications are separate for each level (Levels 2, 3 & 4):
  - Margin above
  - Font size & leading
  - Text color
  - Continued text content (e.g., "...continued")
  - Continued text font size
  - Continued text color

**Generic-A Category Style**
<img src="http://app.catalog-on-demand.com/images/layoutsplus-images/generic-a-example.PNG" width="600">

In order to support all four levels of the Generic-A category style, the categories.csv file must contain all of the parameter labels shown in this sample csv. The values (to the right of the comma) are the defaults.
```
LType,Generic-A
FontFamily,HelveticaNeue

// Page header image
PageHeaderImageLeft,http://app.catalog-on-demand.com/images/misc/safetyskills_left-header-150dpi.jpg
PageHeaderImageRight,http://app.catalog-on-demand.com/images/misc/safetyskills_right-header_150dpi.jpg

// category header (Level 1 category)
CategoryFontSize_L1,14.0
CategoryLeading_L1,12.0
CategoryTextColor_L1,FFFFFF
CategoryBackFillHeight_L1,0.25
CategoryBackFillWidth_L1,6.5
CategoryBackFillColor,A9A9A9
CategoryOutsideMargin_L1,0.5
CategoryMarginBelow_L1,0.25

// subcategory header (Level 2 category)
CategoryFontSize_L2,12.0
CategoryLeading_L2,14.4
CategoryTextColor_L2,DF2A25
CategoryContinuedText_L2, - continued
CategoryContinuedTextFontSize_L2,9.5
CategoryContinuedTextColor_L2,DF2A25
CategoryMarginAbove_L2,0.25

// subcategory header (Level 3 category)
CategoryFontSize_L3,10.0
CategoryLeading_L3,14.4
CategoryTextColor_L3,000000
CategoryContinuedText_L3, - continued
CategoryContinuedTextFontSize_L3,7.5
CategoryContinuedTextColor_L3,000000
CategoryMarginAbove_L3,0.08

// subcategory header (Level 4 category)
CategoryFontSize_L4,9.0
CategoryLeading_L4,14.4
CategoryTextColor_L4,A9A9A9
CategoryContinuedText_L4, - continued
CategoryContinuedTextFontSize_L4,6.5
CategoryContinuedTextColor_L4,A9A9A9
CategoryMarginAbove_L4,0.08
```

## Generic-B
(based on _3mib_, except for Level 1)

This Category Style displays the entire hierarchy path for all subcategories in each subcategory heading. Level 1 is handled in the same way as Generic-A. Generic-B offers the following features:
- Overall
  - Font family selection (same choices as for LayoutsPlus)
- Level 1
  - same as Generic-A
- Levels 2-4 — These specifications are **the same** for each subcategory level (Levels 2, 3 & 4):
  - Margin above
  - Margin below
  - Font size & leading
  - Text color
  - Background fill color
  - Delimiter between subcategories
  - Continued text content (e.g., "...continued")
  - Continued text font size
  - Continued text color

**Generic-B Category Style**
<img src="http://app.catalog-on-demand.com/images/layoutsplus-images/generic-b-example.PNG" width="600">

In order to support all four levels of the Generic-A category style, the categories.csv file must contain all of the parameter labels shown in this sample csv. The values (to the right of the comma) are the defaults.
```
LType,Generic-A
FontFamily,HelveticaNeue

// Page header image
PageHeaderImageLeft,http://app.catalog-on-demand.com/images/misc/safetyskills_left-header-150dpi.jpg
PageHeaderImageRight,http://app.catalog-on-demand.com/images/misc/safetyskills_right-header_150dpi.jpg

// category header (Level 1 category)
CategoryFontSize_L1,14.0
CategoryLeading_L1,12.0
CategoryTextColor_L1,FFFFFF
CategoryBackFillHeight_L1,0.25
CategoryBackFillWidth_L1,6.5
CategoryBackFillColor,A9A9A9
CategoryOutsideMargin_L1,0.5
CategoryMarginBelow_L1,0.25

// subcategory header (for showing subcategories levels 2, 3, & 4)
// the suffix L2 is used for all subcategory levels
CategoryFontSize_L2,12.0
CategoryLeading_L2,14.4
CategoryTextColor_L2,DF2A25
CategoryBackFillColor_L2,3692b6
CategoryPadding_L2,0.05
CategoryContinuedText_L2, - continued
CategoryContinuedTextFontSize_L2,9.5
CategoryContinuedTextColor_L2,DF2A25
CategoryMarginAbove_L2,0.25
CategoryMarginBelow_L2,0.1
CategoryDelimiter_L2," / "

```
# Parameter definitions

#### LType
The options are:
* [Generic-A](#generic-a)
* [Generic-B](#generic-b)

#### FontFamily
Same options as for [product layouts](../wiki/Configuration-of-Primary-Layouts#fontfamily)

#### PageHeaderImageLeft, PageHeaderImageRight
These appear above the Level 1 headers. Follow the specs for [page headers](https://www.catalog-on-demand.com/private_gallery#size-specs-catalog-headers-footers)

#### Category header (Level 1 category)

##### CategoryFontSize_L1
The font size of the category name in points. This can be a decimal number. (Default is 14)

##### CategoryLeading_L1
The leading of the category name in points. This can be a decimal number. (Default is 12.0)

##### CategoryTextColor_L1
Hex color of the category name. (Default is FFFFFF)

##### CategoryBackFillHeight_L1
This is the height of the fill behind the category name, in inches. (Default is 0.25)

##### CategoryBackFillWidth_L1
This is the width of the fill behind the category name, in inches. (Default is 6.5)

##### CategoryBackFillColor_L1
Hex color of the fill behind the category name. (Default is A9A9A9)

##### CategoryOutsideMargin_L1
The outside margin of the category name, in inches. This is the distance from the category name to the outside edge of the page (right side of page for right-facing pages; left side of the page for left-facing pages).

##### CategoryMarginBelow_L1
The vertical space between the category name and the start of the product information.


#### Subcategory headers (Levels 2-4)
**For Generic-A:** The Lx in each parameter name should be replaced by L2, L3, or L4, depending on the subcategory level that you are specifying. The defaults can be seen in the sample csv above.

**For Generic-B:** The Lx in each parameter name should be replaced by L2.

##### CategoryFontSize_Lx
The font size of the subcategory name in points. This can be a decimal number.

##### CategoryLeading_Lx
The leading of the subcategory name in points. This can be a decimal number.

##### CategoryTextColor_Lx
Hex color of the subcategory name.

##### CategoryBackFillColor_Lx
Hex color of the fill behind the subcategories. (Default is 3692b6)

##### CategoryPadding_Lx
The distance, in inches, that the category text is pulled back from the edge of the fill. This value applies to all four sides of the fill. (Default is 0.05)

##### CategoryContinuedText_Lx
This is the text that appears after the subcategory name, when that subcategory breaks to the next column or page (e.g., _...continued_)

##### CategoryContinuedTextFontSize_Lx
The font size of the continued text in points. This can be a decimal number.

##### CategoryContinuedTextColor_Lx
Hex color of the continued text.

##### CategoryMarginAbove_Lx
The vertical space preceding the subcategory name in inches. (Default is 0.25)

##### CategoryMarginBelow_Lx
The vertical space preceding the subcategory name in inches. (Default is 0.1)

##### CategoryDelimiter_Lx
The characters that will appear between each level of the subcategory path. Quote marks are required. (Default is " , ")
