# 🛩️ UAV Photogrammetry and 3D Terrain Modelling Using Agisoft Metashape

### Digital Photogrammetry | 3D Reconstruction | Point Cloud Processing | DEM Generation

**Developed by:** Sudip Adhikary
**Field:** MSc Geoinformatics | GIS and Remote Sensing
**Software:** Agisoft Metashape
**Dataset:** PIX4D Example Dataset – Switzerland
**Data Type:** UAV RGB Imagery and Photogrammetric Data

---

## 1. Project Overview

This project focuses on UAV-based photogrammetric processing and 3D terrain reconstruction using Agisoft Metashape.

The project uses a downloaded aerial imagery dataset to perform photogrammetric processing, 3D point cloud generation, surface reconstruction, texture mapping and terrain modelling.

The workflow includes sparse point cloud generation, dense point cloud processing, 3D mesh reconstruction, texture model generation, Digital Surface Model (DSM), Digital Terrain Model (DTM), DEM and orthomosaic generation.

The project demonstrates the application of photogrammetry and 3D geospatial modelling for terrain visualization, surface analysis and GIS applications.

### Project Processing Preview

\<p align="center">
&#x20; \<img src="SCREENSHOTS/01_Metashape_Project_Overview\.png" width="900" alt="Agisoft Metashape Project Overview">
\</p>

---

## 2. Dataset Information

The project uses the PIX4D example dataset documented in the official PIX4D documentation.

### Dataset Specifications

| Parameter                | Dataset Information    |
| ------------------------ | ---------------------- |
| Location                 | Switzerland            |
| UAV Platform             | eBee X (senseFly)      |
| Camera                   | senseFly S.O.D.A.      |
| Number of Images         | 101                    |
| Image Dimensions         | 5472 × 3648 pixels     |
| Flight Plan              | 2 flights, single grid |
| Average GSD              | 2.39 cm                |
| Area Covered             | 0.0441 km²             |
| Image Coordinate System  | WGS 84                 |
| Output Coordinate System | CH1903+ / LV95         |
| Laser Scanner            | Leica RTC360           |
| Number of Laser Scans    | 2                      |

