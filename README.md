# 🛩️ UAV Photogrammetry and 3D Terrain Modelling Using Agisoft Metashape

### Digital Photogrammetry | 3D Reconstruction | Point Cloud Processing | Terrain Analysis

**Project Documentation:** Sudip Adhikary  
**Academic Programme:** M.Sc. Geoinformatics  
**Software:** Agisoft Metashape  
**Dataset:** PIX4D Example Dataset – Switzerland  
**Data Type:** UAV RGB Imagery and Photogrammetric Data

---

## 1. Project Overview

This project focuses on UAV-based photogrammetric processing, 3D reconstruction and terrain modelling using Agisoft Metashape.

The project uses an aerial imagery dataset documented by PIX4D to demonstrate image-based 3D reconstruction and geospatial product generation.

The workflow covers image alignment, sparse and dense point cloud generation, point cloud classification, 3D surface reconstruction, Digital Elevation Model (DEM), Digital Surface Model (DSM), Digital Terrain Model (DTM) and orthomosaic generation.

Additional terrain derivatives, including slope, aspect, contour and hillshade, are included to demonstrate the application of photogrammetric outputs in GIS-based terrain analysis.

The project demonstrates the practical application of UAV photogrammetry in surveying, 3D modelling, topographic analysis and geospatial data production.

### Project Preview – Orthomosaic

<p align="center">
  <img src="OUTPUTS/Ortomosaic.png" width="950" alt="UAV Orthomosaic generated using Agisoft Metashape">
</p>

---

## 2. Dataset Information

The project uses the PIX4D example dataset documented in the official PIX4D example datasets documentation.

### Dataset Specifications

| Parameter | Dataset Information |
|---|---|
| Location | Switzerland |
| UAV Platform | eBee X (senseFly) |
| Camera | senseFly S.O.D.A. |
| Number of Images | 101 |
| Image Dimensions | 5472 × 3648 pixels |
| Flight Plan | 2 flights, single grid |
| Average GSD | 2.39 cm |
| Area Covered | 0.0441 km² |
| Image Coordinate System | WGS 84 |
| Documented Output Coordinate System | CH1903+ / LV95 |
| Laser Scanner | Leica RTC360 |
| Number of Laser Scans | 2 |

