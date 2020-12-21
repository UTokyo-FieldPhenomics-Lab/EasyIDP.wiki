**Contents | 目录**

- [1. SfM-MVS software outputs organization | 文件管理](#1-sfm-mvs-software-outputs-organization--文件管理)
- [2. Region of Interest (ROI) Marking | ROI标注](#2-region-of-interest-roi-marking--roi标注)
  - [2.1 Marking ROI on digital images | 普通相片标注](#21-marking-roi-on-digital-images--普通相片标注)
    - [1) Demo image | 示例图片](#1-demo-image--示例图片)
    - [2) Data annotation | 数据标注](#2-data-annotation--数据标注)
    - [3) Annotation reading | 标注读入](#3-annotation-reading--标注读入)
  - [2.2 Marking ROI on point cloud | 点云标注](#22-marking-roi-on-point-cloud--点云标注)
    - [1) Save to TXT file | 保存为TXT格式](#1-save-to-txt-file--保存为txt格式)
    - [2) Save to DXF file | 保存为DXF格式](#2-save-to-dxf-file--保存为dxf格式)
  - [2.3 Marking ROI on GIS maps | 地图标注](#23-marking-roi-on-gis-maps--地图标注)
    - [1) Add Polygons | 添加多边形](#1-add-polygons--添加多边形)
    - [2) Read shp file | 导入shp文件](#2-read-shp-file--导入shp文件)

# 1. SfM-MVS software outputs organization | 文件管理

The package natively supports using SfM-MVS software project file or folder directly. For better field data management of users, the package also accepts specify the path of required files once user putting those outputs into other folders.

>   目前这个软件包天然的支持原始的三维重建软件项目文件或文件夹的直接识别和导入，并且为了用户更好的数据管理，这个软件包也支持用户给定具体的文件路径，以便用户把三维重建的这些输出分门别类的归类到其他文件夹里面

**Pix4D**

<table>
<thead>
  <tr>
    <th>Default (默认)</th>
    <th>Specify (自定义)</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td valign="top">:page_facing_up:project_name_time.p4d<br />:file_folder:project_name_time<br />:wavy_dash::page_facing_up:project_name_time.log<br />:wavy_dash::file_folder:1_initial<br />:wavy_dash::wavy_dash::file_folder:images<br >:wavy_dash::wavy_dash::file_folder:params<br />:wavy_dash::file_folder:2_densification<br />:wavy_dash::wavy_dash::file_folder:3d_mesh<br />:wavy_dash::wavy_dash::file_folder:point_cloud<br />:wavy_dash::wavy_dash::wavy_dash::page_facing_up:project_name_time_densified_point_cloud.ply<br />:wavy_dash::wavy_dash::file_folder:project_data<br />:wavy_dash::file_folder:3_dsm_ortho<br />:wavy_dash::wavy_dash::file_folder:1_dsm<br />:wavy_dash::wavy_dash::wavy_dash::page_facing_up:project_name_time_dsm.tif<br />:wavy_dash::wavy_dash::file_folder:2_mosaic<br />:wavy_dash::wavy_dash::wavy_dash::page_facing_up:project_name_time_mosaic_group1.tif<br />:wavy_dash::file_folder:4_index<br /></td>
    <td valign="top">:file_folder:time<br />:wavy_dash::file_folder:images<br >:wavy_dash::file_folder:params<br />:wavy_dash::page_facing_up:project_name_time_densified_point_cloud.ply<br />:wavy_dash::page_facing_up:project_name_time_dsm.tif<br />:wavy_dash::page_facing_up:project_name_time_mosaic_group1.tif<br /></td>
  </tr>
</tbody>
</table>


# 2. Region of Interest (ROI) Marking | ROI标注

## 2.1 Marking ROI on digital images | 普通相片标注

The [LabelMe](https://github.com/wkentaro/labelme) is used to mark ROI on digital images, please refer to [releases](https://github.com/wkentaro/labelme/releases) to download the execuatable file.

> 使用[LabelMe](https://github.com/wkentaro/labelme)来进行普通照片的标注，请参考[releases](https://github.com/wkentaro/labelme/releases)来下载可执行的文件。

### 1) Demo image | 示例图片

Here is the domo image, and can be download <a href="https://github.com/HowcanoeWang/EasyIDP/wiki/static/data-preparation/labelme_demo_img.JPG" download="labelme_demo_img.JPG">raw image here</a>:

>   示例图片长这样，然后可以从这里<a href="https://github.com/HowcanoeWang/EasyIDP/wiki/static/data-preparation/labelme_demo_img.JPG" download="labelme_demo_img.JPG">下载原图</a>: 

[[static/data-preparation/labelme_demo_preview.png]]

### 2) Data annotation | 数据标注

Firstly, before marking, remember to **cancel** the option `Save with image data`, otherwise it will save full image data into final annotation json file and making the file size from 1kb to >5MB, unless you decide to share the annotation data without providing original image.

> 在标注之前，记得要先取消勾选`保存图像数据`这个选项,不然软件会把所有的图像数据转换成字符串保存到生成的json标注文件内，然后把文件大小从1kb膨胀到至少5MB以上(根据原始图像大小而定)，除非特地为了分享标注数据时免去共享原始图片。

[[static/data-preparation/labelme_cancel_save_img_data.png]]

Then follow the aninamtion below to mark key points of ROI
> 然后按照下面的动图来标注ROI的关键边界点

[[static/data-preparation/labelme_mark.gif]]

It will save a annotation json file like below:

> 之后软件会保存如下标注结果：

```json
{
  "version": "4.5.6",
  "flags": {},
  "shapes": [
    {
      "label": "1",
      "points": [
        [
          2447.239263803681,
          1369.325153374233
        ],
        [
          2469.9386503067485,
          1628.2208588957053
        ],
        [
          2730.0613496932515,
          1605.5214723926379
        ],
        [
          2703.0674846625766,
          1348.4662576687115
        ]
      ],
      "group_id": null,
      "shape_type": "polygon",
      "flags": {}
    }
  ],
  "imagePath": "labelme_demo_img.JPG",
  "imageData": null,
  "imageHeight": 3456,
  "imageWidth": 4608
}
```

The json file could be downloaded <a href="https://github.com/HowcanoeWang/EasyIDP/wiki/static/data-preparation/labelme_demo_img.json" download="labelme_demo_img.json">here</a>

> 生成的Json文件也可以从这里直接<a href="https://github.com/HowcanoeWang/EasyIDP/wiki/static/data-preparation/labelme_demo_img.json" download="labelme_demo_img.json">下载</a>

### 3) Annotation reading | 标注读入

Currently, the reading function hasn't been implemented into `easyric` package, it will be supported later in `easyidp` version, but users can using the following codes to read json file into python:

> 目前json数据的读取还没有整合到当前的`easyric`包里面，之后重构的`easyidp`版本会囊括，目前用户可以使用下面的代码来读取进python：

```python
import json
import numpy as np

def load_json(json_path):
    with open(json_path) as f:
        js = json.load(f)
        ground_poly = js['shapes'][0]['points']
        
    return np.asarray(ground_poly)

if __name__ == '__main__':
    json_file = 'labelme_demo_img.json'
    poly = load_json(json_file)
    print(poly)
```

It will give the following results, which read the vertex of ROI into python numpy ndarray.

> 上面的代码会返回如下的结果，即把ROI的顶点给读取为numpy的ndarray格式

```python
[[2447.2392638  1369.32515337]
 [2469.93865031 1628.2208589 ]
 [2730.06134969 1605.52147239]
 [2703.06748466 1348.46625767]]
```

Also, users can use any other software which can displace the coordinates where mouse hovered on, and recording the points directly in python codes, for the example below:

> 当然，用户也可以选取其他可以显示鼠标悬停坐标的软件，然后直接把坐标值记录在代码里，如下：

```python
import numpy as np

np.asarray([[1065, 1875], [...], [...], ])
```

[[static/data-preparation/gimp_coord.jpg]]


## 2.2 Marking ROI on point cloud | 点云标注

The open source software [CloudCompare](http://cloudcompare.org/) is used to mark ROI on point clouds based on point picking. There are two possible ways to do: a) save picked points to txt file; b) save picked points to dxf file (AutoCAD 3D). Users can also choosing other 3D software which can obtain the point coordinates, and saving `x,y,z` points to `*.txt` file, please refer **ROI reading** below for example, or produce standard 3D polyline `*.dxf` files.

> 一个开源的软件[CloudCompare](http://cloudcompare.org/)被用来标注点云的ROI。目前有两种可能的方式：把点保存为txt格式，或者保存为dxf格式(AutoCAD 3D)。用户也可以选择其他能够获取点坐标的3D软件，并且把点保存为`*.txt`文件(参考下面**ROI读取**部分)，或者生成标准的`*.dxf`文件格式。

### 1) Save to TXT file | 保存为TXT格式

**ROI marking | ROI标注**

The steps to getting a txt file is as follows, by using `pick several points` tools to pick points and saving only `x,y,z` to txt file.

> 下面的动图展示了获取txt文件的步骤，通过使用`多点选取`工具来选点并在保存时选择保存为`x,y,z`格式

[[static/data-preparation/cc_mark_txt.gif]]

**Attention**：it is recommend to make only one ROI in one TXT file which benefits for ROI management, unless you have advanced python data processing skills to deal with mixed ROIs in one TXT file.

> **注意**：建议每个ROI单独保存为一个TXT文件，这有助于后续的文件管理。除非用户有进阶的Python数据处理基础，能够处理所有的ROI混合在一个文件中的情况。

**ROI reading | ROI读取**

The produced TXT file looks like this, including 4 vertex by (x, y, z)

> 生成的TXT文件如下所示，包含了四个顶点的XYZ坐标

```
7.876980304718,-6.117620944977,-0.568696975708
8.262033462524,-8.053977966309,-0.585714340210
10.198881149292,-7.656465530396,-0.626638412476
9.816680908203,-5.730380535126,-0.562286376953
```

It can be loaded by Numpy directly:

> 上面的文件可以直接被numpy读取

```python
>>> test_data = np.loadtxt(r'picking_list.txt', delimiter=',')
>>> test_data
array([[ 7.8769803 , -6.11762094, -0.56869698],
       [ 8.26203346, -8.05397797, -0.58571434],
       [10.19888115, -7.65646553, -0.62663841],
       [ 9.81668091, -5.73038054, -0.56228638]])
```

However, the definition of polygon requires the first point should be the last points, so an extra step is required to making it an acceptable polygon shape

> 但是，根据多边形的定义，起始点和终止点应该是一样的，所以还需要以下额外的步骤，来使得上述符合多边形的定义：

```python
>>> poly_data = np.append(test_data, test_data[0,:][None,:], axis = 0)
>>> poly_data
array([[ 7.8769803 , -6.11762094, -0.56869698],
       [ 8.26203346, -8.05397797, -0.58571434],
       [10.19888115, -7.65646553, -0.62663841],
       [ 9.81668091, -5.73038054, -0.56228638],
       [ 7.8769803 , -6.11762094, -0.56869698]])
```

### 2) Save to DXF file | 保存为DXF格式

**ROI marking | ROI标注**

Compared with previous TXT method, the DXF file can be loaded directly by CloudCompare and other 3D softwares, **however**, currently there is a bug exists with CloudCompare, which is unable to produce a standard `*.dxf` file that python can read, we have reported this to the developer: https://github.com/CloudCompare/CloudCompare/issues/1373, this function will be provided later.

> 和上面的TXT方法比起来，大部分的3D软件都支持直接打开DXF文件，**但是**目前CloudCompare生成的`*.dxf`文件有一个错误，无法生成标准的DXF文件，我们已经将他提交给官方https://github.com/CloudCompare/CloudCompare/issues/1373 ，待官方修复后，后续会支持这一方式。

[[static/data-preparation/cc_mark_dxf.gif]]

**Attention**: You don't need to "close" the polyline, what the `easyidp` package requires is the vertex of polygon, the package will automatically generated a standard polygon when reading the dxf files

> **注意**：不需要闭合选区，只需要标注上及各顶点即可，`easyidp`这个包会自动的生成闭合多边形文件。

## 2.3 Marking ROI on GIS maps | 地图标注

The open source [QGIS](https://www.qgis.org/en/site) is used to make `*.shp` file of ROI on GIS maps, including DOM and DSM. Users can also select any other GIS software which produces standard `*.shp` file. The example map data can be downloaded from [here](https://github.com/HowcanoeWang/EasyIDP/releases/download/v0.1-alpha/lotus_170525.zip):

> 开源的[QGIS](https://www.qgis.org/en/site)软件被用来制作正射图和地形图标注的Shp文件。用户也可以使用其他可以生成标准Shp文件的GIS软件来达到这个目的。示例用的地图可以从[这里下载](https://github.com/HowcanoeWang/EasyIDP/releases/download/v0.1-alpha/lotus_170525.zip)。

Firstly, loading the maps into QGIS software:

### 1) Add Polygons | 添加多边形

> 首先，需要把地图载入进来

[[static/data-preparation/qgis_load_map.png]]

And activate `digitizing toolbar` in `view -> toolbars` if not activated

> 然后激活`数字化工具栏`如果之前没有激活的话(在`view -> toolbars`里)

[[static/data-preparation/qgis_activate_toolbar.png]]

Then clicking `new shapefile layer` in the `Data Source Manager Toolbar`, specify the shp file name and path, changing geometry type to `polygon` and projection system to `Project: xxx`, and add a text field called label (or delete original `id` if you want), press ok to finish.

> 然后点击`数据源管理工具`里面的`新形状文件图层`，指定shp文件的路径和文件名，把几何类型改为`多边形`，然后投影系统改为`跟随系统`(即刚刚导入的地图投影系统)，增加一个叫`label`的文字字段(也可以删掉之前自带的`id`字段)，点击确定。

[[static/data-preparation/qgis_init_shp.gif]]

Click `Toggle Editing` in the `Digitizing toolbar`, then click `add polygon feature` button, the mouse will change to scope symbol, clicking the vertex of roi, right click to close polygon, and type labels to finish.

> 点击`数字化工具栏`中的`切换编辑`按钮开启shp编辑模式，然后点击`增加多边形特征`按钮，鼠标此时会变成准星，然后点击ROI的几个定点后，用鼠标右键来结束编辑，并填上该roi的标签

[[static/data-preparation/qgis_add_roi.gif]]

Repeat previous steps until all ROI are marked.

> 重复以上步骤，直到地图中所有的ROI都被标上了

**Tips | 小技巧**

* **Move or duplicate ROI (移动或复制ROI)**
  
  Activate `Advanced digitizing toolbar` and `Attributes toolbar` in `view -> toolbars` if not activated

  > 激活`高级数字化工具栏`和`属性工具栏`如果之前没有激活的话(在`view -> toolbars`里)

  [[static/data-preparation/qgis_mv_roi.gif]]

  Keypoints: click `Select feature by area or single click` button in `Attributes toolbar`, and select target roi (its vertex will change to red cross after selection); click `copy and move feature` button in `advanced digitizing toolbar`, the dropdown column will switch between move and copy.

  > 关键点：点击`属性工具`里面的`用区域或单点选择形状`按钮，选中的形状的顶点会变成红叉；点击`高级数字化工具栏`里面的`复制和移动形状`按钮，旁边的下拉菜单提供移动和复制的转换

* **Make advanced shape ROI (制作特定形状的ROI)**

  Activate `Shape digitizing toolbar` in `view -> toolbars` and if not activated

  > 激活`形状数字化工具栏`如果之前没有激活的话(在`view -> toolbars`里)

  [[static/data-preparation/qgis_adv_roi.gif]]

  It provides advanced options for circular string, add circle, add ellipse, add rectangle, and add regular polygon.

  > 提供了创建更高级的圆弧、圆、椭圆、矩形(直角)和常规多边形的工具

### 2) Read shp file | 导入shp文件

Please refer [[using source codes]] before importing `easyric` packages

> 导入包之前，请参考如何使用源码([[using source codes]])

**Read shp to 2D coordinate | 读成2D坐标**

Read the data of `*.shp` directly, in this example, the `plots.shp` file using default projection system EPSG 4326 which default value is (latitude, longitude), and is different with DOM coordinate system (UTM 54N).

> 这部分直接读取`*.shp`文件里面的数据，在这个示例里，`plots.shp`用的是默认的经纬度坐标系统，和地图用的UTM 54N坐标系并不一致

```python
>>> from easyric.io import shp

>>> plot = shp.read_shp2d(r'roi/plots.shp')
[io][shp][fields] Shp fields: {'plot_id': 0}
[io][shp][proj] find ESRI projection file roi/plots.prj, and successfully obtain projection ellipsoidal
>>> plot.keys()
dict_keys(['N1W1', 'N1W2', 'N1W3', ... , 'S4E5', 'S4E6', 'S4E7'])
>>> plot['N1W2']
array([[ 35.73473289, 139.54053488],
       [ 35.73473691, 139.54055632],
       [ 35.73471937, 139.54056118],
       [ 35.73471541, 139.54053963],
       [ 35.73473289, 139.54053488]])
```

**Read shp to 3D coordinate | 读成3D坐标**

The shp file only provides 2D coordinates, while 3D geography coordinates is needed for further calculation. The DSM can provides the height value. And the 3D coordinates can be obtained by combining shp and DSM file together. For more details about this, please refer to [[package usage]] and [[easyric.io#read-shp3d]]

> shp文件仅仅能提供二维坐标，但是三维的地理空间坐标在后续的计算中也是很有用的。而DSM恰好可以提供高度值，因此整合两个文件到一起获取三维坐标是可行的。更详细的信息，可以参考[[package usage]]和[[easyric.io#read-shp3d]]。

```python
>>> from easyric.objects import Pix4D

# init the Pix4D projects
>>> project_path = r"."
>>> project_name = "hasu_tanashi_20170525_Ins1RGB_30m"
>>> raw_img_folder=f"{project_path}/photos"
>>> param_folder = f"{project_path}/params"
>>> shp_file = r"roi/plots.shp"

>>> p4d = Pix4D(project_path=project_path, raw_img_path=raw_img_folder,  project_name=project_name, param_folder=param_folder)

>>> plots = p4d.read_shp3d(shp_path=shp_file, get_z_by='all', shp_proj=pyproj.CRS.from_epsg(4326))

# change to shp coordinates (latitude, longitude) to GIS map coordinates (UTM 54N)
>>> print(plots['N1E1'])
array([[ 368020.2974959 , 3955511.61264302, 97.56272272],
       [ 368022.24288365, 3955512.02973983, 97.56272272],
       [ 368022.65361232, 3955510.07798313, 97.56272272],
       [ 368020.69867274, 3955509.66725421, 97.56272272],
       [ 368020.2974959 , 3955511.61264302, 97.56272272]]
```