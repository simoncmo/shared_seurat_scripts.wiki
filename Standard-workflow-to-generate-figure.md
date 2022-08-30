## Use STBlendPlot to make feature expression blend plots of Spatial Transcriptomics Seurat object
- First load function in the folder
``` R
library(tidyverse)
library(Seurat)
function_folder_path = '/diskmnt/Datasets/Spatial_Transcriptomics/Analysis/Shared_resource/script_git/STPlot/'
list.files(full.names = T) %>% walk(function(path) source(path))
```
- Load and process ST
``` R
st_path = '/diskmnt/Datasets/Spatial_Transcriptomics/outputs_FFPE/HT264P1/H2/HT264P1-S1H2Fs1U1Bp1/outs/'
st_seurat = Load10X_Spatial(st_path)
st_seurat = SCTransform(st_seurat, assay = 'Spatial')
```
- Blend Plot
``` R
STBlendPlot(st_seurat, feature_pairs = list(c('EPCAM','KRTCAP2')), assay = 'Spatial', wrap_slices = T, pt.size.factor = 1.9, show_blend_only = T) | 
STBlendPlot(st_seurat, feature_pairs = list(c('EPCAM','KRTCAP2')), assay = 'SCT', wrap_slices = T, pt.size.factor = 1.9, show_blend_only = T)
```
![image](https://user-images.githubusercontent.com/54045654/187556113-0c0a0006-27d2-4684-b3c6-2349fb57b8d5.png)
- Add histology
``` R
STBlendPlot(st_seurat, feature_pairs = list(c('EPCAM','KRTCAP2')), assay = 'Spatial', pt.size.factor = 1.4, show_blend_only = T, show_histology=T) | 
STBlendPlot(st_seurat, feature_pairs = list(c('EPCAM','KRTCAP2')), assay = 'SCT',pt.size.factor = 1.4, show_blend_only = T, show_histology=T)
```
![image](https://user-images.githubusercontent.com/54045654/187556508-a98bdb9c-bdb3-4d33-a5a9-6ec606ece121.png)