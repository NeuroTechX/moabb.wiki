

The main object of this page is to maintain a list of datasets available in MOABB and those to add. 

To add a dataset in MOABB:
1. Indicate in this [issue](https://github.com/NeuroTechX/moabb/issues/1) the dataset that you want to include, 
2. We validate the dataset (verifying the license, the type of data, etc) and add it to this section.
3. Open a PR to add the dataset to MOABB!


# Supported datasets

TODO: add number of trial per class

## Motor Imagery

| Name | Link | Paper | #Subj | #Chan | #Classes | #Trials / class | Trials length | Sampling rate | #Sessions | Size | License | Remarks |
|-|-|-|-|-|-|-|-|-|-|-|-|-|
| ﻿[Alex MI](http://https://neurotechx.github.io/moabb/generated/moabb.datasets.AlexMI.html#moabb.datasets.AlexMI) | [Zenodo](https://zenodo.org/record/806023/files/) | [PhD](https://tel.archives-ouvertes.fr/tel-01196752) | 8 | 16 | 3 (rh, feet, rest) | 20 | 3s | 512Hz | 1 | 133M | ? |
| [BNCI2014001](http://https://neurotechx.github.io/moabb/generated/moabb.datasets.BNCI2014001.html#moabb.datasets.BNCI2014001) | [BNCI](http://bnci-horizon-2020.eu/database/data-sets) | [Frontiers](https://doi.org/10.3389/fnins.2012.00055) | 10 | 22 | 4 (rh,lh,feet,tongue) | 144 | 4s | 250Hz | 2 | 744 M | [Open access](http://bnci-horizon-2020.eu/database/data-sets) |
| [BNCI2014002](http://https://neurotechx.github.io/moabb/generated/moabb.datasets.BNCI2014002.html#moabb.datasets.BNCI2014002) | [BNCI](http://bnci-horizon-2020.eu/database/data-sets) | [BME](https://doi.org/10.1515/bmt-2014-0117) | 15 | 15 | 2 (rh, feet) | 80 | 5s | 512Hz | 1 | 848M | [Open access](http://bnci-horizon-2020.eu/database/data-sets) |
| [BNCI2014004](http://https://neurotechx.github.io/moabb/generated/moabb.datasets.BNCI2014004.html#moabb.datasets.BNCI2014004) | [BNCI](http://bnci-horizon-2020.eu/database/data-sets) | [TNSRE](https://doi.org/10.1109/TNSRE.2007.906956) | 10  | 3 | 2 (lh, rh) | 360 | 4.5s | 250Hz | 5 | 456M | [Open access](http://bnci-horizon-2020.eu/database/data-sets) |
| [BNCI2015001](http://https://neurotechx.github.io/moabb/generated/moabb.datasets.BNCI2015001.html#moabb.datasets.BNCI2015001) | [BNCI](http://bnci-horizon-2020.eu/database/data-sets) | [TNSRE](https://doi.org/10.1109/TNSRE.2012.2189584) | 13 | 13 | 2 (rh, feet) | 200 | 5s | 512Hz| 2 | 1.8G | [Open access](http://bnci-horizon-2020.eu/database/data-sets) |
| [BNCI2015004](http://https://neurotechx.github.io/moabb/generated/moabb.datasets.BNCI2015004.html#moabb.datasets.BNCI2015004) | [BNCI](http://bnci-horizon-2020.eu/database/data-sets) | [PLoS](https://doi.org/10.1371/journal.pone.0123727) | 10 | 30 | 5 (rh, feet, navigation, subtraction, word_ass) | 80 | 7s | 256Hz | 2 | 1.7G | [Open access](http://bnci-horizon-2020.eu/database/data-sets) |
| [Cho2017](http://https://neurotechx.github.io/moabb/generated/moabb.datasets.Cho2017.html#moabb.datasets.Cho2017) | [GigaDb](ftp://parrot.genomics.cn/gigadb/pub/10.5524/100001_101000/100295/mat_data/) | [GigaScience](https://doi.org/10.1093/gigascience/gix034) | 53 | 64 | 2 (lh, rh) | 100 | 3s | 512Hz | 1 | 9.4G | [CC0](http://creativecommons.org/about/cc0) |
| [Lee2019_MI](http://https://neurotechx.github.io/moabb/generated/moabb.datasets.Lee2019_MI.html) | [GigaDB](ftp://parrot.genomics.cn/gigadb/pub/10.5524/100001_101000/100542/) | [GigaScience](https://doi.org/10.1093/gigascience/giz002) | 55 | 62 | 2 (lh, rh) | 100 | 4s | 1000Hz | 2 | 61G | [CC0](http://creativecommons.org/about/cc0) |
| [MunichMI](http://https://neurotechx.github.io/moabb/generated/moabb.datasets.MunichMI.html) | [Zenodo](https://zenodo.org/record/1217449/files/) | [TBME](https://doi.org/10.1109/TBME.2008.2009768) | 10 | 128 | 2 (lh, rh) | 150 | 7s | 500Hz | 1 | 7.3G | ? |
| [Ofner2017](http://https://neurotechx.github.io/moabb/generated/moabb.datasets.Ofner2017.html) | [Zenodo](https://zenodo.org/record/834976/files/) | [PLoS](https://doi.org/10.1371/journal.pone.0182578) | 15 | 61 | 7 (see below) | 60 | 3s | 512Hz | 1 | 13G | ? | Imagined or executed movements |
| [PhysionetMI](http://https://neurotechx.github.io/moabb/generated/moabb.datasets.PhysionetMI.html) | [Physionet](https://physionet.org/content/eegmmidb/1.0.0/) | [TBME](https://doi.org/10.1109/TBME.2004.827072) | 109 | 64 | 5 (lh, rh, feet, hands, rest) | 23 | 3s | 160Hz | 1 | 5.5G | [ODC-By](https://physionet.org/content/eegmmidb/view-license/1.0.0/) | Imagined or executed movements |
[Schirrmeister2017](http://https://neurotechx.github.io/moabb/generated/moabb.datasets.Schirrmeister2017.html) | [Gin](https://web.gin.g-node.org/robintibor/high-gamma-dataset/raw/master/data) | [HBM](https://doi.org/10.1002/hbm.23730) | 14 | 128 | 4 (lh, rh, feet, rest) | 120 | 4s | 500Hz | 1 | 23G | ? |
| [Shin2017A](http://https://neurotechx.github.io/moabb/generated/moabb.datasets.Shin2017A.html) | [web](http://doc.ml.tu-berlin.de/hBCI) | [TNSRE](https://doi.org/10.1109/TNSRE.2016.2628057) | 29 | 30 | 2 (lh, rh) | 30 | 10s | 200Hz | 3 | 5.9G | [GPL v3](http://www.gnu.org/licenses/gpl.txt) | includes fNIRS recording | 
| [Shin2017B](http://https://neurotechx.github.io/moabb/generated/moabb.datasets.Shin2017B.html) | [web](http://doc.ml.tu-berlin.de/hBCI) | [TNSRE](https://doi.org/10.1109/TNSRE.2016.2628057) | 29 | 30 | 2 (substraction, rest) | 30 | 10s | 200Hz | 3 | 5.9G | [GPL v3](http://www.gnu.org/licenses/gpl.txt) | mental arithmetics, includes fNIRS recording | 
| [Weibo2014](http://https://neurotechx.github.io/moabb/generated/moabb.datasets.Weibo2014.html) | [web](https://dataverse.harvard.edu/api/access/datafile/2499178) | [PLoS](https://doi.org/10.1371/journal.pone.0114853) | 10 | 60 | 7 (lh, rh, hands, feet, left_hand_right_foot, right_hand_left_foot, rest) | 80 | 4s | 200Hz | 1 | 4.1G | ? |
| [Zhou2016](http://https://neurotechx.github.io/moabb/generated/moabb.datasets.Zhou2016.html) | [Figshare](https://ndownloader.figshare.com/files/3662952) | [PLoS](https://doi.org/10.1371/journal.pone.0162657) | 4 | 14 | 3 (lh, rh, feet) | 160 | 5 | 250Hz | 3 | 177M | ? |

For Ofner2017, classes are : "right_elbow_flexion", "right_elbow_extension", "right_supination", "right_pronation", "right_hand_close", "right_hand_open", "rest"


## P300

| Name | Link | Paper | #Subj | #Chan | #Trials / class | Trials length | Sampling rate | #Sessions | Size | License | Remarks |
|-|-|-|-|-|-|-|-|-|-|-|-|
| [BNCI2014008](https://neurotechx.github.io/moabb/generated/moabb.datasets.BNCI2014008.html) | [BNCI](http://bnci-horizon-2020.eu/database/data-sets) | [Frontiers](https://doi.org/10.3389/fnhum.2013.00732) | 8 | 8 | 3500 NT / 700 T | 1s | 256Hz | 1 | 165M | [Open access](http://bnci-horizon-2020.eu/database/data-sets) |
| [BNCI2014009](https://neurotechx.github.io/moabb/generated/moabb.datasets.BNCI2014009.html) | [BNCI](http://bnci-horizon-2020.eu/database/data-sets) | [JNE](https://doi.org/10.1088/1741-2560/11/3/035008) | 10 | 16 | 1440 NT / 288 T | 0.8s | 256Hz | 3 | 177M | [Open access](http://bnci-horizon-2020.eu/database/data-sets) | 
| [BNCI2015003](https://neurotechx.github.io/moabb/generated/moabb.datasets.BNCI2015003.html) | [BNCI](http://bnci-horizon-2020.eu/database/data-sets) | [NL](https://doi.org/10.1016/j.neulet.2009.06.045) | 10 | 8 | 1500 NT / 300 T | 0.8s | 256Hz | 1 | 53M | [Open access](http://bnci-horizon-2020.eu/database/data-sets) | The first two subject have have a very off target/non-target ratio! |
| [DemonsP300](https://neurotechx.github.io/moabb/generated/moabb.datasets.DemonsP300.html) | [gin](https://gin.g-node.org/v-goncharenko/neiry-demons/raw/master/nery_demons_dataset.zip) | [arXiv](https://arxiv.org/abs/2005.02251) | 60 | 8 | 935 NT / 50 T | 1s | 500Hz | 1 | 812M | ? |
| [EPFLP300](https://neurotechx.github.io/moabb/generated/moabb.datasets.EPFLP300.html) | [web](http://documents.epfl.ch/groups/m/mm/mmspg/www/BCI/p300/) | [JNM](https://doi.org/10.1016/j.jneumeth.2007.03.005) | 8 | 32 | 2753 NT / 551 T | 1s | 2048Hz | 4 | 4.3G | ? |
| [Lee2019_ERP](https://neurotechx.github.io/moabb/generated/moabb.datasets.Lee2019_ERP.html) | [ftp](ftp://parrot.genomics.cn/gigadb/pub/10.5524/100001_101000/100542/) | [GigaScience](https://doi.org/10.1093/gigascience/giz002) | 54 | 62 | 6900 NT / 1380 T | 1s | 1000Hz | 2 | 86G | [CC0](http://creativecommons.org/about/cc0) |
| [bi2013a](https://neurotechx.github.io/moabb/generated/moabb.datasets.bi2013a.html) | [zenodo](https://zenodo.org/record/806023/files/) | [HAL](https://hal.archives-ouvertes.fr/hal-00641412) | 24 | 16 | 3200 NT / 640 T | 1s | 512Hz | (S1-S7) 8 sessions / (S8-S24) 1 session | 7.2G | ? |


## SSVEP

| Name | Link | Paper | #Subj | #Chan | #Classes | #Trials / class | Trials length | Sampling rate | #Sessions | Size | License | Remarks |
|-|-|-|-|-|-|-|-|-|-|-|-|-|
| [Lee2019_SSVEP](https://neurotechx.github.io/moabb/generated/moabb.datasets.Lee2019_SSVEP.html) | [ftp](ftp://parrot.genomics.cn/gigadb/pub/10.5524/100001_101000/100542/) | [GigaScience](https://doi.org/10.1093/gigascience/giz002) | 24 | 16 | 4 (5.45, 6.67, 8.57, 12Hz) | 25 | 1s | 1000Hz | 1 | 60G | [CC0](http://creativecommons.org/about/cc0) |
| [MAMEM1](https://neurotechx.github.io/moabb/generated/moabb.datasets.MAMEM1.html) | [figshare](https://figshare.com/articles/dataset/MAMEM_EEG_SSVEP_Dataset_I_256_channels_11_subjects_5_frequencies_/2068677) | [arXiv](http://arxiv.org/abs/1602.00904) | 10 | 256 | 5 (6.66, 7.5, 8.57, 10, 12Hz) | 12-15 | 3s | 250Hz | 1 | 5.5G | ? |
| [MAMEM2](https://neurotechx.github.io/moabb/generated/moabb.datasets.MAMEM2.html) | [figshare](https://figshare.com/articles/dataset/MAMEM_EEG_SSVEP_Dataset_II_256_channels_11_subjects_5_frequencies_presented_simultaneously_/3153409) | [arXiv](http://arxiv.org/abs/1602.00904) | 10 | 256 | 5 (6.66, 7.5, 8.57, 10, 12Hz) | 20-30 | 3s | 250Hz | 1 | 4.9G | ? |
| [MAMEM3](https://neurotechx.github.io/moabb/generated/moabb.datasets.MAMEM3.html) | [figshare](https://figshare.com/articles/dataset/MAMEM_EEG_SSVEP_Dataset_III_14_channels_11_subjects_5_frequencies_presented_simultaneously_/3413851) | [arXiv](http://arxiv.org/abs/1602.00904) | 10 | 14 | 4 (6.66, 8.57, 10, 12Hz) | 20-30 | 3s | 128Hz | 1 | 144M | ? |
| [Nakanishi2015](https://neurotechx.github.io/moabb/generated/moabb.datasets.Nakanishi2015.html) | [GH](https://github.com/mnakanishi/12JFPM_SSVEP/raw/master/data/) | [PLoS](https://doi.org/10.1371/journal.pone.0140703) | 9 | 8 | 12 (9.25, 9.75, 10.25, ..., 14.75Hz) | 15 | 4.15s | 256Hz | 1 | 132M | ? |
| [SSVEPExo](https://neurotechx.github.io/moabb/generated/moabb.datasets.SSVEPExo.html) | [zenodo](https://zenodo.org/record/2392979/files/) | [Neurocomputing](https://doi.org/10.1016/j.neucom.2016.01.007) | 12 | 8 | 4 (13, 17, 21Hz, rest) | 16 | 2s | 256Hz | 1 | 83M | ? |
| [Wang2016](https://neurotechx.github.io/moabb/generated/moabb.datasets.Wang2016.html) | [ftp](ftp://sccn.ucsd.edu/pub/ssvep_benchmark_dataset/) | [TNSRE](https://doi.org/10.1109/tnsre.2016.2627556) | 32 | 62 | 40 (8, 8.2, ..., 15.8Hz) | 6 | 5s | 250Hz | 1 | 6.8G | ? |


# Datasets to include

To complete

## SSVEP
| Name of the Dataset | Description | Link to Dataset | Direct Download | Link to Paper | Type of Paradigm | Number of Subjects | Number of Electrodes | Size of the Dataset | License |
|-|-|-|-|-|-|-|-|-|-| 
|Single-flicker online SSVEP BCI datset|4-class SSVEP|[Link](https://zenodo.org/record/580485)|Yes|[Link](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0178385)|SSVEP|12|32|5.8Gb|Creative Common|

Single stimulus location for two inputs: A combined SSVEP-based brain-computer interface - [Data Link](https://figshare.com/articles/dataset/Data_For_Single_stimulus_location_for_two_inputs_A_combined_SSVEP-based_brain-computer_interface/13066955)

## ERP
| Name of the Dataset | Link to Dataset | Direct Download | Link to Paper | Type of Paradigm | Number of Subjects | Number of Electrodes | Size of the Dataset | License |
|-|-|-|-|-|-|-|-|-|
|RSA EEG | [Link](https://purl.stanford.edu/bq914sc3730)|Yes|[Link](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0135697)|Event Related Potential|10|128|3Gb|Creative Common|
|David Hubner's ERP dataset|[Link](https://zenodo.org/record/192684#.WykGTDP-gkg)|Yes|[Link](https://github.com/DavidHuebner/Unsupervised-BCI-Matlab)|Event Related Potential|13|31|3 Gb in total|Creative Common|
|Medicon 2019|[Link](https://www.medicon2019.org/scientific-challenge/#sci_datasets)|Yes|NA|Event Related Potential|15|8|NA|Not Available|

- RSA: 72 different class of images presented for RSA with EEG|
- Hubners: Data from the ERP data for the paper "Learning from Label Proportions in Brain-Computer Interfaces". This method won the Graz BCI 2017 best paper award.
- Medicon: The dataset includes data from 15 participants, with 7 sessions each. It represents the complete EEG recordings of a feasibility clinical trial (clinical-trial ID: NCT02445625 — clinicaltrials.gov) that tested a P300-based Brain Computer Interface to train youngsters with Autism Spectrum Disorder to follow social cues (Amaral et. al, 2017; Amaral et al., 2018). A further description of the experimental setup and design can be found here - The competition dataset is divided into two parts: train and test sets. The train set is available with labels (the target object – out of the 8 different possibilities – for each block) for the contest participants to train their models. The test set is available without labels. The challenge is to predict the labels for each block of the test set. Within each session, the train set consists of 20 blocks and the test set consists of 50 blocks.

[Dataset of an EEG-based BCI experiment in Virtual Reality and on a Personal Computer](https://zenodo.org/record/2605205#.XR8x2eszapp)

BEnchmark database Towards BCI Application [BETA Dataset](http://bci.med.tsinghua.edu.cn/download.html) , [Paper](https://pubmed.ncbi.nlm.nih.gov/32655358/)

## Affective BCI
| Name of the Dataset | Link to Dataset | Direct Download | Link to Paper | Type of Paradigm | Number of Subjects | Number of Electrodes | Size of the Dataset | License |
|-|-|-|-|-|-|-|-|-|
|SEED|[Link](http://bcmi.sjtu.edu.cn/~seed/index.html)|No|NA|Affective BCI|15|64|>10 Gb|Not Available|

- SEED: A dataset collection for various purposes using EEG signals.SJTU Emotion EEG Dataset(SEED)"

## Motor Imagery
Motor Imagery Under Distraction - [Paper Link](https://www.frontiersin.org/articles/10.3389/fnins.2020.566147/full)

## Miscellaneous
Rapid Serial Visual Presentation (RSVP) - [Paper Link](https://www.frontiersin.org/articles/10.3389/fnins.2020.579469/full)

# Other Places to Look for Datasets
Openlists for ElectrophysiologyData - [Link](https://github.com/openlists/ElectrophysiologyData)

Another List of EEG datasets - [Link](https://github.com/meagmohit/EEG-Datasets)

# Instructions to add Datasets

Take a look at the [datasets folder](https://github.com/NeuroTechX/moabb/tree/master/moabb/datasets) for an example in the paradigm you seek to add a dataset in.
Have a look at the [tutorial](https://github.com/NeuroTechX/moabb/blob/master/tutorials/tutorial_4_adding_a_dataset.py).

Other files to be edited -
1. docs/source/dataset.rst
2. moabb/datasets/init.py
3. (if needed) requirements.txt