**Dataset Documentation:** [PIX4D Example Datasets](https://www.pix4d.com/)

The original dataset documentation describes UAV RGB imagery and additional survey-related data. The photogrammetric image-processing workflow documented in this repository was performed using Agisoft Metashape.

---

## 3. Project Objectives

- Process UAV aerial imagery using Agisoft Metashape.
- Align images and estimate camera positions.
- Generate sparse and dense point clouds.
- Understand Ground Control Point (GCP) marking and adjustment.
- Perform point cloud classification.
- Generate 3D surface models.
- Produce Digital Surface Models (DSM) and Digital Terrain Models (DTM).
- Generate elevation and orthomosaic products.
- Derive slope, aspect, contour and hillshade maps.
- Explore the application of photogrammetry in GIS and terrain analysis.

---

## 4. Software and Technologies

| Software / Technology | Application |
|---|---|
| Agisoft Metashape | Photogrammetric processing |
| UAV RGB Imagery | Image-based 3D reconstruction |
| GCPs | Georeferencing and accuracy improvement |
| Sparse Point Cloud | Initial 3D reconstruction |
| Dense Point Cloud | Detailed surface reconstruction |
| 3D Mesh | Three-dimensional surface modelling |
| DEM / DSM / DTM | Elevation and terrain modelling |
| Orthomosaic | Georeferenced aerial image mapping |
| GIS | Terrain analysis and visualization |

---

## 5. Photogrammetric Processing Methodology

The project follows an image-based photogrammetric workflow using Agisoft Metashape.

### Processing Workflow

1. **Image Acquisition and Import:** Import UAV RGB images into Agisoft Metashape and inspect the image dataset.
2. **Image Alignment:** Match common image features, estimate camera positions and generate tie points.
3. **Sparse Point Cloud Generation:** Generate the initial 3D reconstruction from aligned images.
4. **GCP Marking and Coordinate Assignment:** Mark Ground Control Points in multiple overlapping images and assign their surveyed coordinates and coordinate reference system, if GCP survey data are available.
5. **Camera Optimization and Adjustment:** Optimize camera alignment using available GCP coordinates and inspect control-point residuals. Checkpoints can be used for independent accuracy assessment.
6. **Dense Point Cloud Generation:** Generate a detailed point cloud using depth-map reconstruction.
7. **Point Cloud Classification:** Classify point cloud data into ground and other relevant surface categories.
8. **3D Model Reconstruction:** Generate a 3D mesh from the reconstructed surface.
9. **Texture Generation:** Apply image texture to the 3D model.
10. **DEM / DSM / DTM Generation:** Generate elevation and surface models from the reconstructed data.
11. **Orthomosaic Generation:** Produce a georeferenced aerial image mosaic.
12. **Terrain Derivative Analysis:** Generate slope, aspect, contour and hillshade products.
13. **Final Quality Review and Export:** Inspect outputs, coordinate reference systems and data completeness before export.

### Methodology Diagram

<p align="center">
  <img src="Documentation/Metashape_Methodology_Workflow.png" width="1000" alt="UAV Photogrammetry and GCP Adjustment Workflow">
</p>

**GCP Processing Note:** GCP adjustment requires surveyed ground-control coordinates and identifiable points in the UAV images. If these data are unavailable, the GCP stage should be omitted from the completed-processing record. Camera optimization using GCPs and independent checkpoint validation should not be claimed unless actually performed.

---

## 6. Photogrammetric Processing Outputs

The following images document the actual processing results included in this repository.

### 6.1 Sparse Point Cloud

<p align="center">
  <img src="OUTPUTS/sprase_pointcloud.png" width="950" alt="Sparse Point Cloud Reconstruction">
</p>

The sparse point cloud represents the initial 3D reconstruction obtained from aligned aerial images.

### 6.2 Dense Point Cloud

<p align="center">
  <img src="OUTPUTS/Dense_Pointcloud.png" width="950" alt="Dense Point Cloud Reconstruction">
</p>

The dense point cloud provides a more detailed representation of the reconstructed surface.

---

## 7. Final Photogrammetric and Terrain Outputs

### 7.1 Orthomosaic

<p align="center">
  <img src="OUTPUTS/Ortomosaic.png" width="950" alt="UAV Orthomosaic">
</p>

The orthomosaic provides a georeferenced aerial image representation of the mapped area.

### 7.2 Digital Elevation Model / Digital Surface Model

<p align="center">
  <img src="OUTPUTS/DEM_DSM.png" width="950" alt="DEM and DSM Output">
</p>

The elevation output represents the reconstructed surface elevation information. DEM and DSM should be distinguished according to the surface represented and the processing configuration.

### 7.3 Digital Terrain Model (DTM)

<p align="center">
  <img src="OUTPUTS/DTMpng.png" width="950" alt="Digital Terrain Model">
</p>

The DTM represents the terrain surface, ideally excluding above-ground objects through appropriate ground-point classification.

### 7.4 Slope Map

<p align="center">
  <img src="OUTPUTS/slope_map.png" width="950" alt="Terrain Slope Map">
</p>

Slope analysis represents the rate of elevation change across the terrain.

### 7.5 Aspect Map

<p align="center">
  <img src="OUTPUTS/Aspect.png" width="950" alt="Terrain Aspect Map">
</p>

Aspect analysis represents the direction that terrain slopes face.

### 7.6 Contour Map

<p align="center">
  <img src="OUTPUTS/Contour_Map.jpg" width="950" alt="Terrain Contour Map">
</p>

Contour lines represent locations of equal elevation and help visualize terrain variation.

### 7.7 Hillshade

<p align="center">
  <img src="OUTPUTS/Hillshading.png" width="950" alt="Terrain Hillshade Map">
</p>

Hillshade provides a shaded-relief visualization of the terrain surface.

---

## 8. Generated Project Outputs

| Output | Description |
|---|---|
| Sparse Point Cloud | Initial 3D reconstruction from aligned images |
| Dense Point Cloud | Detailed 3D representation of the surveyed surface |
| Orthomosaic | Georeferenced aerial image mosaic |
| DEM / DSM | Elevation and surface representation |
| DTM | Ground terrain representation |
| Slope Map | Terrain steepness analysis |
| Aspect Map | Terrain slope-direction analysis |
| Contour Map | Equal-elevation line representation |
| Hillshade | Shaded-relief terrain visualization |

**Important distinction:**
- DSM represents the elevation of visible surface features, including buildings and vegetation.
- DTM represents the bare-earth terrain surface.
- DEM is a general term for digital elevation representation and may refer to different elevation-surface models depending on the workflow.

---

## 9. Applications

- UAV-based surveying and mapping.
- 3D terrain reconstruction.
- Topographic and elevation modelling.
- Infrastructure and engineering surveys.
- Surface and terrain visualization.
- Slope and aspect analysis.
- GIS and remote sensing applications.
- Environmental and spatial planning.

---

## 10. Repository Structure

```text
UAV-Photogrammetry-Metashape/
│
├── README.md
│
├── DATA/
│   └── Dataset_Information.md
│
├── SCREENSHOTS/
│   ├── 01_Metashape_Project_Overview.png
│   └── 02_Photogrammetric_Methodology.png
│
├── OUTPUTS/
│   ├── Ortomosaic.png
│   ├── sprase_pointcloud.png
│   ├── Dense_Pointcloud.png
│   ├── DEM_DSM.png
│   ├── DTMpng.png
│   ├── slope_map.png
│   ├── Aspect.png
│   ├── Contour_Map.jpg
│   └── Hillshading.png
│
└── DOCUMENTATION/
    └── Processing_Details.pdf
```

---

## 11. Limitations and Accuracy Considerations

- Photogrammetric reconstruction quality depends on image resolution, overlap, image sharpness and camera geometry.
- Dense point cloud and mesh quality depend on image alignment and reconstruction settings.
- Accurate georeferencing requires reliable camera-position information or surveyed ground control points.
- GCP adjustment requires known coordinates and correct identification of control points in the images.
- Independent checkpoints are recommended for positional accuracy assessment.
- Ground classification quality directly affects DTM generation.
- Vegetation and other obstructions may limit the reconstruction of the actual ground surface.
- Elevation products should be checked for their coordinate reference system and vertical reference.

---

## 12. Dataset Attribution

**Dataset Documentation:** PIX4D – Example Datasets.

The original PIX4D documentation specifies that the example dataset is intended for personal or professional training. Commercial or promotional use requires compliance with the attribution and linking requirements stated in the original dataset documentation.

Please retain the required PIX4D attribution when publishing or distributing project materials.

---

## 13. Author

**Sudip Adhikary**  
M.Sc. Geoinformatics

**Technical Interests:** GIS | Remote Sensing | UAV Photogrammetry | Agisoft Metashape | ArcGIS Pro | Python | GeoAI | 3D Modelling

**GitHub:** [sudip-gis](https://github.com/sudip-gis)

**LinkedIn:** [Sudip Adhikary](https://linkedin.com/in/sudip-adhikary-38445237a)

---

*This repository documents UAV photogrammetric processing, 3D reconstruction, elevation modelling and terrain analysis using Agisoft Metashape.*
