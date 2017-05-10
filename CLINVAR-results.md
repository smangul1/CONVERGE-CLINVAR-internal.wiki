Cases:
1) common in CONVERGE and rare (<5%) in NFE and present in CLINVAR as pathogenic  
2) rare (<5%) in CONVERGE and common in NFE and present in CLINVAR as pathogenic 
3) common in CONVERGE and common in NFE and present in CLINVAR as pathogenic 
4) present in CONVERGE and not present in NFE and present in CLINVAR as pathogenic  



# Update May 10

Rerun extracting EXAC freq from vcf
```
while read line; do python ~/code/CONVERGE-CLINVAR-internal/vcf2freq.py ~/scratch/CONVERGE_CLINVAR/ExAC.r0.3.1.sites.vep_chr${line}.vcf ${line}_NFE.csv ${line} NFE 1;done<~/code/CONVERGE-CLINVAR-internal/chr.txt 
```


i use this command to compare EXAC, CONVERGE, and CLINVAR

```
while read line; do python ~/code/CONVERGE-CLINVAR-internal/compare_clinvar_converge_exac.py ../freq_EXAC_supportedByAnyIndividuals/${line}_NFE.csv ../freq_CONVERGE/converge.maf.chr${line}.frq.count ${line} chr${line};done<~/code/CONVERGE-CLINVAR-internal/chr.txt 
```

results are here
```
/u/home/s/serghei/project/CONVERGE/clinvarNew
```

```
12,6.1998843e-05,0.0508928571429,112241766,G,A,48388,3,20197,1083,G,A,MEASURESET_TYPE=Variant;MEASURESET_ID=18390;RCV=RCV000020058|RCV000020059|RCV000020060|RCV000020061|RCV000020062;ALLELE_ID=33429;SYMBOL=ALDH2;HGVS_C=NM_000690.3:c.1510G>A;HGVS_P=NP_000681.2:p.Glu504Lys;MOLECULAR_CONSEQUENCE=NM_000690.3:c.1510G>A:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic|protective|risk_factor;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Acute_alcohol_sensitivity|ALCOHOL_SENSITIVITY..ACUTE|Alcohol_dependence|Susceptibility_to_hangover|Sublingual_nitroglycerin..susceptibility_to_poor_response_to|Esophageal_cancer..alcohol-related..susceptibility_to;ALL_PMIDS=10627091..10780266..15654505..16046871..16440063..17885622..18056758..20010786..2987944..4065146..6582480..7180842..7593603..8903321;ORIGIN=germline;XREFS=Genetic_Alliance:Acute+alcohol+sensitivity/7630|MedGen:C2674838|OMIM:610251|Genetic_Alliance:Alcohol+dependence/7663|MedGen:C0001973|OMIM:100650.0001|OMIM:103720.0001|OMIM:103720.0002|OMIM:103730.0001|OMIM:103730.0002|OMIM:103780|MedGen:C2608086|MedGen:C2676227|MedGen:C3149226
13,0.001934555052,0.0555921052632,20763612,C,T,66682,129,20097,1183,C,T,MEASURESET_TYPE=Variant;MEASURESET_ID=17023;RCV=RCV000018550|RCV000080365|RCV000146005|RCV000211759;ALLELE_ID=32062;SYMBOL=GJB2;HGVS_C=NM_004004.5:c.109G>A;HGVS_P=NP_003995.2:p.Val37Ile;MOLECULAR_CONSEQUENCE=NM_004004.5:c.109G>A:missense_variant;CLINICAL_SIGNIFICANCE=Likely_pathogenic|Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=criteria_provided..multiple_submitters..no_conflicts;GOLD_STARS=2;ALL_SUBMITTERS=OMIM|GeneReviews|Emory_Genetics_Laboratory..Emory_University|Division_of_Human_Genetics..Children's_Hospital_of_Philadelphia|UCLA_Clinical_Genomics_Center..UCLA|GeneDx|Genetic_Services_Laboratory..University_of_Chicago|Centre_for_Mendelian_Genomics..University_Medical_Centre_Ljubljana|Laboratory_for_Molecular_Medicine..Partners_HealthCare_Personalized_Medicine|Genetics_Diagnostic_Laboratory..Children's_Hospital_of_Eastern_Ontario;ALL_TRAITS=Deafness..autosomal_recessive_1A|DEAFNESS..AUTOSOMAL_RECESSIVE_1A|DFNB_1_Nonsyndromic_Hearing_Loss_and_Deafness|not_provided|Not_Provided|Hearing_impairment|Non-syndromic_genetic_deafness;ALL_PMIDS=10982180..12121355..12505163..16840571..17036313..17041943..17935238..2003..2006..2012..20301449..20301607..22574200..23873582..25326637..26832775..9529365|23757202|18414213..24651602..25741868|16380907..17036313..17935238..18414213..24033266;INHERITANCE_MODES=Autosomal_recessive_inheritance;AGE_OF_ONSET=Infancy;PREVALENCE=Congenital_deafness_affects_1_in_1..000_births|Congenital_deafness_affects_1_in_1..000_births.|DFNB1_accounts_for_approximately_50%_of_congenital..severe-to-profound..autosomal_recessive_nonsyndromic_hearing_loss_in_the_United_States..France..Britain..and_New_Zealand/Australia_[Denoyelle_et_al_1997..Green_et_al_1999]._Its_approximate_prevalence_in_the_general_population_is_14:100..000..based_on_the_following_calculation:_the_incidence_of_congenital_hereditary_hearing_impairment_is_1:2000_neonates..of_which_70%_have_nonsyndromic_hearing_loss._Seventy-five_to_80%_of_cases_of_nonsyndromic_hearing_loss_are_autosomal_recessive:_of_these..50%_result_from_GJB2_mutations._Thus..5:10..000_x_0.7_x_0.8_x_0.5__eq__14:100..000.;ORIGIN=germline|not_provided|unknown;XREFS=GeneReviews:NBK1272|Genetic_Alliance:Deafness%2C+autosomal+recessive+1A/8159|Genetic_Testing_Registry_(GTR):GTR000056463|Genetic_Testing_Registry_(GTR):GTR000073172|Genetic_Testing_Registry_(GTR):GTR000091949|Genetic_Testing_Registry_(GTR):GTR000091951|Genetic_Testing_Registry_(GTR):GTR000256512|Genetic_Testing_Registry_(GTR):GTR000323135|Genetic_Testing_Registry_(GTR):GTR000323596|Genetic_Testing_Registry_(GTR):GTR000326557|Genetic_Testing_Registry_(GTR):GTR000335368|Genetic_Testing_Registry_(GTR):GTR000500213|Genetic_Testing_Registry_(GTR):GTR000501122|Genetic_Testing_Registry_(GTR):GTR000501789|Genetic_Testing_Registry_(GTR):GTR000501790|Genetic_Testing_Registry_(GTR):GTR000501845|Genetic_Testing_Registry_(GTR):GTR000502361|Genetic_Testing_Registry_(GTR):GTR000507864|Genetic_Testing_Registry_(GTR):GTR000510415|Genetic_Testing_Registry_(GTR):GTR000512701|Genetic_Testing_Registry_(GTR):GTR000519426|Genetic_Testing_Registry_(GTR):GTR000529595|Genetic_Testing_Registry_(GTR):GTR000552033|MedGen:C2673759|OMIM:220290|Office_of_Rare_Diseases:1697|Orphanet:90636|UMLS:C2673759|MedGen:CN221809|Genetic_Alliance:Hearing+Impairment/3253|HP:HP:0000365|Human_Phenotype_Ontology:HP:0000365|Human_Phenotype_Ontology:HP:0000404|Human_Phenotype_Ontology:HP:0001728|Human_Phenotype_Ontology:HP:0001729|Human_Phenotype_Ontology:HP:0001754|Human_Phenotype_Ontology:HP:0008560|Human_Phenotype_Ontology:HP:0008563|MedGen:CN000341|Genetic_Testing_Registry_(GTR):GTR000528277|Genetics_Home_Reference:nonsyndromic-hearing-loss|MedGen:CN043648|Orphanet:87884|Orphanet:ORPHA87884
19,0.042511092457,0.0695018796992,5831840,C,T,66712,2836,19801,1479,C,T,MEASURESET_TYPE=Variant;MEASURESET_ID=16239;RCV=RCV000017626;ALLELE_ID=31278;SYMBOL=FUT6;HGVS_C=NM_000150.2:c.739G>A;HGVS_P=NP_000141.1:p.Glu247Lys;MOLECULAR_CONSEQUENCE=NM_000150.2:c.739G>A:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Fucosyltransferase_6_deficiency|FUCOSYLTRANSFERASE_6_DEFICIENCY;ALL_PMIDS=8175676;ORIGIN=germline;XREFS=Genetic_Alliance:Fucosyltransferase+6+deficiency/8447|MedGen:C3151219|OMIM:613852
3,1.4984865e-05,0.0479793233083,170201230,C,T,66734,1,20259,1021,C,T,MEASURESET_TYPE=Variant;MEASURESET_ID=126446;RCV=RCV000114374;ALLELE_ID=131974;SYMBOL=SLC7A14;HGVS_C=NM_020949.2:c.988G>A;HGVS_P=NP_066000.2:p.Gly330Arg;MOLECULAR_CONSEQUENCE=NM_020949.2:c.988G>A:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Retinitis_pigmentosa_68|RETINITIS_PIGMENTOSA_68;ALL_PMIDS=24670872;AGE_OF_ONSET=Adolescent;PREVALENCE=1-5_/_10_000;ORIGIN=germline;XREFS=MedGen:C3810380|OMIM:615725|Orphanet:791
6,0.00034537646,0.0634398496241,46677098,C,A,66594,23,19930,1350,C,A,MEASURESET_TYPE=Variant;MEASURESET_ID=7914;RCV=RCV000008376;ALLELE_ID=22953;SYMBOL=PLA2G7;HGVS_C=NM_001168357.1:c.835G>T;HGVS_P=NP_001161829.1:p.Val279Phe;MOLECULAR_CONSEQUENCE=NM_001168357.1:c.835G>T:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Platelet-activating_factor_acetylhydrolase_deficiency|PLATELET-ACTIVATING_FACTOR_ACETYLHYDROLASE_DEFICIENCY;ALL_PMIDS=10194471..16787988..8675689..9412624;ORIGIN=germline;XREFS=Genetic_Alliance:Platelet-activating+factor+acetylhydrolase+deficiency/9122|MedGen:C1866472|OMIM:614278
```


Am i missing those?
```
15:45409472 (triallelic SNP in ExAC, should use the second most common allele in ExAC and see whether that allele is less than 0.05)
1:201035071 
20:10639222
2:241812428 
6:51824680 (also triallelic) 
8:133900495
```

- No. all of them have different alleles in the CLINVAR compared to EXAC/CONVEGRE

### Number  of BENIGN variants common in CONVEGRE ana rare in EXAC

```
/u/home/s/serghei/project/CONVERGE/clinvarNew
77 chr10.BENIGN
36 chr11.BENIGN
43 chr12.BENIGN
26 chr13.BENIGN
39 chr14.BENIGN
52 chr15.BENIGN
57 chr16.BENIGN
61 chr17.BENIGN
13 chr18.BENIGN
65 chr19.BENIGN
101 chr1.BENIGN
18 chr20.BENIGN
18 chr21.BENIGN
24 chr22.BENIGN
168 chr2.BENIGN
61 chr3.BENIGN
46 chr4.BENIGN
56 chr5.BENIGN
72 chr6.BENIGN
56 chr7.BENIGN
36 chr8.BENIGN
58 chr9.BENIGN
```

