
**Contents | 目录**

- [1. Basic Usage | 基本应用](#1-basic-usage--基本应用)
  - [1.1. Package preparation | 准备工作](#11-package-preparation--准备工作)
  - [1.2 GeoTiff | 地图](#12-geotiff--地图)
    - [1.2.1 Clipper | 切块工具](#121-clipper--切块工具)
      - [Polygon | 多边形法](#polygon--多边形法)
      - [Grids | 网格法](#grids--网格法)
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

Please refer [[using source codes]] for more details

> 请参考“使用源码”[[using source codes]]获取更多细节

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

#### Polygon | 多边形法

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

---

#### Grids | 网格法

Firstly, initialize a `TiffSpliter` Class, the geotiff path and grid size is required.

> 首先，建立一个`TiffSpliter`类，需要提供地图的文件路径和网格的尺寸

```python
>>> from easyric.caas_lite import TiffSpliter
>>> ts = TiffSpliter(tif_path=p4d.dom_file, grid_h=300, grid_w=300)
```

After init the GeoTiff grid class, several basic attributes can be accessed by:

> 初始化了GeoTiff网格类之后，一些(网格)的基本参数可以用下面的方式来获取：

* `self.grid_h`: the height of grid
  > 获取网格的高度
* `self.grid_w`: the width of grid
  > 获取网格的宽度
* `self.img_h`: the height of GeoTiff
  > 获取地图影像的高度
* `self.img_w`: the width of GeoTiff
  > 获取地图影像的宽度
* `self.img_band_num`: the number of band, DSM=1, RGB=3, RGBA=4
  > 获取地图影像的图层数，DSM为1层，RGB为3层，RGBA为4层
* `self.geo_xmin`, `self.geo_xmax`, `self.geo_ymin`, `self.geo_ymax`: the range of geo-coordinates
  > 地理空间坐标的范围
* `self.scale_x`, `self.scale_y`: the resolution of each pixel of geo image
  > 地理影像的像素分辨率
* `self.proj`: the projection information of GeoTiff by `pyproj` package
  > `pyproj`读取出来的地图影像的地理投影坐标系

Then save a specific grids, e.g. the fourth horizontal and fourth vertical grid origin from left-upper corner:

> 然后保存一个指定的网格，如左起第四上起第四个的网格(左上角为计数原点)：

```python
>>> ts.save_one_grid('out/grid_x4_y4.tif', w_id=4, h_id=4)
```

Or you can batch save all grid to files:

> 或者你也可以批处理保存所有的网格

```python
>>> ignored_list = ts.save_all_grids(save_folder='out/grid_clipper', extend=True, skip_empty=True)
```

[[static/package-usage/clipper_grid_all.jpg]]

Some options in previous saving function：

> 前面保存函数的一些选择：

1. **Save the actual size of grid clipped images(default)**: If the grid size is 1000x1000, but the last grid is 230x340, it will save the size of 230x340
    > **保存网格的实际大小(默认)**：如果网格是1000x1000，但是最后的边角料只有230x340像素，那么就保存为230x340像素的图片
    ```python
    >>> ts.save_one_grid('temp_x28_y2.tif', w_id=28, h_id=2)
    True   # means write successfully in disk
    ```
2. **Fill the blanks by transparent layer**: Though the last grid is 230x340, but it will also save a 1000x1000 images, the empty part filled by transparent
    > **把空白部分用透明图层填充**：尽管最后的边角料只有230x340像素，但是强制保存为1000x1000网格大小的图片，其余空白的部分用透明色填充
    ```python
    >>> ts.save_one_grid('temp_x28_y2.tif', w_id=28, h_id=2, extend=True)
    True   # means write successfully in disk
    ```
3. **Skip the empty image**: Most of the edge grid, are totally white, black, or transparent, which is useless and doesn't necessary to save, they are skipped in this package:
    > **跳过空白图片**: 大部分的边缘网格完全是白色、黑色或透明的，不包含任何有效信息也没必要保存，可以用下面的方法来跳过保存这类网格
    ```python
    >>> ts.save_one_grid('temp_x0_y0.tif', w_id=0, h_id=0, extend=True)
    False  # means skipped and didn't write in disk
    ```

---

PS: temporary ways to clip shp polygon by grids (will be deprecated in the future and implemented by an advanced API)

> 附录：临时的用网格切割shp文件里多边形的方法(将会在未来被弃用然后整合到更高级的接口里)

First, check the shp data and read the shp file (the grid clipper can not use the previous polygon clipper loaded shp data)

> 首先，读取shp文件(网格切片工具不能直接使用之前多边形切片工具读出来的shp文件格式)

```python
>>> field_df = ts.get_shp_fields(shp_file, encoding='utf-8')
>>> field_df
	plot_id
0	N1W1
1	N1W2
2	N1W3
3	N1W4
...	...
109	S4E5
110	S4E6
111	S4E7
>>> shp_dict = ts.read_shp(shp_file, name_field=0)  # name field here is to tell which column used as polygon id, either int or string "plot_id" works here
Shp fields: {'plot_id': 0}
[io][shp][proj] find ESRI projection file C:\OneDrive\Program\GitHub\EasyIDP.wiki\static\data\lotus_170525/roi/plots.prj, and successfully obtain projection ellipsoidal
>>> shp_dict['N4E5']
array([[ 368046.7194379 , 3955508.41467769],
       [ 368048.66482486, 3955508.83178027],
       [ 368049.07555947, 3955506.88002497],
       [ 368047.12062067, 3955506.46929024],
       [ 368046.7194379 , 3955508.41467769]])
```

Then crop this polygon by previous grids

> 然后用之前的网格去切这个多边形

```python
>>> out_dict = ts.crop_polygon_on_grids(shp_dict['N4E5'])
>>> out_dict
{'grid_x14_y4.tif': [array([[193.6730038 , 300.        ],
                            [300.        , 300.        ],
                            [300.        , 105.65779468],
                            [160.        , 136.        ],
                            [193.6730038 , 300.        ]])],
 'grid_x14_y5.tif': [array([[300.        ,  81.1509434 ],
                            [300.        ,   0.        ],
                            [193.6730038 ,   0.        ],
                            [214.        ,  99.        ],
                            [300.        ,  81.1509434 ]])],
 'grid_x15_y4.tif': [array([[  0.        , 105.65779468],
                            [  0.        , 300.        ],
                            [169.70188679, 300.        ],
                            [123.        ,  79.        ],
                            [  0.        , 105.65779468]])],
 'grid_x15_y5.tif': [array([[  0.        ,   0.        ],
                            [  0.        ,  81.1509434 ],
                            [179.        ,  44.        ],
                            [169.70188679,   0.        ],
                            [  0.        ,   0.        ]])]}
```

And this package also provide a function to visualize this result

> 这个软件包也提供了结果可视化的函数

```python
>>> ts.exam_crop_polygon_result(out_dict, tiff_folder=r'out/grid_clipper', show=True, 
                                save_name=r'out/crop_grid.png', dpi=96)
```
[[static/package-usage/clipper_grid_shp.png]]

And batch processing function for all polygons in shp file

> 以及批处理shp文件里的所有多边形函数

```python
>>> grid_df = ts.shp_dict_clip_grids(shp_dict)
>>> grid_df
	dict_key	grid_name	polygon_list
0	N1W1	grid_x1_y3.tif	[[[181.22727272727275, 300.0], [300.0, 300.0],...
1	N1W1	grid_x1_y4.tif	[[[300.0, 14.543396226415098], [300.0, 0.0], [...
2	N1W1	grid_x2_y3.tif	[[[0.0, 39.0], [0.0, 300.0], [68.8214285714285...
...	...	...	...
434	S4E7	grid_x17_y14.tif	[[[182.51785714285688, 300.0], [207.0606060606...
435	S4E7	grid_x17_y15.tif	[[[0.0, 38.86311787072282], [0.0, 300.0], [67....
436	S4E7	grid_x17_y16.tif	[[[0.0, 0.0], [0.0, 14.366037735849204], [67.9...
437 rows × 3 columns

# merge and sort by grid_name, using "grid_id" as key
>>> grid_tag = ts.dataframe_add_shp_tags(grid_df, field_df, 
                                         align_field='plot_id', 
                                         tag_field='plot_id')
>>> grid_tag
	grid_name	dict_key	polygon_list	tag
135	grid_x10_y1.tif	N3E1	[[[38.36363636363649, 300.0], [300.0, 300.0], ...	N3E1
327	grid_x10_y10.tif	S3W1	[[[253.41666666666652, 300.0], [300.0, 300.0],...	S3W1
331	grid_x10_y11.tif	S3W2	[[[300.0, 212.0], [300.0, 136.81818181818198],...	S3W2
...	...	...	...	...
124	grid_x9_y6.tif	N3W5	[[[300.0, 98.9132075471698], [300.0, 0.0], [23...	N3W5
127	grid_x9_y6.tif	N3W6	[[[297.90494296577936, 300.0], [300.0, 300.0],...	N3W6
128	grid_x9_y7.tif	N3W6	[[[300.0, 10.203703703703923], [300.0, 0.0], [...	N3W6
437 rows × 4 columns
```

And saving results to LabelMe readable json file

> 并且表结果保存为LabelMe可以读取的json文件

```python
>>> ts.save_jsons(grid_tag, json_folder='out/grid_clipper', minimize=False)
```

e.g. `grid_x5_y15.json`

[[static/package-usage/clipper_gird_labelme.png]]

```javascript
{
  "version": "4.5.6",
  "flags": {},
  "imagePath": "grid_x5_y15.tif",
  "imageHeight": 1000,
  "imageWidth": 1000,
  "imageData": null,
  "shapes": [
    {
      "label": "S1W5",
      "group_id": null,
      "shape_type": "polygon",
      "flags": {},
      "points": [
        [
          0.0,
          209.848484848485
        ],
        [
          0.0,
          300.0
        ],
        [
          23.303030303030255,
          300.0
        ],
        [
          4.0,
          209.0
        ],
        [
          0.0,
          209.848484848485
        ]
      ]
    },
    {
      "label": "S1E4",
      "group_id": null,
      "shape_type": "polygon",
      "flags": {},
      "points": [
        [
          300.0,
          125.13207547169804
        ],
        [
          300.0,
          0.0
        ],
        [
          43.23954372623575,
          0.0
        ],
        [
          79.0,
          171.0
        ],
        [
          300.0,
          125.13207547169804
        ]
      ]
    },
    {
      "label": "S1E5",
      "group_id": null,
      "shape_type": "polygon",
      "flags": {},
      "points": [
        [
          105.70833333333326,
          300.0
        ],
        [
          300.0,
          300.0
        ],
        [
          300.0,
          144.969696969697
        ],
        [
          83.0,
          191.0
        ],
        [
          105.70833333333326,
          300.0
        ]
      ]
    }
  ]
}
```

### 1.2.2 Transformer | 转换工具

This tool transforms the given ROI to the pixel coordinates on all raw images. Let's back using previous `N1W1` as example:

> 这个工具把给定的ROI多边形转换为所有原始图片上的像素坐标，用之前的`N1W1`做一个展示：

[[static/package-usage/clipper_polygon_lotus_sector.png]]

```python
>>> img_dict = geo2raw.get_img_coords_dict(p4d, plots['N1W1']-p4d.offset.np, 
                                           method='pmat')
>>> img_dict.keys()
dict_keys(['DJI_0177.JPG', 'DJI_0178.JPG', 'DJI_0179.JPG', 'DJI_0180.JPG', 'DJI_0181.JPG', 'DJI_0189.JPG', 'DJI_0190.JPG', 'DJI_0191.JPG', 'DJI_0198.JPG', 'DJI_0199.JPG', 'DJI_0200.JPG', 'DJI_0201.JPG', 'DJI_0209.JPG', 'DJI_0295.JPG', 'DJI_0296.JPG', 'DJI_0297.JPG', 'DJI_0298.JPG', 'DJI_0299.JPG', 'DJI_0300.JPG', 'DJI_0321.JPG', 'DJI_0322.JPG', 'DJI_0323.JPG', 'DJI_0324.JPG', 'DJI_0325.JPG', 'DJI_0326.JPG', 'DJI_0327.JPG', 'DJI_0328.JPG', 'DJI_0344.JPG', 'DJI_0345.JPG', 'DJI_0346.JPG', 'DJI_0347.JPG', 'DJI_0348.JPG', 'DJI_0349.JPG', 'DJI_0350.JPG', 'DJI_0368.JPG', 'DJI_0369.JPG'])
```

The `img_dict` records all the raw images contains the given polygon and `img_dict['img_names']` to obtain the coordinates.

> `img_dict`包含了给定多边形在所有原始图片上的像素坐标，用`img_dict['img_names']`来获取对应图片的像素坐标

The package also contains a visualization function to view the result

> 然后有一个快速的结果可视化函数：

```python
draw_polygon_on_img(param, img_name, img_coord, title=None, file_name=None, show=False, color='red', alpha=0.5, dpi=72):
```

* `title` is the figure_title in the previous image, can be generated by default
* `file_name` is saved img name, optional, can be generated automatically
* `show` is calling `plt.imshow()`, optional and suit for cmd mode

```python
>>> plot.draw_polygon_on_img(p4d, img_name='DJI_0198.JPG', img_coord=img_dict['DJI_0198.JPG'], title='demo', file_name='out/poly_trans.png', show=True, color='red', alpha=0.5, dpi=72)
```

[[static/package-usage/clipper_poly_trans.png]]

And a batch function to do all the results (please notice, the demo only has 5 raw images)

> 然后一个批处理函数来保存所有的结果(请注意，这个例子里只有5张原始图像)

```python
# filter out the only 5 demo raw images from results
>>> demo_raw_imgs = ['DJI_0197.JPG', 'DJI_0198.JPG', 'DJI_0199.JPG', 'DJI_0200.JPG', 'DJI_0201.JPG']
>>> img_dict_demo = {im: img_dict[im] for im in demo_raw_imgs if im in img_dict.keys()}
>>> img_dict_demo.keys()
dict_keys(['DJI_0198.JPG', 'DJI_0199.JPG', 'DJI_0200.JPG', 'DJI_0201.JPG'])

# then the batch function
>>> plot.draw_polygon_on_imgs(p4d, img_dict_demo, out_folder='out/poly_view', coord_prefix='N1W1')
```

[[static/package-usage/clipper_polygon_view_batch.png]]

## 1.3 Point Clouds | 点云

Assume you have read the instructions to know how to mark a polygon on point cloud directly [[Data-Preparation#1-save-to-txt-file--保存为TXT格式]], or using polygons in shp file directly.

> 假设已经读过了如何直接在点云上标多边形的指导手册[[Data-Preparation#1-save-to-txt-file--保存为TXT格式]]， 或者也可以选择直接用shp文件里面的多边形来作为输入

### 1.3.1 Clipper | 切块工具

Current version has not implemented point cloud operations, but another package `EasyPCP` developed by our lab can (now renamed to `EasyDCP` in latest release) be used temporary to do this work if urgent, remember to install several dependencies if you use this function (will be deprecated and implement to an advanced API in the future ):

> 目前的版本还没有整合点云操作，但是我们实验室的另一个包`EasyPCP`(最新版已改名为`EasyDCP`)可以被用来暂时性的解决这个紧急需求，但是记得需要按照下面的依赖包(未来会被弃用并整合到更高级的接口里)：

```
scipy>=1.3.1
open3d==0.10.0.0
plyfile==0.7
scikit-learn>=0.21.3
send2Trash==1.5.0
pyshp==2.1.0
```

And activate this point cloud processing function by:

> 然后用下面的方法激活点云编辑函数

```python
>>> import easypcp as pcp
```

And read point cloud *ply file:

> 然后读取点云ply文件

```python
>>> p4d.ply_file
'C:/OneDrive/Program/GitHub/EasyIDP.wiki/static/data/lotus_170525/lotus_170525_group1_densified_point_cloud.ply'
>>> pcd = pcp.read_ply(p4d.ply_file)
>>> pcd.points
std::vector<Eigen::Vector3d> with 6235713 elements.
```

Then make 3D polygon boundary and clip point clouds

> 然后制作3D多边形边界并切割点云

```python
# make boundary
>>> n1w1_bound = plots['N1E1'] - p4d.offset.np
>>> n1w1_bound
array([[-22.7025041 ,  16.61264302,  -0.35701447],
       [-20.75711635,  17.02973983,  -0.35701447],
       [-20.34638768,  15.07798313,  -0.35701447],
       [-22.30132726,  14.66725421,  -0.35701447],
       [-22.7025041 ,  16.61264302,  -0.35701447]])

# clip points
>>> n1w1_bound_pcp = pcp.pcd_tools.build_cut_boundary(n1w1_bound, (-100, 100))
>>> n1w1_clipped = n1w1_bound_pcp.crop_point_cloud(pcd)

>>> n1w1_clipped.points
std::vector<Eigen::Vector3d> with 15568 elements.
```

And can use `Open3D` packages to check or save clipped point cloud

> 然后可以用`Open3D`包来检查或者保存切割的点云

```python
>>> import open3d as o3d
>>> o3d.io.write_point_cloud('out/n1w1.ply', n1w1_clipped)
>>> o3d.visualization.draw_geometries([n1w1_clipped])
```

[[static/package-usage/pcd_clip_view.png]]

### 1.3.2 Transformer | 转换工具

The transformation of pcd 3D polygon is same to [[Package-Usage#122-transformer--转换工具]]

> 点云的3D多边形变换和[[Package-Usage#122-transformer--转换工具]]完全一致

## 1.4 Raw images transform | 原始图转换

Here is a simple example to show how to convert one polygon on raw image to another raw images

> 一个简单的例子来展示如何把一张原始图上的多边形转换对另外的原始图上

```python
>>> origin = 'DJI_0198.JPG'
>>> targets = ['DJI_0199.JPG', 'DJI_0200.JPG', 'DJI_0201.JPG']

>>> original_bound = img_dict_demo[origin].astype(int)
>>> original_bound
array([[2992, 2339],
       [2735, 2362],
       [2711, 2105],
       [2968, 2082],
       [2992, 2339]])
```

Here is the given polygon coordinates in image `DJI_0198.JPG`, and want to project this to another image `DJI_0201.JPG`.

> 首先在`DJI_0198.JPG`上给定一个多边形，然后想把这个多边形投影到另一张原始图上`DJI_0201.JPG`.

```python
>>> xu2, yu2 = raw2raw.get_another_photo_pixel(p4d, 
>>>                                            from_img_name=origin, 
>>>                                            to_img_name=targets[-1], 
>>>                                            xu=original_bound[:,0],
>>>                                            yu=original_bound[:,1])

>>> poly = np.concatenate([xu2[:,None], yu2[:,None]], axis=1)
>>> poly
array([[3801.90865595, 2717.08287794],
       [3554.0827761 , 2737.15634389],
       [3535.35981582, 2486.50306292],
       [3783.29476082, 2466.90955   ],
       [3801.90865595, 2717.08287794]])
```

This is the new polygon coordinates in another raw images. And a code to display this results

> 算出来的就是另一张原始图上的新多边形坐标，然后下面是展示结果的代码

```python
from skimage.io import imread
import matplotlib.patches as pts
from matplotlib.collections import PatchCollection

fig = plt.figure()

ax = fig.add_subplot(1,2,1)
ax.imshow(imread(p4d.img[origin].path))
ax.set_title(origin)
polygon = pts.Polygon(original_bound, True)
p = PatchCollection([polygon], alpha=0.6, facecolors='red')
ax.add_collection(p)
ax.set_axis_off()

ax = fig.add_subplot(1,2,2)
ax.imshow(imread(p4d.img[targets[-1]].path))
ax.set_title(targets[-1])
polygon = pts.Polygon(poly, True)
p = PatchCollection([polygon], alpha=0.6, facecolors='red')
ax.add_collection(p)
ax.set_axis_off()

plt.tight_layout()
plt.savefig('out/raw2raw.png')
plt.show()
```

[[static/package-usage/raw2raw.png]]

# 2. Advanced Usage | 进阶应用

Some codes in paper

## 2.1 Application

## 2.2 Application