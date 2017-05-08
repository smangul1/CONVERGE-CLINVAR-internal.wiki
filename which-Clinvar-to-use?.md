# Exac-clinvar is wrong?

# New download 

```
wget ftp://ftp.ncbi.nlm.nih.gov/pub/clinvar/vcf_GRCh37/clinvar_20170501.vcf.gz
```

Ignore this for now 

```
1	201035071	rs2297902	G	A,C	.	.	RS=2297902;RSPOS=201035071;RV;dbSNPBuildID=100;SSR=0;SAO=1;VP=0x050168000b05150537100100;GENEINFO=CACNA1S:779;WGT=1;VC=SNV;PM;PMC;SLO;NSM;REF;SYN;ASP;VLD;G5;HD;GNO;KGPhase1;KGPhase3;LSD;CLNALLE=1,2;CLNHGVS=NC_000001.10:g.201035071G>A,NC_000001.10:g.201035071G>C;CLNSRC=.,.;CLNORIGIN=1,1;CLNSRCID=.,.;CLNSIG=2|2,5;CLNDSDB=MedGen|MedGen:Orphanet,MedGen:OMIM;CLNDSDBID=CN169374|C0238358:ORPHA681,C3714580:170400;CLNDBN=not_specified|Hypokalemic_periodic_paralysis,Hypokalemic_periodic_paralysis_1;CLNREVSTAT=mult|single,no_criteria;CLNACC=RCV000248838.2|RCV000298607.1,RCV000132734.2;CAF=0.9461,0.05391,.;COMMON=1
```


- some information here
https://davetang.org/muse/2017/01/27/genomic-location-pathogenic-clinvar-variants/


- CLNSIG
```
##INFO=<ID=CLNSIG,Number=.,Type=String,Description="Variant Clinical Significance, 0 - Uncertain significance, 1 - not provided, 2 - Benign, 3 - Likely benign, 4 - Likely pathogenic, 5 - Pathogenic, 6 - drug response, 7 - histocompatibility, 255 - other">
```

- New version : clinvar_20170501.vcf
- Old version : clinvar_20170130.vcf



# Looks like EXAC-CLINVAR is OK! Updated :  May 8 2017

For example  201035071

- from clinvar:

```
grep 201035071 clinvar_20170501.vcf | awk -F "CLNSIG" '{print $2}'
=2|2,5;CLNDSDB=MedGen|MedGen:Orphanet,MedGen:OMIM;CLNDSDBID=CN169374|C0238358:ORPHA681,C3714580:170400;CLNDBN=not_specified|Hypokalemic_periodic_paralysis,Hypokalemic_periodic_paralysis_1;CLNREVSTAT=mult|single,no_criteria;CLNACC=RCV000248838.2|RCV000298607.1,RCV000132734.2;CAF=0.9461,0.05391,.;COMMON=1
```

- From exac-clinvar
```
1	201035071	.	G	A	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=254822;RCV=RCV000248838|RCV000298607;ALLELE_ID=249618;SYMBOL=CACNA1S;HGVS_C=NM_000069.2:c.2748C>T;HGVS_P=NP_000060.2:p.His916_eq_;MOLECULAR_CONSEQUENCE=NM_000069.2:c.2748C>T:synonymous_variant;CLINICAL_SIGNIFICANCE=Benign;PATHOGENIC=0;BENIGN=1;CONFLICTED=0;REVIEW_STATUS=criteria_provided..multiple_submitters..no_conflicts;GOLD_STARS=2;ALL_SUBMITTERS=PreventionGenetics..PreventionGenetics|Illumina_Clinical_Services_Laboratory..Illumina;ALL_TRAITS=not_specified|NOT_SPECIFIED|Hypokalemic_periodic_paralysis|Hypokalemic_Periodic_Paralysis;ALL_PMIDS=23788249..25741868|20301512..21845430..23788249;ORIGIN=germline;XREFS=MedGen:CN169374|GeneReviews:NBK1338|MedGen:C0238358|OMIM:170400|Office_of_Rare_Diseases:6729
1	201035071	.	G	C	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=143198;RCV=RCV000132734;ALLELE_ID=152916;SYMBOL=CACNA1S;HGVS_C=NM_000069.2:c.2748C>G;HGVS_P=NP_000060.2:p.His916Gln;MOLECULAR_CONSEQUENCE=NM_000069.2:c.2748C>G:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=GeneReviews;ALL_TRAITS=Hypokalemic_periodic_paralysis_1|Hypokalemic_periodic_paralysis_1;ALL_PMIDS=20298421..20301512..21845430..23788249;AGE_OF_ONSET=Childhood;PREVALENCE=1-9_/_100_000;ORIGIN=germline;XREFS=GeneReviews:NBK1338|Genetic_Alliance:Hypokalemic+periodic+paralysis/3661|Genetics_Home_Reference:hypokalemic-periodic-paralysis|MedGen:C3714580|MedGen:CN031165|OMIM:170400|Orphanet:681
```


# May 8. I decided to use exac-clinvar

```
/u/home/s/serghei/project/CONVERGE/clinvar/new/clinvar/output/b37/single/clinvar_alleles.single.b37.vcf
```

