
To get the ALT allele FREQ
* AC/AN


To get number of individuals AN/2


We ignore cases with 3rd allele

To run and get FREQ

```
python ~/code2/exac/vcf2freq.py ../exac_2015/ExAC.r0.3.1.sites.vep.vcf chr1_EAS.csv  1 4 16 2000
python ~/code2/exac/vcf2freq.py ../exac_2015/ExAC.r0.3.1.sites.vep.vcf chr1_NFE.csv 1 8 18 10000
```
- update may 3 2017
X was wrong. rerunning it
```
awk '{if ($1=="X") print}' ExAC.r0.3.1.sites.vep.vcf >ExAC.r0.3.1.sites.vep_chrX.vcf
python ~/code/CONVERGE-CLINVAR-internal/vcf2freq.py ../exac_2015/ExAC.r0.3.1.sites.vep_chrX.vcf chrX_EAS.csv  1 4 16 2000
python ~/code/CONVERGE-CLINVAR-internal/vcf2freq.py ../exac_2015/ExAC.r0.3.1.sites.vep_chrX.vcf chrX_NFe.csv 1 8 18 10000
```



## NFE Non-Finland Europeans 
Number of variants with 3rd allele, 62415
Number of variants with <10K, 68810
753,068 chr1_NFE.csv
R2=0.904

## EAS
- Number of variants with 3rd allele, 62415
- Number of variants with <2K, 84656
- 737,222 chr1_EAS.csv
- R2=0.99460062219370582

# Current results March 10, 2017

EXAC (NFE) only variants present at least in 10K people
Number of variants extracted from EXAC 753068
Number of variants present in EXAC and CONVERGE 31411
 
EXAC (EAS) only variants present at least in 2K 
Number of variants extracted from EXAC 737222
Number of variants present in EXAC and CONVERGE 30745

![EAS vs CONVERGE chr1](https://github.com/smangul1/CONVERGE-CLINVAR-internal/blob/master/corrPlot/EAS_VS_CONVERGE.png)


![NFE vs CONVERGE](https://github.com/smangul1/CONVERGE-CLINVAR-internal/blob/master/corrPlot/NFE_vs_CONVERGE.png)

Plots are in ppt here /Users/serghei/Dropbox/papers/CLINVAR/

# Results April 25, 2017

```
/u/home/s/serghei/anaconda2/bin/python ~/code/CONVERGE-CLINVAR-internal/vcf2freq.py ~/project/CONVERGE/exac_2015/ExAC.r0.3.1.sites.vep.vcf 1_NFE.csv 1 8 18 10000
```

Run here
/u/home/s/serghei/scratch/CONVERGE_CLINVAR/exac

For NFE
```
while read line; do echo "/u/home/s/serghei/anaconda2/bin/python ~/code/CONVERGE-CLINVAR-internal/vcf2freq.py ~/project/CONVERGE/exac_2015/ExAC.r0.3.1.sites.vep.vcf ${line}_NFE.csv ${line} 8 18 10000">run_${line}.sh;done<~/code/CONVERGE-CLINVAR-internal/chr.txt ```

```

```
while read line; do echo "/u/home/s/serghei/anaconda2/bin/python ~/code/CONVERGE-CLINVAR-internal/vcf2freq.py ~/project/CONVERGE/exac_2015/ExAC.r0.3.1.sites.vep.vcf ${line}_EAS.csv ${line} 4 16 2000">run_${line}_EAS.sh;done<~/code/CONVERGE-CLINVAR-internal/chr.txt 
```

Submit jobs
```
ls run*sh | awk '{i+=1;print "qsub -cwd -V -N ncl"i" -l h_data=8G,time=05:00:00 "$1}' > ALL.SH
```


### Compare EXON vs CONVERGE


Use  compare2exac.py 

```
while read line; do python ~/code/CONVERGE-CLINVAR-internal/compare2exac.py ../freq_EXAC/${line}_NFE.csv ../freq_CONVERGE/converge.maf.chr${line}.frq.count chr${line}_exacNFE_converge.txt;done<~/code/CONVERGE-CLINVAR-internal/chr.txt
```

for EAS
```
```
while read line; do python ~/code/CONVERGE-CLINVAR-internal/compare2exac.py ../freq_EXAC/${line}_EAS.csv ../freq_CONVERGE/converge.maf.chr${line}.frq.count chr${line}_exacEAS_converge.txt;done<~/code/CONVERGE-CLINVAR-internal/chr.txt
```
```

update may 3. rerun x
```
python ~/code/CONVERGE-CLINVAR-internal/compare2exac.py ../freq_EXAC/X_NFE.csv ../freq_CONVERGE/converge.maf.chrX.frq.count chrX_exacNFE_converge.txt
```


Results are here
```
/u/home/s/serghei/project/CONVERGE/CONVERGE_vs_EXAC_freq
```
 
### Generate correlation scripts

Using corrPlot.R

Get samples
```
ls chr*EAS* | awk -F ".txt" '{print $1}' >samples_EAS.txt
```


For NFE
```
while read line; do Rscript ~/code/CONVERGE-CLINVAR-internal/corrPlot.R ${line}.txt ${line}.png;done<samples.txt
```

for EAS
```
while read line; do Rscript ~/code/CONVERGE-CLINVAR-internal/corrPlot.R ${line}.txt ${line}.png;done<samples_EAS.txt
```







### Generate links to visualize in github
```
while read line; do echo "(https://github.com/smangul1/CONVERGE-CLINVAR-internal/blob/master/corr_exacNFE_CONVERGE/chr${line}_exacNFE_converge.png)";done<chr.txt
```

# Compare to prevoius variants

Extract 


```
awk '{print $2}' converge.maf.chr1.frq.count | grep -v POS | sort | uniq>pos_CONVERGE_previous.txt
```


