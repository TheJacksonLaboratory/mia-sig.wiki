## Download
1. Download **GSM3347523T.txt.gz** file from this [link](https://thejacksonlaboratory.box.com/s/hmj9p227q22g91iemw3k7o1i655xeghn) to your **./miasig/data/** folder. 
2. Decompress the file by typing: <br>
   `$ gunzip GSM3347523T.txt.gz` <br>

This file was downloaded from the GEO site ([GSE109355](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE109355)), and filtered to only keep data in chr2L.  

## Run 'Distance test'
We run the distance test to call statistically significant chromatin complexes and to remove 'multiplets', droplets with more than one chromatin complex.

![](https://github.com/TheJacksonLaboratory/mia-sig/blob/master/images/MIA-Sig_distancetest.png)

`$ pwd` <br>
/projects/kimm/miasig/data <br>
`$ source miasig_conf.sh`  <br>
`$ qsub -F "--conf miasig_conf.sh --lib GSM3347523T --gen dm3 --fdr 0.1 --cef 2 --sz 100000 --dir ${data_dir} --file GSM3347523T.txt --chrdir ${data_dir}" ${miasig_dir}domain_dist_sigtest.pbs`
<br>

After ~3 minutes, MIA-Sig should have created the following 3 files in a directory ${data_dir}GSM3347523T_DistTest_FDR_0.1/: 
* GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_master.txt
* GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_logFile.txt
* GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_pseudo_chr2L.txt

## (optional) Generate .hic files
To visualize results on Juicebox, create .hic files on 'PASS', 'FAIL', 'ALL' categories from the 'master' file.

`$ pwd` <br>
/projects/kimm/miasig/data <br>
`$ source miasig_conf.sh`  <br>
<br>

`$ declare -a StringArray=("PASS" "FAIL" "ALL")` <br>
`$ for val in ${StringArray[@]}; do qsub -F "--conf miasig_conf.sh --dir ${data_dir}GSM3347523T_DistTest_FDR_0.1/ --fn GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_master.txt --cat ${val} --meth allpairs --bedpe True --gf ${data_dir}dm3.chrom.sizes" ${miasig_dir}master2hic.pbs; done`
<br>

We now have 3 .hic files:
* GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_PASS_allpairs.hic
* GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_FAIL_allpairs.hic
* GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_ALL_allpairs.hic

## Run 'TAD caller'
We call TADs directly from multiplex data. Results look something like this:

<img src="https://github.com/TheJacksonLaboratory/mia-sig/blob/master/images/MIA-Sig_tads.png" width="300">

`$ pwd` <br>
/projects/kimm/miasig/data <br>
`$ source miasig_conf.sh`  <br>
<br>
`$ qsub -F "--conf miasig_conf.sh --dir ${data_dir}GSM3347523T_DistTest_FDR_0.1/ --file GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_master.txt --cat PASS --bs 1000 --sp drosophila --r dm3 --chdir ${data_dir}" ${miasig_dir}call_tads.pbs`
<br>

TAD coordinates are stored in .bed format in:
* GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_PASS_subgem_cov_gem_wgt.1000bp_binned_TAD.bed

Juicebox-compatible file is also available:
* GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_PASS_subgem_cov_gem_wgt.1000bp_binned_TAD_JBox.txt

## Annotate fragments by TAD ID
1. We first extract only 'PASS' complexes. <br>
`$ pwd` <br>
/projects/kimm/miasig/data/GSM3347523T_DistTest_FDR_0.1 <br>
`$ header=$(head -n 1 GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_master.txt)`  <br>
`$ cat GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_master.txt | grep -w "PASS" > GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_master_PASS.txt` <br>
`$ sed -i "1i$header" GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_master_PASS.txt`
<br>

2. Annotate fragments. <br>
`$ pwd` <br>
/projects/kimm/miasig/data <br>
`$ source miasig_conf.sh`  <br>
`$ qsub -F "--conf miasig_conf.sh --dir ${data_dir}GSM3347523T_DistTest_FDR_0.1/ --in_f GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_master_PASS.txt --tad GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_PASS_subgem_cov_gem_wgt.1000bp_binned_TAD.bed" ${miasig_dir}annot_frags.pbs ` <br>

Resulting annotated master file is:
* GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_master_PASS_annot.txt

## Run 'Inter-TAD binomial test'
We next identify subsets of TADs that are frequently in contact. 

<img src="https://github.com/TheJacksonLaboratory/mia-sig/blob/master/images/MIA-Sig_binomialtest.png" width="500">

`$ pwd` <br>
/projects/kimm/miasig/data <br>
`$ source miasig_conf.sh`  <br>
`$ qsub -F "--conf miasig_conf.sh --dir ${data_dir}GSM3347523T_DistTest_FDR_0.1/ --cf ${data_dir}dm3.chrom.sizes --tf GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_PASS_subgem_cov_gem_wgt.1000bp_binned_TAD.bed --af GSM3347523T_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_master_PASS_annot.txt --lib GSM3347523T --p 0.05" ${miasig_dir}freqtad_binom_sigtest.pbs` <br>

MIA-Sig assesses significance of multi-TAD interactions and stores them in:
* GSM3347523T_interTAD_BinomTest_sig.tsv

## (optional) Generate plots
To characterize the data and algorithms further, we have a script to generate some plots after running the distance test.

We tested the script with python v3.6.6 with packages numpy, matplotlib.pyplot, scipy.stats.kde. 

`$ source miasig_conf.sh`  <br>

`$ cat ${data_dir}GSM3347523_DistTest_FDR_0.1/*_pseudo_* > GSM3347523_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_pseudo.txt `  <br>
`$ python plot_dist_test_results.py GSM3347523 ${data_dir}GSM3347523_DistTest_FDR_0.1/ GSM3347523_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_pseudo.txt GSM3347523_FDR_0.1_ratiothresh_2_pseudoGEM_100000_distTest_master.txt  `  <br>
<br>

The script generates 14 .pdf files:
* GSM3347523_entropy_filt_boxplot_set1.pdf (Supp. Figure S3a)
* GSM3347523_entropy_filt_boxplot_set2.pdf (Supp. Figure S3b)
* GSM3347523_fail_f2f_all.pdf (Supp. Figure S2b)
* GSM3347523_fail_f2f_by_fnum.pdf (Supp. Figure S2b)
* GSM3347523_fail_fragnum.pdf (Supp. Figure S2c)
* GSM3347523_orig_f2f_all.pdf (Supp. Figure S2b)
* GSM3347523_orig_f2f_by_fnum.pdf (Supp. Figure S2b)
* GSM3347523_orig_fragnum.pdf (Supp. Figure S2c)
* GSM3347523_original_vs_pass_distance_ecdf.pdf (Figure 1e)
* GSM3347523_pass_f2f_all.pdf (Supp. Figure S2b)
* GSM3347523_pass_f2f_by_fnum.pdf (Supp. Figure S2b)
* GSM3347523_pass_fragnum.pdf (Supp. Figure S2c)
* GSM3347523_pseudonull_f2f_all.pdf (Supp. Figure S1b)
* GSM3347523_pseudonull_f2f_by_fnum.pdf (Supp. Figure S1b)

## Conclusion

If any parts are unclear or did not run as expected, report a bug on the Issues page. 