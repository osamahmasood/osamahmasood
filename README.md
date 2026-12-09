<!-- Animated header banner -->
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c9a8f&height=220&section=header&text=Osamah%20Masood&fontSize=58&fontColor=ffffff&fontAlignY=38&animation=fadeIn&desc=Computer%20Vision%20%C2%B7%20Remote%20Sensing%20%C2%B7%20Cold%20Regions%20%C2%B7%20Machine%20Learning&descSize=18&descAlignY=60" alt="Osamah Masood banner" />

<!-- Typing animation -->
<a href="https://github.com/osamahmasood">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=21&duration=3200&pause=900&color=2C9A8F&center=true&vCenter=true&width=760&height=48&lines=Detecting+small+objects+in+UAV+imagery;Tracking+Arctic+thaw+slumps+across+a+decade;Reading+frozen+ground+from+Sentinel-1+InSAR;Validating+models+on+places+they+have+never+seen;Open+to+PhD+positions+and+collaborations" alt="Typing animation" />
</a>

<br/>

<!-- Roaming satellite and drone animation (file lives in assets/hero-animation.svg) -->
<img width="100%" src="assets/hero-animation.svg" alt="A satellite orbiting above while a drone flies over terrain and detects targets" />

<br/>

**MSc Computer Science and Technology, Dalian University of Technology** (2024 to 2027)

<a href="mailto:osamahm32@gmail.com"><img src="https://img.shields.io/badge/Email-osamahm32%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://orcid.org/0009-0007-8001-3678"><img src="https://img.shields.io/badge/ORCID-0009--0007--8001--3678-A6CE39?style=for-the-badge&logo=orcid&logoColor=white" alt="ORCID" /></a>
<a href="https://linkedin.com/in/osamahmasood"><img src="https://img.shields.io/badge/LinkedIn-osamahmasood-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>

<br/>

<img src="https://img.shields.io/badge/Status-Open%20to%20PhD%20positions-2C9A8F?style=flat-square" alt="Open to PhD positions" />
<img src="https://img.shields.io/badge/Published-Fire%202026-success?style=flat-square" alt="Published in Fire" />
<img src="https://img.shields.io/badge/Under%20review-4%20manuscripts-blue?style=flat-square" alt="Under review" />

