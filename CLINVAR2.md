# New way to compare

- generate per chr, rare in EXAC and common in CONVERGE and present in CLINVAR as pathogenic 
- consider NFE EXAC
- no constraints on the number of individuals


Here we have all Exac variants supported by at least 1 individual

```
/u/home/s/serghei/project/CONVERGE/freq_EXAC_supportedByAnyIndividuals

```

## Update

make this work 

```
python ~/code/CONVERGE-CLINVAR-internal/compare_clinvar_converge_exac.py ../freq_EXAC_supportedByAnyIndividuals/1_NFE.csv ../freq_CONVERGE/converge.maf.chr1.frq.count clinvarByChr/clinvar_2017013-chr1.vcf  test
```

working!!!!

problem with clinvar file
check consistency of clinvar exac and clinvar !