```
10,0.290789473684,127511790,G,T,15092,6188,G,T,MEASURESET_TYPE=Variant;MEASURESET_ID=225268;RCV=RCV000210862;ALLELE_ID=227033;SYMBOL=UROS;HGVS_C=NM_001324039.1:c.-219C>A;MOLECULAR_CONSEQUENCE=NM_000375.2:c.-219C>A:5_prime_UTR_variant|NR_136675.1:n.48C>A:non-coding_transcript_variant;CLINICAL_SIGNIFICANCE=Benign|Pathogenic;PATHOGENIC=1;BENIGN=1;CONFLICTED=1;REVIEW_STATUS=criteria_provided..conflicting_interpretations;GOLD_STARS=1;ALL_SUBMITTERS=GeneReviews|Illumina_Clinical_Services_Laboratory..Illumina;ALL_TRAITS=Congenital_erythropoietic_porphyria|Congenital_Erythropoietic_Porphyria;ALL_PMIDS=24027798;AGE_OF_ONSET=All_ages;PREVALENCE=<1_/_1_000_000;ORIGIN=germline;XREFS=GeneReviews:NBK154652|Genetic_Alliance:Congenital+Porphyria/1863|MedGen:C0162530|OMIM:263700|Office_of_Rare_Diseases:4446|Orphanet:79277
11,0.815930451128,17298125,C,G,3917,17363,C,G,MEASURESET_TYPE=Variant;MEASURESET_ID=127108;RCV=RCV000114966;ALLELE_ID=132617;SYMBOL=NUCB2;HGVS_C=NM_005013.2:c.-406C>G;MOLECULAR_CONSEQUENCE=NM_005013.2:c.-406C>G:2KB_upstream_variant;CLINICAL_SIGNIFICANCE=Likely_pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=Genomic_Research_Center..Shahid_Beheshti_University_of_Medical_Sciences;ALL_TRAITS=not_provided|not_provided;ORIGIN=somatic;XREFS=MedGen:CN221809|OMIM:608020
17,0.584680451128,32579788,A,G,8838,12442,A,G,MEASURESET_TYPE=Variant;MEASURESET_ID=14207;RCV=RCV000015271|RCV000015272|RCV000015273|RCV000015274;ALLELE_ID=29246;SYMBOL=CCL2;CLINICAL_SIGNIFICANCE=Pathogenic|risk_factor;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Spina_bifida..susceptibility_to|SPINA_BIFIDA..SUSCEPTIBILITY_TO|Coronary_artery_disease..modifier_of|Coronary_artery_disease..development_of..in_hiv|Mycobacterium_tuberculosis..susceptibility_to;ALL_PMIDS=11500196..15466648..16352737..16596675..18940815;ORIGIN=germline;XREFS=MedGen:C1834750|MedGen:C1834751|Genetic_Alliance:Mycobacterium+tuberculosis%2C+susceptibility+to+infection+by/5011|MedGen:C1834752|OMIM:607948
19,0.161842105263,13007458,C,T,17836,3444,C,T,MEASURESET_TYPE=Variant;MEASURESET_ID=221908;RCV=RCV000207433;ALLELE_ID=223593;SYMBOL=GCDH;HGVS_C=NM_000159.3:c.852+223C>T;MOLECULAR_CONSEQUENCE=NM_000159.3:c.852+223C>T:intron_variant;CLINICAL_SIGNIFICANCE=Likely_pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=National_Institute_of_Mental_Health_and_Neurosciences;ALL_TRAITS=Glutaric_aciduria..type_1;INHERITANCE_MODES=Autosomal_recessive_inheritance;AGE_OF_ONSET=Infancy;PREVALENCE=>1_/_1000;ORIGIN=germline;XREFS=Genetic_Alliance:Glutaric+Acidemia+I/3110|Genetic_Testing_Registry_(GTR):GTR000300993|Genetic_Testing_Registry_(GTR):GTR000500613|Genetic_Testing_Registry_(GTR):GTR000500614|Genetic_Testing_Registry_(GTR):GTR000501218|Genetic_Testing_Registry_(GTR):GTR000503102|Genetic_Testing_Registry_(GTR):GTR000503116|Genetic_Testing_Registry_(GTR):GTR000507579|Genetic_Testing_Registry_(GTR):GTR000521394|Genetic_Testing_Registry_(GTR):GTR000522527|Genetic_Testing_Registry_(GTR):GTR000530097|Genetic_Testing_Registry_(GTR):GTR000552033|Genetic_Testing_Registry_(GTR):GTR000552177|Genetic_Testing_Registry_(GTR):GTR000552248|MedGen:C0268595|OMIM:231670|Office_of_Rare_Diseases:6522|Orphanet:25|SNOMED_CT:360416003|SNOMED_CT:76175005
19,0.163157894737,13010643,G,T,17808,3472,G,T,MEASURESET_TYPE=Variant;MEASURESET_ID=208505;RCV=RCV000190519|RCV000336585;ALLELE_ID=205030;SYMBOL=GCDH;HGVS_C=NM_000159.3:c.*288G>T;MOLECULAR_CONSEQUENCE=NM_000159.3:c.*288G>T:3_prime_UTR_variant|NR_102316.1:n.1768G>T:non-coding_transcript_variant;CLINICAL_SIGNIFICANCE=Benign|Likely_pathogenic;PATHOGENIC=1;BENIGN=1;CONFLICTED=1;REVIEW_STATUS=criteria_provided..conflicting_interpretations;GOLD_STARS=1;ALL_SUBMITTERS=National_Institute_of_Mental_Health_and_Neurosciences|Illumina_Clinical_Services_Laboratory..Illumina;ALL_TRAITS=Glutaric_aciduria..type_1|GLUTARIC_ACIDEMIA_I|Glutaric_acidemia|Glutaric_Acidemia;INHERITANCE_MODES=Autosomal_recessive_inheritance;AGE_OF_ONSET=Infancy;PREVALENCE=>1_/_1000;ORIGIN=germline;XREFS=Genetic_Alliance:Glutaric+Acidemia+I/3110|Genetic_Testing_Registry_(GTR):GTR000300993|Genetic_Testing_Registry_(GTR):GTR000500613|Genetic_Testing_Registry_(GTR):GTR000500614|Genetic_Testing_Registry_(GTR):GTR000501218|Genetic_Testing_Registry_(GTR):GTR000503102|Genetic_Testing_Registry_(GTR):GTR000503116|Genetic_Testing_Registry_(GTR):GTR000507579|Genetic_Testing_Registry_(GTR):GTR000521394|Genetic_Testing_Registry_(GTR):GTR000522527|Genetic_Testing_Registry_(GTR):GTR000530097|Genetic_Testing_Registry_(GTR):GTR000552033|Genetic_Testing_Registry_(GTR):GTR000552177|Genetic_Testing_Registry_(GTR):GTR000552248|MedGen:C0268595|OMIM:231670|Office_of_Rare_Diseases:6522|Orphanet:25|SNOMED_CT:360416003|SNOMED_CT:76175005|Human_Phenotype_Ontology:HP:0003530|MedGen:CN003186
2,0.186654135338,172305177,C,T,17308,3972,C,T,MEASURESET_TYPE=Variant;MEASURESET_ID=191260;RCV=RCV000171450|RCV000341904;ALLELE_ID=189063;SYMBOL=DCAF17;HGVS_C=NM_025000.3:c.322-14C>T;MOLECULAR_CONSEQUENCE=NM_025000.3:c.322-14C>T:intron_variant;CLINICAL_SIGNIFICANCE=Benign|Likely_pathogenic;PATHOGENIC=1;BENIGN=1;CONFLICTED=1;REVIEW_STATUS=criteria_provided..conflicting_interpretations;GOLD_STARS=1;ALL_SUBMITTERS=Developmental_Genetics_Unit..King_Faisal_Specialist_Hospital_&_Research_Centre|Illumina_Clinical_Services_Laboratory..Illumina;ALL_TRAITS=not_provided|Not_provided|Hypogonadism..diabetes_mellitus..alopecia..mental_retardation_and_electrocardiographic_abnormalities|Woodhouse-Sakati_Syndrome;ALL_PMIDS=25741868|23447832..27489925;AGE_OF_ONSET=Adolescent;PREVALENCE=<1_/_1_000_000;ORIGIN=germline;XREFS=MedGen:CN221809|GeneReviews:NBK121988|Genetic_Alliance:Hypogonadism%2C+alopecia%2C+diabetes+mellitus%2C+mental+retardation%2C+and+extrapyramidal+syndrome/3649|MedGen:C0342286|OMIM:241080|Orphanet:3464|SNOMED_CT:237616002
3,0.578571428571,46411935,A,G,8968,12312,A,G,MEASURESET_TYPE=Variant;MEASURESET_ID=8189;RCV=RCV000008671|RCV000008674|RCV000008675;ALLELE_ID=23228;SYMBOL=CCR5;HGVS_C=NM_000579.3:c.-301+246A>G;MOLECULAR_CONSEQUENCE=NM_000579.3:c.-301+246A>G:intron_variant;CLINICAL_SIGNIFICANCE=Benign|Pathogenic|protective;PATHOGENIC=1;BENIGN=1;CONFLICTED=1;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Acquired_immunodeficiency_syndrome..delayed_progression_to|ACQUIRED_IMMUNODEFICIENCY_SYNDROME..DELAYED_PROGRESSION_TO|CCR5_PROMOTER_POLYMORPHISM|Human_immunodeficiency_virus_type_1..susceptibility_to;ALL_PMIDS=12610055..9742978|12815099..9742978;ORIGIN=germline;XREFS=MedGen:C4016730|OMIM:601373.0009|MedGen:C1836230|OMIM:158105.0001|OMIM:158105.0002|OMIM:600835.0001|OMIM:601156.0001|OMIM:601267.0001|OMIM:601373.0001|OMIM:601373.0005|OMIM:601373.0008|OMIM:603029.0002|OMIM:609423
4,0.952960526316,6295693,C,G,1001,20279,C,G,MEASURESET_TYPE=Variant;MEASURESET_ID=4528;RCV=RCV000004786;ALLELE_ID=19567;SYMBOL=WFS1;HGVS_C=NM_006005.3:c.713-1075C>G;MOLECULAR_CONSEQUENCE=NM_006005.3:c.713-1075C>G:intron_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Diabetes_mellitus..noninsulin-dependent..association_with|DIABETES_MELLITUS..NONINSULIN-DEPENDENT..ASSOCIATION_WITH;ALL_PMIDS=17603484;ORIGIN=germline;XREFS=MedGen:C4016960
6,0.366776315789,151948366,G,A,13475,7805,G,A,MEASURESET_TYPE=Variant;MEASURESET_ID=155877;RCV=RCV000143994;ALLELE_ID=165626;SYMBOL=CCDC170;CLINICAL_SIGNIFICANCE=Likely_pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=Department_of_Breast_and_Endocrine_Surgery..Kumamoto_University;ALL_TRAITS=Estrogen_resistance|Poor_prognosis|Estrogen_resistance|Breast_Cancer;ORIGIN=somatic;XREFS=MedGen:C1851467|OMIM:615363
```



# New results (May 8, 2017)

Obtained by running 

```
while read line ; do python ~/code/CONVERGE-CLINVAR-internal/compare_clinvar_converge_exac.py ../freq_EXAC_supportedByAnyIndividuals/${line}_NFE.csv ../freq_CONVERGE/converge.maf.chr${line}.frq.count ${line} ${line}_CLINVAR.csv;done<~/code/CONVERGE-CLINVAR-internal/chr.txt
```




- Results

header
```
chr,freqEXAC,freqCONVERGE,pos,allele_1,allele_2,REF_EXAC_COUNT,ALT_EXAC_COUNT,allele_1_count,allele_2_count, allele_1_CLINVAR, allele_2_CLINVAR, CLINVAR_DATA
```

