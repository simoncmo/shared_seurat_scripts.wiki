## Create Marker Dotplot for a Seurat obj. Default uses a Human Kidney Datatset

```r
MakeKidneyMarkerDotPlot(obj, sample_name = 'KNAT3CC-46M')
```
![image](https://user-images.githubusercontent.com/54045654/189270464-475a2ec8-a89d-4d69-b292-60e0641d7f3b.png)


## Average scaled expression from Dotplot and get cell type with highest score
* top figure is Average of all marker expression per cell type
* bottom figure is 'scaled' per group, to get 'most likely cell type'
```r
MakeKidneyMarkerDotPlot(obj, sample_name = 'KNAT3CC-46M')
```
![image](https://user-images.githubusercontent.com/54045654/189270741-e06996f0-7250-4c4a-8d8b-8122b3ba176f.png)
