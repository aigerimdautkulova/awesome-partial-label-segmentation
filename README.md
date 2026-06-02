# awesome-partial-label-segmentation
Curated papers, code repositories, and resources for image segmentation with partial, sparse, heterogeneous, and incomplete annotations.

# Learning from Incomplete Annotations in Medical Image Segmentation

A curated collection of papers, code repositories, and resources related to learning from incomplete annotations for image segmentation, with a focus on medical imaging.

## Motivation

Pixel-level annotation is expensive and time-consuming, especially in medical imaging where expert knowledge is often required. In practice, datasets may contain missing labels, partial annotations, sparse annotations, or heterogeneous label definitions across different sources.

This repository gathers papers and resources on methods designed to learn from such imperfect annotation settings.

---

## Taxonomy

* Missing / incomplete labels in semantic segmentation
* Partially supervised multi-structure segmentation
* Sparse / weak annotations
* Heterogeneous labels and mixed annotation protocols
* Related multi-label learning with incomplete labels

---

## Missing / Incomplete Labels in Semantic Segmentation

### Handling Missing Annotations for Semantic Segmentation with Deep ConvNets

**Paper:** https://hal.archives-ouvertes.fr/hal-02471187/document

Addresses semantic segmentation when some structures are missing from the annotations and should not be treated as true background.

---

### A learning approach with incomplete pixel-level labels for deep neural networks

**Paper:** https://www.sciencedirect.com/science/article/abs/pii/S0893608020302409

Studies deep neural network training for semantic segmentation when pixel-level labels are incomplete.

---

### A Data-Adaptive Loss Function for Incomplete Data and Incremental Learning in Semantic Image Segmentation

**Paper:** https://arxiv.org/abs/2104.11020

Proposes a loss function that uses all available data even when annotations are missing or added incrementally.

---

## Partial Annotations / Partially Supervised Multi-Structure Segmentation

### Transfer Learning from Partial Annotations for Whole Brain Segmentation

**Paper:** https://arxiv.org/pdf/1908.10851

Uses automatically generated partial annotations together with a small fully annotated set for whole-brain segmentation.

---

### Prior-aware Neural Network for Partially-Supervised Multi-Organ Segmentation

**Paper:** https://arxiv.org/pdf/1904.06346  
**Unofficial Code:** https://github.com/Kalwing/PaNN

Introduces anatomical priors to learn multi-organ segmentation from datasets where only some organs are labeled.

---

### Neural Network Segmentation of Cell Ultrastructure Using Incomplete Annotation

**Paper:** https://arxiv.org/pdf/2004.09673

Uses partially labeled soft X-ray tomography data to improve full cell ultrastructure segmentation.

---

## Sparse / Weak Annotations

### Learning to Localise and Count with Incomplete Dot-Annotations

**Paper:** https://openaccess.thecvf.com/content/ICCV2021W/ILDAV/papers/Chen_Learning_to_Localise_and_Count_With_Incomplete_Dot-Annotations_ICCVW_2021_paper.pdf

Learns object localization and counting from sparse and incomplete dot annotations.

---

### Semantic Image Segmentation Using Scant Pixel Annotations

**Paper:** https://www.mdpi.com/2504-4990/4/3/29

Explores semantic segmentation using only a very small number of annotated pixels.

---

### Efficient End-to-End Learning for Cell Segmentation with Machine Generated Incomplete Annotations

**Paper:** https://www.biorxiv.org/content/biorxiv/early/2022/07/03/2022.07.03.498609.full.pdf  
**Code:** https://github.com/jiyuuchc/lacss

Presents a cell segmentation framework trained with machine-generated incomplete annotations.

---

### Recursive Training Strategy for a Deep Learning Network for Segmentation of Pathology Nuclei With Incomplete Annotation

**Paper:** https://pmc.ncbi.nlm.nih.gov/articles/PMC9161776/

Uses recursive training to improve pathology nuclei segmentation from incompletely annotated H&E images.

---

## Heterogeneous Labels / Mixed Annotation Protocols

### Methods for the Frugal Labeler: Multi-class Semantic Segmentation on Heterogeneous Labels

**Paper:** https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0263656  
**Code:** https://github.com/Heterogeneous-Semantic-Segmentation/Utilities-for-The-Frugal-Labeler

Addresses multi-class semantic segmentation when datasets use different or heterogeneous label definitions.

---

## Related Multi-Label Learning with Incomplete Labels

### Learning with Incomplete Labels for Multi-label Image Annotation Using CNN and Restricted Boltzmann Machines

**DOI:** https://link.springer.com/chapter/10.1007/978-3-030-36711-4_25

Uses Restricted Boltzmann Machines to reconstruct missing labels for CNN-based multi-label image annotation.

---

### Semi-Supervised Multi-Label Learning with Incomplete Labels

**Paper:** https://www.ijcai.org/Proceedings/15/Papers/570.pdf

Combines label matrix recovery and semi-supervised learning to handle incomplete labels in multi-label prediction.

---

## Contributing

Suggestions are welcome. If you know relevant papers, code repositories, or datasets related to segmentation with incomplete annotations, feel free to open an issue or pull request.