**Dataset Source:** [PIX4D Example Datasets](https://support.pix4d.com/hc/en-us/articles/360040354192)

The original dataset documentation describes RGB imagery, point cloud data and a PIX4Dsurvey project file.

---

## 3. Project Objectives

- Process UAV aerial imagery using Agisoft Metashape.
- Generate sparse and dense point clouds.
- Perform 3D mesh reconstruction.
- Generate textured 3D models.
- Create Digital Surface Models (DSM).
- Generate Digital Terrain Models (DTM).
- Generate Digital Elevation Models (DEM).
- Produce high-resolution orthomosaic imagery.
- Understand the application of photogrammetry in GIS and terrain analysis.

---

## 4. Software and Technologies

| Software / Technology  | Application                   |
| ---------------------- | ----------------------------- |
| Agisoft Metashape      | Photogrammetric processing    |
| UAV RGB Imagery        | Image-based 3D reconstruction |
| Point Cloud Processing | 3D spatial representation     |
| DEM / DSM / DTM        | Terrain and surface modelling |
| Orthomosaic Generation | Georeferenced aerial mapping  |
| Photogrammetry         | 3D reconstruction and mapping |

---

## 5. Photogrammetric Processing Methodology

The project follows an image-based photogrammetric processing workflow in Agisoft Metashape.

### Processing Workflow

1. UAV image dataset acquisition and import.
2. Image alignment and camera position estimation.
3. Sparse point cloud generation.
4. Dense point cloud generation.
5. Point cloud classification.
6. 3D mesh reconstruction.
7. Texture model generation.
8. Digital Surface Model (DSM) generation.
9. Digital Terrain Model (DTM) generation.
10. Digital Elevation Model (DEM) generation.
11. Orthomosaic generation.
12. Final visualization and output preparation.

### Methodology Diagram

\<p align="center">   \<img src="SCREENSHOTS/02_Photogrammetric_Methodology.png" width="950" alt="UAV Photogrammetry Methodology Workflow"> \</p>

---

## 6. Processing Screenshots

The following section documents the photogrammetric processing stages completed in Agisoft Metashape.

### 6.1 Image Alignment

\<p align="center">
&#x20; \<img src="SCREENSHOTS/03_Image_Alignment.png" width="900" alt="Image Alignment in Agisoft Metashape">
\</p>

### 6.2 Sparse Point Cloud

\<p align="center">
&#x20; \<img src="SCREENSHOTS/04_Sparse_Point_Cloud.png" width="900" alt="Sparse Point Cloud">
\</p>

### 6.3 Dense Point Cloud

\<p align="center">
&#x20; \<img src="SCREENSHOTS/05_Dense_Point_Cloud.png" width="900" alt="Dense Point Cloud">
\</p>

### 6.4 Point Cloud Classification

\<p align="center">
&#x20; \<img src="SCREENSHOTS/06_Point_Cloud_Classification.png" width="900" alt="Point Cloud Classification">
\</p>

### 6.5 3D Mesh Reconstruction

\<p align="center">   \<img src="SCREENSHOTS/07_3D_Mesh.png" width="900" alt="3D Mesh Reconstruction"> \</p>

### 6.6 Texture Model

\<p align="center">
&#x20; \<img src="SCREENSHOTS/08_Texture_Model.png" width="900" alt="Textured 3D Model">
\</p>

---

## 7. Final Photogrammetric Outputs

The project generated the following photogrammetric and terrain products.

### 7.1 Digital Surface Model (DSM)

\<p align="center">   \<img src="OUTPUTS/DSM.png" width="900" alt="Digital Surface Model"> \</p>

### 7.2 Digital Terrain Model (DTM)

\<p align="center">   \<img src="OUTPUTS/DTM.png" width="900" alt="Digital Terrain Model"> \</p>

### 7.3 Digital Elevation Model (DEM)

\<p align="center">   \<img src="OUTPUTS/DEM.png" width="900" alt="Digital Elevation Model"> \</p>

### 7.4 Orthomosaic

\<p align="center">   \<img src="OUTPUTS/Orthomosaic.png" width="900" alt="UAV Orthomosaic"> \</p>

---

## 8. Generated Project Outputs

| Output                     | Description                                          |
| -------------------------- | ---------------------------------------------------- |
| Sparse Point Cloud         | Initial 3D reconstruction from aligned images        |
| Dense Point Cloud          | Detailed 3D representation of the surveyed surface   |
| Point Cloud Classification | Classification of point cloud points into categories |
| 3D Mesh                    | Three-dimensional surface reconstruction             |
| Texture Model              | Textured 3D surface representation                   |
| DSM                        | Elevation of visible surface features                |
| DTM                        | Ground terrain representation                        |
| DEM                        | Digital elevation representation                     |
| Orthomosaic                | Georeferenced aerial image mosaic                    |

**Note:** DSM and DEM are related elevation products. Their distinction depends on the surface represented and the processing configuration.

---

## 9. Applications

- UAV-based surveying and mapping.
- 3D terrain reconstruction.
- Digital elevation modelling.
- Infrastructure and engineering surveys.
- Land surface visualization.
- GIS and remote sensing applications.
- Topographic analysis.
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
│   ├── 02_Photogrammetric_Methodology.png
│   ├── 03_Image_Alignment.png
│   ├── 04_Sparse_Point_Cloud.png
│   ├── 05_Dense_Point_Cloud.png
│   ├── 06_Point_Cloud_Classification.png
│   ├── 07_3D_Mesh.png
│   └── 08_Texture_Model.png
│
├── OUTPUTS/
│   ├── DSM.png
│   ├── DTM.png
│   ├── DEM.png
│   └── Orthomosaic.png
│
└── DOCUMENTATION/
    └── Processing_Details.pdf
```

---

## 11. Limitations

- Processing quality depends on the quality and overlap of the input aerial imagery.
- Dense reconstruction and mesh quality depend on image alignment and processing parameters.
- Accurate elevation products require appropriate coordinate reference systems and elevation control.
- Ground classification quality affects DTM generation.
- Independent ground control points and checkpoints are needed for rigorous positional accuracy assessment.

---

## 12. Dataset Attribution

Dataset documentation: PIX4D – Example Datasets.

The original PIX4D documentation specifies that the example dataset is intended for personal or professional training. Commercial or promotional use requires the stated PIX4D courtesy attribution and linking requirements.

---

## 13. Author

**Sudip Adhikary**
MSc Geoinformatics

**Technical Interests:** GIS | Remote Sensing | UAV Photogrammetry | Agisoft Metashape | ArcGIS Pro | Python | GeoAI

**GitHub:** [sudip-gis](https://github.com/sudip-gis)

**LinkedIn:** [Sudip Adhikary](https://linkedin.com/in/sudip-adhikary-38445237a)

---

*This repository documents UAV photogrammetric processing, 3D reconstruction and terrain modelling performed using Agisoft Metashape.*