```
12,6.1998843e-05,0.0508928571429,112241766,G,A,48388,3,20197,1083,G,A,MEASURESET_TYPE=Variant;MEASURESET_ID=18390;RCV=RCV000020058|RCV000020059|RCV000020060|RCV000020061|RCV000020062;ALLELE_ID=33429;SYMBOL=ALDH2;HGVS_C=NM_000690.3:c.1510G>A;HGVS_P=NP_000681.2:p.Glu504Lys;MOLECULAR_CONSEQUENCE=NM_000690.3:c.1510G>A:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic|protective|risk_factor;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Acute_alcohol_sensitivity|ALCOHOL_SENSITIVITY..ACUTE|Alcohol_dependence|Susceptibility_to_hangover|Sublingual_nitroglycerin..susceptibility_to_poor_response_to|Esophageal_cancer..alcohol-related..susceptibility_to;ALL_PMIDS=10627091..10780266..15654505..16046871..16440063..17885622..18056758..20010786..2987944..4065146..6582480..7180842..7593603..8903321;ORIGIN=germline;XREFS=Genetic_Alliance:Acute+alcohol+sensitivity/7630|MedGen:C2674838|OMIM:610251|Genetic_Alliance:Alcohol+dependence/7663|MedGen:C0001973|OMIM:100650.0001|OMIM:103720.0001|OMIM:103720.0002|OMIM:103730.0001|OMIM:103730.0002|OMIM:103780|MedGen:C2608086|MedGen:C2676227|MedGen:C3149226
13,0.001934555052,0.0555921052632,20763612,C,T,66682,129,20097,1183,C,T,MEASURESET_TYPE=Variant;MEASURESET_ID=17023;RCV=RCV000018550|RCV000080365|RCV000146005|RCV000211759;ALLELE_ID=32062;SYMBOL=GJB2;HGVS_C=NM_004004.5:c.109G>A;HGVS_P=NP_003995.2:p.Val37Ile;MOLECULAR_CONSEQUENCE=NM_004004.5:c.109G>A:missense_variant;CLINICAL_SIGNIFICANCE=Likely_pathogenic|Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=criteria_provided..multiple_submitters..no_conflicts;GOLD_STARS=2;ALL_SUBMITTERS=OMIM|GeneReviews|Emory_Genetics_Laboratory..Emory_University|Division_of_Human_Genetics..Children's_Hospital_of_Philadelphia|UCLA_Clinical_Genomics_Center..UCLA|GeneDx|Genetic_Services_Laboratory..University_of_Chicago|Centre_for_Mendelian_Genomics..University_Medical_Centre_Ljubljana|Laboratory_for_Molecular_Medicine..Partners_HealthCare_Personalized_Medicine|Genetics_Diagnostic_Laboratory..Children's_Hospital_of_Eastern_Ontario;ALL_TRAITS=Deafness..autosomal_recessive_1A|DEAFNESS..AUTOSOMAL_RECESSIVE_1A|DFNB_1_Nonsyndromic_Hearing_Loss_and_Deafness|not_provided|Not_Provided|Hearing_impairment|Non-syndromic_genetic_deafness;ALL_PMIDS=10982180..12121355..12505163..16840571..17036313..17041943..17935238..2003..2006..2012..20301449..20301607..22574200..23873582..25326637..26832775..9529365|23757202|18414213..24651602..25741868|16380907..17036313..17935238..18414213..24033266;INHERITANCE_MODES=Autosomal_recessive_inheritance;AGE_OF_ONSET=Infancy;PREVALENCE=Congenital_deafness_affects_1_in_1..000_births|Congenital_deafness_affects_1_in_1..000_births.|DFNB1_accounts_for_approximately_50%_of_congenital..severe-to-profound..autosomal_recessive_nonsyndromic_hearing_loss_in_the_United_States..France..Britain..and_New_Zealand/Australia_[Denoyelle_et_al_1997..Green_et_al_1999]._Its_approximate_prevalence_in_the_general_population_is_14:100..000..based_on_the_following_calculation:_the_incidence_of_congenital_hereditary_hearing_impairment_is_1:2000_neonates..of_which_70%_have_nonsyndromic_hearing_loss._Seventy-five_to_80%_of_cases_of_nonsyndromic_hearing_loss_are_autosomal_recessive:_of_these..50%_result_from_GJB2_mutations._Thus..5:10..000_x_0.7_x_0.8_x_0.5__eq__14:100..000.;ORIGIN=germline|not_provided|unknown;XREFS=GeneReviews:NBK1272|Genetic_Alliance:Deafness%2C+autosomal+recessive+1A/8159|Genetic_Testing_Registry_(GTR):GTR000056463|Genetic_Testing_Registry_(GTR):GTR000073172|Genetic_Testing_Registry_(GTR):GTR000091949|Genetic_Testing_Registry_(GTR):GTR000091951|Genetic_Testing_Registry_(GTR):GTR000256512|Genetic_Testing_Registry_(GTR):GTR000323135|Genetic_Testing_Registry_(GTR):GTR000323596|Genetic_Testing_Registry_(GTR):GTR000326557|Genetic_Testing_Registry_(GTR):GTR000335368|Genetic_Testing_Registry_(GTR):GTR000500213|Genetic_Testing_Registry_(GTR):GTR000501122|Genetic_Testing_Registry_(GTR):GTR000501789|Genetic_Testing_Registry_(GTR):GTR000501790|Genetic_Testing_Registry_(GTR):GTR000501845|Genetic_Testing_Registry_(GTR):GTR000502361|Genetic_Testing_Registry_(GTR):GTR000507864|Genetic_Testing_Registry_(GTR):GTR000510415|Genetic_Testing_Registry_(GTR):GTR000512701|Genetic_Testing_Registry_(GTR):GTR000519426|Genetic_Testing_Registry_(GTR):GTR000529595|Genetic_Testing_Registry_(GTR):GTR000552033|MedGen:C2673759|OMIM:220290|Office_of_Rare_Diseases:1697|Orphanet:90636|UMLS:C2673759|MedGen:CN221809|Genetic_Alliance:Hearing+Impairment/3253|HP:HP:0000365|Human_Phenotype_Ontology:HP:0000365|Human_Phenotype_Ontology:HP:0000404|Human_Phenotype_Ontology:HP:0001728|Human_Phenotype_Ontology:HP:0001729|Human_Phenotype_Ontology:HP:0001754|Human_Phenotype_Ontology:HP:0008560|Human_Phenotype_Ontology:HP:0008563|MedGen:CN000341|Genetic_Testing_Registry_(GTR):GTR000528277|Genetics_Home_Reference:nonsyndromic-hearing-loss|MedGen:CN043648|Orphanet:87884|Orphanet:ORPHA87884
19,0.042511092457,0.0695018796992,5831840,C,T,66712,2836,19801,1479,C,T,MEASURESET_TYPE=Variant;MEASURESET_ID=16239;RCV=RCV000017626;ALLELE_ID=31278;SYMBOL=FUT6;HGVS_C=NM_000150.2:c.739G>A;HGVS_P=NP_000141.1:p.Glu247Lys;MOLECULAR_CONSEQUENCE=NM_000150.2:c.739G>A:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Fucosyltransferase_6_deficiency|FUCOSYLTRANSFERASE_6_DEFICIENCY;ALL_PMIDS=8175676;ORIGIN=germline;XREFS=Genetic_Alliance:Fucosyltransferase+6+deficiency/8447|MedGen:C3151219|OMIM:613852
3,1.4984865e-05,0.0479793233083,170201230,C,T,66734,1,20259,1021,C,T,MEASURESET_TYPE=Variant;MEASURESET_ID=126446;RCV=RCV000114374;ALLELE_ID=131974;SYMBOL=SLC7A14;HGVS_C=NM_020949.2:c.988G>A;HGVS_P=NP_066000.2:p.Gly330Arg;MOLECULAR_CONSEQUENCE=NM_020949.2:c.988G>A:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Retinitis_pigmentosa_68|RETINITIS_PIGMENTOSA_68;ALL_PMIDS=24670872;AGE_OF_ONSET=Adolescent;PREVALENCE=1-5_/_10_000;ORIGIN=germline;XREFS=MedGen:C3810380|OMIM:615725|Orphanet:791
6,0.00034537646,0.0634398496241,46677098,C,A,66594,23,19930,1350,C,A,MEASURESET_TYPE=Variant;MEASURESET_ID=7914;RCV=RCV000008376;ALLELE_ID=22953;SYMBOL=PLA2G7;HGVS_C=NM_001168357.1:c.835G>T;HGVS_P=NP_001161829.1:p.Val279Phe;MOLECULAR_CONSEQUENCE=NM_001168357.1:c.835G>T:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Platelet-activating_factor_acetylhydrolase_deficiency|PLATELET-ACTIVATING_FACTOR_ACETYLHYDROLASE_DEFICIENCY;ALL_PMIDS=10194471..16787988..8675689..9412624;ORIGIN=germline;XREFS=Genetic_Alliance:Platelet-activating+factor+acetylhydrolase+deficiency/9122|MedGen:C1866472|OMIM:614278
```




-
-
-
-
-
-










# Old results obtained semi-manually  (confirmed by my script)

## I missed those
```
6	46677098	2	21280	C:19930	A:1350	0.0677371
```

# Results

### Cases from (4) present in CONVERGE and not present in NFE

```
17	32579788	2	21280	A:8838	G:12442	0.710336
17	32579788	.	A	G	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=14207;RCV=RCV000015271|RCV000015272|RCV000015273|RCV000015274;ALLELE_ID=29246;SYMBOL=CCL2;CLINICAL_SIGNIFICANCE=Pathogenic|risk_factor;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Spina_bifida..susceptibility_to|SPINA_BIFIDA..SUSCEPTIBILITY_TO|Coronary_artery_disease..modifier_of|Coronary_artery_disease..development_of..in_hiv|Mycobacterium_tuberculosis..susceptibility_to;ALL_PMIDS=11500196..15466648..16352737..16596675..18940815;ORIGIN=germline;XREFS=MedGen:C1834750|MedGen:C1834751|Genetic_Alliance:Mycobacterium+tuberculosis%2C+susceptibility+to+infection+by/5011|MedGen:C1834752|OMIM:607948

```

### Cases from  (1) common in CONVERGE and rare (<5%) in NFE and present in CLINVAR as pathogenic  

1) 
```
CONVERGE : 12	112241766	2	21280	G:20197	A:1083	0.0536218
EXAC : 12 112241766 rs671 G A	6.19988e-05 
CLINVAR : 12	112241766	.	G	A	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=18390;RCV=RCV000020058|RCV000020059|RCV000020060|RCV000020061|RCV000020062;ALLELE_ID=33429;SYMBOL=ALDH2;HGVS_C=NM_000690.3:c.1510G>A;HGVS_P=NP_000681.2:p.Glu504Lys;MOLECULAR_CONSEQUENCE=NM_000690.3:c.1510G>A:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic|protective|risk_factor;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Acute_alcohol_sensitivity|ALCOHOL_SENSITIVITY..ACUTE|Alcohol_dependence|Susceptibility_to_hangover|Sublingual_nitroglycerin..susceptibility_to_poor_response_to|Esophageal_cancer..alcohol-related..susceptibility_to;ALL_PMIDS=10627091..10780266..15654505..16046871..16440063..17885622..18056758..20010786..2987944..4065146..6582480..7180842..7593603..8903321;ORIGIN=germline;XREFS=Genetic_Alliance:Acute+alcohol+sensitivity/7630|MedGen:C2674838|OMIM:610251|Genetic_Alliance:Alcohol+dependence/7663|MedGen:C0001973|OMIM:100650.0001|OMIM:103720.0001|OMIM:103720.0002|OMIM:103730.0001|OMIM:103730.0002|OMIM:103780|MedGen:C2608086|MedGen:C2676227|MedGen:C3149226
```
2)
```
CONVERGE : 19	5831840	2	21280	C:19801	T:1479	0.0746932
EXAC : 19 5831840 rs17855739 C T	0.0425111
19	5831840	.	C	T	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=16239;RCV=RCV000017626;ALLELE_ID=31278;SYMBOL=FUT6;HGVS_C=NM_000150.2:c.739G>A;HGVS_P=NP_000141.1:p.Glu247Lys;MOLECULAR_CONSEQUENCE=NM_000150.2:c.739G>A:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Fucosyltransferase_6_deficiency|FUCOSYLTRANSFERASE_6_DEFICIENCY;ALL_PMIDS=8175676;ORIGIN=germline;XREFS=Genetic_Alliance:Fucosyltransferase+6+deficiency/8447|MedGen:C3151219|OMIM:613852
```

3)
```
CONVERGE : 3	170201230	2	21280	C:20259	T:1021	0.0503974
EXAC : 3 170201230 rs2276717 C T	1.49849e-05
3	170201230	.	C	T	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=126446;RCV=RCV000114374;ALLELE_ID=131974;SYMBOL=SLC7A14;HGVS_C=NM_020949.2:c.988G>A;HGVS_P=NP_066000.2:p.Gly330Arg;MOLECULAR_CONSEQUENCE=NM_020949.2:c.988G>A:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Retinitis_pigmentosa_68|RETINITIS_PIGMENTOSA_68;ALL_PMIDS=24670872;AGE_OF_ONSET=Adolescent;PREVALENCE=1-5_/_10_000;ORIGIN=germline;XREFS=MedGen:C3810380|OMIM:615725|Orphanet:791
```





### Raw summary 

