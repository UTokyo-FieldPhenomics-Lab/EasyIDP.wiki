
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

Then read pure ROI 2D data from shp file:

> 然后从shp文件里读取纯粹的2维数据

```python
>>> import pyproj
>>> plot2d = p4d.read_shp2d(shp_path=shp_file, shp_proj=pyproj.CRS.from_epsg(4326))
[io][shp][fields] Shp fields: {'plot_id': 0}
>>> plot2d['N1E1']
array([[ 368020.2974959 , 3955511.61264302],
       [ 368022.24288365, 3955512.02973983],
       [ 368022.65361232, 3955510.07798313],
       [ 368020.69867274, 3955509.66725421],
       [ 368020.2974959 , 3955511.61264302]])
```

Or you can read ROI 3D data from shp and dsm (for height):

> 或者你也可以结合shp文件和dsm文件，读入3维ROI的数据：

```python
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

In this part, you will learn how to using this tool to clip GIS maps to small sectors in two different way: the **polygon clipper** and **grid clipper**

> 在这部分里面，你将学习到如何使用这个工具里的两种方法去把地图裁剪成小块，分别为**多边形裁剪法**和**网格裁剪法**

**Polygon | 多边形法**

We start from a single polygon in demo shp file

> 我们从示例shp文件里面的某个多边形开始

```python
>>> plot2d['N1E1']
array([[ 368020.2974959 , 3955511.61264302],
       [ 368022.24288365, 3955512.02973983],
       [ 368022.65361232, 3955510.07798313],
       [ 368020.69867274, 3955509.66725421],
       [ 368020.2974959 , 3955511.61264302]])
```

It is a geo coordinates, though our packages can clip polygon with geo coordinate directly via `easyric.io.geotiff.clip_roi()`[[easyric.io#clip-roi]], let's start to know how it works behind this function.

> 他是一个地理坐标，虽然我们的包可以直接使用`easyric.io.geotiff.clip_roi()`[[easyric.io#clip-roi]]函数，按照地理坐标去切地图，但是先让我们学习这个函数背后是如何工作的。

First, we need to convert the geo coordinate to pixel coordinate by `easyric.io.geotiff.geo2pixel()`[[easyric.io#geo2pixel]]:

> 首先，我们需要使用`easyric.io.geotiff.geo2pixel()`[[easyric.io#geo2pixel]]这个函数，把地理坐标转换为地图的像素坐标：

```python
>>> pix2d = geotiff.geo2pixel(points_hv=plot2d['N1E1'], geo_head=p4d.dom_header)
>>> pix2d
array([[ 779,  902],
       [1043,  846],
       [1099, 1110],
       [ 834, 1166],
       [ 779,  902]])
