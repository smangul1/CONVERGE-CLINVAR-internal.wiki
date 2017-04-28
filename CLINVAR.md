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


# Compare positions from CLINVAR and CONVERGE and EXAC for chr1

We consider 31410 variants which have the same alleles in both CONVERGE and EXAC-NFE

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

Common position between CLINVAR and EXAC-CONVERGE obtain by 
```
comm -12 clinvar_alleles.single.b37_Pathogenic_chr1.pos chr1_exacNFE_converge.pos
```
For chr1 - 41 positions


To extract lines from EXAC/CONVERGE freq file from that 41 positions

```
while read line; do awk -F "," '{if($3=='$line') print}' ../CONVERGE_vs_EXAC_freq/chr1_exacNFE_converge.txt;done<Pathogenic_positions_present_3studies.txt >Pathogenic_positions_present_3studies.freq
```

```
0.0,0.0046522556391,115220086,C,T,66734,0,21181,99
0.034975723791,0.000187969924812,115222237,T,A,66732,2334,21276,4
0.0,0.0,11854500,C,A,66732,0,21280,0
3.0325085e-05,0.00117481203008,11863038,G,A,65952,2,21255,25
0.0,4.6992481203e-05,119964900,C,T,66696,0,21279,1
1.4983518e-05,0.000187969924812,152284886,G,A,66740,1,21276,4
1.49884590001e-05,9.3984962406e-05,155262968,C,T,66718,1,21278,2
0.970422535211,0.96954887218,156563813,G,A,66740,64766,648,20632
0.0,0.000140977443609,156843392,T,A,48802,0,21277,3
0.0,0.0,156849128,G,T,66030,0,21280,0
0.014425816513,0.000187969924812,159175494,C,T,66686,962,21276,4
7.5093115e-05,0.000281954887218,160011281,G,A,66584,5,21274,6
0.0,4.6992481203e-05,169524538,T,C,66694,0,21279,1
3.1559679e-05,4.6992481203e-05,171083479,G,A,63372,2,21279,1
1.5015466e-05,0.0,17349180,G,A,66598,1,21280,0
0.0,4.6992481203e-05,173873149,G,A,66696,0,21279,1
0.009733345331,4.6992481203e-05,17597423,C,T,66678,649,21279,1
0.0,0.0,197062298,G,A,66508,0,21280,0
4.6329184e-05,0.0,197070620,A,G,64754,3,21280,0
0.0,0.000516917293233,197390140,C,T,66572,0,21269,11
4.4953249e-05,4.6992481203e-05,197390534,C,T,66736,3,21279,1
0.014940274559,0.207142857143,201035071,G,A,56090,838,16872,4408
0.0,9.3984962406e-05,216051224,T,C,66716,0,21278,2
1.49925040001e-05,0.000375939849624,216419934,A,C,66700,1,21272,8
4.5387152e-05,4.6992481203e-05,230841679,C,T,66098,3,21279,1
0.005310371726,0.000281954887218,23233346,G,A,66662,354,21274,6
0.0,9.3984962406e-05,240656738,G,A,51688,0,21278,2
0.0,0.000234962406015,241676979,C,T,66718,0,21275,5
0.0,4.6992481203e-05,24192112,A,T,66740,0,21279,1
0.0,0.000657894736842,35250901,C,T,66730,0,21266,14
0.0,0.000751879699248,41284190,C,G,61308,0,21264,16
0.004958047292,4.6992481203e-05,43296522,G,A,34086,169,21279,1
0.0,9.3984962406e-05,43396718,G,T,65432,0,21278,2
0.0,9.3984962406e-05,45974520,G,A,66564,0,21278,2
0.0,0.000610902255639,45974647,G,A,66732,0,21267,13
3.0114133e-05,0.0,46660532,G,A,66414,2,21280,0
0.0,9.3984962406e-05,53679181,C,T,66736,0,21278,2
3.8960533e-05,4.6992481203e-05,9322320,C,G,51334,2,21279,1
1.49857640001e-05,4.6992481203e-05,94490534,G,A,66730,1,21279,1
1.49988e-05,0.000140977443609,94564355,G,A,66672,1,21277,3
1.5083866e-05,9.3984962406e-05,97564154,C,T,66296,1,21278,2
```

There 2 variants with MAF>5%. 
```
case3. 0.970422535211,0.96954887218,156563813,G,A,66740,64766,648,20632
0.014940274559,0.207142857143,201035071,G,A,56090,838,16872,4408
```


