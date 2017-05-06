# May 6 2017


Split CONVERGE by chr

```
while read line; do awk '{if($1=='${line}') print}' clinvar_20170130.vcf >clinvar_2017013-chr${line}.vcf;done<~/code/CONVERGE-CLINVAR-internal/chr.txt
Separatelly for chrX
awk '{if ($1=="X") print}' clinvar_20170130.vcf  >clinvar_2017013-chrX.vcf
/u/home/s/serghei/project/CONVERGE/clinvar_vs_converge2
 ```

Extract positions for ClinvaR
```
while read line ; do awk '{print $2}' clinvar_2017013-chr${line}.vcf | sort | uniq >clinvar_2017013-chr${line}.pos;done<~/code/CONVERGE-CLINVAR-internal/chr.txt
```

Extract pos from Converge
```
while read line ; do awk '{print $2}' converge.maf.chr${line}.frq.count | grep -v POS | sort | uniq>converge.maf.chr${line}.frq.pos;done<~/code/CONVERGE-CLINVAR-internal/chr.txt 
```

Extract ExAc

```
while read line ; do awk -F "," '{print $2}' ${line}_NFE.csv | sort | uniq >${line}_NFE.pos;done<~/code/CONVERGE-CLINVAR-internal/chr.txt 
```

## Where the data 

- CLINVAR

```
/u/home/s/serghei/project/CONVERGE/clinvar_vs_converge2
clinvarByChr  posCLINVAR
```
- ExAC
```
/u/home/s/serghei/project/CONVERGE/freq_EXAC
```
- CONVERGE

```
/u/home/s/serghei/project/CONVERGE/freq_CONVERGE
```