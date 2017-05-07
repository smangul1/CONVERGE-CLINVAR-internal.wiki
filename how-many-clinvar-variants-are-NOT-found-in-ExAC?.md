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

Among those CLINvAR variants not present in EXAC, see below the number present in CONveRGE

```
   707 10_CONVERGE.pos
   924 11_CONVERGE.pos
   751 12_CONVERGE.pos
   545 13_CONVERGE.pos
   450 14_CONVERGE.pos
   557 15_CONVERGE.pos
   826 16_CONVERGE.pos
  1032 17_CONVERGE.pos
   350 18_CONVERGE.pos
   689 19_CONVERGE.pos
  1181 1_CONVERGE.pos
   359 20_CONVERGE.pos
   231 21_CONVERGE.pos
   336 22_CONVERGE.pos
  1274 2_CONVERGE.pos
   824 3_CONVERGE.pos
   637 4_CONVERGE.pos
   981 5_CONVERGE.pos
   811 6_CONVERGE.pos
   574 7_CONVERGE.pos
   545 8_CONVERGE.pos
   724 9_CONVERGE.pos
   283 X_CONVERGE.pos
 15591 total
```

For exampe:

```
1	100340225	rs634880	G	A	.	.	RS=634880;RSPOS=100340225;dbSNPBuildID=83;SSR=0;SAO=0;VP=0x05010008000515053f000100;GENEINFO=AGL:178;WGT=1;VC=SNV;SLO;INT;ASP;VLD;G5;HD;GNO;KGPhase1;KGPhase3;CLNALLE=1;CLNHGVS=NC_000001.10:g.100340225G>A;CLNSRC=.;CLNORIGIN=1;CLNSRCID=.;CLNSIG=2;CLNDSDB=MedGen;CLNDSDBID=CN169374;CLNDBN=not_specified;CLNREVSTAT=single;CLNACC=RCV000246437.1;CAF=0.2566,0.7434;COMMON=1

1	100340225	2	21280	G:6311	A:14969

```