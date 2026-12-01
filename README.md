# MAGMA

## Documentation

The manual can be downloaded [here](documentation/manual_v1.10.pdf). An additional brief overview of conditional, joint and interaction modelling can be found [here](documentation/models_qc_v1.07a.pdf). Note: the SNP-wise Mean model has been updated in version 1.08 of MAGMA, changing the test statistic used and the way the corresponding p-value is computed. Details on this change are outlined [here](documentation/snpwise_model_update.pdf).

The primary publication for MAGMA is:

> De Leeuw C, Mooij J, Heskes T, Posthuma D (2015): **MAGMA: Generalized gene-set analysis of GWAS data.** PLoS Comput Biol 11(4): e1004219. doi:10.1371/journal.pcbi.1004219 ([link](http://journals.plos.org/ploscompbiol/article?id=10.1371%2Fjournal.pcbi.1004219))

When using MAGMA, please refer to this paper.

An in-depth statistical view of gene-set analysis in general can be found here:

> de Leeuw C, Neale BM, Heskes T, Posthuma D (2016): **The statistical properties of gene-set analysis.** Nat Rev Genet 17(6): 353-64. doi:10.1038/nrg.2016.29 ([link](https://www.nature.com/articles/nrg.2016.29))

A detailed workflow and guideline for conditional, joint and interaction gene-set and gene property analyis can be found in this paper:

> de Leeuw C, Stringer S, Dekkers IA, Heskes T, Posthuma D (2018): **Conditional and interaction gene-set analysis reveals novel function pathways for blood pressure.** Nat Commun 9(1): 3768. doi:10.1038/s41467-018-06022-6 ([link](https://www.nature.com/articles/s41467-018-06022-6))

For questions, comments, feedback and feature requests, contact [Christiaan de Leeuw](mailto:c.a.de.leeuw@vu.nl). To be kept informed about important program updates, you can also send an email to join the (low-traffic) [mailing list](mailto:c.a.de.leeuw@vu.nl?subject=magma-mailing-list).


## Program and auxiliary files

Download links for the program itself as well as a number of auxiliary files can be found below. For Linux, binaries were compiled on Debian but will also usually run on other distributions. An additional statically linked binary is provided in case certain libraries cannot be found due to some difference in Linux distributions (typically an error message regarding a missing .dll file); using this may resolve the problem.

The MAGMA source code can also be downloaded below, which can be used to compile the program on the target system if this is not supported by the provided binaries (note that standard copyright applies; the MAGMA binaries and source code may not be distributed or modified).

A log of all the major changes in the latest version can be found [here](CHANGELOG).

### MAGMA v1.10 (updated 10/01/2022)
Operating system 	Compiler 	Link
Linux (Debian, 64 bits) 	Intel / icpc 	Download
Linux (Debian, 64 bits, static linking) 	Intel / icpc 	Download
Windows (64 bits, static linking) 	MinGW-w64 	Download
Mac OS (64 bits) 	g++ 	Download
Source code 	– 	Download

Older versions of MAGMA can be found here. When you download MAGMA, we request that you subscribe to the (low-traffic) mailing list as well. This will keep you informed of any updates to the program and auxiliary files.

Supporting R scripts and documentation for performing post-hoc QC of gene set and interaction analysis results can be downloaded here.


## Auxiliary files (updated 19/09/2018)

For the gene location files, gene locations for protein-coding genes were obtained from the NCBI site. Locations are defined as the region from transcription start site to transcription stop site. These location files contain Entrez gene IDs.

The SNP synonym file contains lists of synonymous SNP rs IDs that refer to the same SNP, up to date to dbSNP release 151. These synonyms can be included in MAGMA analyses to improve mapping of SNPs across different files, in particular SNP p-value files and reference data. The 1,000 Genomes reference data files below already include a data-specific synonym file.

Latest update: updated synonyms to dbSNP 151.

| File | Link |
| --- | --- |
| Gene locations, build 38 | Download |
| Gene locations, build 37 | Download |
| Gene locations, build 36 | Download |
| SNP synonyms, dbSNP 151 | Download |