[Research](#research) &nbsp;·&nbsp; [Highlights](#highlights) &nbsp;·&nbsp; [Open Source](#open-source) &nbsp;·&nbsp; [Publications](#publications) &nbsp;·&nbsp; [Skills](#skills) &nbsp;·&nbsp; [Contact](#contact)

</div>

---

## About

I am an MSc student at Dalian University of Technology. My work sits between **computer vision** and **environmental remote sensing**, and the two feed each other: ideas I develop for tracking small objects in UAV video, such as tracking by association, carry over to multi-year satellite records of Arctic and alpine landscapes.

What I care about most is **evaluation that holds up**. That means careful ablations, significance testing, bootstrap intervals, and validation on locations the model has never seen.

## Highlights

<div align="center">

| 46.2% | 98.8% | 67,639 | 592,344 |
|:-----:|:-----:|:------:|:-------:|
| mAP@0.5 on VisDrone2019-DET (YOLOv8s baseline: 40.8%) | tracking accuracy on pan-Arctic thaw slump tracks | multi-year slump tracks built from 113,064 detections | InSAR pixels in a full-grid validation |

</div>

## Research

<table>
<tr>
<td width="33%" valign="top">

### Small-object detection and tracking
YOLO-family design for sub-32 px targets, with gating and attention modules, multi-scale fusion and corner-aware regression. Detector and tracker co-design, association costs, camera-motion compensation and calibrated track-birth decisions, evaluated with MOTA, IDF1 and HOTA.

</td>
<td width="33%" valign="top">

### Cold-region remote sensing
Sentinel-1 InSAR, Sentinel-2 time series and multi-year detection records. Physics-constrained inversion of frost-creep motion, permafrost trajectory under CMIP6 warming, and fitness-for-purpose checks of global gridded products against field sites.

</td>
<td width="33%" valign="top">

### Explainable and validated ML
Random Forest with SHAP, spatial block cross-validation, bootstrap confidence intervals, isotonic calibration and survival analysis. Applied to vegetation recovery, medical imaging and canopy change from LiDAR.

</td>
</tr>
</table>

## Open Source

<table>
<tr>
<td width="50%" valign="top">

### [Darts-RTS-Tracker](https://github.com/osamahmasood/Darts-RTS-Tracker)
Tracks individual Arctic retrogressive thaw slumps across years in the DARTS database. Hungarian assignment over an IoU plus Normalized Wasserstein Distance cost, with gap bridging when a slump is not redetected.

**67,639 tracks** from 113,064 detections (2016 to 2025), **98.8% tracking accuracy**, the best of 9 benchmarked association methods. It also shows that most apparent appearances and disappearances are redetection artefacts, not real slump turnover.

</td>
<td width="50%" valign="top">

### [kosciuszko-postfire-recovery](https://github.com/osamahmasood/kosciuszko-postfire-recovery)
Code for the paper *Elevation Outlasts Fire Severity*. A full pipeline from Sentinel-2 compositing in Google Earth Engine, through Random Forest and SHAP with bootstrap confidence intervals, to spatial block cross-validation of post-fire vegetation recovery.

Companion to the *Fire* article listed below.

</td>
</tr>
</table>

## Publications

### Published

- **Temporal Changes in the Relative Importance of Fire Severity and Elevation in Explaining Post-Fire Vegetation Greenness Recovery in Kosciuszko National Park**
  *Fire*, 9(11), 519 (2026). [DOI](https://doi.org/10.3390/fire9110519) · [Code](https://github.com/osamahmasood/kosciuszko-postfire-recovery)
  Annual Random Forest and SHAP models on 2021 to 2025 Sentinel-2 NDVI and NBR. Spatial cross-validation showed limited transfer to unseen locations, and NDVI consistently overstated recovery compared with NBR.

### Under review or submitted

- **HGC-YOLO: Hierarchical Gating and Corner-Based Regression for Small-Object Detection in UAV Imagery**
  *Image and Vision Computing*.
  VisDrone2019-DET mAP@0.5 rises from 40.8% to 46.2% over YOLOv8s, ahead of YOLOv9 to v12 and RT-DETR, and reaches 81.8% on HazyDet.

- **Size-Conditioned Isotonic Calibration of Track-Birth Decisions for UAV Vehicle Tracking and Counting**
  *Neurocomputing*.
  Presents DCAT, a BoT-SORT based tracker with size-conditioned isotonic calibration and periodic keyframe re-anchoring. Expected calibration error drops from 0.127 to 0.018, with an IDF1 of 68.06.

- **From Detections to Life Histories: A Validated Pan-Arctic Tracking Framework and Survival Analysis of Retrogressive Thaw Slump Activity Duration**
  *Journal of Geophysical Research: Earth Surface*.

- **A Physics-Constrained InSAR Decomposition of Frost-Creep Slope Motion at Maxian Mountain, Gansu, China: Full-Grid Validation and the Spatial Transferability of Frost-Heave Parameters**
  *Cold Regions Science and Technology*.

### In preparation

- **Fitness-for-Purpose of Global Gridded Soil, Terrain, and Land-Cover Products for Cold-Region Carbon Assessment**
  Evaluates SoilGrids 2.0, Copernicus GLO-30, ESA WorldCover and a global mineral-associated organic-carbon product against field data from 14 cold-region sites.

- **Projecting the Thermal and Mechanical Trajectory of China's Southernmost Relict Permafrost Under 21st-Century Warming**
  Arctic Frontiers 2027 abstract accepted, GeoOttawa 2027 submitted.

## Other Research Studies

- **Mammographic microcalcification detection:** point-detection pipeline with position-consistency and spacing-preservation losses, patient-level bootstrap intervals.
- **Pelvic fracture candidate localization:** edge-suppressed mirroring, anatomical search regions and ResNet patch scoring on FracAtlas and PXR150.
- **Wildfire LiDAR canopy-change assessment:** raw change versus cover-dependent correction, with repeat-survey uncertainty, at the Chimney Tops 2 and Lookout fires.

## Skills

<div align="center">

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
<img src="https://img.shields.io/badge/Ultralytics-111F68?style=for-the-badge&logoColor=white" alt="Ultralytics" />
<img src="https://img.shields.io/badge/Google%20Earth%20Engine-4285F4?style=for-the-badge&logo=googleearth&logoColor=white" alt="Google Earth Engine" />
<img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />

</div>

- **Vision:** object detection, multi-object tracking, image registration, candidate localization
- **Remote sensing:** Sentinel-1 InSAR, Sentinel-2 NDVI and NBR, LiDAR, raster and vector processing, CMIP6
- **Evaluation:** Random Forest, SHAP, isotonic regression, survival analysis, spatial cross-validation, bootstrap intervals, ablations, mAP, MOTA, IDF1, HOTA
- **Languages:** Arabic (native), Mandarin Chinese (HSK 6), English (IELTS 7.0), Turkish (daily use)

## Contact

I am open to **PhD positions** and **research collaborations** in computer vision and environmental remote sensing. The best way to reach me is email at [osamahm32@gmail.com](mailto:osamahm32@gmail.com).

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2c9a8f,50:203a43,100:0f2027&height=120&section=footer" alt="footer" />

</div>
