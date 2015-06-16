This is a very first draft of SyncSheets User Manual

# Getting Started
## Prerequisites
In order to install and use SyncSheets you must have:

* Google account,
* PHP v5.4 or later on your Opencart server,
* Opencart versions 1.5.5.1 or later.

## Installation

Make sure you have a Google account. You need one to use Google Sheets anyway.

### Opencart 1.5.x

1. Copy files to your Opencart installation.  
![screenshot - how to copy files](https://docs.google.com/drawings/d/1sn1eue73q3-pPkxyniHEt9oa7wELoHidtdkGPObKqoI/pub?w=960&h=443)

2. go to *Extensions → Product Feeds* and click on Install against *Ⓟ SyncSheets*

3. Click on Edit against *Ⓟ SyncSheets*

### Opencart 2.0.x

Coming soon…

## Terminology
<dl>
  <dt>pull</dt>
  <dd>Fetch data from your e-Commerce store to Google Sheets.</dd>

  <dt>push</dt>
  <dd>Push data from Google Sheets to your e-Commerce store.</dd>
</dl>
To be continued...

## Your first pull
coming soon...

## Your first push
coming soon...

## Adding New Products

1. Fill the product data in a new row;
2. Enter some non-numeric value in the leftmost column *product_id*. For example, "new1";
3. Repeat steps 1 and 2 for adding more products. **Note** that the non-numeric value in the column **_product_id_ must be unique**. For exmample, it may be "new2" and "new3" for second and third new product;
4. Select the newly created rows and click on menu *Syncsheets->Push Selected Rows*.

## Adding images to products
There are two columns that are used to store product images:

* `image` - this column stores the main product image file name,
* `additional_images` - this column stores file names of additional images. There can be more than one. Multiple file names are separated with `|` (pipe) symbol by default.

File name should include the path starting from images base directory.

You can add images [manually](#manual-way-of-adding-images) or [semi-automatically](#semi-automatic-way-of-adding-images).

### Manual way of adding images
The most basic way is to add the image file name by entering it directly into the cell of the corresponding product line.
> Example

> You can find Opencart base image directory in `admin/config.php` as variable which usually is in `<your-opencart-base-dir>/image` directory. For example:
```
define('DIR_IMAGE', '/home/myid/public_html/image/');
```
Images, that are acessible from the Opencart image manager are in `<your-opencart-base-dir>/image/data/` -- so, for example, if you have image1.jpg as main image and image2.jpg and image3.jpg as additional images, you would write the following in the cells.

> ![screenshot-writing-image-file-names-in-cells](image/screenshot-writing-image-file-names-in-cells.png)

### Semi-automatic way of adding images
SyncSheets allows you to populate image file names from the list of all file names. The pre-requisite is to have naming convention for filenames.

To be continued...

## Limitations
coming soon...

## What is not supported yet!
This section lists functionality that is not tested or is not supported. These funcions **should not** be used.

### Merging cells
Do not merge cells - this is not tested and may cause unpredictable results.

### Hiding rows
Do not hide rows - this is not tested.

###Delition of products
Products cannot be deleted using the spreadsheet. If you delete row with product, it will not be deleted from the store.

To delete product completely you need to delete it from store **and** from spreadsheet.

## Data input requirements
coming soon...