```
-----------------------------
results for chr10
-----------------------------
CONVERGE-------------------
10	54531235	2	21280	C:17795	T:3485	0.195842
10	70645376	2	21280	A:19450	C:1830	0.0940874
EXAC-------------------
10 54531235 rs1800450 C T	0.14594
10 70645376 rs10509305 A C	0.221969
CLINVAR-------------------
10	54531235	.	C	T	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=14350;RCV=RCV000015424;ALLELE_ID=29389;SYMBOL=MBL2;HGVS_C=NM_000242.2:c.161G>A;HGVS_P=NP_000233.1:p.Gly54Asp;MOLECULAR_CONSEQUENCE=NM_000242.2:c.161G>A:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Mannose-binding_protein_deficiency|MANNOSE-BINDING_LECTIN_DEFICIENCY;ALL_PMIDS=10888598..1303250..1304173..1458688..15472209..1675710..7707811;ORIGIN=germline;XREFS=Genetic_Alliance:Mannose+binding+lectin+protein+deficiency/4446|MedGen:C1835140|OMIM:154545.0001|OMIM:154545.0002|OMIM:154545.0003|OMIM:614372
10	70645376	.	A	C	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=1720;RCV=RCV000001790;ALLELE_ID=16759;SYMBOL=STOX1;HGVS_C=NM_001130159.2:c.663+1161A>C;HGVS_P=NP_001123633.1:p.Glu608Asp;MOLECULAR_CONSEQUENCE=NM_001130159.2:c.663+1161A>C:intron_variant|NM_001130161.2:c.1824A>C:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Preeclampsia/eclampsia_4|PREECLAMPSIA/ECLAMPSIA_4;ALL_PMIDS=15806103;ORIGIN=germline;XREFS=Genetic_Alliance:Preeclampsia-eclampsia+4/9141|Genetics_Home_Reference:preeclampsia|MedGen:C1836255|OMIM:609404
-----------------------------
results for chr11
-----------------------------
CONVERGE-------------------
11	13514053	2	21280	G:18108	T:3172	0.175171
11	18290859	2	21280	C:14486	T:6794	0.469005
11	48145375	2	21280	A:16385	C:4895	0.298749
EXAC-------------------
11 13514053 rs6256 G T	0.160073
11 18290859 rs1136743 C T	0.564385
11 48145375 rs1566734 A C	0.160969
CLINVAR-------------------
11	13514053	.	G	A	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=13759;RCV=RCV000014767;ALLELE_ID=28798;SYMBOL=PTH;HGVS_C=NM_000315.3:c.247C>T;HGVS_P=NP_000306.1:p.Arg83Ter;MOLECULAR_CONSEQUENCE=NM_000315.3:c.247C>T:nonsense;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Primary_hyperparathyroidism|HYPERPARATHYROIDISM..PRIMARY;ALL_PMIDS=1425431..18784115;ORIGIN=germline;XREFS=MedGen:C0221002|SNOMED_CT:36348003
11	18290859	.	C	T	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=18108;RCV=RCV000019736;ALLELE_ID=33147;SYMBOL=SAA1;HGVS_C=NM_199161.4:c.209C>T;HGVS_P=NP_954630.1:p.Ala70Val;MOLECULAR_CONSEQUENCE=NM_000331.5:c.209C>T:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Serum_amyloid_a_variant|SERUM_AMYLOID_A_VARIANT;ALL_PMIDS=7655463;ORIGIN=germline
11	48145375	.	A	C	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=8690;RCV=RCV000009227;ALLELE_ID=23729;SYMBOL=PTPRJ;HGVS_C=NM_002843.3:c.827A>C;HGVS_P=NP_002834.3:p.Gln276Pro;MOLECULAR_CONSEQUENCE=NM_002843.3:c.827A>C:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Carcinoma_of_colon|COLON_CANCER..SOMATIC;ALL_PMIDS=12089527..17060676..19042984..22138009..22855150..23012255..23429431..23852704..24996433..25006736..25373533;INHERITANCE_MODES=Somatic_mutation;ORIGIN=somatic;XREFS=Genetic_Alliance:Colorectal+Cancer/1746|Genetic_Testing_Registry_(GTR):GTR000500363|Genetic_Testing_Registry_(GTR):GTR000500646|Genetic_Testing_Registry_(GTR):GTR000512585|Genetic_Testing_Registry_(GTR):GTR000512636|Genetic_Testing_Registry_(GTR):GTR000512726|Genetic_Testing_Registry_(GTR):GTR000514883|Genetic_Testing_Registry_(GTR):GTR000515821|Genetic_Testing_Registry_(GTR):GTR000520069|Genetic_Testing_Registry_(GTR):GTR000520077|Genetic_Testing_Registry_(GTR):GTR000520080|Genetic_Testing_Registry_(GTR):GTR000522383|Genetic_Testing_Registry_(GTR):GTR000522559|Genetic_Testing_Registry_(GTR):GTR000523332|Genetic_Testing_Registry_(GTR):GTR000523334|Genetic_Testing_Registry_(GTR):GTR000525919|Genetic_Testing_Registry_(GTR):GTR000527980|Genetic_Testing_Registry_(GTR):GTR000527983|Genetic_Testing_Registry_(GTR):GTR000528059|Genetic_Testing_Registry_(GTR):GTR000528378|Genetic_Testing_Registry_(GTR):GTR000528513|Genetic_Testing_Registry_(GTR):GTR000530013|Genetic_Testing_Registry_(GTR):GTR000530028|Genetic_Testing_Registry_(GTR):GTR000530118|Genetic_Testing_Registry_(GTR):GTR000530202|Genetic_Testing_Registry_(GTR):GTR000552245|Genetic_Testing_Registry_(GTR):GTR000552440|MedGen:C0699790|OMIM:114500|SNOMED_CT:269533000
-----------------------------
results for chr12
-----------------------------
CONVERGE-------------------
12	103246700	2	21280	C:5214	T:16066	0.324536
12	112241766	2	21280	G:20197	A:1083	0.0536218
12	32908237	2	21280	C:19938	A:1342	0.0673087
EXAC-------------------
12 103246700 rs1042503 C T	0.258429
12 112241766 rs671 G A	6.19988e-05
12 32908237 rs11539445 C A	0.141289
CLINVAR-------------------
12	103246700	.	CA	TG	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=203874;RCV=RCV000186078;ALLELE_ID=200223;SYMBOL=PAH;HGVS_C=NM_000277.1:c.734_735delTGinsCA;HGVS_P=NP_000268.1:p.Val245Ala;MOLECULAR_CONSEQUENCE=NM_000277.1:c.734_735delTGinsCA:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=criteria_provided..single_submitter;GOLD_STARS=1;ALL_SUBMITTERS=GeneDx;ALL_TRAITS=not_provided|Not_Provided;ORIGIN=germline;XREFS=MedGen:CN221809
12	112241766	.	G	A	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=18390;RCV=RCV000020058|RCV000020059|RCV000020060|RCV000020061|RCV000020062;ALLELE_ID=33429;SYMBOL=ALDH2;HGVS_C=NM_000690.3:c.1510G>A;HGVS_P=NP_000681.2:p.Glu504Lys;MOLECULAR_CONSEQUENCE=NM_000690.3:c.1510G>A:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic|protective|risk_factor;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Acute_alcohol_sensitivity|ALCOHOL_SENSITIVITY..ACUTE|Alcohol_dependence|Susceptibility_to_hangover|Sublingual_nitroglycerin..susceptibility_to_poor_response_to|Esophageal_cancer..alcohol-related..susceptibility_to;ALL_PMIDS=10627091..10780266..15654505..16046871..16440063..17885622..18056758..20010786..2987944..4065146..6582480..7180842..7593603..8903321;ORIGIN=germline;XREFS=Genetic_Alliance:Acute+alcohol+sensitivity/7630|MedGen:C2674838|OMIM:610251|Genetic_Alliance:Alcohol+dependence/7663|MedGen:C0001973|OMIM:100650.0001|OMIM:103720.0001|OMIM:103720.0002|OMIM:103730.0001|OMIM:103730.0002|OMIM:103780|MedGen:C2608086|MedGen:C2676227|MedGen:C3149226
12	32908237	.	C	T	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=102434;RCV=RCV000088672;ALLELE_ID=108176;SYMBOL=YARS2;HGVS_C=NM_001040436.2:c.572G>A;HGVS_P=NP_001035526.1:p.Gly191Asp;MOLECULAR_CONSEQUENCE=NM_001040436.2:c.572G>A:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Myopathy..lactic_acidosis..and_sideroblastic_anemia_2|MYOPATHY..LACTIC_ACIDOSIS..AND_SIDEROBLASTIC_ANEMIA_2;ALL_PMIDS=24344687;AGE_OF_ONSET=Adolescent;PREVALENCE=<1_/_1_000_000;ORIGIN=germline;XREFS=Genetic_Alliance:Myopathy%2C+lactic+acidosis%2C+and+sideroblastic+anemia+2/8956|MedGen:C3150802|OMIM:613561|Orphanet:2598
-----------------------------
results for chr13
-----------------------------
CONVERGE-------------------
EXAC-------------------
CLINVAR-------------------
-----------------------------
results for chr14
-----------------------------
CONVERGE-------------------
EXAC-------------------
CLINVAR-------------------
-----------------------------
results for chr15
-----------------------------
CONVERGE-------------------
15	45409472	2	21280	C:20201	T:1079	0.0534132
EXAC-------------------
15 45409472 rs4774518 C T,G	0.0134194
CLINVAR-------------------
15	45409472	.	C	G	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=444;RCV=RCV000000473;ALLELE_ID=15483;SYMBOL=DUOXA2;HGVS_C=NM_207581.3:c.738C>G;HGVS_P=NP_997464.2:p.Tyr246Ter;MOLECULAR_CONSEQUENCE=NM_207581.3:c.738C>G:nonsense;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Thyroglobulin_synthesis_defect|THYROID_DYSHORMONOGENESIS_5;ALL_PMIDS=18042646;INHERITANCE_MODES=Autosomal_recessive_inheritance;PREVALENCE=1-9_/_100_000;ORIGIN=germline;XREFS=Genetic_Alliance:Thyroglobulin+synthesis+defect/9400|Genetic_Testing_Registry_(GTR):GTR000500520|Genetics_Home_Reference:congenital-hypothyroidism|MedGen:C0342196|OMIM:274900|Orphanet:95716|SNOMED_CT:63127008
-----------------------------
results for chr16
-----------------------------
CONVERGE-------------------
16	23646191	2	21280	T:18043	C:3237	0.179405
16	27356203	2	21280	A:10552	G:10728	0.983594
EXAC-------------------
16 23646191 rs152451 T C	0.0955215
16 27356203 rs1805010 A G	0.44636
CLINVAR-------------------
16	23646191	.	TG	CA	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=128121;RCV=RCV000116070|RCV000235193;ALLELE_ID=133578;SYMBOL=PALB2;HGVS_C=NM_024675.3:c.1675_1676delCAinsTG;HGVS_P=NP_078951.2:p.Gln559Ter;MOLECULAR_CONSEQUENCE=NM_024675.3:c.1675_1676delCAinsTG:nonsense;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=criteria_provided..multiple_submitters..no_conflicts;GOLD_STARS=2;ALL_SUBMITTERS=Ambry_Genetics|GeneDx;ALL_TRAITS=Hereditary_cancer-predisposing_syndrome|not_provided|Not_Provided;ALL_PMIDS=25394175;INHERITANCE_MODES=Autosomal_dominant_inheritance;ORIGIN=germline;XREFS=Genetic_Alliance:Hereditary+Cancer/3345|Genetic_Testing_Registry_(GTR):GTR000320688|Genetic_Testing_Registry_(GTR):GTR000520026|Genetic_Testing_Registry_(GTR):GTR000520029|Genetic_Testing_Registry_(GTR):GTR000520030|Genetic_Testing_Registry_(GTR):GTR000522559|Genetic_Testing_Registry_(GTR):GTR000525919|Genetic_Testing_Registry_(GTR):GTR000552078|Genetic_Testing_Registry_(GTR):GTR000552245|Genetic_Testing_Registry_(GTR):GTR000552302|MeSH:D009386|MedGen:C0027672|SNOMED_CT:699346009|MedGen:CN221809
16	27356203	.	A	G	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=14666;RCV=RCV000015776|RCV000015777;ALLELE_ID=29705;SYMBOL=IL4R;HGVS_C=NM_000418.3:c.223A>G;HGVS_P=NP_000409.1:p.Ile75Val;MOLECULAR_CONSEQUENCE=NM_000418.3:c.223A>G:missense_variant|NM_001257997.1:c.-253A>G:5_prime_UTR_variant;CLINICAL_SIGNIFICANCE=Pathogenic|protective;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Atopy..resistance_to|ATOPY..RESISTANCE_TO|Acquired_immunodeficiency_syndrome..slow_progression_to;ALL_PMIDS=15712015..16189667..2278997..2307934..9620765;ORIGIN=germline;XREFS=MedGen:C4016232|MedGen:C1840084
-----------------------------
results for chr17
-----------------------------
CONVERGE-------------------
17	32579788	2	21280	A:8838	G:12442	0.710336
17	3397702	2	21280	C:19892	T:1388	0.0697768
17	41244435	2	21280	T:13638	C:7642	0.560346
17	41244936	2	21280	G:13637	A:7643	0.560461
17	42427630	2	21280	T:19663	C:1617	0.0822357
EXAC-------------------
17 3397702 rs12948217 C T,A	0.316533
17 41244435 rs16941 T C	0.325399
17 41244936 rs799917 G A	0.334058
17 42427630 rs63749801 TAGTC CAGTC,T	0.0267796
CLINVAR-------------------
17	32579788	.	A	G	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=14207;RCV=RCV000015271|RCV000015272|RCV000015273|RCV000015274;ALLELE_ID=29246;SYMBOL=CCL2;CLINICAL_SIGNIFICANCE=Pathogenic|risk_factor;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Spina_bifida..susceptibility_to|SPINA_BIFIDA..SUSCEPTIBILITY_TO|Coronary_artery_disease..modifier_of|Coronary_artery_disease..development_of..in_hiv|Mycobacterium_tuberculosis..susceptibility_to;ALL_PMIDS=11500196..15466648..16352737..16596675..18940815;ORIGIN=germline;XREFS=MedGen:C1834750|MedGen:C1834751|Genetic_Alliance:Mycobacterium+tuberculosis%2C+susceptibility+to+infection+by/5011|MedGen:C1834752|OMIM:607948
17	3397702	.	C	A	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=2609;RCV=RCV000002727;ALLELE_ID=17648;SYMBOL=ASPA;HGVS_C=NM_001128085.1:c.693C>A;HGVS_P=NP_001121557.1:p.Tyr231Ter;MOLECULAR_CONSEQUENCE=NM_001128085.1:c.693C>A:nonsense;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=criteria_provided..multiple_submitters..no_conflicts;GOLD_STARS=2;ALL_SUBMITTERS=OMIM|Emory_Genetics_Laboratory..Emory_University|Laboratory_for_Molecular_Medicine..Partners_HealthCare_Personalized_Medicine|Invitae|Illumina_Clinical_Services_Laboratory..Illumina;ALL_TRAITS=Spongy_degeneration_of_central_nervous_system|CANAVAN_DISEASE|Spongy_degeneration_of_central_nervous_system|Canavan_Disease;ALL_PMIDS=10464621..1234..149699612..16113575..18197057..19815695..19888064..20301412..21228398..231..24033266..7485179..7562269..8023850..8088831..8659549..9887384;INHERITANCE_MODES=Autosomal_recessive_inheritance;AGE_OF_ONSET=Childhood;ORIGIN=germline;XREFS=GeneReviews:NBK1234|Genetic_Alliance:Canavan+Disease/1042|Genetic_Testing_Registry_(GTR):GTR000020286|Genetic_Testing_Registry_(GTR):GTR000262361|Genetic_Testing_Registry_(GTR):GTR000271662|Genetic_Testing_Registry_(GTR):GTR000319033|Genetic_Testing_Registry_(GTR):GTR000500095|Genetic_Testing_Registry_(GTR):GTR000501121|Genetic_Testing_Registry_(GTR):GTR000501482|Genetic_Testing_Registry_(GTR):GTR000506215|Genetic_Testing_Registry_(GTR):GTR000506216|Genetic_Testing_Registry_(GTR):GTR000507864|Genetic_Testing_Registry_(GTR):GTR000512500|Genetic_Testing_Registry_(GTR):GTR000512620|Genetic_Testing_Registry_(GTR):GTR000514624|Genetic_Testing_Registry_(GTR):GTR000514625|Genetic_Testing_Registry_(GTR):GTR000552033|MedGen:C0206307|OMIM:271900|Orphanet:141|SNOMED_CT:80544005
17	41244435	.	TCTTTAA	T	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=54770;RCV=RCV000048070|RCV000111999;ALLELE_ID=69437;SYMBOL=BRCA1;HGVS_C=NM_007298.3:c.788-1392_788-1387delTTAAAG;HGVS_P=NP_009225.1:p.Phe1036_Cys1372delinsTer;MOLECULAR_CONSEQUENCE=NM_007294.3:c.3107_3112delTTAAAG:inframe_variant|NM_007298.3:c.788-1392_788-1387delTTAAAG:intron_variant|NR_027676.1:n.3243_3248delTTAAAG:non-coding_transcript_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=reviewed_by_expert_panel;GOLD_STARS=3;ALL_SUBMITTERS=Invitae|Breast_Cancer_Information_Core_(BIC)_(BRCA1)|Evidence-based_Network_for_the_Interpretation_of_Germline_Mutant_Alleles_(ENIGMA);ALL_TRAITS=Familial_cancer_of_breast|Breast-ovarian_cancer..familial_1;ALL_PMIDS=11595708..15604628..17508274..18163131..20301425..23788249..24366376..24366402..24432435|15604628..17392385..17508274..19305347..20065170..20301425..23188549..23788249..23918944..24366376..24366402..24432435..24493721..25356965..25394175..27854360;INHERITANCE_MODES=Autosomal_dominant_inheritance;AGE_OF_ONSET=All_ages;PREVALENCE=1-9_/_100_000|Hereditary_breast_and_ovarian_cancer_(HBOC)_resulting_from_mutations_in_BRCA1_and_BRCA2_is_the_most_common_form_of_both_hereditary_breast_and_ovarian_cancers_and_occurs_in_all_ethnic_and_racial_populations._The_overall_prevalence_of_BRCA1/2_mutations_is_estimated_to_be_from_1:400_to_1:800_[Ford_et_al_1994..Claus_et_al_1996..Whittemore_et_al_1997]..but_varies_depending_on_ethnicity.;DISEASE_MECHANISM=loss_of_function;ORIGIN=germline;XREFS=GeneReviews:NBK1247|Genetic_Alliance:Familial+cancer+of+breast/8375|Genetic_Testing_Registry_(GTR):GTR000325401|Genetic_Testing_Registry_(GTR):GTR000325409|Genetic_Testing_Registry_(GTR):GTR000325992|Genetic_Testing_Registry_(GTR):GTR000326160|Genetic_Testing_Registry_(GTR):GTR000330054|Genetic_Testing_Registry_(GTR):GTR000500363|Genetic_Testing_Registry_(GTR):GTR000501981|Genetic_Testing_Registry_(GTR):GTR000502103|Genetic_Testing_Registry_(GTR):GTR000505644|Genetic_Testing_Registry_(GTR):GTR000508371|Genetic_Testing_Registry_(GTR):GTR000509980|Genetic_Testing_Registry_(GTR):GTR000509982|Genetic_Testing_Registry_(GTR):GTR000509983|Genetic_Testing_Registry_(GTR):GTR000509985|Genetic_Testing_Registry_(GTR):GTR000511453|Genetic_Testing_Registry_(GTR):GTR000515771|Genetic_Testing_Registry_(GTR):GTR000515844|Genetic_Testing_Registry_(GTR):GTR000519001|Genetic_Testing_Registry_(GTR):GTR000519002|Genetic_Testing_Registry_(GTR):GTR000519003|Genetic_Testing_Registry_(GTR):GTR000519257|Genetic_Testing_Registry_(GTR):GTR000519258|Genetic_Testing_Registry_(GTR):GTR000519259|Genetic_Testing_Registry_(GTR):GTR000520069|Genetic_Testing_Registry_(GTR):GTR000520072|Genetic_Testing_Registry_(GTR):GTR000520077|Genetic_Testing_Registry_(GTR):GTR000520117|Genetic_Testing_Registry_(GTR):GTR000520118|Genetic_Testing_Registry_(GTR):GTR000520119|Genetic_Testing_Registry_(GTR):GTR000520122|Genetic_Testing_Registry_(GTR):GTR000520394|Genetic_Testing_Registry_(GTR):GTR000520865|Genetic_Testing_Registry_(GTR):GTR000520866|Genetic_Testing_Registry_(GTR):GTR000520867|Genetic_Testing_Registry_(GTR):GTR000520869|Genetic_Testing_Registry_(GTR):GTR000520870|Genetic_Testing_Registry_(GTR):GTR000520871|Genetic_Testing_Registry_(GTR):GTR000520872|Genetic_Testing_Registry_(GTR):GTR000522159|Genetic_Testing_Registry_(GTR):GTR000522160|Genetic_Testing_Registry_(GTR):GTR000522161|Genetic_Testing_Registry_(GTR):GTR000522162|Genetic_Testing_Registry_(GTR):GTR000522278|Genetic_Testing_Registry_(GTR):GTR000522559|Genetic_Testing_Registry_(GTR):GTR000523331|Genetic_Testing_Registry_(GTR):GTR000523332|Genetic_Testing_Registry_(GTR):GTR000523334|Genetic_Testing_Registry_(GTR):GTR000525134|Genetic_Testing_Registry_(GTR):GTR000527942|Genetic_Testing_Registry_(GTR):GTR000527981|Genetic_Testing_Registry_(GTR):GTR000527984|Genetic_Testing_Registry_(GTR):GTR000528059|Genetic_Testing_Registry_(GTR):GTR000528378|Genetic_Testing_Registry_(GTR):GTR000528379|Genetic_Testing_Registry_(GTR):GTR000528534|Genetic_Testing_Registry_(GTR):GTR000528890|Genetic_Testing_Registry_(GTR):GTR000530028|Genetic_Testing_Registry_(GTR):GTR000530120|Genetic_Testing_Registry_(GTR):GTR000530202|Genetic_Testing_Registry_(GTR):GTR000531737|Genetic_Testing_Registry_(GTR):GTR000531738|Genetic_Testing_Registry_(GTR):GTR000531756|Genetic_Testing_Registry_(GTR):GTR000552111|Genetic_Testing_Registry_(GTR):GTR000552183|Genetic_Testing_Registry_(GTR):GTR000552245|Genetic_Testing_Registry_(GTR):GTR000552302|Genetic_Testing_Registry_(GTR):GTR000552440|Genetic_Testing_Registry_(GTR):GTR000552479|MedGen:C0346153|OMIM:114480|SNOMED_CT:254843006|Genetic_Alliance:Breast-ovarian+cancer%2C+familial+1/7865|Genetic_Testing_Registry_(GTR):GTR000017876|Genetic_Testing_Registry_(GTR):GTR000021517|Genetic_Testing_Registry_(GTR):GTR000320777|Genetic_Testing_Registry_(GTR):GTR000501196|Genetic_Testing_Registry_(GTR):GTR000501743|Genetic_Testing_Registry_(GTR):GTR000501746|Genetic_Testing_Registry_(GTR):GTR000501817|Genetic_Testing_Registry_(GTR):GTR000507653|Genetic_Testing_Registry_(GTR):GTR000507764|Genetic_Testing_Registry_(GTR):GTR000507864|Genetic_Testing_Registry_(GTR):GTR000507913|Genetic_Testing_Registry_(GTR):GTR000507930|Genetic_Testing_Registry_(GTR):GTR000509001|Genetic_Testing_Registry_(GTR):GTR000509002|Genetic_Testing_Registry_(GTR):GTR000509348|Genetic_Testing_Registry_(GTR):GTR000509349|Genetic_Testing_Registry_(GTR):GTR000509363|Genetic_Testing_Registry_(GTR):GTR000509450|Genetic_Testing_Registry_(GTR):GTR000509451|Genetic_Testing_Registry_(GTR):GTR000509692|Genetic_Testing_Registry_(GTR):GTR000512320|Genetic_Testing_Registry_(GTR):GTR000512644|Genetic_Testing_Registry_(GTR):GTR000512645|Genetic_Testing_Registry_(GTR):GTR000512816|Genetic_Testing_Registry_(GTR):GTR000514601|Genetic_Testing_Registry_(GTR):GTR000519030|Genetic_Testing_Registry_(GTR):GTR000520071|Genetic_Testing_Registry_(GTR):GTR000520410|Genetic_Testing_Registry_(GTR):GTR000521908|Genetic_Testing_Registry_(GTR):GTR000522243|Genetic_Testing_Registry_(GTR):GTR000528915|Genetic_Testing_Registry_(GTR):GTR000528916|Genetic_Testing_Registry_(GTR):GTR000531275|Genetic_Testing_Registry_(GTR):GTR000551440|Genetic_Testing_Registry_(GTR):GTR000552078|Genetic_Testing_Registry_(GTR):GTR000552304|Genetics_Home_Reference:ovarian-cancer|MedGen:C2676676|OMIM:113705.0001|OMIM:113705.0002|OMIM:113705.0003|OMIM:113705.0004|OMIM:113705.0005|OMIM:113705.0006|OMIM:113705.0007|OMIM:113705.0008|OMIM:113705.0009|OMIM:113705.0010|OMIM:113705.0012|OMIM:113705.0013|OMIM:113705.0014|OMIM:113705.0015|OMIM:113705.0016|OMIM:113705.0017|OMIM:113705.0018|OMIM:113705.0019|OMIM:113705.0020|OMIM:113705.0021|OMIM:113705.0023|OMIM:113705.0024|OMIM:113705.0025|OMIM:113705.0026|OMIM:113705.0027|OMIM:113705.0028|OMIM:113705.0029|OMIM:113705.0030|OMIM:113705.0031|OMIM:113705.0032|OMIM:113705.0033|OMIM:113705.0034|OMIM:113705.0035|OMIM:113705.0036|OMIM:113705.0037|OMIM:602667.0001|OMIM:604370|Orphanet:145
17	41244936	.	G	AA	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=54620;RCV=RCV000047901|RCV000257105;ALLELE_ID=69287;SYMBOL=BRCA1;HGVS_C=NM_007298.3:c.787+1825delCinsTT;HGVS_P=NP_009225.1:p.Pro871Leufs;MOLECULAR_CONSEQUENCE=NM_007294.3:c.2612delCinsTT:frameshift_variant|NM_007298.3:c.787+1825delCinsTT:intron_variant|NR_027676.1:n.2748delCinsTT:non-coding_transcript_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=reviewed_by_expert_panel;GOLD_STARS=3;ALL_SUBMITTERS=Invitae|Evidence-based_Network_for_the_Interpretation_of_Germline_Mutant_Alleles_(ENIGMA)|Consortium_of_Investigators_of_Modifiers_of_BRCA1/2_(CIMBA)..c/o_University_of_Cambridge;ALL_TRAITS=Familial_cancer_of_breast|Breast-ovarian_cancer..familial_1;ALL_PMIDS=15604628..17508274..18163131..20301425..21702907..23788249..24366376..24366402..24432435|15604628..17392385..17508274..19305347..20065170..20301425..23188549..23788249..23918944..24366376..24366402..24432435..24493721..25356965..25394175..27854360;INHERITANCE_MODES=Autosomal_dominant_inheritance;AGE_OF_ONSET=All_ages;PREVALENCE=1-9_/_100_000|Hereditary_breast_and_ovarian_cancer_(HBOC)_resulting_from_mutations_in_BRCA1_and_BRCA2_is_the_most_common_form_of_both_hereditary_breast_and_ovarian_cancers_and_occurs_in_all_ethnic_and_racial_populations._The_overall_prevalence_of_BRCA1/2_mutations_is_estimated_to_be_from_1:400_to_1:800_[Ford_et_al_1994..Claus_et_al_1996..Whittemore_et_al_1997]..but_varies_depending_on_ethnicity.;DISEASE_MECHANISM=loss_of_function;ORIGIN=germline;XREFS=GeneReviews:NBK1247|Genetic_Alliance:Familial+cancer+of+breast/8375|Genetic_Testing_Registry_(GTR):GTR000325401|Genetic_Testing_Registry_(GTR):GTR000325409|Genetic_Testing_Registry_(GTR):GTR000325992|Genetic_Testing_Registry_(GTR):GTR000326160|Genetic_Testing_Registry_(GTR):GTR000330054|Genetic_Testing_Registry_(GTR):GTR000500363|Genetic_Testing_Registry_(GTR):GTR000501981|Genetic_Testing_Registry_(GTR):GTR000502103|Genetic_Testing_Registry_(GTR):GTR000505644|Genetic_Testing_Registry_(GTR):GTR000508371|Genetic_Testing_Registry_(GTR):GTR000509980|Genetic_Testing_Registry_(GTR):GTR000509982|Genetic_Testing_Registry_(GTR):GTR000509983|Genetic_Testing_Registry_(GTR):GTR000509985|Genetic_Testing_Registry_(GTR):GTR000511453|Genetic_Testing_Registry_(GTR):GTR000515771|Genetic_Testing_Registry_(GTR):GTR000515844|Genetic_Testing_Registry_(GTR):GTR000519001|Genetic_Testing_Registry_(GTR):GTR000519002|Genetic_Testing_Registry_(GTR):GTR000519003|Genetic_Testing_Registry_(GTR):GTR000519257|Genetic_Testing_Registry_(GTR):GTR000519258|Genetic_Testing_Registry_(GTR):GTR000519259|Genetic_Testing_Registry_(GTR):GTR000520069|Genetic_Testing_Registry_(GTR):GTR000520072|Genetic_Testing_Registry_(GTR):GTR000520077|Genetic_Testing_Registry_(GTR):GTR000520117|Genetic_Testing_Registry_(GTR):GTR000520118|Genetic_Testing_Registry_(GTR):GTR000520119|Genetic_Testing_Registry_(GTR):GTR000520122|Genetic_Testing_Registry_(GTR):GTR000520394|Genetic_Testing_Registry_(GTR):GTR000520865|Genetic_Testing_Registry_(GTR):GTR000520866|Genetic_Testing_Registry_(GTR):GTR000520867|Genetic_Testing_Registry_(GTR):GTR000520869|Genetic_Testing_Registry_(GTR):GTR000520870|Genetic_Testing_Registry_(GTR):GTR000520871|Genetic_Testing_Registry_(GTR):GTR000520872|Genetic_Testing_Registry_(GTR):GTR000522159|Genetic_Testing_Registry_(GTR):GTR000522160|Genetic_Testing_Registry_(GTR):GTR000522161|Genetic_Testing_Registry_(GTR):GTR000522162|Genetic_Testing_Registry_(GTR):GTR000522278|Genetic_Testing_Registry_(GTR):GTR000522559|Genetic_Testing_Registry_(GTR):GTR000523331|Genetic_Testing_Registry_(GTR):GTR000523332|Genetic_Testing_Registry_(GTR):GTR000523334|Genetic_Testing_Registry_(GTR):GTR000525134|Genetic_Testing_Registry_(GTR):GTR000527942|Genetic_Testing_Registry_(GTR):GTR000527981|Genetic_Testing_Registry_(GTR):GTR000527984|Genetic_Testing_Registry_(GTR):GTR000528059|Genetic_Testing_Registry_(GTR):GTR000528378|Genetic_Testing_Registry_(GTR):GTR000528379|Genetic_Testing_Registry_(GTR):GTR000528534|Genetic_Testing_Registry_(GTR):GTR000528890|Genetic_Testing_Registry_(GTR):GTR000530028|Genetic_Testing_Registry_(GTR):GTR000530120|Genetic_Testing_Registry_(GTR):GTR000530202|Genetic_Testing_Registry_(GTR):GTR000531737|Genetic_Testing_Registry_(GTR):GTR000531738|Genetic_Testing_Registry_(GTR):GTR000531756|Genetic_Testing_Registry_(GTR):GTR000552111|Genetic_Testing_Registry_(GTR):GTR000552183|Genetic_Testing_Registry_(GTR):GTR000552245|Genetic_Testing_Registry_(GTR):GTR000552302|Genetic_Testing_Registry_(GTR):GTR000552440|Genetic_Testing_Registry_(GTR):GTR000552479|MedGen:C0346153|OMIM:114480|SNOMED_CT:254843006|Genetic_Alliance:Breast-ovarian+cancer%2C+familial+1/7865|Genetic_Testing_Registry_(GTR):GTR000017876|Genetic_Testing_Registry_(GTR):GTR000021517|Genetic_Testing_Registry_(GTR):GTR000320777|Genetic_Testing_Registry_(GTR):GTR000501196|Genetic_Testing_Registry_(GTR):GTR000501743|Genetic_Testing_Registry_(GTR):GTR000501746|Genetic_Testing_Registry_(GTR):GTR000501817|Genetic_Testing_Registry_(GTR):GTR000507653|Genetic_Testing_Registry_(GTR):GTR000507764|Genetic_Testing_Registry_(GTR):GTR000507864|Genetic_Testing_Registry_(GTR):GTR000507913|Genetic_Testing_Registry_(GTR):GTR000507930|Genetic_Testing_Registry_(GTR):GTR000509001|Genetic_Testing_Registry_(GTR):GTR000509002|Genetic_Testing_Registry_(GTR):GTR000509348|Genetic_Testing_Registry_(GTR):GTR000509349|Genetic_Testing_Registry_(GTR):GTR000509363|Genetic_Testing_Registry_(GTR):GTR000509450|Genetic_Testing_Registry_(GTR):GTR000509451|Genetic_Testing_Registry_(GTR):GTR000509692|Genetic_Testing_Registry_(GTR):GTR000512320|Genetic_Testing_Registry_(GTR):GTR000512644|Genetic_Testing_Registry_(GTR):GTR000512645|Genetic_Testing_Registry_(GTR):GTR000512816|Genetic_Testing_Registry_(GTR):GTR000514601|Genetic_Testing_Registry_(GTR):GTR000519030|Genetic_Testing_Registry_(GTR):GTR000520071|Genetic_Testing_Registry_(GTR):GTR000520410|Genetic_Testing_Registry_(GTR):GTR000521908|Genetic_Testing_Registry_(GTR):GTR000522243|Genetic_Testing_Registry_(GTR):GTR000528915|Genetic_Testing_Registry_(GTR):GTR000528916|Genetic_Testing_Registry_(GTR):GTR000531275|Genetic_Testing_Registry_(GTR):GTR000551440|Genetic_Testing_Registry_(GTR):GTR000552078|Genetic_Testing_Registry_(GTR):GTR000552304|Genetics_Home_Reference:ovarian-cancer|MedGen:C2676676|OMIM:113705.0001|OMIM:113705.0002|OMIM:113705.0003|OMIM:113705.0004|OMIM:113705.0005|OMIM:113705.0006|OMIM:113705.0007|OMIM:113705.0008|OMIM:113705.0009|OMIM:113705.0010|OMIM:113705.0012|OMIM:113705.0013|OMIM:113705.0014|OMIM:113705.0015|OMIM:113705.0016|OMIM:113705.0017|OMIM:113705.0018|OMIM:113705.0019|OMIM:113705.0020|OMIM:113705.0021|OMIM:113705.0023|OMIM:113705.0024|OMIM:113705.0025|OMIM:113705.0026|OMIM:113705.0027|OMIM:113705.0028|OMIM:113705.0029|OMIM:113705.0030|OMIM:113705.0031|OMIM:113705.0032|OMIM:113705.0033|OMIM:113705.0034|OMIM:113705.0035|OMIM:113705.0036|OMIM:113705.0037|OMIM:602667.0001|OMIM:604370|Orphanet:145
17	42427630	.	TAGTC	T	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=16011;RCV=RCV000017384|RCV000084442;ALLELE_ID=31050;SYMBOL=GRN;HGVS_C=NM_002087.3:c.388_391delCAGT;HGVS_P=NP_002078.1:p.Gln130Serfs;MOLECULAR_CONSEQUENCE=NM_002087.3:c.388_391delCAGT:frameshift_variant;CLINICAL_SIGNIFICANCE=Pathogenic|not_provided;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM|VIB__Department_of_Molecular_Genetics..University_of_Antwerp;ALL_TRAITS=Frontotemporal_dementia..ubiquitin-positive|FRONTOTEMPORAL_LOBAR_DEGENERATION_WITH_UBIQUITIN-POSITIVE_INCLUSIONS|not_provided;ALL_PMIDS=16862116..20298421..20301545;INHERITANCE_MODES=Autosomal_dominant_inheritance;AGE_OF_ONSET=Adult;PREVALENCE=1-9_/_100_000;DISEASE_MECHANISM=loss_of_function;ORIGIN=germline|not_provided;XREFS=GeneReviews:NBK1371|Genetic_Alliance:Frontotemporal+Dementia%2C+Ubiquitin-Positive/2945|Genetic_Testing_Registry_(GTR):GTR000512437|Genetic_Testing_Registry_(GTR):GTR000530102|Genetic_Testing_Registry_(GTR):GTR000551442|MedGen:C1843792|OMIM:138945.0001|OMIM:138945.0002|OMIM:138945.0003|OMIM:138945.0004|OMIM:138945.0005|OMIM:138945.0006|OMIM:138945.0007|OMIM:138945.0008|OMIM:138945.0009|OMIM:138945.0011|OMIM:138945.0014|OMIM:138945.0015|OMIM:138945.0016|OMIM:138945.0017|OMIM:138945.0019|OMIM:607485|Office_of_Rare_Diseases:10004|Orphanet:100070|Orphanet:282|MedGen:CN221809
-----------------------------
results for chr18
-----------------------------
CONVERGE-------------------
18	55238820	2	21280	A:14663	G:6617	0.451272
EXAC-------------------
18 55238820 rs2272783 A G	0.0515163
CLINVAR-------------------
18	55238820	.	A	G	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=562;RCV=RCV000000592|RCV000414979;ALLELE_ID=15601;SYMBOL=FECH;HGVS_C=NM_001012515.2:c.333-48T>C;MOLECULAR_CONSEQUENCE=NM_000140.3:c.315-48T>C:intron_variant;CLINICAL_SIGNIFICANCE=Pathogenic|Uncertain_significance;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM|GeneReviews|Centre_for_Mendelian_Genomics..University_Medical_Centre_Ljubljana;ALL_TRAITS=Erythropoietic_protoporphyria|PROTOPORPHYRIA..ERYTHROPOIETIC|Erythropoietic_Protoporphyria..Autosomal_Recessive|Jaundice|Erythema;ALL_PMIDS=11753383..14669009..16385445..17875872..23016163;AGE_OF_ONSET=Infancy;PREVALENCE=<1_/_1_000_000;ORIGIN=germline|not_provided|unknown;XREFS=GeneReviews:NBK100826|Genetic_Alliance:Erythropoietic+Protoporphyria/2648|MedGen:C0162568|OMIM:177000|Office_of_Rare_Diseases:4527|Orphanet:79278|SNOMED_CT:51022005|HP:HP:0000952|HP:HP:0010783|Human_Phenotype_Ontology:HP:0000952|Human_Phenotype_Ontology:HP:0010783|MedGen:CN000891|MedGen:CN009609
-----------------------------
results for chr19
-----------------------------
CONVERGE-------------------
19	11227602	2	21280	C:17838	T:3442	0.192959
19	35786868	2	21280	C:12886	T:8394	0.651405
19	45411941	2	21280	T:19718	C:1562	0.079217
19	5831840	2	21280	C:19801	T:1479	0.0746932
EXAC-------------------
19 11227602 rs688 C T	0.429796
19 35786868 rs2301600 C T	0.229437
19 45411941 rs429358 T C	0.207781
19 5831840 rs17855739 C T	0.0425111
CLINVAR-------------------
19	11227602	.	C	CG	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=252026;RCV=RCV000238170;ALLELE_ID=246327;SYMBOL=LDLR;HGVS_C=NM_000527.4:c.1778dupG;HGVS_P=NP_000518.1:p.Asn594Glnfs;MOLECULAR_CONSEQUENCE=NM_000527.4:c.1778dupG:frameshift_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=criteria_provided..single_submitter;GOLD_STARS=1;ALL_SUBMITTERS=LDLR-LOVD..British_Heart_Foundation;ALL_TRAITS=Familial_hypercholesterolemia;ALL_PMIDS=15177124..21600525..22364837..23725921..23788249..24418289..24636176..25053660..25356965..25404096..27854360..9852677;INHERITANCE_MODES=Autosomal_dominant_inheritance;PREVALENCE=1-9_/_1_000_000;ORIGIN=germline;XREFS=Genetic_Alliance:Familial+Hypercholesterolemia/2746|Genetic_Testing_Registry_(GTR):GTR000203962|Genetic_Testing_Registry_(GTR):GTR000260633|Genetic_Testing_Registry_(GTR):GTR000320944|Genetic_Testing_Registry_(GTR):GTR000321567|Genetic_Testing_Registry_(GTR):GTR000500234|Genetic_Testing_Registry_(GTR):GTR000500235|Genetic_Testing_Registry_(GTR):GTR000500236|Genetic_Testing_Registry_(GTR):GTR000512385|Genetic_Testing_Registry_(GTR):GTR000520922|Genetic_Testing_Registry_(GTR):GTR000521881|Genetic_Testing_Registry_(GTR):GTR000523352|Genetic_Testing_Registry_(GTR):GTR000523354|Genetic_Testing_Registry_(GTR):GTR000525924|Genetic_Testing_Registry_(GTR):GTR000528325|Genetic_Testing_Registry_(GTR):GTR000528380|Genetic_Testing_Registry_(GTR):GTR000528697|Genetic_Testing_Registry_(GTR):GTR000528701|Genetic_Testing_Registry_(GTR):GTR000552211|MedGen:C0020445|OMIM:143890|OMIM:144400|OMIM:600946.0028|Orphanet:391665|SNOMED_CT:397915002|SNOMED_CT:398036000
19	11227602	.	CG	C	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=252025;RCV=RCV000237597;ALLELE_ID=246326;SYMBOL=LDLR;HGVS_C=NM_000527.4:c.1778delG;HGVS_P=NP_000518.1:p.Gly593Alafs;MOLECULAR_CONSEQUENCE=NM_000527.4:c.1778delG:frameshift_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=criteria_provided..single_submitter;GOLD_STARS=1;ALL_SUBMITTERS=LDLR-LOVD..British_Heart_Foundation;ALL_TRAITS=Familial_hypercholesterolemia;ALL_PMIDS=10559517..10634824..15177124..19318025..21600525..22364837..23725921..23788249..24418289..24636176..25053660..25356965..25404096..27854360;INHERITANCE_MODES=Autosomal_dominant_inheritance;PREVALENCE=1-9_/_1_000_000;ORIGIN=germline;XREFS=Genetic_Alliance:Familial+Hypercholesterolemia/2746|Genetic_Testing_Registry_(GTR):GTR000203962|Genetic_Testing_Registry_(GTR):GTR000260633|Genetic_Testing_Registry_(GTR):GTR000320944|Genetic_Testing_Registry_(GTR):GTR000321567|Genetic_Testing_Registry_(GTR):GTR000500234|Genetic_Testing_Registry_(GTR):GTR000500235|Genetic_Testing_Registry_(GTR):GTR000500236|Genetic_Testing_Registry_(GTR):GTR000512385|Genetic_Testing_Registry_(GTR):GTR000520922|Genetic_Testing_Registry_(GTR):GTR000521881|Genetic_Testing_Registry_(GTR):GTR000523352|Genetic_Testing_Registry_(GTR):GTR000523354|Genetic_Testing_Registry_(GTR):GTR000525924|Genetic_Testing_Registry_(GTR):GTR000528325|Genetic_Testing_Registry_(GTR):GTR000528380|Genetic_Testing_Registry_(GTR):GTR000528697|Genetic_Testing_Registry_(GTR):GTR000528701|Genetic_Testing_Registry_(GTR):GTR000552211|MedGen:C0020445|OMIM:143890|OMIM:144400|OMIM:600946.0028|Orphanet:391665|SNOMED_CT:397915002|SNOMED_CT:398036000
19	35786868	.	C	G	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=218187;RCV=RCV000202409;ALLELE_ID=214840;SYMBOL=MAG;HGVS_C=NM_080600.2:c.399C>G;HGVS_P=NP_542167.1:p.Ser133Arg;MOLECULAR_CONSEQUENCE=NM_080600.2:c.399C>G:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Spastic_paraplegia_75..autosomal_recessive|SPASTIC_PARAPLEGIA_75..AUTOSOMAL_RECESSIVE;ALL_PMIDS=26179919;AGE_OF_ONSET=Childhood;PREVALENCE=<1_/_1_000_000;ORIGIN=germline;XREFS=MedGen:CN233361|OMIM:616680|Orphanet:459056
19	45411941	.	T	C	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=17864;RCV=RCV000019448|RCV000292119;ALLELE_ID=32903;SYMBOL=APOE;HGVS_C=NM_000041.3:c.388T>C;HGVS_P=NP_000032.1:p.Cys130Arg;MOLECULAR_CONSEQUENCE=NM_000041.3:c.388T>C:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic|other;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM|Emory_Genetics_Laboratory..Emory_University;ALL_TRAITS=Alzheimer_disease_2|ALZHEIMER_DISEASE_2..DUE_TO_APOE4_ISOFORM|not_provided;ALL_PMIDS=10213549..11024044..11835377..11940706..15048896..15096402..15184602..15326261..15557508..15668424..20298421..20831773..21500874..24829003..25333069..2987927..3922972..7263700..7863332..8346443..8350998..8618665..9932938|21500874;AGE_OF_ONSET=Adult;PREVALENCE=1-9_/_100_000;ORIGIN=germline;XREFS=Genetic_Alliance:Alzheimer+Disease+Type+2/352|Genetic_Testing_Registry_(GTR):GTR000325431|Genetics_Home_Reference:alzheimer-disease|MedGen:C1863051|OMIM:104310|Office_of_Rare_Diseases:9467|Orphanet:1020|MedGen:CN221809
19	5831840	.	C	T	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=16239;RCV=RCV000017626;ALLELE_ID=31278;SYMBOL=FUT6;HGVS_C=NM_000150.2:c.739G>A;HGVS_P=NP_000141.1:p.Glu247Lys;MOLECULAR_CONSEQUENCE=NM_000150.2:c.739G>A:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Fucosyltransferase_6_deficiency|FUCOSYLTRANSFERASE_6_DEFICIENCY;ALL_PMIDS=8175676;ORIGIN=germline;XREFS=Genetic_Alliance:Fucosyltransferase+6+deficiency/8447|MedGen:C3151219|OMIM:613852
-----------------------------
results for chr1
-----------------------------
CONVERGE-------------------
1	201035071	2	21280	G:16872	A:4408	0.261261
1	85733374	2	21280	C:17881	T:3399	0.19009
EXAC-------------------
1 201035071 rs2297902 G A	0.0149403
1 85733374 . CCTT TCTT,C	0.0522186
CLINVAR-------------------
1	201035071	.	G	C	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=143198;RCV=RCV000132734;ALLELE_ID=152916;SYMBOL=CACNA1S;HGVS_C=NM_000069.2:c.2748C>G;HGVS_P=NP_000060.2:p.His916Gln;MOLECULAR_CONSEQUENCE=NM_000069.2:c.2748C>G:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=GeneReviews;ALL_TRAITS=Hypokalemic_periodic_paralysis_1|Hypokalemic_periodic_paralysis_1;ALL_PMIDS=20298421..20301512..21845430..23788249;AGE_OF_ONSET=Childhood;PREVALENCE=1-9_/_100_000;ORIGIN=germline;XREFS=GeneReviews:NBK1338|Genetic_Alliance:Hypokalemic+periodic+paralysis/3661|Genetics_Home_Reference:hypokalemic-periodic-paralysis|MedGen:C3714580|MedGen:CN031165|OMIM:170400|Orphanet:681
1	85733374	.	CCTT	C	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=6258;RCV=RCV000006636;ALLELE_ID=21297;SYMBOL=BCL10;HGVS_C=NM_003921.4:c.635_637delAAG;HGVS_P=NP_003912.1:p.Glu212del;MOLECULAR_CONSEQUENCE=NM_003921.4:c.635_637delAAG:inframe_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Follicular_lymphoma|FOLLICULAR_LYMPHOMA..SOMATIC;ALL_PMIDS=9989495;ORIGIN=somatic;XREFS=MedGen:C0024301|OMIM:603517.0004|OMIM:603517.0005|OMIM:603517.0006|OMIM:603517.0007|OMIM:603517.0008|OMIM:603517.0009|Office_of_Rare_Diseases:2356|SNOMED_CT:55150002
-----------------------------
results for chr20
-----------------------------
CONVERGE-------------------
20	10633237	2	21280	G:15269	A:6011	0.393673
20	10639222	2	21280	G:16659	A:4621	0.277388
20	23618427	2	21280	C:18649	T:2631	0.14108
20	3214819	2	21280	T:8559	G:12721	0.672824
EXAC-------------------
20 10633237 rs1131695 G A	0.468875
20 10639222 rs1801138 G A	0.0475006
20 23618427 rs1064039 C T	0.220249
20 3214819 rs3827075 T G,A	0.405076
CLINVAR-------------------
20	10633237	.	G	C	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=234555;RCV=RCV000214085;ALLELE_ID=232108;SYMBOL=JAG1;HGVS_C=NM_000214.2:c.765C>G;HGVS_P=NP_000205.1:p.Tyr255Ter;MOLECULAR_CONSEQUENCE=NM_000214.2:c.765C>G:nonsense;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=criteria_provided..single_submitter;GOLD_STARS=1;ALL_SUBMITTERS=GeneDx;ALL_TRAITS=not_provided|Not_Provided;ORIGIN=germline;XREFS=MedGen:CN221809
20	10639222	.	GC	A	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=213550;RCV=RCV000198520;ALLELE_ID=210338;SYMBOL=JAG1;HGVS_C=NM_000214.2:c.587_588delGCinsT;HGVS_P=NP_000205.1:p.Cys196Leufs;MOLECULAR_CONSEQUENCE=NM_000214.2:c.587_588delGCinsT:frameshift_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=criteria_provided..single_submitter;GOLD_STARS=1;ALL_SUBMITTERS=GeneDx;ALL_TRAITS=not_provided|not_provided;ORIGIN=germline;XREFS=MedGen:CN221809
20	23618427	.	C	T	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=5635;RCV=RCV000005989;ALLELE_ID=20674;SYMBOL=CST3;HGVS_C=NM_000099.3:c.73G>A;HGVS_P=NP_000090.1:p.Ala25Thr;MOLECULAR_CONSEQUENCE=NM_000099.3:c.73G>A:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Age-related_macular_degeneration_11|MACULAR_DEGENERATION..AGE-RELATED..11;ALL_PMIDS=11815350..25893795;ORIGIN=germline;XREFS=Genetics_Home_Reference:age-related-macular-degeneration|MedGen:C2677774|OMIM:611953
20	3214819	.	TGGCGAAGC	T	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=1312;RCV=RCV000001375;ALLELE_ID=16351;SYMBOL=SLC4A11;HGVS_C=NM_032034.3:c.473_480delGCTTCGCC;HGVS_P=NP_114423.1:p.Arg158Glnfs;MOLECULAR_CONSEQUENCE=NM_001174089.1:c.425_432delGCTTCGCC:frameshift_variant|NR_135000.1:n.593_600delGCTTCGCC:non-coding_transcript_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Corneal_dystrophy_and_perceptive_deafness|CORNEAL_DYSTROPHY_AND_PERCEPTIVE_DEAFNESS;ALL_PMIDS=17220209;AGE_OF_ONSET=Neonatal;PREVALENCE=<1_/_1_000_000;ORIGIN=germline;XREFS=Genetic_Alliance:Corneal+Dystrophy+and+Perceptive+Deafness/1905|MedGen:C1857572|OMIM:217400|Office_of_Rare_Diseases:1529|Orphanet:1490
-----------------------------
results for chr21
-----------------------------
CONVERGE-------------------
EXAC-------------------
CLINVAR-------------------
-----------------------------
results for chr22
-----------------------------
CONVERGE-------------------
EXAC-------------------
CLINVAR-------------------
-----------------------------
results for chr2
-----------------------------
CONVERGE-------------------
2	215674224	2	21280	G:13487	A:7793	0.577816
2	241812428	2	21280	C:19787	T:1493	0.0754536
EXAC-------------------
2 215674224 rs1048108 G A	0.44428
2 241812428 rs117195882 C T	0.000961336
CLINVAR-------------------
2	215674224	.	GC	ACGCGGAACGAGGCTCGTTCCCGGA	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=231232;RCV=RCV000220228;ALLELE_ID=232453;SYMBOL=BARD1;HGVS_C=NM_000465.3:c.69_70delGCinsTCCGGGAACGAGCCTCGTTCCGCGT;HGVS_P=NP_000456.2:p.Ala25Glyfs;MOLECULAR_CONSEQUENCE=NM_000465.3:c.69_70delGCinsTCCGGGAACGAGCCTCGTTCCGCGT:frameshift_variant|NR_104212.1:n.211_212delGCinsTCCGGGAACGAGCCTCGTTCCGCGT:non-coding_transcript_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=criteria_provided..single_submitter;GOLD_STARS=1;ALL_SUBMITTERS=Ambry_Genetics;ALL_TRAITS=Hereditary_cancer-predisposing_syndrome;ALL_PMIDS=25394175;INHERITANCE_MODES=Autosomal_dominant_inheritance;ORIGIN=germline;XREFS=Genetic_Alliance:Hereditary+Cancer/3345|Genetic_Testing_Registry_(GTR):GTR000320688|Genetic_Testing_Registry_(GTR):GTR000520026|Genetic_Testing_Registry_(GTR):GTR000520029|Genetic_Testing_Registry_(GTR):GTR000520030|Genetic_Testing_Registry_(GTR):GTR000522559|Genetic_Testing_Registry_(GTR):GTR000525919|Genetic_Testing_Registry_(GTR):GTR000552078|Genetic_Testing_Registry_(GTR):GTR000552245|Genetic_Testing_Registry_(GTR):GTR000552302|MeSH:D009386|MedGen:C0027672|SNOMED_CT:699346009
2	241812428	.	CATCCC	ATCGGT	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=204189;RCV=RCV000186396;ALLELE_ID=200512;SYMBOL=AGXT;HGVS_C=NM_000030.2:c.557_562delCATCCCinsATCGGT;HGVS_P=NP_000021.1:p.Ala186_Ser187delinsAspArg;MOLECULAR_CONSEQUENCE=NM_000030.2:c.557_562delCATCCCinsATCGGT:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=Clinical_Biochemistry_Laboratory..Health_Services_Laboratory;ALL_TRAITS=Primary_hyperoxaluria..type_I|Primary_hyperoxaluria..type_I;ALL_PMIDS=20301460..22547750;INHERITANCE_MODES=Autosomal_recessive_inheritance;AGE_OF_ONSET=All_ages;PREVALENCE=1_per_million|<1_/_1_000_000;DISEASE_MECHANISM=loss_of_function;ORIGIN=germline;XREFS=GeneReviews:NBK1283|Genetic_Alliance:Primary+hyperoxaluria+type+1/5947|Genetic_Testing_Registry_(GTR):GTR000118454|Genetic_Testing_Registry_(GTR):GTR000507681|Genetic_Testing_Registry_(GTR):GTR000514623|Genetic_Testing_Registry_(GTR):GTR000515735|Genetic_Testing_Registry_(GTR):GTR000515765|Genetic_Testing_Registry_(GTR):GTR000521390|Genetic_Testing_Registry_(GTR):GTR000528276|Genetic_Testing_Registry_(GTR):GTR000552033|MedGen:C0268164|OMIM:259900|Office_of_Rare_Diseases:2835|Orphanet:416|Orphanet:93598|SNOMED_CT:65520001
-----------------------------
results for chr3
-----------------------------
CONVERGE-------------------
3	10331457	2	21280	G:16644	T:4636	0.278539
3	170201230	2	21280	C:20259	T:1021	0.0503974
3	8775661	2	21280	C:11493	T:9787	0.851562
EXAC-------------------
3 10331457 rs696217 G T	0.0846922
3 170201230 rs2276717 C T	1.49849e-05
3 8775661 rs1008642 C T	0.264841
CLINVAR-------------------
3	10331457	.	G	T	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=5062;RCV=RCV000005365|RCV000005366;ALLELE_ID=20101;SYMBOL=GHRL;HGVS_C=NM_001134946.1:c.73-2961C>A;HGVS_P=NP_057446.1:p.Leu72Met;MOLECULAR_CONSEQUENCE=NM_001134944.1:c.178C>A:missense_variant|NM_001134946.1:c.73-2961C>A:intron_variant;CLINICAL_SIGNIFICANCE=Pathogenic|risk_factor;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Obesity..age_at_onset_of|OBESITY..AGE_AT_ONSET_OF|Metabolic_syndrome..susceptibility_to;ALL_PMIDS=11502844..12050239..12161552..16204371;ORIGIN=germline;XREFS=MedGen:C4016925
3	170201230	.	C	T	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=126446;RCV=RCV000114374;ALLELE_ID=131974;SYMBOL=SLC7A14;HGVS_C=NM_020949.2:c.988G>A;HGVS_P=NP_066000.2:p.Gly330Arg;MOLECULAR_CONSEQUENCE=NM_020949.2:c.988G>A:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Retinitis_pigmentosa_68|RETINITIS_PIGMENTOSA_68;ALL_PMIDS=24670872;AGE_OF_ONSET=Adolescent;PREVALENCE=1-5_/_10_000;ORIGIN=germline;XREFS=MedGen:C3810380|OMIM:615725|Orphanet:791
3	8775661	.	C	G	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=8289;RCV=RCV000008786;ALLELE_ID=23328;SYMBOL=CAV3;HGVS_C=NM_033337.2:c.99C>G;HGVS_P=NP_203123.1:p.Asn33Lys;MOLECULAR_CONSEQUENCE=NM_033337.2:c.99C>G:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic|not_provided;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM|Leiden_Muscular_Dystrophy_(CAV3);ALL_TRAITS=Distal_myopathy..Tateyama_type|MYOPATHY..DISTAL..TATEYAMA_TYPE|MYOPATHY..DISTAL..TATEYAMA_TYPE;ALL_PMIDS=15564037..15580566;ORIGIN=germline;XREFS=Genetic_Alliance:MYOPATHY%2C+DISTAL%2C+TATEYAMA+TYPE/8953|Genetics_Home_Reference:cav3-related-distal-myopathy|MedGen:C3280443|OMIM:614321
-----------------------------
results for chr4
-----------------------------
CONVERGE-------------------
4	187158034	2	21280	G:7599	A:13681	0.555442
EXAC-------------------
4 187158034 rs3733402 G A	0.503674
CLINVAR-------------------
4	187158034	.	G	A	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=12037;RCV=RCV000012817;ALLELE_ID=27076;SYMBOL=KLKB1;HGVS_C=NM_000892.4:c.428G>A;HGVS_P=NP_000883.2:p.Ser143Asn;MOLECULAR_CONSEQUENCE=NM_000892.4:c.428G>A:missense_variant|NM_001318396.1:c.-210G>A:5_prime_UTR_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Prekallikrein_deficiency|PREKALLIKREIN_DEFICIENCY;ALL_PMIDS=17598838;ORIGIN=germline;XREFS=Genetic_Alliance:Prekallikrein+deficiency/9145|Genetics_Home_Reference:prekallikrein-deficiency|MedGen:C0272339|OMIM:612423|SNOMED_CT:48976006
-----------------------------
results for chr5
-----------------------------
CONVERGE-------------------
5	118811533	2	21280	G:10398	A:10882	0.955523
5	150227998	2	21280	C:12039	T:9241	0.767589
5	176520243	2	21280	G:12247	A:9033	0.737568
5	33954511	2	21280	T:3702	C:17578	0.210604
EXAC-------------------
5 118811533 rs25640 G A	0.464252
5 150227998 rs10065172 C T	0.111229
5 176520243 rs351855 G A	0.302866
5 33954511 rs2287949 T C	0.988412
CLINVAR-------------------
5	118811533	.	G	C	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=7657;RCV=RCV000008096;ALLELE_ID=22696;SYMBOL=HSD17B4;HGVS_C=NM_000414.3:c.317G>C;HGVS_P=NP_000405.1:p.Arg106Pro;MOLECULAR_CONSEQUENCE=NM_000414.3:c.317G>C:missense_variant|NM_001292028.1:c.-95G>C:5_prime_UTR_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Bifunctional_peroxisomal_enzyme_deficiency|D-BIFUNCTIONAL_PROTEIN_DEFICIENCY;ALL_PMIDS=11743515..16385454;INHERITANCE_MODES=Autosomal_recessive_inheritance;PREVALENCE=1/200..000;DISEASE_MECHANISM=loss_of_function;ORIGIN=germline;XREFS=Genetic_Alliance:D-Bifunctional+Protein+Deficiency/2093|Genetic_Testing_Registry_(GTR):GTR000028499|Genetic_Testing_Registry_(GTR):GTR000070507|Genetic_Testing_Registry_(GTR):GTR000500811|Genetic_Testing_Registry_(GTR):GTR000515759|Genetic_Testing_Registry_(GTR):GTR000515764|Genetic_Testing_Registry_(GTR):GTR000515765|Genetic_Testing_Registry_(GTR):GTR000552033|MedGen:C0342870|OMIM:261515|SNOMED_CT:238068007
5	150227998	.	C	T	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=30716;RCV=RCV000023694;ALLELE_ID=39673;SYMBOL=IRGM;HGVS_C=NM_001145805.1:c.313C>T;HGVS_P=NP_001139277.1:p.Leu105_eq_;MOLECULAR_CONSEQUENCE=NM_001145805.1:c.313C>T:synonymous_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Inflammatory_bowel_disease_19|INFLAMMATORY_BOWEL_DISEASE_(CROHN_DISEASE)_19;ALL_PMIDS=17554261..18985712..19174780..21278745;ORIGIN=germline;XREFS=Gene:100190926|Genetic_Alliance:Inflammatory+bowel+disease+19/8669|MedGen:C2677079|OMIM:608212.0001|OMIM:612278
5	176520243	.	G	A	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=16326;RCV=RCV000017723;ALLELE_ID=31365;SYMBOL=FGFR4;HGVS_C=NM_213647.2:c.1162G>A;HGVS_P=NP_998812.1:p.Gly388Arg;MOLECULAR_CONSEQUENCE=NM_022963.3:c.1058-90G>A:intron_variant|NM_213647.2:c.1162G>A:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Cancer_progression_and_tumor_cell_motility|CANCER_PROGRESSION_AND_TUMOR_CELL_MOTILITY;ALL_PMIDS=11830541..26675719;ORIGIN=unknown;XREFS=MedGen:C4016099
5	33954511	.	TG	T	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=4500;RCV=RCV000004758;ALLELE_ID=19539;SYMBOL=SLC45A2;HGVS_C=NM_016180.4:c.986delC;HGVS_P=NP_057264.3:p.Thr329Lysfs;MOLECULAR_CONSEQUENCE=NM_016180.4:c.986delC:frameshift_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=criteria_provided..single_submitter;GOLD_STARS=1;ALL_SUBMITTERS=OMIM|Emory_Genetics_Laboratory..Emory_University;ALL_TRAITS=Oculocutaneous_albinism_type_4|OCULOCUTANEOUS_ALBINISM..TYPE_IV;ALL_PMIDS=14722913..20301683;AGE_OF_ONSET=Infancy;PREVALENCE=1-9_/_100_000;ORIGIN=germline;XREFS=GeneReviews:NBK1510|Genetic_Alliance:Oculocutaneous+albinism%2C+type+4/9033|MedGen:C1847836|OMIM:606574|Orphanet:79435
-----------------------------
results for chr6
-----------------------------
CONVERGE-------------------
6	46677098	2	21280	C:19930	A:1350	0.0677371
6	51824680	2	21280	G:19070	A:2210	0.115889
EXAC-------------------
6 46677098 rs76863441 C A	0.000345376
6 51824680 rs1266923 G A,GT	0.00581849
CLINVAR-------------------
6	46677098	.	C	A	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=7914;RCV=RCV000008376;ALLELE_ID=22953;SYMBOL=PLA2G7;HGVS_C=NM_001168357.1:c.835G>T;HGVS_P=NP_001161829.1:p.Val279Phe;MOLECULAR_CONSEQUENCE=NM_001168357.1:c.835G>T:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Platelet-activating_factor_acetylhydrolase_deficiency|PLATELET-ACTIVATING_FACTOR_ACETYLHYDROLASE_DEFICIENCY;ALL_PMIDS=10194471..16787988..8675689..9412624;ORIGIN=germline;XREFS=Genetic_Alliance:Platelet-activating+factor+acetylhydrolase+deficiency/9122|MedGen:C1866472|OMIM:614278
6	51824680	.	G	GT	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=167486;RCV=RCV000153714|RCV000177889;ALLELE_ID=177954;SYMBOL=PKHD1;HGVS_C=NM_138694.3:c.5895dupA;HGVS_P=NP_619639.3:p.Leu1966Thrfs;MOLECULAR_CONSEQUENCE=NM_138694.3:c.5895dupA:frameshift_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=criteria_provided..single_submitter;GOLD_STARS=1;ALL_SUBMITTERS=Emory_Genetics_Laboratory..Emory_University;ALL_TRAITS=not_provided|Autosomal_recessive_polycystic_kidney_disease;ALL_PMIDS=20301501..25015577;INHERITANCE_MODES=Autosomal_recessive_inheritance;AGE_OF_ONSET=Childhood;PREVALENCE=1-9_/_100_000;ORIGIN=germline;XREFS=MedGen:CN221809|GeneReviews:NBK1326|Genetic_Alliance:Autosomal+Recessive+Polycystic+Kidney+Disease/691|Genetic_Testing_Registry_(GTR):GTR000530030|Genetic_Testing_Registry_(GTR):GTR000551657|Genetic_Testing_Registry_(GTR):GTR000552013|Genetic_Testing_Registry_(GTR):GTR000552033|MedGen:C0085548|OMIM:263200|Office_of_Rare_Diseases:8378|Orphanet:731|SNOMED_CT:28770003
-----------------------------
results for chr7
-----------------------------
CONVERGE-------------------
7	150648198	2	21280	A:2129	G:19151	0.111169
7	150696111	2	21280	T:1756	G:19524	0.0899406
EXAC-------------------
7 150648198 rs1137617 A G	0.599397
7 150696111 rs1799983 T G	0.686188
CLINVAR-------------------
7	150648198	.	A	T	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=200402;RCV=RCV000181832;ALLELE_ID=197236;SYMBOL=KCNH2;HGVS_C=NM_172057.2:c.936T>A;HGVS_P=NP_742053.1:p.Tyr652Ter;MOLECULAR_CONSEQUENCE=NM_000238.3:c.1956T>A:nonsense;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=criteria_provided..single_submitter;GOLD_STARS=1;ALL_SUBMITTERS=GeneDx;ALL_TRAITS=not_provided|Not_Provided;ALL_PMIDS=23788249;ORIGIN=germline;XREFS=MedGen:CN221809
7	150696111	.	T	G	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=14015;RCV=RCV000015053|RCV000015054|RCV000015055|RCV000015056|RCV000015057|RCV000015058;ALLELE_ID=29054;SYMBOL=NOS3;HGVS_C=NM_000603.4:c.894T>G;HGVS_P=NP_000594.2:p.Asp298Glu;MOLECULAR_CONSEQUENCE=NM_000603.4:c.894T>G:missense_variant;CLINICAL_SIGNIFICANCE=Pathogenic|risk_factor;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=no_assertion_criteria_provided;GOLD_STARS=0;ALL_SUBMITTERS=OMIM;ALL_TRAITS=Coronary_artery_spasm_1..susceptibility_to|CORONARY_ARTERY_SPASM_1..SUSCEPTIBILITY_TO|Alzheimer_disease..late-onset..susceptibility_to|Hypertension..pregnancy-induced..susceptibility_to|Hypertension_resistant_to_conventional_therapy|Ischemic_heart_disease..susceptibility_to|Ischemic_stroke..susceptibility_to;ALL_PMIDS=10475066..10510054..10514107..11026457..11354626..11394896..11745998..15007011..16059745..16813604..17165044..9737779..9894802;ORIGIN=germline;XREFS=MedGen:C3149657|MedGen:C1834153|MedGen:C1834154|MedGen:C1834155
-----------------------------
results for chr8
-----------------------------
CONVERGE-------------------
8	133900495	2	21280	G:19488	A:1792	0.091954
EXAC-------------------
8 133900495 rs16904774 G A	0.00424097
CLINVAR-------------------
8	133900495	.	G	T	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=372918;RCV=RCV000412820;ALLELE_ID=359830;SYMBOL=TG;HGVS_C=NM_003235.4:c.2443G>T;HGVS_P=NP_003226.4:p.Gly815Ter;MOLECULAR_CONSEQUENCE=NM_003235.4:c.2443G>T:nonsense;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=criteria_provided..single_submitter;GOLD_STARS=1;ALL_SUBMITTERS=GeneDx;ALL_TRAITS=not_provided|Not_Provided;ORIGIN=germline;XREFS=MedGen:CN221809
-----------------------------
results for chr9
-----------------------------
CONVERGE-------------------
9	97365720	2	21280	T:1185	C:20095	0.0589699
EXAC-------------------
9 97365720 rs1769257 T C	0.847927
CLINVAR-------------------
9	97365720	.	T	CC	.	.	MEASURESET_TYPE=Variant;MEASURESET_ID=372364;RCV=RCV000413288;ALLELE_ID=359779;SYMBOL=FBP1;HGVS_C=NM_001127628.1:c.960delAinsGG;HGVS_P=NP_001121100.1:p.Ser321Valfs;MOLECULAR_CONSEQUENCE=NM_001127628.1:c.960delAinsGG:frameshift_variant;CLINICAL_SIGNIFICANCE=Pathogenic;PATHOGENIC=1;BENIGN=0;CONFLICTED=0;REVIEW_STATUS=criteria_provided..single_submitter;GOLD_STARS=1;ALL_SUBMITTERS=GeneDx;ALL_TRAITS=not_provided|Not_Provided;ORIGIN=germline;XREFS=MedGen:CN221809
-----------------------------
results for chrX
-----------------------------
CONVERGE-------------------
EXAC-------------------
CLINVAR-------------------
```