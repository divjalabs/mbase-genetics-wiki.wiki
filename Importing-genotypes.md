- 1st line is assumed to be header and is ignored in the import
   - allele
   - marker
   - sequence 

> If any of the upper field values is missing in the row, then the row is discarded from the import. All the discarded rows are listed in the import report.

- excel file is to have at least two pages, where 1st page is allele_seq and 2nd page are samples' genotypes

After the import allele sequence reference table is imported and filtered for the missing field values and repeated rows two conditions are validated:

1. the same sequence on the same marker is to have the same name
2. different sequence on the same marker is not to have the same name

![image](uploads/80c6cc1c1579fbe3e6de42cf4493ca0f/image.png)