case3.

```
clinvar_alleles.single.b37_Pathogenic.vcf:1	156563813	.	GAAG A	MEASURESET_TYPE=Variant;MEASURESET_ID=268119;RCV=RCV000258817;ALLELE_ID=263645;SYMBOL=NAXE;HGVS_C=NM_144772.2:c.804_807delGAAGinsA;HGVS_P=NP_658985.2:p.Lys270del;MOLECULAR_CONSEQUENCE=NM_144772.2:c.804_807delGAAGinsA:inframe_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=ENCEPHALOPATHY..PROGRESSIVE..EARLY-ONSET..WITH_BRAIN_EDEMA_AND/OR_LEUKOENCEPHALOPATHY|ENCEPHALOPATHY..PROGRESSIVE..EARLY-ONSET..WITH_BRAIN_EDEMA_AND/OR_LEUKOENCEPHALOPATHY;ALL_PMIDS=27616477;ORIGIN=germline;XREFS=MedGen:CN239055|OMIM:608862.0002|OMIM:608862.0003|OMIM:608862.0004|OMIM:608862.0005|OMIM:608862.0006|OMIM:608862.0007|OMIM:617186

Pathogenic_positions_present_3studies.freq:0.970422535211,0.96954887218,156563813,G,A,66740,64766,648,20632
```

different alleles

```
clinvar_alleles.single.b37_Pathogenic.vcf:1	201035071	.	G	C	MEASURESET_TYPE=Variant;MEASURESET_ID=143198;RCV=RCV000132734;ALLELE_ID=152916;SYMBOL=CACNA1S;HGVS_C=NM_000069.2:c.2748C>G;HGVS_P=NP_000060.2:p.His916Gln;MOLECULAR_CONSEQUENCE=NM_000069.2:c.2748C>G:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=GeneReviews;ALL_TRAITS=Hypokalemic_periodic_paralysis_1|Hypokalemic_periodic_paralysis_1;ALL_PMIDS=20298421..20301512..21845430..23788249;AGE_OF_ONSET=Childhood;PREVALENCE=1-9_/_100_000;ORIGIN=germline;XREFS=GeneReviews:NBK1338|Genetic_Alliance:Hypokalemic+periodic+paralysis/3661|Genetics_Home_Reference:hypokalemic-periodic-paralysis|MedGen:C3714580|MedGen:CN031165|OMIM:170400|Orphanet:681

Pathogenic_positions_present_3studies.freq:0.014940274559,0.207142857143,201035071,G,A,56090,838,16872,4408
```
# Compare CONVERGE and CLINVAR

We don't consider EXAC here

Extrcact position from converge
```
awk '{print $2}' converge.maf.chr1.frq.count | sort | uniq >../clinvar_vs_converge/chr1_ONLY_converge.pos
```

Variants which are in CLINVAR and CONVERGE. But not in EXAC
```
152285219
156100479
171621616
179544941
24124208
27240332
29344900
35226920
40737681
45973163
55464869
55464881
6528438
70881670
85733374
```

We obtained them by
```
comm -23 t2 Pathogenic_positions_present_3studies.txt >Pathogenic_positions_present_CONVERGE_CLINVAR_notEXAC.pos
```

get FREQ by

```
while read line; do awk '{if($2=='$line') print}' ../freq_CONVERGE/converge.maf.chr1.frq.count;done<Pathogenic_positions_present_CONVERGE_CLINVAR_notEXAC.pos 
```

```
1	152285219	2	21280	G:21279	A:1
1	156100479	2	21280	C:21279	G:1
MAF>=4 % 1	171621616	2	21280	G:21195	A:85
1	179544941	2	21280	G:21279	A:1
1	24124208	2	21280	G:21278	A:2
1	27240332	2	21280	G:21278	A:2
1	29344900	2	21280	C:21280	T:0
1	35226920	2	21280	G:21278	A:2
1	40737681	2	21280	C:21279	T:1
1	45973163	2	21280	C:21279	T:1
1	55464869	2	21280	G:21279	A:1
1	55464881	2	21280	C:21280	T:0
1	6528438	2	21280	C:21279	G:1
1	70881670	2	21280	C:21279	T:1
MAF>5% 19% 1	85733374	2	21280	C:17881	T:3399
```



