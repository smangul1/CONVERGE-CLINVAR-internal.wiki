## Automate this 

```
mkdir chr2
awk '{if ($1==2) print $2}' /u/home/s/serghei/scratch/CONVERGE_CLINVAR/clinvar_alleles.single.b37_Pathogenic.vcf | sort >chr2_CLINVAR.pos
awk '{print $2}'  ~/project/CONVERGE/freq_CONVERGE/converge.maf.chr2.frq.count | grep -v POS | sort >chr2_CONVERGE.pos
comm -12 chr2_CONVERGE.pos chr2_CLINVAR.pos
while read line; do awk  '{if ($2=='${line}') print}' ~/project/CONVERGE/freq_CONVERGE/converge.maf.chr2.frq.count ;done<commom.pos >commom.CONVERGE.freq
awk '{print $5,$6}' commom.CONVERGE.freq | awk -F ":" '{print $2,$3}' | awk '{print $1,$3}' | awk '{if($1<$2) print $1/$2;else print $2/$1}' >commom.CONVERGE.freq2 
paste commom.CONVERGE.freq commom.CONVERGE.freq2 | awk '{if ($7>0.05) print}'
awk '{print $8}' result_EXAC.pos | awk -F ";" '{print $9,$19}' | sed 's/AN_NFE=//' | sed 's/AC_NFE=//'
```

This commands resulted in run.sh
Which i run like this
```
while read line;do ./run.sh ${line} >summary_chr${line}.txt;done<~/code/CONVERGE-CLINVAR-internal/chr.txt 
```

