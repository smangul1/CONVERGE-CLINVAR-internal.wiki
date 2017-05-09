200879,A,G

```
0.00086496639,0.0031954887218,200879,A,G,121392,105,21212,68

Exac:121392,105
from browser : 105	8650	1	0	0.01214

```



# Other chrs are not impacted! 

```
My : 0.999403625954,0.999906015038,69511,A,G,8384,8379,2,21278
from browser : East Asian	8379	8384	4187	0.9994
```

## problem in the X chr 
```
Hi Charleston,

1)
 I found a problem in the X chr
i was assuming certain format for vcf file, where AC_NFE and AC_NFE
were assumed to be 8 18 columns using ";" delimiter. But this is not
the case for chrX

I will change my script to use AC_NFE and AC_NFE as delimiters when
parsing vcf. I will update all the results

2) Answering you comment: "I believe you mean the alternate allele from EXAC."

To get the freq i am using this formula: AC/AN. Not sure if this major
or minor allele

3) I will check how many clinvar variants are NOT found in ExAC


Thanks,
Serghei
```

## Update May 6, 2017

The problem was solved. vcf2freq.py was updated! 

Example chrX
```
X,200879,rs193011766,A,G,105,8650,0.987861271676
from browser : 105	8650	1	0	0.01214
Sucess! 
```


```
Hi Serghei,

Thanks for these. However, I have a few questions for both parts of your results:

(1) Manually going through your results presented previously (on the bottom of https://github.com/smangul1/CONVERGE-CLINVAR-internal/wiki/CLINVAR-results, after "Raw Summary"), the following SNPs should have been identified based on your criteria, but were not reported this time. Can you comment on why?

15:45409472 (triallelic SNP in ExAC, should use the second most common allele in ExAC and see whether that allele is less than 0.05)
1:201035071
20:10639222
2:241812428
6:51824680 (also triallelic)
8:133900495

Secondly, 13:20763612 was not previously identified, but is now reported. Why was it missed last time?


(2) I just hand-checked a few of the 43 variants that you said were not in ExAC, but they are in fact in ExAC. Please check why your script is erring on at least these sites, and then report again the sites that are in CLINVAR as pathogenic, but not present in ExAC.

http://exac.broadinstitute.org/variant/10-54531235-C-T

http://exac.broadinstitute.org/variant/10-70645376-A-C

http://exac.broadinstitute.org/variant/11-18290859-C-T

http://exac.broadinstitute.org/variant/X-105278361-C-A

Thanks,
Charleston
```

