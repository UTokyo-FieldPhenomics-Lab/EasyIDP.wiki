**Contents | 目录**

- [1. SfM-MVS software outputs organization | 文件管理](#1-sfm-mvs-software-outputs-organization--文件管理)
- [2. Region of Interest (ROI) Marking | ROI标注](#2-region-of-interest-roi-marking--roi标注)
  - [2.1 Marking ROI on digital images | 普通相片标注](#21-marking-roi-on-digital-images--普通相片标注)
    - [1) Demo image | 示例图片](#1-demo-image--示例图片)
    - [2) Data annotation | 数据标注](#2-data-annotation--数据标注)
    - [3) Annotation reading | 标注读入](#3-annotation-reading--标注读入)
  - [2.2 Marking ROI on point cloud | 点云标注](#22-marking-roi-on-point-cloud--点云标注)
    - [1) Save to TXT file | 保存为TXT格式](#1-save-to-txt-file--保存为txt格式)
    - [2) Save to DXF file | 保存为DXF格式**](#2-save-to-dxf-file--保存为dxf格式)
  - [2.3 Marking ROI on GIS maps | 地图标注](#23-marking-roi-on-gis-maps--地图标注)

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

> 目前json数据的读取还没有整合到当前的`easyric`包里面，之后重构的`easyidp`版本会囊括，目前用户可以使用下面的代码来读取近python：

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


## 2.2 Marking ROI on point cloud | 点云标注

The open source software [CloudCompare](http://cloudcompare.org/) is used to mark ROI on point clouds based on point picking. There are two possible ways to do: a) save picked points to txt file; b) save picked points to dxf file (AutoCAD 3D).


> 一个开源的软件[CloudCompare](http://cloudcompare.org/)被用来标注点云的ROI。目前有两种可能的方式：把点保存为txt格式，或者保存为dxf格式(AutoCAD 3D)。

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

### 2) Save to DXF file | 保存为DXF格式**

**ROI marking | ROI标注**

Compared with previous TXT method, the DXF file can be loaded directly by CloudCompare and other 3D softwares, **however**, currently there is a bug exists with Python `ezdxf` package, which is unable to load CloudCompare produced `*.dxf` file, we have reported this to the developer: https://github.com/mozman/ezdxf/issues/278, this function will be provided later.

> 和上面的TXT方法比起来，大部分的3D软件都支持直接打开DXF文件，**但是**目前Python的`exdxf`库有一个bug，无法识别CloudCompare生成的`*.dxf`文件，我们已经将他提交给官方，后续会支持这一方式。

[[static/data-preparation/cc_mark_dxf.gif]]

## 2.3 Marking ROI on GIS maps | 地图标注

