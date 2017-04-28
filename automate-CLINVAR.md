## Automate this 

```
mkdir chr2
awk '{if ($1==2) print $2}' /u/home/s/serghei/scratch/CONVERGE_CLINVAR/clinvar_alleles.single.b37_Pathogenic.vcf | sort >chr2_CLINVAR.pos
comm -12 chr2_CONVERGE.pos chr2_CLINVAR.pos

```

Split exac
```
while read line; do awk '{if($1=='${line}') print}' ~/project/CONVERGE/exac_2015/ExAC.r0.3.1.sites.vep.vcf  >ExAC.r0.3.1.sites.vep_chr${line}.vcf;done<~/code/CONVERGE-CLINVAR-internal/chr.txt
```