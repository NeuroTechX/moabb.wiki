

The main object of this page is to maintain a list of datasets available in MOABB and those to add. 

To add a dataset in MOABB:
1. Indicate in this [issue](https://github.com/NeuroTechX/moabb/issues/1) the dataset that you want to include, 
2. We validate the dataset (verifying the license, the type of data, etc) and add it to this section.
3. Open a PR to add the dataset to MOABB!

# Supported datasets

## Motor Imagery

| Name | Description | Link | Paper | Subjects | Electrodes | Classes | Sessions | Size | License |
|-|-|-|-|-|-|-|-|-|-|
| ﻿AlexMI | [Alex MI](http://moabb.neurotechx.com/docs/generated/moabb.datasets.AlexMI.html#moabb.datasets.AlexMI) | [Zenodo](https://zenodo.org/record/806023/files/) | [1] | 8 | 16 | 2 | 1 | ? | ? |

**References**     
.. [1] Barachant, A., 2012. Commande robuste d'un effecteur par une
       interface cerveau machine EEG asynchrone (Doctoral dissertation,
       Université de Grenoble).
       https://tel.archives-ouvertes.fr/tel-01196752

## P300

| Name | Description | Link | Paper | Subjects | Electrodes | Classes | Sessions | Size | License |
|-|-|-|-|-|-|-|-|-|-|

## SSVEP

| Name | Description | Link | Paper | Subjects | Electrodes | Classes | Sessions | Size | License |
|-|-|-|-|-|-|-|-|-|-|

# Datasets to include

Add the Lee dataset for SSVEP and ERP, currently only the MI is merged. (http://gigadb.org/dataset/100542)

## SSVEP
| Name of the Dataset | Description | Link to Dataset | Direct Download | Link to Paper | Type of Paradigm | Number of Subjects | Number of Electrodes | Size of the Dataset | License |
|-|-|-|-|-|-|-|-|-|-| 
|Single-flicker online SSVEP BCI datset|4-class SSVEP|[Link](https://zenodo.org/record/580485)|Yes|[Link](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0178385)|SSVEP|12|32|5.8Gb|Creative Common|

Single stimulus location for two inputs: A combined SSVEP-based brain-computer interface - [Data Link](https://figshare.com/articles/dataset/Data_For_Single_stimulus_location_for_two_inputs_A_combined_SSVEP-based_brain-computer_interface/13066955)

## ERP
| Name of the Dataset | Description | Link to Dataset | Direct Download | Link to Paper | Type of Paradigm | Number of Subjects | Number of Electrodes | Size of the Dataset | License |
|-|-|-|-|-|-|-|-|-|-|
|RSA EEG|72 different class of images presented for RSA with EEG|[Link](https://purl.stanford.edu/bq914sc3730)|Yes|[Link](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0135697)|Event Related Potential|10|128|3Gb|Creative Common|
|David Hubner's ERP dataset|Data from the ERP data for the paper "Learning from Label Proportions in Brain-Computer Interfaces". This method won the Graz BCI 2017 best paper award..|[Link](https://zenodo.org/record/192684#.WykGTDP-gkg)|Yes|[Link](https://github.com/DavidHuebner/Unsupervised-BCI-Matlab)|Event Related Potential|13|31|3 Gb in total|Creative Common|
|Medicon 2019|"The dataset includes data from 15 participants, with 7 sessions each. It represents the complete EEG recordings of a feasibility clinical trial (clinical-trial ID: NCT02445625 — clinicaltrials.gov) that tested a P300-based Brain Computer Interface to train youngsters with Autism Spectrum Disorder to follow social cues (Amaral et. al, 2017; Amaral et al., 2018). A further description of the experimental setup and design can be found here - The competition dataset is divided into two parts: train and test sets. The train set is available with labels (the target object – out of the 8 different possibilities – for each block) for the contest participants to train their models. The test set is available without labels. The challenge is to predict the labels for each block of the test set. Within each session, the train set consists of 20 blocks and the test set consists of 50 blocks."|[Link](https://www.medicon2019.org/scientific-challenge/#sci_datasets)|Yes|NA|Event Related Potential|15|8|NA|Not Available|

[Dataset of an EEG-based BCI experiment in Virtual Reality and on a Personal Computer](https://zenodo.org/record/2605205#.XR8x2eszapp)

BEnchmark database Towards BCI Application [BETA Dataset](http://bci.med.tsinghua.edu.cn/download.html) , [Paper](https://pubmed.ncbi.nlm.nih.gov/32655358/)

## Affective BCI
| Name of the Dataset | Description | Link to Dataset | Direct Download | Link to Paper | Type of Paradigm | Number of Subjects | Number of Electrodes | Size of the Dataset | License |
|-|-|-|-|-|-|-|-|-|-|
|SEED|"A dataset collection for various purposes using EEG signals.SJTU Emotion EEG Dataset(SEED)"|[Link](http://bcmi.sjtu.edu.cn/~seed/index.html)|No|NA|Affective BCI|15|64|>10 Gb|Not Available|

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