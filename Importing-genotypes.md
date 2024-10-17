Genotypes are imported from the Excel file which is to have at least two pages. First page is reference table where all of the alleles in the genotypes (2nd) page are referenced.

## Allele reference table
- 1st line is assumed to be header and is ignored in the import, the columns are to be in the following order:
   - allele name
   - marker
   - nucleotid sequence 

> If any of the upper field values is missing in the row, then the row is discarded from the import. All the discarded rows are listed in the import report.

After the import allele sequence reference table is imported and filtered for the missing field values and duplicated rows two conditions are validated:

1. the same sequence on the same marker is to have the same name
2. different sequence on the same marker is not to have the same name

![image](uploads/80c6cc1c1579fbe3e6de42cf4493ca0f/image.png)

According to the user's preference (as selected in the import dialog), the offending rows are either imported following the database naming schema or discarded from the import process.

For every imported sequence-marker pair, the originally imported names can be downloaded.