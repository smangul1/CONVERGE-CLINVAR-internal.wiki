# May 6 2017


Split CONVERGE by chr

```
while read line; do awk '{if($1=='${line}') print}' clinvar_20170130.vcf >clinvar_2017013-chr${line}.vcf;done<~/code/CONVERGE-CLINVAR-internal/chr.txt 
```