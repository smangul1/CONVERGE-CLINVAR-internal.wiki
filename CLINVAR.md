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

There 41 variants present in all 3

For example case3 - rare in Exac and rare in CONVERGE
```
1	97564154	.	C	T	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=437;RCV=RCV000000466;ALLELE_ID=15476;SYMBOL=DPYD-AS1;HGVS_C=NM_000110.3:c.2657G>A;HGVS_P=NP_000101.2:p.Arg886His;MOLECULAR_CONSEQUENCE=NM_000110.3:c.2657G>A:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Dihydropyrimidine_dehydrogenase_deficiency|DIHYDROPYRIMIDINE_DEHYDROGENASE_DEFICIENCY;ALL_PMIDS=9439663;INHERITANCE_MODES=Autosomal_recessive_inheritance;AGE_OF_ONSET=All_ages;ORIGIN=germline;XREFS=Genetic_Alliance:Dihydropyrimidine+Dehydrogenase+Deficiency/2282|Genetic_Testing_Registry_(GTR):GTR000329938|Genetic_Testing_Registry_(GTR):GTR000503671|Genetic_Testing_Registry_(GTR):GTR000509033|Genetic_Testing_Registry_(GTR):GTR000509034|Genetic_Testing_Registry_(GTR):GTR000509078|Genetic_Testing_Registry_(GTR):GTR000509079|Genetic_Testing_Registry_(GTR):GTR000509080|Genetic_Testing_Registry_(GTR):GTR000509806|Genetic_Testing_Registry_(GTR):GTR000552033|MedGen:C2720286|OMIM:274270|Office_of_Rare_Diseases:19|Orphanet:1675
```

```
1.5083866e-05,9.3984962406e-05,97564154,C,T,66296,1,21278,2
```