```

Then, read the dom as a image matrix by [[easyric.io#get-imarray]]:

> 然后把地图读为图像矩阵[[easyric.io#get-imarray]]：

```python
>>> mat_dom = geotiff.get_imarray(p4d.dom_file, geo_head=p4d.dom_header)
>>> mat_dom.shape
(5752, 5490, 4)
```

The relationship between DOM image matrix and pixel coordinate polygon is as follows:

> 地图的图像矩阵和多边形的像素坐标的关系如下图所示

```python
>>> plt.imshow(mat_dom.astype(np.uint8))
>>> plt.plot(*pix2d.T, 'r--')
>>> plt.show()
```

[[static/package-usage/clipper_polygon_lotus_map.png]]

Then, the `easyric.io.geotiff.imarray_clip()`[[easyric.io#imarray-clip]]function can be used to clip image matrix of DOM.

> 然后，`easyric.io.geotiff.imarray_clip()`[[easyric.io#imarray-clip]]这个函数被用来切已经转换为图像矩阵的DOM地图

```python
>>> pix2d_out, pix2d_offset = geotiff.imarray_clip(imarray=mat_dom, polygon_hv=pix2d)
>>> pix2d_offset
array([779, 846])
>>> plt.imshow(pix2d_out.astype(np.uint8))
>>> plt.show()
```

[[static/package-usage/clipper_polygon_lotus_sector.png]]

Please note, previous clipped sector, the upper left corner represent pixel coordinates `pix2d_offset=(779, 848)` in the DOM maps

> 需要注意，上图切出来小块的左上角，对应上面算出来的偏移量`pix2d_offset=(779, 848)`

As mentioned above, all previous steps can be integrated into an advanced wrapper `easyric.io.geotiff.clip_roi()`[[easyric.io#clip-roi]], you can use the geo coordinate directly.

> 就像上面提到的，之前所有的步骤被封装到了一个高级的函数里`easyric.io.geotiff.clip_roi()`[[easyric.io#clip-roi]]，可以直接使用地理坐标去切

```python
>>> pix2d_out_geo, pix2d_offset_geo = geotiff.clip_roi(roi_polygon_hv=plot2d['N1E1'],
...                                                    geotiff=p4d.dom_file, 
...                                                    is_geo=True, 
...                                                    geo_head=p4d.dom_header)
>>> pix2d_offset_geo
[array([779, 846])]
```

Please note, the output results are contained in a python list `[]`, which means compared with `geotiff.imarray_clip`, the `goetiff.clip_roi` supports import multiple polygons into it and batch processing all of them, e.g. `roi_polygon_hv=[poly1, poly2, poly3, ...]` and you will obtain a batch result `sector=[sector1, sector2, sector3, ...]` and `offset = [off1, off2, off3, ...]`

> 请注意，相比于之前的`geotiff.imarray_clip`函数，这个`goetiff.clip_roi`出来的结果被放置到了python的一个list`[]`里面了，意味着这个函数支持批量输入一堆多边形，然后导出一堆对应的结果，如输入维 `roi_polygon_hv=[poly1, poly2, poly3, ...]`可以获得以下批处理输出：`sector=[sector1, sector2, sector3, ...]`与`offset = [off1, off2, off3, ...]`

Furthermore, there is a more advanced wrapper to support batch processing whole shp file directly:

> 更进一步，有一个更更高级的封装，可以直接批量处理一整个shp文件：

```python
>>> out_dict = geo2tiff.shp_clip_geotiff(shp_path=shp_file,
...                                      geotiff_path=p4d.dom_file,
...                                      out_folder='out/geo_clip', 
...                                      shp_proj=pyproj.CRS.from_epsg(4326),
...                                      refresh_folder=True)
[io][geotiff][GeoCorrd] Comprehense [* 34737 geo_ascii_params (29s) b'WGS84 / UTM zone 54N|WGS 84|'] to geotiff coordinate tag [WGS84 / UTM zone 54N]
[io][shp][fields] Shp fields: {'plot_id': 0}
[io][geotiff][GeoCorrd] Comprehense [* 34737 geo_ascii_params (29s) b'WGS84 / UTM zone 54N|WGS 84|'] to geotiff coordinate tag [WGS84 / UTM zone 54N]
[io][json] Save Json file -> C:\...\out\geo_clip\offsets_dom.json
```

[[static/package-usage/clipper_polygon_lotus_batch.png]]

The `out_dict` has the following structure

> `out_dict`的结果，有如下的结构

```javascript
out_dict=
{
    'id1':{
        'offset': ...
        'imarray': ...
    },
    'id2': ...,
    ...
}
```

So you can access via:

> 所以你可以通过下面的方式来访问：

```python
>>> out_dict['N1E1']['offset']
array([779, 846])
>>> out_dict['N1E1']['imarray']
array([[[ 84,  71,  60,   0],
        [ 85,  72,  61,   0],
        [ 84,  71,  60,   0],
        ...,
        [104, 116,  68,   0],
        [100, 113,  64,   0],
        [ 97, 110,  61,   0]],

       [[ 84,  71,  60,   0],
        [ 84,  71,  60,   0],
        [ 85,  72,  61,   0],
        ...,
        [105, 118,  69,   0],
        [101, 114,  65,   0],
        [ 97, 110,  60,   0]],

       [[ 84,  71,  60,   0],
        [ 84,  71,  60,   0],
        [ 84,  72,  61,   0],
        ...,
        [108, 120,  71,   0],
        [106, 119,  70,   0],
        [ 98, 111,  62,   0]],

       ...,

       [[190, 187, 181,   0],
        [194, 189, 183,   0],
        [196, 191, 185,   0],
        ...,
        [ 97,  98, 110,   0],
        [ 97,  98, 111,   0],
        [ 97,  98, 111,   0]],

       [[193, 189, 182,   0],
        [196, 191, 185,   0],
        [198, 194, 187,   0],
        ...,
        [ 98,  99, 111,   0],
        [ 97,  98, 111,   0],
        [ 96,  98, 110,   0]],

       [[195, 192, 185,   0],
        [197, 193, 187,   0],
        [199, 194, 188,   0],
        ...,
        [ 98,  99, 111,   0],
        [ 98,  99, 111,   0],
        [ 97,  99, 111,   0]]], dtype=uint8)
```

Apologize, for the polygon clipper, it temporary not support export to geotiff file, but the grid clipper supports, they will be integrated in the future version.

> 很抱歉，目前的多边形裁剪暂时还不支持导出geotiff文件，但是下面的网格裁剪支持，他们将在下一个版本中合并

**Grids | 网格法**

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