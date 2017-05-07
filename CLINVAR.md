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
```
1  Common and 1 almost common

```
1	171621616	2	21280	G:21195	A:85 --- 4%
1	85733374	2	21280	C:17881	T:3399 --- 19%
```

From Exac:

```
NFE=1/66686
EAS=80/8654=0.9%
1	171621616	rs74315337	G	A,C,T	108105.16	PASS	AC=83,1,1;AC_AFR=1,0,0;AC_AMR=0,0,0;AC_Adj=83,1,1;AC_EAS=80,0,0;AC_FIN=0,0,0;AC_Het=79,1,1,0,0,0;AC_Hom=2,0,0;AC_NFE=1,1,0;AC_OTH=0,0,0;AC_SAS=1,0,1;AF=6.836e-04,8.236e-06,8.236e-06;AN=121412;AN_AFR=10386;AN_AMR=11552;AN_Adj=121266;AN_EAS=8654;AN_FIN=6586;AN_NFE=66686;AN_OTH=904;AN_SAS=16498;BaseQRankSum=1.21;ClippingRankSum=0.030;DB;DP=1810517;FS=0.000;GQ_MEAN=70.17;GQ_STDDEV=34.56;Het_AFR=1,0,0,0,0,0;Het_AMR=0,0,0,0,0,0;Het_EAS=76,0,0,0,0,0;Het_FIN=0,0,0,0,0,0;Het_NFE=1,1,0,0,0,0;Het_OTH=0,0,0,0,0,0;Het_SAS=1,0,1,0,0,0;Hom_AFR=0,0,0;Hom_AMR=0,0,0;Hom_EAS=2,0,0;Hom_FIN=0,0,0;Hom_NFE=0,0,0;Hom_OTH=0,0,0;Hom_SAS=0,0,0;InbreedingCoeff=0.0237;MQ=59.70;MQ0=0;MQRankSum=0.279;NCC=9;POSITIVE_TRAIN_SITE;QD=14.48;ReadPosRankSum=0.216;VQSLOD=6.15;culprit=FS;DP_HIST=2|53|268|499|9517|25983|14153|5088|2523|1216|607|311|190|103|59|43|28|19|11|33,0|0|0|0|1|1|7|12|9|12|7|5|8|4|1|5|1|2|0|6,0|0|0|0|0|0|0|0|0|0|1|0|0|0|0|0|0|0|0|0,0|0|0|0|1|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0;GQ_HIST=6|6|2|8|205|133|200|214|126|217|262|161|27763|11160|4240|4851|3232|1279|1657|4984,0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|81,0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|1,0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|1;DOUBLETON_DIST=.,.,.;AC_MALE=41,0,0;AC_FEMALE=42,1,1;AN_MALE=67226;AN_FEMALE=54040;AC_CONSANGUINEOUS=0,0,0;AN_CONSANGUINEOUS=2162;Hom_CONSANGUINEOUS=0,0,0;CSQ=A|stop_gained|HIGH|MYOC|ENSG00000034971|Transcript|ENST00000037502|protein_coding|1/3||ENST00000037502.6:c.136C>T|ENSP00000037502.5:p.Arg46Ter|208|136|46|R/*|Cga/Tga|rs74315337&CM990907|1||-1|SNV||HGNC|7610|YES||CCDS1297.1|ENSP00000037502|MYOC_HUMAN|B4DV60_HUMAN|UPI00000012D6|||hmmpanther:PTHR23192&hmmpanther:PTHR23192:SF11||A:0.0014|A:0|A:0||A:0.0069|A:0|A:0|||pathogenic||1&1||||||POSITION:0.0897689768976898&ANN_ORF:802.149&MAX_ORF:802.149|||HC|CGG|,C|missense_variant|MODERATE|MYOC|ENSG00000034971|Transcript|ENST00000037502|protein_coding|1/3||ENST00000037502.6:c.136C>G|ENSP00000037502.5:p.Arg46Gly|208|136|46|R/G|Cga/Gga|rs74315337&CM990907|2||-1|SNV||HGNC|7610|YES||CCDS1297.1|ENSP00000037502|MYOC_HUMAN|B4DV60_HUMAN|UPI00000012D6|deleterious(0)|benign(0.411)|hmmpanther:PTHR23192&hmmpanther:PTHR23192:SF11||A:0.0014|A:0|A:0||A:0.0069|A:0|A:0|||pathogenic||1&1||||||||||CGG|,T|synonymous_variant|LOW|MYOC|ENSG00000034971|Transcript|ENST00000037502|protein_coding|1/3||ENST00000037502.6:c.136C>A|ENST00000037502.6:c.136C>A(p.%3D)|208|136|46|R|Cga/Aga|rs74315337&CM990907|3||-1|SNV||HGNC|7610|YES||CCDS1297.1|ENSP00000037502|MYOC_HUMAN|B4DV60_HUMAN|UPI00000012D6|||hmmpanther:PTHR23192&hmmpanther:PTHR23192:SF11||A:0.0014|A:0|A:0||A:0.0069|A:0|A:0|||pathogenic||1&1||||||||||CGG|;AC_POPMAX=80,1,1;AN_POPMAX=8654,66686,16498;POPMAX=EAS,NFE,SAS;clinvar_measureset_id=7955,NA,NA;clinvar_conflicted=0,NA,NA;clinvar_pathogenic=1,NA,NA;clinvar_mut=ALT,NA,NA;K1_RUN=G:1,G:1,G:1;K2_RUN=GG:0,GG:0,GG:0;K3_RUN=GGC:0,GGC:0,GGC:0;ESP_AF_POPMAX=0,0,0;ESP_AF_GLOBAL=0,0,0;ESP_AC=0,0,0;KG_AF_POPMAX=0.006899999920278788,0,0;KG_AF_GLOBAL=0.0013977636117488146,0,0;KG_AC=7,0,0

C/T
NFE=3474/66528=5.2%
EAS=1313/8642=15.2%
1	85733374	.	CCTT	TCTT,C	9850970.88	PASS	AC=7761,2;AC_AFR=113,0;AC_AMR=950,1;AC_Adj=7754,2;AC_EAS=1313,0;AC_FIN=299,0;AC_Het=7074,2,0;AC_Hom=340,0;AC_NFE=3474,0;AC_OTH=52,0;AC_SAS=1553,1;AF=0.064,1.647e-05;AN=121412;AN_AFR=10380;AN_AMR=11560;AN_Adj=121124;AN_EAS=8642;AN_FIN=6614;AN_NFE=66528;AN_OTH=904;AN_SAS=16496;BaseQRankSum=-2.562e+00;ClippingRankSum=-2.140e-01;DP=1816174;FS=1.122;GQ_MEAN=151.81;GQ_STDDEV=278.81;Het_AFR=111,0,0;Het_AMR=876,1,0;Het_EAS=1119,0,0;Het_FIN=285,0,0;Het_NFE=3270,0,0;Het_OTH=40,0,0;Het_SAS=1373,1,0;Hom_AFR=1,0;Hom_AMR=37,0;Hom_EAS=97,0;Hom_FIN=7,0;Hom_NFE=102,0;Hom_OTH=6,0;Hom_SAS=90,0;InbreedingCoeff=0.0279;MQ=59.68;MQ0=0;MQRankSum=0.075;NCC=7;QD=13.30;ReadPosRankSum=0.322;VQSLOD=3.54;culprit=InbreedingCoeff;DP_HIST=1|128|60|99|35644|10867|3875|1407|1090|1062|1064|984|884|772|625|524|321|264|192|843,0|2|4|14|39|92|172|340|512|672|799|795|761|677|565|479|296|241|183|777,0|0|0|0|0|0|0|0|0|1|0|1|0|0|0|0|0|0|0|0;GQ_HIST=4|4|5|5|153|21|47|37|34|41|54|39|39768|5335|1534|1842|1068|445|509|9761,3|0|0|1|0|0|1|0|3|2|3|3|4|6|2|6|2|4|4|7376,0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|2;DOUBLETON_DIST=.,0.0542593770698;AC_MALE=4367,1;AC_FEMALE=3387,1;AN_MALE=67228;AN_FEMALE=53896;AC_CONSANGUINEOUS=188,0;AN_CONSANGUINEOUS=2164;Hom_CONSANGUINEOUS=16,0;CSQ=-|inframe_deletion|MODERATE|BCL10|ENSG00000142867|Transcript|ENST00000370580|protein_coding|3/3||ENST00000370580.1:c.635_637delAAG|ENSP00000359612.1:p.Glu212del|1373-1375|635-637|212-213|EG/G|gAAGga/gga||2||-1|SNV|1|HGNC|989|YES||CCDS704.1|ENSP00000359612|BCL10_HUMAN||UPI000012682F|||Low_complexity_(Seg):seg|||||||||||||||||||||||TCCTTC|,-|downstream_gene_variant|MODIFIER|Y_RNA|ENSG00000223254|Transcript|ENST00000411322|misc_RNA|||||||||||2|3290|1|SNV|1|RFAM||YES||||||||||||||||||||||||||||||||TCCTTC|,T|missense_variant|MODERATE|BCL10|ENSG00000142867|Transcript|ENST00000370580|protein_coding|3/3||ENST00000370580.1:c.638G>A|ENSP00000359612.1:p.Gly213Glu|1376|638|213|G/E|gGa/gAa||1||-1|SNV|1|HGNC|989|YES||CCDS704.1|ENSP00000359612|BCL10_HUMAN||UPI000012682F|tolerated(0.28)|benign(0.003)||||||||||||||||||||||||TCCTTC|,T|downstream_gene_variant|MODIFIER|Y_RNA|ENSG00000223254|Transcript|ENST00000411322|misc_RNA|||||||||||1|3289|1|SNV|1|RFAM||YES||||||||||||||||||||||||||||||||TCCTTC|;AC_POPMAX=1313,1;AN_POPMAX=8642,11560;POPMAX=EAS,AMR;clinvar_measureset_id=NA,6258;clinvar_conflicted=NA,0;clinvar_pathogenic=NA,1;clinvar_mut=NA,ALT;K1_RUN=C:1,C:1;K2_RUN=CC:0,CC:0;K3_RUN=CCT:0,CCT:0;ESP_AF_POPMAX=NA,0;ESP_AF_GLOBAL=NA,0;ESP_AC=NA,0;KG_AF_POPMAX=NA,0;KG_AF_GLOBAL=NA,0;KG_AC=NA,0
```




```
1	171621616	.	G	A	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=7955;RCV=RCV000008418;ALLELE_ID=22994;SYMBOL=MYOC;HGVS_C=NM_000261.1:c.136C>T;HGVS_P=NP_000252.1:p.Arg46Ter;MOLECULAR_CONSEQUENCE=NM_000261.1:c.136C>T:nonsense;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Glaucoma_1..open_angle..a..autosomal_recessive|GLAUCOMA_1..OPEN_ANGLE..A..AUTOSOMAL_RECESSIVE;ALL_PMIDS=10330365;ORIGIN=germline;XREFS=MedGen:C4016749
```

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

# New May 6 2017


- Do you know how many clinvar variants are NOT found in ExAC? As another angle to set our paper apart from ExAC, I'm wondering if there are a set of variants in clinvar that are in non-exonic regions such that ExAC can't say anything about their pathogenicity but CONVERGE can? You showed 1 variant that was in CONVERGE, common, but not in ExAC. Is that the only variant in clinvar that is not in ExAC?

to get pos which are on Clinvar but not in COnvergE

```
while read line ; do comm -13 posCLINVAR/clinvar_2017013-chr${line}.pos ../freq_EXAC/${line}_NFE.pos >clinvar_notEXaC/${line}.pos;done<~/code/ROP-internal/chr.txt
```

```
   5193 10.pos
   9414 11.pos
   6805 12.pos
   6008 13.pos
   3851 14.pos
   4469 15.pos
   7542 16.pos
  10545 17.pos
   2650 18.pos
   5931 19.pos
  10398 1.pos
   2547 20.pos
   1568 21.pos
   2458 22.pos
  13949 2.pos
   7225 3.pos
   4004 4.pos
   8089 5.pos
   5192 6.pos
   6098 7.pos
   4083 8.pos
   5624 9.pos
   7571 X.pos
 141214 total
```

```
while read line ; do comm -12 ${line}.pos ../../freq_CONVERGE/converge.maf.chr${line}.frq.pos | sort >1_CONVERGE.pos;done<~/code/CONVERGE-CLINVAR-internal/chr.txt
```

