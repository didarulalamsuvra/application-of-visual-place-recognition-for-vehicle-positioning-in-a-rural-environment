# Application of Visual Place Recognition for Vehicle Positioning in a Rural Environment
Visual Place Recognition for vehicle positioning in GNSS-denied rural environments using deep learning.

## Overview

This project investigates the use of deep learning-based Visual Place Recognition (VPR) for vehicle positioning in rural environments where Global Navigation Satellite System (GNSS) signals may be unavailable or unreliable.

The work was developed as part of my Master's thesis at the University of Vaasa, Finland. It evaluates visual retrieval performance using real-world vehicle-mounted camera imagery and cross-domain Google Street View (GSV) queries collected along a rural road in Norway.

## Project Highlights

- Deep visual feature extraction using ResNet-18.
- Generalized Mean (GeM) pooling for image descriptor generation.
- FAISS-based similarity search.
- In-domain and cross-domain visual retrieval experiments.
- Geographical evaluation using Recall@K metrics at multiple distance thresholds.
- Investigation of domain differences between vehicle-mounted camera and Google Street View imagery.

## Methodology

The visual retrieval pipeline consists of three main stages:

1. **Feature Extraction:** A pretrained ResNet-18 network, truncated at the conv4 layer and equipped with a GeM pooling head, extracts visual descriptors from input images.
2. **Similarity Search:** FAISS is used to retrieve visually similar reference images from the database.
3. **Performance Evaluation:** Recall@K metrics evaluate whether at least one of the top-K retrieved images is geographically within a specified distance of the query location.

The model was obtained from the Deep Visual Geo-Localization Benchmark and pretrained on Pitts30k.

## Experimental Setup

The experiments use rural road imagery collected along the Nordmela–Stave route in Norway during the JammerTest 2024 campaign.

### Dataset

| Component | Details |
|---|---|
| Reference database | 8,157 vehicle-camera images |
| In-domain queries | 2,718 vehicle-camera images |
| GSV experiment 1 | 100 images from 20 locations |
| GSV experiment 2 | 50 images from 50 locations |
| Image resolution | 640 × 480 |
| Coordinate system | WGS84 / UTM zone 33N (EPSG:32633) |

### Retrieval Scenarios

**1. In-domain retrieval (Car Camera → Car Camera)**

Vehicle-mounted camera images were used as queries against a reference database constructed from the same recording sequence.

**2. Cross-domain retrieval (Google Street View → Car Camera)**

Google Street View images collected along the same rural road corridor were used as queries against the vehicle-camera reference database.

Two GSV query experiments were conducted to investigate the effect of different query sampling strategies.

## Results

### 1. In-domain Retrieval

The in-domain evaluation achieved:

| Metric | Recall |
|---|---:|
| Recall@1 | 100% |
| Recall@5 | 100% |
| Recall@10 | 100% |
| Recall@20 | 100% |

All results were achieved within a 100-metre localisation threshold.

The perfect recall is consistent with near-duplicate views captured within short temporal intervals along the same driving sequence. It demonstrates successful retrieval under matched camera and environmental conditions, rather than generalisation across different camera domains.

### 2. Cross-domain Retrieval: GSV → Car Camera

**Experiment 1: Multiple viewing directions**

100 GSV query images were collected from 20 locations, with five different viewing directions per location.

| Success radius | Recall@1 | Recall@5 | Recall@10 | Recall@20 |
|---|---:|---:|---:|---:|
| 100 m | 1% | 1% | 3% | 4% |
| 200 m | 1% | 1% | 6% | 9% |
| 500 m | 4% | 10% | 13% | 17% |
| 800 m | 7% | 17% | 20% | 23% |

**Experiment 2: One image per location**

A second query set contained 50 GSV images collected from 50 distinct locations.

| Success radius | Recall@1 | Recall@5 | Recall@10 | Recall@20 |
|---|---:|---:|---:|---:|
| 100 m | 0% | 0% | 0% | 0% |
| 200 m | 0% | 0% | 0% | 0% |
| 500 m | 2% | 2% | 2% | 2% |
| 800 m | 8% | 8% | 8% | 8% |

### Key Findings

- In-domain retrieval achieved 100% Recall@K, consistent with near-duplicate images from the same recording sequence.
- Cross-domain retrieval from GSV imagery to vehicle-camera imagery showed substantially lower performance.
- Differences in viewpoint, focal length, field of view, camera geometry, lighting and visual appearance contributed to the domain gap.
- In the second GSV experiment, only 4 out of 50 query locations had any reference database frame within 800 metres, indicating limited spatial overlap also affected the evaluation.
- Manually cropping GSV images to resemble vehicle-camera views did not significantly improve retrieval performance.

These findings demonstrate that strong in-domain visual retrieval performance does not necessarily translate into reliable cross-domain localisation.

## Limitations and Future Work

The experiments highlight the challenges of applying a pretrained visual place recognition model across different camera domains.

Potential improvements identified in the thesis include:

- Focal-length and field-of-view correction of GSV query images to better match the vehicle-camera reference images.
- Geometric alignment and horizon correction.
- Photometric harmonisation to reduce appearance differences.
- Evaluation of multiple nearby GSV viewing directions.
- Further domain adaptation through fine-tuning, if suitable training data and resources are available.

## Technologies and Tools

- **Programming:** Python
- **Deep Learning:** PyTorch, Torchvision
- **Model Architecture:** ResNet-18, GeM Pooling
- **Similarity Search:** FAISS
- **Computer Vision:** OpenCV
- **Data Processing:** NumPy, Pandas, SciPy
- **Environment:** Google Colab
- **Geospatial Processing:** WGS84, UTM, EPSG:32633

## Repository Structure

This repository contains selected implementation notebooks, data preparation procedures, evaluation workflows, experimental results and visualisations.

The original datasets and pretrained model weights are not included. Refer to the thesis and relevant benchmark resources for dataset and model information.

## Thesis Reference

**Official Thesis Title:** Application of Visual Place Recognition for Vehicle Positioning in a Rural Environment

**Degree:** Master of Science in Computing Sciences

**University:** University of Vaasa, Finland

**Year:** 2025

**Official Thesis Repository:**

[Read the full Master's Thesis – University of Vaasa](https://urn.fi/URN:NBN:fi-fe20251208115610)


## Author

**Md Didarul Alam Suvra**

Master of Science in Computing Sciences  
University of Vaasa, Finland

**Research interests:** ML, AI, Computer Vision, Deep Learning, Visual Place Recognition and Autonomous Navigation.
