# CLINVAR Data

01/07/17

Data was downloaded from 
https://github.com/macarthur-lab/clinvar

The tools didn't work I directly download from here
https://github.com/macarthur-lab/clinvar/blob/master/clinvar.tsv.gz

The original data is here
ftp://ftp.ncbi.nlm.nih.gov/pub/clinvar/vcf_GRCh37/

# Update April 27

```
git clone https://github.com/macarthur-lab/clinvar.git
```

to here
```
/u/home/s/serghei/project/CONVERGE/clinvar/new/clinvar/output/b37/single
```

This is the summary based on clinvar_alleles_stats.single.b37.txt

```
column 13: clinical_significance
 111800 Uncertain significance
  49995 Likely benign
  43214 Pathogenic
  32664 Benign
  17292 not provided
  13232 Likely pathogenic
   1938 other
    643 risk factor
    355 drug response
    145 association
    111 Affects
     57 protective
      2 not reported for simple variant
```

```
column 17: review_status
 160477 criteria provided, single submitter
  31735 no assertion criteria provided
  23991 criteria provided, multiple submitters, no conflicts
  11171 no assertion provided
   8809 criteria provided, conflicting interpretations
   7271 reviewed by expert panel
     23 practice guideline
```

Exclude 510 which are in conflict 

Consider only 40,643 Pathogenic 

```
grep CONFLICTED=0 clinvar_alleles.single.b37.vcf |  grep CLINICAL_SIGNIFICANCE=Pathogenic | wc -l
grep CONFLICTED=0 clinvar_alleles.single.b37.vcf |  grep CLINICAL_SIGNIFICANCE=Pathogenic > clinvar_alleles.single.b37_Pathogenic.vcf
```


### Compare positions from CLINVAR and CONVERGE and EXAC

```
awk -F "," '{print $3}'  ../CONVERGE_vs_EXAC_freq/chr1_exacNFE_converge.txt | grep -v pos | sort | uniq >chr1_exacNFE_converge.pos
```


