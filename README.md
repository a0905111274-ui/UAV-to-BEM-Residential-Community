# UAV-to-BEM-Residential-Community

This repository provides supplementary reproducibility materials for the study:

**From UAV Oblique Imagery to Residential Energy Models: UAV-Based 3D Reconstruction and Deep Learning-Based Point Cloud Segmentation**

This project presents a UAV-to-BEM workflow integrating UAV oblique photogrammetry, point cloud semantic segmentation (Point Transformer V3), rule-based parametric BIM reconstruction, and EnergyPlus building energy simulation for existing residential communities.

## Workflow Overview

The workflow includes:

- UAV oblique photogrammetry for dense RGB point cloud reconstruction;
- Mixed-domain point cloud semantic segmentation of energy-relevant envelope components (wall, window, roof, and clutter);
- Rule-based parametric BIM reconstruction from segmented point clouds;
- Automated BIM-to-BEM conversion (Rhino.Inside.Revit / Honeybee) and EnergyPlus simulation;
- Community-scale annual electricity and EUI estimation.

## Available Materials

Core research materials (including point clouds, semantic annotations, training configurations, trained model checkpoints, reconstruction scripts, parametric BIM models, and BEM/EnergyPlus files) can be accessed via the cloud archive below:

- **Baidu Netdisk Archive**: [https://pan.baidu.com/s/1ma7N-bdchT7T-oSOIPZYsA?pwd=qatu](https://pan.baidu.com/s/1ma7N-bdchT7T-oSOIPZYsA?pwd=qatu)
- **Extraction Code**: `qatu`

*(Note: Dataset folders correspond to the eight study scenes listed in Table 2 of the manuscript.)*

## Restricted Materials

Raw individual household questionnaire responses are not publicly released to protect resident privacy; aggregated bill-interval frequency distributions used to construct the community electricity benchmarks are provided in Appendix B of the manuscript.

## Data Access Request

Researchers outside Mainland China who require an alternative download mirror or have questions regarding the materials may contact:

- Email: 975331330@qq.com

Please briefly state your affiliation and intended academic use.
