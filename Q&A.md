Here are answers to some of your questions:

**Q: I need field price with VAT 21% (now I calculate price without VAT manually )**

You can use formulas for that. Create new column “Price w Tax”, where you enter all your prices with VAT, and in “price” column have a formula “=d2/0.21” (use your own tax formula to calculate with your tax).

Note, that your formulas are protected, as columns that have formulas in the first row cell, will not be overwritten when updating sheet from store. You can insert any amount of your own columns. So i suggest you insert column and name it.


**Q: Is it possible to export categories and sub categories from open cart in new spreadsheet and create/edit categories in it (not in open cart)?**

No, category management is not yet implemented, there are some open questions how to practically do it on the spreadsheed. Suggestions welcome.

**Q: Is it possible select categories and sub categories in spreadsheet from a pop-up list (not input manually)?**

Good feature, not yet existing in SyncSheets. Added to new feature request.

**Q: Field `model`, rows 9 and 10 original values are 060420 and 064630 (now without 0 in the begin)**

This is not working as expected, i agree. The workaround is delete that column. Format that column as text and pull only that column.
