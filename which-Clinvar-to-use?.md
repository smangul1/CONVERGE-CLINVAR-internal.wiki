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

# How to get status

```
grep 201035071 clinvar_20170501.vcf | awk -F "CLNSIG" '{print $2}'
=2|2,5;CLNDSDB=MedGen|MedGen:Orphanet,MedGen:OMIM;CLNDSDBID=CN169374|C0238358:ORPHA681,C3714580:170400;CLNDBN=not_specified|Hypokalemic_periodic_paralysis,Hypokalemic_periodic_paralysis_1;CLNREVSTAT=mult|single,no_criteria;CLNACC=RCV000248838.2|RCV000298607.1,RCV000132734.2;CAF=0.9461,0.05391,.;COMMON=1
```
