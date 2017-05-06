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

