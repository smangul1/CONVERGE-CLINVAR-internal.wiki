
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
python ~/code/CONVERGE-CLINVAR-internal/vcf2freq.py ../exac_2015/ExAC.r0.3.1.sites.vep_chrX.vcf X_EAS.csv  X 4 16 2000
python ~/code/CONVERGE-CLINVAR-internal/vcf2freq.py ../exac_2015/ExAC.r0.3.1.sites.vep_chrX.vcf X_NFe.csv X 8 18 10000
```

I need to rewrite the script to extract AC_NFE and AC_EAS since the column number corresponding to AC_NFE and AC_EAS is differnt at least of X chr

chrX
```
C=111	AC_AFR=6	AC_AMR=0	AC_Adj=111	AC_EAS=105	AC_FIN=0	AC_Hemi=0	AC_Het=109	AC_Hom=1	AC_NFE=0	AC_OTH=0	AC_SAS=0	AF=9.142e-04	AN=121412	AN_AFR=10406	AN_AMR=11578	AN_Adj=121392	AN_EAS=8650	AN_FIN=6614	AN_NFE=66726
```

other chr
```
AC=3	AC_AFR=0	AC_AMR=0	AC_Adj=2	AC_EAS=0	AC_FIN=0	AC_Het=0	AC_Hom=1	AC_NFE=0	AC_OTH=0	AC_SAS=2	AF=6.998e-05	AN=42870	AN_AFR=770	AN_AMR=134	AN_Adj=8432	AN_EAS=254	AN_FIN=16	AN_NFE=2116	AN_OTH=90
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
while read line; do python ~/code/CONVERGE-CLINVAR-internal/compare2exac.py ../freq_EXAC/${line}_EAS.csv ../freq_CONVERGE/converge.maf.chr${line}.frq.count chr${line}_exacEAS_converge.txt;done<~/code/CONVERGE-CLINVAR-internal/chr.txt
```

```
grep "(" log.txt  | sed 's/(//' | awk -F "," '{print $1}' >t1.txt
grep "Number of variants from ExAC" log.txt | awk '{print $6}' >t2.txt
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

# New. Re-calculate the freq for EXAC. USE AC_ and AN_ as delimiters 

EAS
```
while read line; do python ~/code/CONVERGE-CLINVAR-internal/vcf2freq.py /u/home/s/serghei/scratch/CONVERGE_CLINVAR/ExAC.r0.3.1.sites.vep_chr${line}.vcf ${line}_EAS.csv ${line} EAS 2000;done<~/code/CONVERGE-CLINVAR-internal/chr.txt 
```

NFE

```
while read line; do python ~/code/CONVERGE-CLINVAR-internal/vcf2freq.py /u/home/s/serghei/scratch/CONVERGE_CLINVAR/ExAC.r0.3.1.sites.vep_chr${line}.vcf ${line}_NFE.csv ${line} NFE 10000;done<~/code/CONVERGE-CLINVAR-internal/chr.txt 
```
Rerruning coparison of EXAC vs CONVERGE freq

```
while read line; do python ~/code/CONVERGE-CLINVAR-internal/compare2exac.py ../freq_EXAC/${line}_EAS.csv ../freq_CONVERGE/converge.maf.chr${line}.frq.count chr${line}_exacEAS_converge.txt;done<~/code/CONVERGE-CLINVAR-internal/chr.txt>log_EAS.txt
while read line; do python ~/code/CONVERGE-CLINVAR-internal/compare2exac.py ../freq_EXAC/${line}_NFE.csv ../freq_CONVERGE/converge.maf.chr${line}.frq.count chr${line}_exacNFE_converge.txt;done<~/code/CONVERGE-CLINVAR-internal/chr.txt  >log_NFE.txt
/u/home/s/serghei/project/CONVERGE/CONVERGE_vs_EXAC_freq
```

```
grep "(" log_EAS.txt | sed 's/(//' | awk -F "," '{print $1}' >corr_EAS1.txt
paste ~/code/CONVERGE-CLINVAR-internal/chr.txt corr_EAS1.txt

grep "(" log_NFE.txt | sed 's/(//' | awk -F "," '{print $1}' >corr_NFE1.txt 
paste ~/code/CONVERGE-CLINVAR-internal/chr.txt corr_NFE1.txt 
```


make corr plots for NFE

```
while read line; do Rscript ~/code/CONVERGE-CLINVAR-internal/corrPlot.R ${line}.txt ${line}.png;done<samples_NFE.txt 
```


# May 8

Get freq for all EXAC with no filtering 

```
while read line; do python ~/code/CONVERGE-CLINVAR-internal/vcf2freq.py /u/home/s/serghei/scratch/CONVERGE_CLINVAR/ExAC.r0.3.1.sites.vep_chr${line}.vcf ${line}_NFE.csv ${line} NFE 1;done<~/code/CONVERGE-CLINVAR-internal/chr.txt 
```


- I assume one per pos 
- Change it here
- when we do comparison