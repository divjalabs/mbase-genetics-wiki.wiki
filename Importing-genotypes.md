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

Only uniquely identifiable combinations will be imported.

For every imported sequence-marker pair, the originally imported names can be downloaded.

## Samples' genotypes table
- in the first column of this table sample codes are expected. 
- the first row must containt marker names. The first field (A1:1) is ignored as it is the header of sample codes column.

There are two options regarding sample codes when importing the data:

- sample codes follow the coding system in the database
- sample codes use a custom coding system

### Sample codes follow the coding system in the database

- if a sample with the same code exists in the database but lacks genotype information, the genotype from the uploaded sample will be added to it.
- if a sample with the same code exists in the database and already has genotype information, the genotype from the uploaded sample will not be imported.
- if a sample with the specific code does not exist in the database, it will be added along with the genotype information from the uploaded sample.

---

**The coding system for the database requires:**
- Exactly 6 characters.
- Characters must be selected from: `012345678ACEFHJKLMPTUX`
- The first character cannot be a digit.

### Sample codes use a custom coding system

All the samples with a valid genotypes are going to be imported. Random database sample code will be generated and your sample code will be stored in the 2nd lab code field.