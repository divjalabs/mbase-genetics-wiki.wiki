- 1st line is assumed to be header and is ignored in the import
   - allele
   - marker
   - sequence 

> If any of the upper field values is missing in the row, then the row is discarded from the import. All the discarded rows are listed in the import report.

- excel file is to have at least two pages, where 1st page is allele_seq and 2nd page are samples' genotypes

After the import allele sequence reference table is imported and filtered for the missing data two conditions are validated:
1. the same sequence on the same marker is to have the same name
2. different sequence on the same marker is not to have the same name

| allele | marker | sequence | condition test fail|
|----|-------|--------------------------------------------------------|
|$`\textcolor{red}{\textsf{{5}}}`$|$`\textcolor{red}{\textsf{{LUP2}}}`$|$`\textcolor{red}{\textsf{{AAGAA}}}`$|1
|$`\textcolor{magenta}{\textsf{\textbf{5\_2}}}`$|$`\textcolor{magenta}{\textsf{\textbf{LUP2}}}`$|$`\textcolor{magenta}{\textsf{\textbf{AAGAA}}}`$|12
|$`\textcolor{blue}{\textsf{{5\_2}}}`$|$`\textcolor{blue}{\textsf{{LUP2}}}`$|$`\textcolor{blue}{\textsf{{GAAGA}}}`$|2
| **5_2** | **Cl274** | aagaa |
