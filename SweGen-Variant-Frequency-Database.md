# Swegen Variant Frequency Database

[This database](http://www.biorxiv.org/content/early/2016/10/17/081505) hosts the variant frequencies of 1000 Swedish individuals. The main idea of this project was to get genetic map of swedish population. I first applied for to access the VCF files from the database. The VCf files contains the information of the individual varaiant in the population. Before proceding to get the rare varaints from the swedish population I first had to do some filtration as  this vcf file contains all the list of including low quality ones from the population. In order to get the high quality varaints I first used the GATK pass filter and also removed the variants that were blacklisted in previous paper. 

I first uploaded downloaded the .tar files from [the link] (https://swefreq.nbis.se/#/terms/) and uploaded the raw vcf files to following location in uppmax.

```sh
scp -r swegen_20161223.tar  sail@milou.uppmax.uu.se:/pica/v19/b2016018/swedgen 
``` 

 


