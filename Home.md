# MIA-Sig

## Introduction
MIA-Sig enables the analysis of multiplex chromatin interaction data by signal processing and statistical algorithms. 
It can
* remove doublets and triplets in droplet-based data
* assign statistical significance to each chromatin complex via distance test
* call topologically associating domains (TADs) directly on multiplex data
* identify subsets of TADs frequently in contact
* assess significance of protein-enriched complexes by the enrichment test

![](https://github.com/TheJacksonLaboratory/mia-sig/blob/master/images/MIA-Sig_overview.png)

MIA-Sig has been tested on ChIA-Drop and RNAPII ChIA-Drop ([Zheng et al.](https://www.nature.com/articles/s41586-019-0949-1), 2019) data, and can potentially be applied to GAM ([Beagrie et al.](https://www.nature.com/articles/nature21411), 2017) and SPRITE ([Quinodoz et al.](https://www.sciencedirect.com/science/article/pii/S0092867418306366?via%3Dihub), 2018) data. 

## Get acquainted
* Read ChIA-Drop paper for experimental protocols: <br>
[Multiplex chromatin interactions with single-molecule precision](https://www.nature.com/articles/s41586-019-0949-1), Zheng et al., _Nature_, 2019
* Read ChIA-DropBox preprint for data processing and visualization: <br>
[ChIA-DropBox: a novel analysis and visualization pipeline for multiplex chromatin interactions](https://www.biorxiv.org/content/10.1101/613034v1), Tian et al., _bioRxiv_, 2019 
* Read MIA-Sig paper for algorithmic details: <br>
[MIA-Sig: multiplex chromatin interaction analysis by signal processing and statistical algorithms](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1868-z), Kim et al., _Genome Biology_, 2019

* Browse through MIA-Sig results: <br>
[miasig_files](https://thejacksonlaboratory.box.com/s/hmj9p227q22g91iemw3k7o1i655xeghn) Box Sync folder contains  data and results presented in our preprint.  Feel free to visualize results on [Juicebox](https://www.aidenlab.org/juicebox/) by downloading the .hic files.

## Get started
1. [Install dependencies](https://github.com/TheJacksonLaboratory/mia-sig/wiki/Install-dependencies).
2. [Set up MIA-Sig](https://github.com/TheJacksonLaboratory/mia-sig/wiki/Set-up-MIA-Sig). 
3. Follow tutorials to run test datasets.
* [ChIA-Drop data](https://github.com/TheJacksonLaboratory/mia-sig/wiki/Test-on-ChIA-Drop-data)
* [RNAPII ChIA-Drop data](https://github.com/TheJacksonLaboratory/mia-sig/wiki/Test-on-RNAPII-ChIA-Drop-data)
4. Use MIA-Sig in your own projects.

## Contact
Contact Minji (minji.kim@jax.org) for questions or comments.