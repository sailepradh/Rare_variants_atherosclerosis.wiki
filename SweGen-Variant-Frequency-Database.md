# Swegen Variant Frequency Database

[This database](http://www.biorxiv.org/content/early/2016/10/17/081505) hosts the variant frequencies of 1000 Swedish individuals. The main idea of this project was to get genetic map of swedish population.  In the appendix paper the consortium has supplied with the relevant information. I am just detailing the statistics so as to be aware of the dataset, I am working with:

* Nr sample  | 1000
* Avg coverage [min /max] | 36.7 [20.2 / 97.5]
* Total nr SNP sites [not in dbSNP147] | 29,162,141 [8,856,354]
* Total nr indel sites: [not in dbSNP147] | 3,825,043 [1,001,047]
* Ts/tv ratio | 2.01
* Avg homoz SNPs [min/max] | 1,486,648 [1,332,739 / 1,578,505]
* Avg heteroz SNPs [min/max] | 2,366,095 [2,190,824 / 2,603,755]
* Avg singleton SNPs: [min/max] | 10,975 [1,030 / 31,087

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

I first applied for to access the VCF files from the database. The VCf files contains the information of the individual varaiant in the population. Before proceeding to get the rare variants from the swedish population I first had to do some filtration as  this vcf file contains all the list of including low quality ones from the population. In order to get the high quality varaints I first used the GATK pass filter and also removed the variants that were blacklisted in previous paper. 

I first uploaded downloaded the .tar files from [the link](https://swefreq.nbis.se/#/terms/) and uploaded the raw vcf files to following location in uppmax.

```sh
scp -r swegen_20161223.tar  sail@milou.uppmax.uu.se:/pica/v19/b2016018/swedgen 
tar -xvf swegen_20161223.tar
``` 

Following the extraction of tar files we now needed to get the files that would need rows that would be needed for further analysis i.e extracting rows that has been tagged "Pass" and additionally remove all the rows that overlapped with black listed variants. The next idea is how to get this?? Either we have to hard code or find the relevant softwares. However, I found the [VCFtools manual](http://vcftools.sourceforge.net/man_latest.html)

There are options such as 

```
**FILTER FLAG FILTERING**

--remove-filtered-all

Removes all sites with a FILTER flag other than PASS.


--recode-INFO <string> 
--recode-INFO-all

These options can be used with the above recode options to define an INFO key name to keep in the output file. This option can be used multiple times to keep more of the INFO fields. The second option is used to keep all INFO values in the original file.

--bed <filename> 
--exclude-bed <filename>

Include or exclude a set of sites on the basis of a BED file. Only the first three columns (chrom, chromStart and chromEnd) are required. The BED file is expected to have a header line. A site will be kept or excluded if any part of any allele (REF or ALT) at a site is within the range of one of the BED entries.
``` 
Following the manual we find that it is easier to write a shell script. However, since it is very big as high as () it is better to run the command as the sbatch script. The main command is


`vcftools --gzvcf input_file.vcf.gz --remove-filtered-all --recode --stdout | gzip -c > output_PASS_only.vcf.gz`






 


