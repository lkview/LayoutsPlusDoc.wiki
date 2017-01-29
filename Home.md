# Introduction to LayoutsPlus
The next generation of layouts builds on the new HTML-based layout functionality in Catalog-on-Demand. It is compatible with both the Ironwood (dynamic composition) and Linden (grid-based composition) models. The new model offers much more flexibility with placement and behavior of elements inside each layout. There are numerous configurable parameters for each layout. There are also sub-layouts to configure certain elements, such as prices or tables. Also, it is much faster to create new layouts.

To use LayoutsPlus, you will need to first create a configuration. Next you will create and upload a parameter file. You can edit either one at any time.

## I. Create a configuration that is LindenPlus-ready
1. Select either the Linden Brochure or Linden Catalog
1. Under Layout Options > Product:
    1. Set up the grid as usual
    1. Ignore the Layout Type setting (this will be overridden by LindenPlus)
1. The settings under Layout Options > SKU table may or may not be used. See the documentation for the LindenPlus Primary Layout that you use.
1. Under Miscellaneous > Plug-Ins, select the following:
    1. Settings for LindenPlus
    1. LindenPlus

## II. Create and upload a LindenPlus parameter file

1. Create a csv per the specifications below
1. Place the csv in the images/codvariables ftp folder

## Naming convention for the csv file
The naming convention is as follows:  
**_account id_-variables.csv**

For example,  
**corvettemods-variables.csv**

## Naming convention for the csv file if you need more than one
If you require additional csv files for the same customer, you need to specify a suffix. An example might be "namewrap".

The naming convention is as follows:  
**_account id_-_suffix_-variables.csv**

For example,  
**corvettemods-namewrap-variables.csv**

