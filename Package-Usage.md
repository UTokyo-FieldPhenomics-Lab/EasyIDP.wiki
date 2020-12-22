
**Contents | 目录**

- [1. Basic Usage | 基本应用](#1-basic-usage--基本应用)
  - [1.1. Package preparation | 准备工作](#11-package-preparation--准备工作)
  - [1.2 GeoTiff | 地图](#12-geotiff--地图)
    - [1.2.1 Clipper | 切块工具](#121-clipper--切块工具)
    - [1.2.2 Transformer | 转换工具](#122-transformer--转换工具)
  - [1.3 Point Clouds | 点云](#13-point-clouds--点云)
    - [1.3.1 Clipper | 切块工具](#131-clipper--切块工具)
    - [1.3.2 Transformer | 转换工具](#132-transformer--转换工具)
  - [1.4 Raw images transform | 原始图转换](#14-raw-images-transform--原始图转换)
- [2. Advanced Usage | 进阶应用](#2-advanced-usage--进阶应用)
  - [2.1 Application](#21-application)
  - [2.2 Application](#22-application)

# 1. Basic Usage | 基本应用

## 1.1. Package preparation | 准备工作

Please refer [[using source code]] for more details

> 请参考“使用源码”[[using source code]]获取更多细节

```python
import sys
sys.path.insert(0, f'C:/path/to/source/code')

from easyric.objects import Pix4D
from easyric.io import shp, geotiff, plot
from easyric.calculate import geo2raw, geo2tiff

import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
```

The demo file structure is as follows, click [demo data](https://github.com/HowcanoeWang/EasyIDP/releases/download/v0.1-alpha/lotus_170525.zip) to download.

> 示例文件结构如下，从[这里下载](https://github.com/HowcanoeWang/EasyIDP/releases/download/v0.1-alpha/lotus_170525.zip)

```bash
C:/path/to/demo/data/lotus_170525
├── lotus_170525_dsm.tif
├── lotus_170525_group1_densified_point_cloud.ply
├── lotus_170525_transparent_mosaic_group1.tif
├── params
│   ├── lotus_170525_calibrated_camera_parameters.txt
│   ├── lotus_170525_calibrated_external_camera_parameters.txt
│   ├── lotus_170525_calibrated_external_camera_parameters_error.txt
│   ├── lotus_170525_calibrated_external_camera_parameters_wgs84.txt
│   ├── lotus_170525_calibrated_images_position.txt
│   ├── lotus_170525_calibrated_internal_camera_parameters.cam
│   ├── lotus_170525_camera.ssk
│   ├── lotus_170525_estimated_gcps_position.txt
│   ├── lotus_170525_measured_estimated_gcps_position.txt
│   ├── lotus_170525_measured_gcps_position.txt
│   ├── lotus_170525_offset.xyz
│   ├── lotus_170525_photo.ssk
│   ├── lotus_170525_pix4d_calibrated_internal_camera_parameters.cam
│   ├── lotus_170525_pmatrix.txt
│   ├── lotus_170525_result_correlations_internals.csv
│   ├── lotus_170525_result_correlations_internals_externals.csv
│   ├── lotus_170525_result_point_uncertainties.csv
│   ├── lotus_170525_sun_angles.csv
│   └── lotus_170525_wkt.prj
├── photos
│   ├── DJI_0197.JPG
│   ├── DJI_0198.JPG
│   ├── DJI_0199.JPG
│   ├── DJI_0200.JPG
│   └── DJI_0201.JPG
└── roi
    ├── plots.cpg
    ├── plots.dbf
    ├── plots.prj
    ├── plots.qpj
    ├── plots.shp
    └── plots.shx
```
Then need to initialization the pix4d object

> 然后需要初始化pix4d项目对象

```python
>>> project_path = r"C:/path/to/demo/data/lotus_170525"
>>> project_name = "lotus_170525"
>>> raw_img_folder=f"{project_path}/photos"
>>> param_folder = f"{project_path}/params"
>>> shp_file = f"{project_path}/roi/plots.shp"

>>> p4d = Pix4D(project_path=project_path, raw_img_path=raw_img_folder, project_name=project_name, 
...             param_folder=param_folder)
[Init][Pix4D] No ply given, however find 'lotus_170525_group1_densified_point_cloud.ply' at current project folder
[Init][Pix4D] No dom given, however find 'lotus_170525_transparent_mosaic_group1.tif' at current project folder
[Init][Pix4D] No dsm given, however find 'lotus_170525_dsm.tif' at current project folder
[io][geotiff][GeoCorrd] Comprehense [* 34737 geo_ascii_params (29s) b'WGS84 / UTM zone 54N|WGS 84|'] to geotiff coordinate tag [WGS84 / UTM zone 54N]
[io][geotiff][GeoCorrd] Comprehense [* 34737 geo_ascii_params (29s) b'WGS84 / UTM zone 54N|WGS 84|'] to geotiff coordinate tag [WGS84 / UTM zone 54N]
```

Then read ROI shp data:

> 然后读入ROI的shp数据：

```python
>>> import pyproj
>>> plots = p4d.read_shp3d(shp_path=shp_file, get_z_by='all', shp_proj=pyproj.CRS.from_epsg(4326))
[io][shp][fields] Shp fields: {'plot_id': 0}
>>> plots['N1E1']
array([[ 368020.2974959 , 3955511.61264302,      97.56272272],
       [ 368022.24288365, 3955512.02973983,      97.56272272],
       [ 368022.65361232, 3955510.07798313,      97.56272272],
       [ 368020.69867274, 3955509.66725421,      97.56272272],
       [ 368020.2974959 , 3955511.61264302,      97.56272272]])
```

**Parameter Notes | 参数备注**

`get_z_by`: 
* 'all': the mean value of full dsm height
  > 使用整张地形图DSM的平均值
* 'local': the height value of each boundary point
  > 对多边形的每个顶点，都选取顶点对应的值
  ```python
  >>> plots = p4d.read_shp3d(shp_path=shp_file, get_z_by='local', shp_proj=pyproj.CRS.from_epsg(4326))
  >>> plots['N1E1']
  array([[ 368020.2974959 , 3955511.61264302,      97.64548492],
         [ 368022.24288365, 3955512.02973983,      97.66351318],
         [ 368022.65361232, 3955510.07798313,      97.65105438],
         [ 368020.69867274, 3955509.66725421,      97.64879608],
         [ 368020.2974959 , 3955511.61264302,      97.64548492]])
  ```
* 'mean': the mean value that boundary polygon covered.
  > 多边形覆盖区域的平均值
  ```python
  >>> plots = p4d.read_shp3d(shp_path=shp_file, get_z_by='mean', shp_proj=pyproj.CRS.from_epsg(4326))
  >>> plots['N1E1']
  array([[ 368020.2974959 , 3955511.61264302,      97.64298553],
         [ 368022.24288365, 3955512.02973983,      97.64298553],
         [ 368022.65361232, 3955510.07798313,      97.64298553],
         [ 368020.69867274, 3955509.66725421,      97.64298553],
         [ 368020.2974959 , 3955511.61264302,      97.64298553]])
  ```

`shp_proj` and `geotiff_proj` is not mandatory, it will automatically find is geo projections from shp header and tiff header. However, sometimes it can not identify correctly, so you need to specify it manually, in the demo case, shp.prj file can not be identified correctly

> `shp_proj`和`geotiff_proj`都是非必须的，它会自动读取对应的地理投影坐标。但是有些情况下并不能准确地识别，所以提供了一个接口给用户去指定，在这个案例中，shp文件的地理投影坐标并不能被正确的识别

## 1.2 GeoTiff | 地图

### 1.2.1 Clipper | 切块工具

**Clip by polygon | 多边形法**

**Clip by grids | 网格法**

### 1.2.2 Transformer | 转换工具

transform ROI to raw images

## 1.3 Point Clouds | 点云

### 1.3.1 Clipper | 切块工具

### 1.3.2 Transformer | 转换工具

## 1.4 Raw images transform | 原始图转换

# 2. Advanced Usage | 进阶应用

Some codes in paper

## 2.1 Application

## 2.2 Application