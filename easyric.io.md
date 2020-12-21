**Contents | 目录**

<!-- no toc -->
- [Description | 说明](#tutorial--教程)
- [References | 参考](#references--参考)
  - [geotiff](#geotiff)
    - [def get_header()](#get-header)
    - [def get_imarray()](#get-imarray)
    - [def point_query()](#point-query)
    - [def mean_values()](#mean-values)
    - [def min_values()](#min-values)
    - [def geo2pixel()](#geo2pixel)
    - [def pixel2geo()](#pixel2geo)
    - [def imarray_clip()](#imarray-clip)
    - [def clip_roi()](#clip-roi)
  - [json](#json)
    - [class MyEncoder()](#myencoder)
      - [def default()](#default)
    - [def dict2json()](#dict2json)
  - [pcd](#pcd)
    - [def read_ply()](#read-ply)
  - [pix4d](#pix4d)
    - [def read_xyz()](#read-xyz)
    - [def read_pmat()](#read-pmat)
    - [def read_cicp()](#read-cicp)
    - [def read_ccp()](#read-ccp)
  - [plot](#plot)
    - [def draw_polygon_on_img()](#draw-polygon-on-img)
    - [def draw_polygon_on_imgs()](#draw-polygon-on-imgs)
  - [shp](#shp)
    - [def read_proj()](#read-proj)
    - [def read_shp2d()](#read-shp2d)
    - [def read_shp3d()](#read-shp3d)

# Description | 说明

Current is just a simple temporary document for the deprecated package `easyric`, the rebuild version `easyridp` is on the way. For the example codes to use this package, please check [[package usage]]

> 目前该文档只是被弃用的包`easyric`的一个临时简易文档，重构的`easyidp`包正在开发中。关于使用这个包的一些示例代码，请参考[[package usage]] (包使用方法)

# References | 参考

## geotiff

* **def** get_header(*geotiff_path*)<a name='get-header'></a>

  a function to get the geotiff meta information.

  > 一个用来获取geotiff的头部信息的函数  
  > geotiffからメタ情報を取得する関数


  ```python
  Parameters
  ----------
  geotiff_path: str
    # the path string of target splitting geotiff file
    e.g. 'C:/path/to/geotiff.tif'

  Returns
  -------
  header: dict
    # a dictionary contains keys of geotiff meta data. 
    e.g. {'width': None, 'length': None, 'scale': None, 'tie_point': None, 'nodata': None, 'proj': None}
  ```

* **def** get_imarray(*geotiff_path, geo_head=None*)<a name='get-imarray'></a>

  a function to get geotiff image RGB matrix

  > 一个用来获取geotiff影像RGB矩阵的函数  
  > geotiffからRGB行列情報を取得する関数

  ```python
  Parameters
  ----------
  geotiff_path: str
    # the path string of target splitting geotiff file
    e.g. = 'C:/path/to/geotiff.tif'
  geo_head: dict [optional]
    # once the geo_head has been readed before, using this to specify 
    # the outputs of get_header() to avoid read it again. 
    # If giving None, it will using get_header to read again.
    e.g. header = get_header('C:/path/to/geotiff.tif')

  Returns
  -------
  data: np.ndarray
    # the numpy matrix with shape of (height, width, dimention) to 
    # represents the RGB image data
    e.g. >>> data.shape
         (10876, 4578, 3)
         >>> data[0,0,:]
         array([255, 255, 0])
  ```

* **def** point_query(*geotiff, point_hv, geo_head=None*<a name='point-query'></a>

  A function to get the point value of given point or points coordinate (in geo) or (in pixel when `type(geotiff)==np.ndarray adn type(geo_head)==None`)

  > 一个用来获取给定点值的函数，坐标可以是地理坐标值，或者当geotiff类型为np.ndarray(给定了具体的图像矩阵)并且没有指定geo_head时，可以为像素坐标
  
  **Warning**: Current version the parameters and control are in the mess and will be rebuilt in the latest version.

  > **警告**：目前的版本的参数和控制流极易引起混乱，在下个版本中会重构

  ```python
  Parameters
  ----------
  geotiff: str | np.ndarray
    # the path of geotiff(dsm only) file
    # or
    # the ndarray of readed geotiff file (avoid read every time in for loops)
  point_hv: tuple | np.ndarray | list
    # can be following three types
    # 1. one point tuple (not recommended)
        :input:  (34.57, 45.62)
        :return: float, value
    # 2. 2d numpy array
        :input:  np.asarray([[34.57, 45.62],[35.57, 46.62]])
        :return: np.array, 1d
    # 3. list of 2d numpy arrays
        a = np.asarray([[34.57, 45.62],[35.57, 46.62]])
        b = np.asarray([[36.57, 47.62],[38.57, 48.62]])
        :input:  p_list = [a, b]
        :return: list, contains np.1darray of each
  geo_head: str | np.ndarray
    # the geotiff head of reading geotiff, default is None
        if geotiff is string:  # give a geotiff path
            geo_head = None -> read header from geotiff_path
            geo_head = Given -> do nothing
        if geotiff is ndarray: # give a geotiff image data directly
            geo_head = None -> point_hv is pixel_coordinate
            geo_head = Given -> use geo2pixel to convert point_hv from geo_coordinate to pixel_coordinate

  Returns
  -------
  height_values: float | np.ndarray | list
    # depends on the input variable :point_hv:
  ```

* **def** mean_values(*geotiff_path, polygon='all', geo_head=None*)<a name='mean-values'></a>

  A function to calculate the mean value (e.g. mean height in DSM) within a given polygon

  > 一个用来计算给定多边形内部平均值(如DSM的平均高度)的函数

  **Warning**: Current version the parameters and control are in the mess and will rebuild in the latest version.

  > **警告**：目前的版本的参数和控制流极易引起混乱，在下个版本中会重构

  ```python
  Parameters
  ----------
  geotiff_path: str
    # the path string of target splitting geotiff file
    e.g. 'C:/path/to/geotiff.tif'
  polygon: str | np.ndarray | list
    # the given polygon to calculate the mean values
    if is str and == 'all': 
        # calculate the mean of full maps
        return: float
    if is np.ndarray:
        # The ndarray should be the vertex of polygon
        return float
    if is list, and element is np.ndarray:
        # the list that contains many polygons
        return [float1, float2, ...]
  geo_head: dict [optional]
    # once the geo_head has been readed before, using this to specify 
    # the outputs of get_header() to avoid read it again. 
    # If giving None, it will using get_header to read again.
    e.g. header = get_header('C:/path/to/geotiff.tif')

  Returns
  -------
  z_mean: float | list
    # depends on the input type of parameter polygon
  ```

* **def** min_values(*geotiff_path, polygon='all', geo_head=None*)<a name='min-values'></a>

  A function to calculate the minimum values in given polygon range. If parameter `polygon='all'`, then calculate the minimum value of whole map.

  > 一个用来计算给定多边形区域内最小值的函数，如果polygon参数给的是`polygon='all'`，那么就计算整张地图的最小值

  ```python
  Parameters
  ----------
  geotiff_path: str
    # the path string of target splitting geotiff file
    e.g. 'C:/path/to/geotiff.tif'
  polygon: str | np.ndarray | list
    # the given polygon to calculate the mean values
    if is str and == 'all': 
        # calculate the mean of full maps
        return: float
    if is np.ndarray:
        # The ndarray should be the vertex of polygon
        return float
    if is list, and element is np.ndarray:
        # the list that contains many polygons
        return [float1, float2, ...]
  geo_head: dict [optional]
    # once the geo_head has been readed before, using this to specify 
    # the outputs of get_header() to avoid read it again. 
    # If giving None, it will using get_header to read again.
    e.g. header = get_header('C:/path/to/geotiff.tif')

  Returns
  -------
  z_min: float | list
  # depends on the input type of parameter polygon
  ```

* **def** geo2pixel(*points_hv, geo_head*)<a name='geo2pixel'></a>

  Convert 3D geo coordinate to geotiff pixel coordinate (horizontal, vertical), please also check [[easyric.caas_lite#geo2pixel]]

  > 把地理空间的三维坐标转换为地图影像上面的2D像素坐标(水平像素，垂直像素)，另外也可以参见[[easyric.caas_lite#geo2pixel]]

  ```python
  Parameters
  ----------
  points_hv: np.array
    # numpy nx3 array, [x, y, z] points or nx2 array [x, y]
    e.g. np.array[[x1, y1, z1],
                  [x2, y2, z2],
                  ...
                  [xn, yn, zn]]
  geo_head: dict
    # the geotiff head dictionary from io.geotiff.get_header() function

  Returns
  -------
  pixel: np.ndarray(dtype=int)
    # The ndarray pixel position of these points (horizontal, vertical)
    #   Please note: gis coordinate, horizontal is x axis, vertical is y axis, origin at left upper
    #   To clip image ndarray, the first columns is vertical pixel (along height),
    #       then second columns is horizontal pixel number (along width),
    #       the third columns is 3 or 4 bands (RGB, alpha),
    #       the x and y is reversed compared with gis coordinates.
    #       This function has already do this reverse, so that you can use the output directly.
    e.g. np.array[[h1, v1],
                  [h2, v2],
                  ...
                  [hn, vn]]

  Examples
  --------
  >>> geo_head = easyric.io.geotiff.get_header('dom_path.tiff')
  >>> gis_coord = np.asarray([(x1, y1), ..., (xn, yn)])  # x is horizonal, y is vertical
  >>> photo_ndarray = skimage.io.imread('img_path.jpg')
  (h, w, 4) ndarray  # please note the axes differences
  >>> pixel_coord = geo2pixel(gis_coord, geo_head)
  (horizontal, vertical) ndarray
  # then you can used the outputs with reverse 0 and 1 axis
  >>> region_of_interest = photo_ndarray[pixel_coord[:,1], pixel_coord[:,0], 0:3]
  ```

* **def** pixel2geo(*points_hv, geo_head*)<a name='pixel2geo'></a>

  convert geotiff pixel coordinate (horizontal, vertical) to 3D geo coordinate (x, y, z), please refer [[easyric.io#geo2pixel]] for more detailed explanation of parameters, and also check [[easyric.caas_lite#pixel2geo]]

  > 把地图影像上面的像素坐标(水平，垂直)转换为三维地理空间坐标(x, y, z)，请参考[[easyric.io#geo2pixel]]来获取更多参数的信息，同类函数也存在于[[easyric.caas_lite#pixel2geo]]

  ```python
  Parameters
  ----------
  points_hv: np.ndarray
    # numpy nx2 array, [horizontal, vertical] points
    e.g. np.array[[h1, v1],
                  [h2, v2],
                  ...
                  [hn, vn]]
  geo_head: dict
    # the geotiff head dictionary from io.geotiff.get_header() function

  Returns
  -------
  gis_geo: np.ndarray
    # The ndarray 3D geo position of these points
    e.g. np.array[[x1, y1, z1],
                  [x2, y2, z2],
                  ...
                  [xn, yn, zn]]
  ```

* **def** imarray_clip(*imarray, polygon_hv*)<a name='imarray-clip'></a>

  clip a given ndarray image by given polygon pixel positions

  > 通过给定多边形区域的像素坐标，来从地图中裁剪对应的区域

  **Warning**: Current version needs to load full maps into memory and then cut, which is not suitable for huge geotiff data. It has already been updated to pixel by pixel searching [[easyric.caas_lite]], will be released in the future version.

  > 目前的版本需要把地图的所有数据都加载到内存之后才能进行裁剪操作，目前已经在[[easyric.caas_lite]]中实现了像素到像素的局部读取，将会在之后放出

  ```python
  Parameters
  ----------
  imarray: np.ndarray
    # the image data to be clipped
    e.g. img_data = get_imarray('C:/path/to/geotiff.tif')
  polygon: np.ndarray
    # pixel position of boundary point, (horizontal, vertical) which reverted the imarray axis 0 to 1
    e.g. np.array[[h1, v1],
                  [h2, v2],
                  ...
                  [hn, vn]]

  Returns
  -------
  imarray_out: np.ndarray
    # the image matrix data
  
  roi_offset: np.ndarray
    # the offset (left top corner) of clipped sectors in original maps
    e.g. np.array([h_offset, v_offset])
  ```

* **def** clip_roi(*roi_polygon_hv, geotiff, is_geo=False, geo_head=None*)<a name='clip-roi'></a>

  An advanced wrapper for previous `imarray_clip()`, can be used directly on GIS maps. 

  > 一个用来直接处理GIS地图的高级封装，基于前面的`imarray_clip()`函数。
  
  **Warning**: If you have several polygons to processing, please processing a list contains those polygons, rather than using for loops outside this function. (as mentioned in `imarray_clip()` it will read full maps each time). But it will be fixed in the future version
  
  > **注意**：如果需要批量处理一些多边形，请把这些多边形放到一个`list`里直接传入，他会自动迭代处理，而不是写一个for循环来反复调用这个函数(在`imarray_clip()`中提到，每次裁剪都会调取一整张图片，循环调用会带来不必要的性能开销)。但是在新版本中会修复这个问题。

  ```python
  Parameters
  ----------
  roi_polygon_hv: np.ndarray | list
    # please do not use "for loops" outside to iterate a list of polygon, for example:
    e.g. >>> polygon_list= [poly1, poly2, ...]
         # the not properate usage:
         >>> for poly in polgon_list:
         >>> ... clip_roi(poly, dsm_path, ...)
         # the recommended usage:
         >>> clip_roi(polygon_list, dsm_path, ...)
  geotiff: str | np.ndarray
    # string of geotiff file path or read geotiff image data
  is_geo: bool [optional]
    # the unit of polygon numpy
    #   False = 2D pixel coordinate of DOM/DSM
    #   True  = 3D Geo coordinate
  geo_head: dict [optional]
    # the geotiff head dictionary from io.geotiff.get_header() function

  Returns
  -------
  imarrays: list
    # the list contains imarray of imarry_clip
    e.g. [imarray1, imarray2, ...]
  offsets: list
    # the list contains offset of imarry_clip
    e.g. [offset1, offset2, ...]

  ```
## json

* **class** MyEncoder(json.JSONEncoder)<a name='myencoder'></a>

  A class inhert from `json.JSONEncoder` to save numpy type to json type, used for `dict2json()` function. Please refer to: https://stackoverflow.com/questions/27050108/convert-numpy-type-to-python for more detail

  > 一个继承了`json.JSONEncoder`把numpy格式转换为json格式的类，用于`dict2json`函数，更多细节请参考https://stackoverflow.com/questions/27050108/convert-numpy-type-to-python

  * **def** default(*self, obj*)<a name='default'></a>
  
    Inhert from `json.JSONEncoder.default()` to adjust numpy type

    > 从`json.JSONEncoder.default()`里继承，用来处理numpy类型

* **def** dict2json(*given_dict, json_path*)<a name='dict2json'></a>

  A function to transform python `dict` type to json file.

  > 一个把python的字典类型转换为json文件的函数

  ```python
  Parameters
  ----------
  given_json: dict
    # the dict to save to json
    e.g. given_dict = {'a':1, 'b':2}
  json_path: str
    # the json path and file name
    e.g. 'C:/path/to/json/file.json'

  Returns
  -------
  None
  ``` 

## pcd

This part is from [EasyDCP](https://github.com/oceam/3Dphenotyping) project in our lab, will be integrated fully in this package in the future

> 这个部分源于我们实验室的另一个项目[EasyDCP](https://github.com/oceam/3Dphenotyping)，未来也会全部整合到这个项目里

* **def** read_ply(*file_path, unit='m'*)<a name='read-ply'></a>

  A function to read point cloud `*.ply` file

  > 一个用来读取点云`*.ply`文件的函数

  ```python
  Parameters
  ----------
  file_path: str
    # the file path of *.ply file
    e.g. 'C:/path/to/ply/file.ply'
  unit: str in ['m', 'dm', 'cm', 'mm', 'km'] 
    # the unit of ply points, then the point clouds will be transfered to unit m

  Returns
  -------
  pcd: open3d.geometry.PointCloud
    # the point cloud data of Open3D library
  ```

## pix4d

* **def** read_xyz(*xyz_path*)<a name='read-xyz'></a>

  read pix4d file `project_offset.xyz` in `params` folder

  > 读取Pix4D里`params`文件夹内`project_offset.xyz`

  ```python
  Parameters
  ----------
  xyz_path: str
    # the file path of project_offset.xyz file
    e.g. 'C:/path/to/project_offset.xyz'

  Returns
  -------
  x, y, z: float
  ```

  project_offset.xyz:
  ```
  368043.000 3955495.000 98.000
  ```

* **def** read_pmat(*pmat_path*)<a name='read-pmat'></a>

  read pix4d file `project_pmatrix.txt` in `params` folder, the file definition please refer to [Pix4D Manual](https://support.pix4d.com/hc/en-us/articles/202977149-What-does-the-Output-Params-Folder-contain#label12)

  > 读取Pix4D里`params`文件夹内`project_pmatrix.txt`，请参考[Pix4D官方文档](https://support.pix4d.com/hc/en-us/articles/202977149-What-does-the-Output-Params-Folder-contain#label12)

  ```python
  Parameters
  ----------
  pmat_path: str
    # the file path of project_pmatrix.txt file
    e.g. 'C:/path/to/project_pmatrix.txt'

  Returns
  -------
  pmat_dict: dict
    e.g. {"DJI_0000.JPG": np.ndarray(3x4), 
          ... ,
          "DJI_9999.JPG": np.ndarray(3x4)}
  ```

  project_pmatrix.txt
  ```
  DJI_0151.JPG -3900.835465 -771.187573 -2254.301769 -25519.612614 -758.092843 3858.845405 -1762.488944 76182.279117 -0.008859 -0.012530 -0.999882 30.560776 
  DJI_0152.JPG -3898.074819 -807.590940 -2246.315570 -26380.745003 -791.530925 3848.466171 -1770.465143 75646.224561 -0.010314 -0.014991 -0.999834 30.421601 
  ...
  DJI_0421.JPG -3896.789708 -874.314971 -2223.449429 -28743.247892 -869.620163 3835.221729 -1762.553533 94529.138524 -0.016085 -0.014467 -0.999766 29.361322 
  ```

* **def** read_cicp(*cicp_path*)<a name='read-cicp'></a>

  Read `project_pix4d_calibrated_internal_camera_parameters.cam` file in `params` folder, please refer to [Pix4D Manual](https://support.pix4d.com/hc/en-us/articles/202977149-What-does-the-Output-Params-Folder-contain#label11)

  > 读取Pix4D里`params`文件夹内`project_pix4d_calibrated_internal_camera_parameters.cam`，请参考[Pix4D官方文档](https://support.pix4d.com/hc/en-us/articles/202977149-What-does-the-Output-Params-Folder-contain#label11)

  ```python
  Parameters
  ----------
  cicp_path: str
    # the file path of project_pix4d_calibrated_internal_camera_parameters.cam file
    e.g. 'C:/path/to/project_pix4d_calibrated_internal_camera_parameters.cam'

  Returns
  -------
  cam_dict: dict
    e.g. cam_dict.keys() = ['F', 'Px', 'Py', 'K1', 'K2', 'K3', 'T1', 'T2']

  ```

  project_pix4d_calibrated_internal_camera_parameters.cam:
  ```
  Pix4D camera calibration file 0
  #Focal Length mm assuming a sensor width of 17.49998592000000030566x13.12498944000000200560mm
  F 15.00522620622411729130
  #Principal Point mm
  Px 8.72818104606089661957
  Py 6.53456239409499151094
  #Symmetrical Lens Distortion Coeffs
  K1 0.01472372304916744548
  K2 -0.00375272264438717123
  K3 0.00058221616164439523
  #Tangential Lens Distortion Coeffs
  T1 0.00129959611975805447
  T2 0.00269733572188506814
  ```

* **def** read_ccp(*ccp_path*)<a name='read-ccp'></a>

  Read `project_calibrated_camera_parameters.txt` file in `params` folder, please refer to [Pix4D Manual](https://support.pix4d.com/hc/en-us/articles/202977149-What-does-the-Output-Params-Folder-contain#label2)

  > 读取Pix4D里`params`文件夹内`project_calibrated_camera_parameters.txt`，请参考[Pix4D官方文档](https://support.pix4d.com/hc/en-us/articles/202977149-What-does-the-Output-Params-Folder-contain#label2)

  ```python
  Parameters
  ----------
  ccp_path: str
    # the file path of project_calibrated_camera_parameters.txt file
    e.g. 'C:/path/to/project_calibrated_camera_parameters.txt'

  Returns
  -------
  img_configs: dict
    e.g. img_configs['DJI_0151.JPG']['w', 'h', 'cam_matrix', 'rad_distort', 'tan_distort', 'cam_pos', 'cam_rot']

  ```
  
  project_calibrated_camera_parameters.txt:

  ```
  fileName imageWidth imageHeight 
  camera matrix K [3x3]
  radial distortion [3x1]
  tangential distortion [2x1]
  camera position t [3x1]
  camera rotation R [3x3]
  camera model m = K [R|-Rt] X

  DJI_0151.JPG 4608 3456
  3951.09359941020647966070 0 2298.25660684009335454903
  0 3951.09359941020647966070 1720.64501363837189273909
  0 0 1
  0.01472372304916744548 -0.00375272264438717123 0.00058221616164439523
  0.00129959611975805447 0.00269733572188506814
  -22.40854796605943377585 -10.03643947271011072075 30.88868772761996339682
  -0.98212693242670467964 -0.18789477982389701793 0.01105623430649763615
  -0.18801119241312452823 0.98210923259865912094 -0.01064174665494032647
  -0.00885890114551365557 -0.01253024179344220355 -0.99988224952295856607

  DJI_0152.JPG ...
  ```

## plot

* **def** draw_polygon_on_img(*param, img_name, img_coord, img_correct=None, title=None, file_name=None, show=False, color='red', alpha=0.5, dpi=72*)<a name='draw-polygon-on-img'></a>

  A function to draw the polygon on one raw image, the result image looks like:

  > 一个在一张给定原始图上画多边形的函数，如下图所示

  [[static/easyric.io/lotus_draw_img.png]]

  ```python
  Parameters
  ----------
  param: easyric.object.Pix4D
    # this package defined pix4d object, 
    #   it contains several parameters read before, 
    #   including DOM, DSM, camera parameters, etc.
    e.g. >>> project_path = r"."
          >>> project_name = "hasu_tanashi_20170525_Ins1RGB_30m"
          >>> raw_img_folder=f"{project_path}/photos"
          >>> param_folder = f"{project_path}/params"
          >>> shp_file = r"roi/plots.shp"

          >>> p4d = Pix4D(project_path=project_path,
                          raw_img_path=raw_img_folder, 
                          project_name=project_name,
                          param_folder=param_folder)

          >>> draw_polygon_on_img(param=p4d, ...)
  img_name: str
    # the image name of raw images, where drawing polygon
    e.g. 'DJI_0198.JPG'
  img_coord: np.ndarray
    # the polygon vertex coordinates, unit is pixel
    e.g. np.array[[h1, v1],
                  [h2, v2],
                  ...
                  [hn, vn]]
  img_correct: None | bool
    # where correct the polygon coordinate by camera lens distortion, 
    #   default is None, means no correction. 
    #   Giving anything else will do correction, e.g. True
  title: str
    # the title displayed in the output image
    e.g. 'Reprojection lotus_DJI_0189 on [DJI_0198.JPG]'
  file_name: None | str
    # the output image file name and dir
    #  if None, will not save to file
    e.g. 'C:/path/to/save/output.png'
  show: bool
    # where pop up a window to show the result 
    #   (e.g. just for a quick check), 
    #   default is False no popup window
  color: str
    # the python color string for polygon color, 
    e.g. color = 'green'
  alpha: float
    # the transpancy of polygon, ranges from 0-1
  dpi: int
    # the dpi of output image.

  Returns
  -------
  None
  ```

* **def** draw_polygon_on_imgs(*param, img_coord_dict, out_folder, coord_prefix, img_correct_dict=None, color='red', alpha=0.5, dpi=72*)<a name='draw-polygon-on-imgs'></a>

  An advanced wrapper of previous `draw_polygon_on_img`, and batch processing for a group of polygons.

  > 一个对之前`draw_polygon_on_img`函数的高级封装，可以批处理规定的一组多边形

  ```python
  Parameters
  ----------
  param: easyric.object.Pix4D
    # this package defined pix4d object, 
    #   it contains several parameters read before, 
    #   including DOM, DSM, camera parameters, etc.
    #   check def draw_polygon_on_img() for more details
  img_coord_dict: dict
    # a dictionay contails polygon coordinates, 
    #   the dict key is raw image file namw
    e.g. img_coord_dict = {
              'DJI_0198.JPG': 
              np.array[[h1, v1],
                       [h2, v2],
                       ...
                       [hn, vn]]}
  out_folder: str
    # the folder path to save those output images
    e.g. 'C:/path/to/save/images'
  coord_prefix: str
    # the prefix of image file to distinguish with other calculation
    #   e.g. coord_prefix = 'test'
    #        the results for "DJI_0198.JPG" will get
    #        test_DJI_0198.JPG.png
  img_correct_dict: dict
    # a dictionary to specify whether do image correction, the keys should be the image name

  # other params please refer previous 
  # def draw_polygon_on_img()

  Returns
  -------
  None
  ```

## shp

* **def** read_proj(*prj_path*)<a name='read-proj'></a>

  A function to obtain the geography projection coordinate of `*.shp` file (recorded in `*.prj` file).

  > 一个读取`*.shp`文件对应的地理投影坐标的函数(记录在`*.prj`文件里)

  ```python
  Parameters
  ----------
  prj_path: str
    # the file path of *.prj file with shp.
    e.g. 'C:/path/to/shp/plot.prj'

  Returns
  -------
  proj: pyproj.CRS
    # the python projection coordinate class from pyproj package
  ```

* **def** read_shp2d(*shp_path, shp_proj=None, geotiff_proj=None, name_field=None, encoding='utf-8'*)<a name='read-shp2d'></a>

  A function to read 2D coordinate data in shp file directly.

  > 一个可以把shp文件直接读成2D坐标数据的函数

  ```python
  Parameters
  ----------
  shp_path: str
    # the file path of *.shp file.
    e.g. 'C:/path/to/shp/plot.shp'
  shp_proj: None | pyproj.CRS
    # the projection coordinate of shp file if you can specify. 
    #   default is None, the package will automatically 
    #   identy the CRS from .prj file
    e.g. shp_proj=pyproj.CRS.from_epsg(4326)
  geotiff_proj: None | pyproj.CRS
    # the projection coordinate of DOM or DSM file if you can specify
    #   default is None, the package will automatically 
    #   identy the CRS from DOM or DSM meta data
    e.g. shp_proj=pyproj.CRS.from_epsg(4326)
  name_field: None | int | str
    # which column of shp data using as the key of output dict
    #   the default is the first column
    #   users can specify the column string or column order to change
  encoding: str
    # for Asian user, given specific file encoding once 
    #   it gives out messy codes
    e.g. encoding='gbk'

  Returns
  -------
  shp_dict: dict
    # the dictionary contains the data from shp file, the key is the index column mentioned in `name_field` parameter.
    e.g. >>> shp_dict.keys()
         dict_keys(['N1W1', 'N1W2', 'N1W3', ... , 'S4E5', 'S4E6', 'S4E7'])
         >>> plot['N1W2']
         array([[ 35.73473289, 139.54053488],
                [ 35.73473691, 139.54055632],
                [ 35.73471937, 139.54056118],
                [ 35.73471541, 139.54053963],
                [ 35.73473289, 139.54053488]])
  ```

* **def** read_shp3d(*shp_path, dsm_path, get_z_by='mean', shp_proj=None, geotiff_proj=None, geo_head=None*)<a name='read-shp3d'></a>

  A function to read 3D coordinate data in shp file with height obtaining from DSM. This will updated in the future version for better API control

  > 一个可以把shp文件配合DSM的高度，读成3D坐标数据的函数，这个在之后会更新API以便更好的调用

  ```python
  Parameters
  ----------
  shp_path: str
    # the file path of *.shp file.
    e.g. 'C:/path/to/shp/plot.shp'
  dsm_path: str
    # the file path of dsm map.
    e.g. 'C:/path/to/dsm.tif'
  get_z_by: str in ['all', 'mean', 'local']
    # the method to get height value of current polygon
    #   "all":  using the mean value of whole DSM as 
    #           the same z-value for all polygons
    #           -> this will get a 2D plane of ROI
    #   "mean": using the mean value of current polygon covered part.
    #   "local":using the z value of where boundary points located, 
    #           each point will get different z-values
    #           -> this will get a 3D curved mesh of ROI
  shp_proj: None | pyproj.CRS
    # the projection coordinate of shp file if you can specify. 
    #   default is None, the package will automatically 
    #   identy the CRS from .prj file
    e.g. shp_proj=pyproj.CRS.from_epsg(4326)
  geotiff_proj: None | pyproj.CRS
    # the projection coordinate of DOM or DSM file if you can specify
    #   default is None, the package will automatically 
    #   identy the CRS from DOM or DSM meta data
    e.g. shp_proj=pyproj.CRS.from_epsg(4326)
  geo_head: dict [optional]
    # once the geo_head has been readed before, using this to specify 
    # the outputs of get_header() to avoid read it again. 
    # If giving None, it will using get_header to read again.
    e.g. header = get_header('C:/path/to/geotiff.tif')

  Returns
  -------
  shp_dict: dict
    # the dictionary contains the data from shp file, the key is the index column mentioned in `name_field` parameter.
    e.g. >>> shp_dict.keys()
         dict_keys(['N1W1', 'N1W2', 'N1W3', ... , 'S4E5', 'S4E6', 'S4E7'])
         >>> plot['N1W2']
         array([[ 368020.2974959 , 3955511.61264302, 97.56272272],
                [ 368022.24288365, 3955512.02973983, 97.56272272],
                [ 368022.65361232, 3955510.07798313, 97.56272272],
                [ 368020.69867274, 3955509.66725421, 97.56272272],
                [ 368020.2974959 , 3955511.61264302, 97.56272272]]
  ```