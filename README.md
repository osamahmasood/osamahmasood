<div align="center">

# Osamah Masood

**Computer Vision · Remote Sensing · Geospatial Analysis · Machine Learning**

MSc Computer Science, Dalian University of Technology

[![Email](https://img.shields.io/badge/Email-osamahm32%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:osamahm32@gmail.com)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0007--8001--3678-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0007-8001-3678)

[Research](#research) &nbsp;·&nbsp; [Open Source](#open-source) &nbsp;·&nbsp; [Publications](#publications) &nbsp;·&nbsp; [Contact](#contact)

</div>

---

I'm an MSc student at Dalian University of Technology working on detection and tracking of small objects in drone imagery and on satellite remote sensing of environmental change. My work moves between the two: methods I develop for UAV video, such as tracking-by-association, carry over to multi-year satellite records. I care most about evaluation that holds up, which means careful ablations, significance testing and validation on locations the model has never seen.

## Research

- **Small-object detection:** YOLO-family architecture design for sub-32 px targets, including gating and attention modules, multi-scale fusion and corner-aware IoU losses
- **Multi-object tracking:** detector-tracker co-design, association-cost design and camera-motion compensation, evaluated with MOTA, IDF1 and HOTA
- **Remote sensing:** Sentinel-2 time series, explainable ML (Random Forest + SHAP), spatial cross-validation, and validation of global gridded products against field data

## Open Source

**[Darts-RTS-Tracker](https://github.com/osamahmasood/Darts-RTS-Tracker)**
Tracks individual Arctic retrogressive thaw slumps across years in the DARTS database. It uses Hungarian assignment over an IoU + Normalized Wasserstein Distance cost and bridges gaps when a slump is not redetected. The repo builds 67,639 tracks from 113,064 detections (2016–2025) with **98.8% tracking accuracy**, the best of 9 benchmarked association methods. It also shows that most apparent appearances and disappearances are redetection artefacts, not real slump turnover.

**[kosciuszko-postfire-recovery](https://github.com/osamahmasood/kosciuszko-postfire-recovery)**
Code for the paper *Elevation Outlasts Fire Severity* below. The pipeline runs from Sentinel-2 compositing in Google Earth Engine through Random Forest + SHAP with bootstrap confidence intervals to spatial block cross-validation of post-fire vegetation recovery.

## Publications

- **Temporal Changes in the Relative Importance of Fire Severity and Elevation in Explaining Post-Fire Vegetation Greenness Recovery in Kosciuszko National Park**  
  *Fire*, 9(11), 519 (2026). [DOI](https://doi.org/10.3390/fire9110519) · [Code](https://github.com/osamahmasood/kosciuszko-postfire-recovery)

- **HGC-YOLO: Hierarchical Gating and Corner-Based Regression for Small-Object Detection in UAV Imagery**
  Under review at *Image and Vision Computing*.
  Raises VisDrone2019-DET mAP@0.5 from 40.8% to 46.2% over YOLOv8s, ahead of YOLOv9–v12 and RT-DETR.

- **DCAT: Detection-Conditioned Multi-Object Tracking for Small Targets in UAV Video**
  Submitted to *Neurocomputing*.
  Extends BoT-SORT with motion compensation, buffered Mahalanobis association, scale-aware Kalman filtering, and periodic keyframe re-anchoring to address scale drift.

## Background

- **MSc, Computer Science and Technology**, Dalian University of Technology, 2024 – 2027
- **BSc, Computer Science and Technology**, Shandong University, 2020 – 2024

**Tools:** Python · PyTorch · Ultralytics · scikit-learn · Google Earth Engine · Java
**Languages:** Arabic (native) · Mandarin Chinese (HSK 6) · English · Turkish

## Contact

I'm open to PhD positions and research collaborations in computer vision and environmental remote sensing. Email me at [osamahm32@gmail.com](mailto:osamahm32@gmail.com).
