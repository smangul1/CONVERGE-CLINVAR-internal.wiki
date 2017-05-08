Install VEP

https://github.com/Ensembl/ensembl-vep


Installation doesn't work on hoffman2.Maybe install on oda

Installed on oda
by
```
perl INSTALL.pl --NO_HTSLIB
```

here
/nfs/home/smangul/code/import/ensembl-vep



# New


Serghei,

I have run the VEP annotation on the CONVERGE data. They are found here:

/u/project/jflint/shared_data/CONVERGE/annotations/chr*.VEP.annotate.tab.txt.gz

Please use these as the basis to form tables, filling in numbers, etc. in the manuscript.

There are a few things to note:

(1) You will want to limit to the subset of variants that have MAC >= 10. You can find the list of these variants here:

/u/project/jflint/shared_data/CONVERGE/popgen/novel_variants/aux.allvar.mac.ge10.txt

(2) VEP output you will want to use are columns 6 (the functional consequence), 11 (SIFT), and 12 (Polyphen).

(3) But NOTE VERY IMPORTANTLY, VEP annotates each variant with respect to all possible transcripts or isoforms of transcripts. So for a given variant entry there may be multiple lines of output. To make things simpler, I would post-process these output with the MOST SEVERE consequence, based on this hierarchy:

http://uswest.ensembl.org/info/genome/variation/predicted_data.html#consequences

So for each variant, we are only looking at the most severe consequence, the most severe prediction term for SIFT, and most severe prediction term for Polyphen.

For example, if a variant is both a stop-loss and a synonymous site, it is counted as a stop-loss; if a variant is both a benign and a possibly damaging allele by polyphen, it is counted as possibly damaging. (I only gave you the hierarchy for consequence, but the hierarchy for SIFT and Polyphen should be fairly straight-forward).

Let me know if you have any questions.

