**Contents | 目录**

<!-- no toc -->
- [Description | 说明](#tutorial--教程)
- [References | 参考](#references--参考)
  - [geo2raw](#geo2raw)
    - [def external_internal_calc()](#external-internal-calc)
    - [def pmatrix_calc()](#pmatrix-calc)
    - [def distortion_correction()](#distortion-correction)
    - [def in_img_boundary()](#in-img-boundary)
    - [def get_img_coords_dict()](#get-img-coords-dict)
    - [def get_shp_result()](#get-shp-result)
  - [geo2tiff](#geo2tiff)
    - [def shp_clip_geotiff()](#shp-clip-geotiff)
  - [raw2raw](#raw2raw)
    - [def get_another_photo_pixel()](#get-another-photo-pixel)
    - [def get_others_photo_pixels()](#get-others-photo-pixels)

# Description | 说明

Current is just a simple temporary document for the deprecated package `easyric`, the rebuild version `easyridp` is on the way. For the example codes to use this package, please check [[package usage]]

> 目前该文档只是被弃用的包`easyric`的一个临时简易文档，重构的`easyidp`包正在开发中。关于使用这个包的一些示例代码，请参考[[package usage]](包使用方法)

# References | 参考

## geo2raw

* **def** external_internal_calc(*param, points, image_name, distort_correct=True*)<a name='external-internal-calc'></a>

  Calculate the 2D pixel coordinates on raw images from 3D geo coordinates, by using the camera external and internal parameters, for more details, please refer [offical document](https://support.pix4d.com/hc/en-us/articles/202559089-How-are-the-Internal-and-External-Camera-Parameters-defined)

  > 通过使用相机的内外部参数，计算从3D地理空间坐标对应的原始图片上2D像素坐标，更多的细节，请参考[官方文档](https://support.pix4d.com/hc/en-us/articles/202559089-How-are-the-Internal-and-External-Camera-Parameters-defined)
  
  ```python
  Parameters
  ----------
  param: easyric.object.Pix4D
      # the Pix4D configure class
  points: np.ndarray
      # the nx3 xyz numpy matrix, the 3D geo coordinates
  image_name: str
      # the string of target projection
      e.g. 'DJI_0198.JPG'
  distort_correct=True: bool
      # whether do the distortion correction
  
  Returns
  -------
  coords_b: np.ndarray
      # the nx2 numpy ndarray, the 2D pixel coordinates
  
  Example
  -------
  >>> from calculate.geo2raw external_internal_calc
  >>> coords = external_internal_calc(param, points=shp_mean_dict['2'], image_name=test_img)
  >>> coords[:5,:]
  array([[205.66042808, 364.060308  ],
         [211.74289725, 366.75581059],
         [220.85402254, 365.72989203],
         [231.23327229, 361.99041811],
         [237.64123696, 356.14638116]])
  ```
  
* **def** pmatrix_calc(*param, points, image_name, distort_correct=True*)<a name='pmatrix-calc'></a>

  Calculate the 2D pixel coordinates on raw images from 3D geo coordinates, by using the Pix4D produced pmatrix file, for more details, please refer to [official document](https://support.pix4d.com/hc/en-us/articles/202977149-What-does-the-Output-Params-Folder-contain#label12)

  > 通过使用Pix4D生成的pmatrix，计算从3D地理空间坐标对应的原始图片上2D像素坐标，更多的细节请参考[官方文档](https://support.pix4d.com/hc/en-us/articles/202977149-What-does-the-Output-Params-Folder-contain#label12)
  
  ```python
  Parameters
  ----------
  param: easyric.object.Pix4D
      # the Pix4D configure class
  points: np.ndarray
      # the nx3 xyz numpy matrix, the 3D geo coordinates
  image_name: str
      # the string of target projection
      e.g. 'DJI_0198.JPG'
  distort_correct=True: bool
      # whether do the distortion correction
  
  Returns
  -------
  coords_b: np.ndarray
      # the nx2 numpy ndarray, the 2D pixel coordinates
  
  Example
  -------
  >>> from calculate.geo2raw import pmatrix_calc
  >>> coords = external_internal_calc(param, points=shp['2'], image_name=test_img)
  >>> coords[:5,:]
  array([[205.66042808, 364.060308  ],
         [211.74289725, 366.75581059],
         [220.85402254, 365.72989203],
         [231.23327229, 361.99041811],
         [237.64123696, 356.14638116]])
  ```
  
* **def** distortion_correction(*param, u, v, image_name*)<a name='distortion-correction'></a>

  A function to correct camera lens distortion. Which also means converting pix4d produced undistorted images pixel coordinate to original image pixel coordinate. Please refer to [official document](https://support.pix4d.com/hc/en-us/articles/202557929-Menu-Process-Save-Undistorted-Images)

  > 一个用来矫正镜头畸变的函数。也意味着是一个把原始图像素坐标转换为pix4d生成的非畸变图像素坐标的函数。请参考[官方文档](https://support.pix4d.com/hc/en-us/articles/202557929-Menu-Process-Save-Undistorted-Images)获取更多细节
  
  ```python
  Parameters
  ----------
  param: easyric.object.Pix4D
      # the Pix4D configure class
  u, v: np.1darray
      # the x pixel coordinate on calibrated image (undistorted)
      e.g. np.asarry([2134, 1254, 2345])
  image_name: str
      # the image name of current image
      e.g. 'DJI_0198.JPG'
  
  Returns
  -------
  xb, yb: np.1darray
      # the pixel coordinate on the raw image (distorted)
  ```
  
* **def** in_img_boundary(*reprojected_coords, img_size, ignore=None, log=False*)<a name='in-img-boundary'></a>

  Judge whether the an 2d pixel polygon on raw images locates in the image range

  > 判断一个2D像素坐标多边形是否落在图片的范围之内
  
  ```python
  Parameters
  ----------
  reprojected_coords: np.2darray
      # the 2D polygon pixel coordinates
      e.g. np.array[[h1, v1],
                    [h2, v2],
                    ...
                    [hn, vn]]
  img_size: tuple
      # the (width, height) of the raw image
  ignore=None: None | str in ['x', 'y']
      # ignore the override in some axis
      None: # no ignore
      'x': # ignore the override of x axis (horizontal)
      'y': # igorne the override of y axis (vertical)
  log=False: bool
      # whether print logs
  
  Returns
  -------
  None | reprojected_coords
      None: # override and skip this image
      roprojected_coords: # not override, the polygon locates in image boundary
  ```
  
* **def** get_img_coords_dict(*param, points, method='pmat', distort_correct=True, ignore=None, log=False*)<a name='get-img-coords-dict'></a>

  An advanced wrapper to obtain all 2D polygon pixel coordinates on raw images from one 3D geo coordinate polygon.

  > 一个比较高级的封装，可以计算一个3D地理空间坐标的多边形在所有原始图片上对应的2D像素坐标多边形

  **Important**: when deal with pix4d projects, remember the 3D geo coordinates should minus `offset.xyz`, and using the relative coordinates.

  > **重要**：当处理pix4d项目时，3D的地理坐标需要减去它生成的`offset.xyz`文件，取得一个相对坐标
  
  ```python
  :param param: the p4d project objects
  :param points: should be the geo coordinate - offsets
  :param method: string
      'exin' use external and internal parameters (seems not so accurate in some cases),
      'pmat' use pmatrix to calculate (recommended method for common digital camera, fisheye camera not suit)
  :param log: boolean, whether print logs in console
  :return:
  
  Parameters
  ----------
  param: easyric.object.Pix4D
      # the Pix4D configure class
  points: np.2darray
      # the 3D geo coordinate
      e.g. array([[ 368020.2974959 , 3955511.61264302, 97.56272272],
                  [ 368022.24288365, 3955512.02973983, 97.56272272],
                  [ 368022.65361232, 3955510.07798313, 97.56272272],
                  [ 368020.69867274, 3955509.66725421, 97.56272272],
                  [ 368020.2974959 , 3955511.61264302, 97.56272272]]
      # !!remember!!, for pix4D file and using method "pmat", the 3D coordinates should minus offset.xyz
  method='pmat': str
      'exin': # use external and internal parameters
              # (seems not so accurate in some cases without ground definition),
      'pmat' # use pmatrix to calculate 
             # (recommended method for common digital camera, fisheye camera not suitable)
  distort_correct=True: bool
      # whether correct lens distortion
      True: # using original raw images directly
      False: # when using pix4D produced undistorted images
  ignore=None: None | str in ['x', 'y']
      # ignore the override in some axis
      None: # no ignore
      'x': # ignore the override of x axis (horizontal)
      'y': # igorne the override of y axis (vertical)
  log=False: bool
      # whether print logs
  
  Returns
  -------
  out_dict: dict
      # the output dict containing the 2D pixel coordinates
      e.g. {'DJI_0198.JPG': np.array([[px1, py1],[px2, py2],...]),
            'DJI_0200.JPG': np.array([[px1, py1],[px2, py2],...]),
            ...}
  ```
  
* **def** get_shp_result(*p4d, shp_dict, method='pmat', distort_correct=True, json_path=None, ignore=None*)<a name='get-shp-result'></a>

  An more advanced wrapper to deal with all polygons of a shp file, calculate all 2D pixel coordinates on raw image of these polygons.

  > 一个更更高级的封装，来批处理一个shp文件内所有多边形在原始图片上面的对应2D像素坐标
  
  ```python
  Parameters
  ----------
  p4d: easyric.object.Pix4D
      # the Pix4D configure class
  shp_dict: dict
      # the dict results from easyric.io.shp.read_shp3d()
      e.g. {'id1': [[gx1,gy1], [gx2,gy2], ..], 
            'id2': [[gx1,gy1], [gx2,gy2], ..],
            ...}
  method='pmat':str
      'exin': # use external and internal parameters
              # (seems not so accurate in some cases without ground definition),
      'pmat' # use pmatrix to calculate 
             # (recommended method for common digital camera, fisheye camera not suitable)
  distort_correct=True:bool
      # whether correct lens distortion
      True: # using original raw images directly
      False: # when using pix4D produced undistorted images
  json_path=None: str
      None: # not saving to json file
      str: # the json file path to save results
  ignore=None: None | str in ['x', 'y']
      # ignore the override in some axis
      None: # no ignore
      'x': # ignore the override of x axis (horizontal)
      'y': # igorne the override of y axis (vertical)
  
  Returns
  -------
  result_dict: dict
      # the final result
      e.g. {'poly1': {
                'exin': {
                    'DJI_0198.JPG': ndarray,
                    'DJI_0199.JPG': ...,
                    ...
                    },
                'pamt': {...},
                },
            'poly2': ...
           }
  ```
    
## geo2tiff

* **def** shp_clip_geotiff(*shp_path, geotiff_path, out_folder, refresh_folder=False, shp_proj=None, geotiff_proj=None*)<a name='shp-clip-geotiff'></a>

  A function to cut polygon in shp file on GIS maps

  > 一个按照shp文件里面的多边形切地图geotiff的函数
  
  ```python
  Parameters
  ----------
  shp_path: str
      # the name and path of shp file
      e.g. 'C:/path/to/polygon.shp'
  geotiff_path: str
      # the name and path of GIS map geotiff file
      e.g. 'C:/path/to/geotiff.tif'
  out_folder: str
      # the folder to save clipped output files
      e.g. 'C:path/to/save/output'
  refresh_folder=False: bool
      # whether overwrite folder once it has some items?
      True: # delete the old folder and make a new folder
      False: # keep items in the folder, and only overwrite the same name images.
  shp_proj=None: pyproj.CRS
      # the projection coordinate of shp file if you can specify
      #   default is None, the package will automatically 
      #   identy the CRS from prj file
      e.g. shp_proj=pyproj.CRS.from_epsg(4326)
  geotiff_proj=None: pyproj.CRS
      # the projection coordinate of DOM or DSM file if you can specify
      #   default is None, the package will automatically 
      #   identy the CRS from DOM or DSM meta data
      e.g. shp_proj=pyproj.CRS.from_epsg(4326)
  
  Returns
  -------
  return_dict: dict
      e.g. {'N1E1': {
                'offset': array([779, 846])
                'imarray': np.ndarray
                   # if is DOM, it will return a RGBA ndarray (h, w, 3), alpha=255 represent inner points
                   # if is DSM, it will return a gray ndarry (h, w), outside value equals to np.nan
                }
            }
  ```
  
## raw2raw

* **def** get_another_photo_pixel(*param, from_img_name, to_img_name, xu, yu, z_prime=None*)<a name='get-another-photo-pixel'></a>

  A function to calculate a given 2D polygon pixel coordinate on one raw image, and the correspond 2D pixel coordinates on another raw image, the algorithms please refer to out [paper](https://github.com/HowcanoeWang/EasyIDP.paper), but current method doesn't performs good when two images are very far away

  > 给定一张原始图上一个多边形像素坐标，计算对应另一张原始图上的多边形像素坐标的函数，具体的算法请参考我们的[论文](https://github.com/HowcanoeWang/EasyIDP.paper)，但是目前的方法在两个距离比较远的图片上表现得不是很好
  
  ```python
  Parameters
  ----------
  param: easyric.object.Pix4D
      # the Pix4D configure class
  from_img_name: str
      # the raw image name of given polygon
      e.g. 'DJI_0198.JPG'
  to_img_name: str
      # the raw image name of target
      e.g. 'DJI_0199.JPG'
  xu, yu: np.ndarray
      # the 2d pixel coordinate of polygon
      e.g. xu = np.array([x1, x2, ...])
  z_prime=None: None | float
      # specify z' of calculation, the defintion of z' please refer to our paper
  
  Returns
  -------
  xu2, yu2: np.ndarray
      # the 2d pixel coordinate of polygon on target image
      e.g. xu2 = np.array([x_1, x_2, ...])
  ```
  
* **def** get_others_photo_pixels(*param, from_img_name, pixels, json_path=None*)<a name='get-others-photo-pixels'></a>

  An advanced function of `get_another_photo_pixel()`,calculate all correspond polygons of all raw images from a given 2D polygon pixel coordinates.

  > 一个对`get_another_photo_pixel()`的更高级封装，可以计算给定某个原始图上多边形对应所有原始图上面的坐标
  
  ```python
  Parameters
  ----------
  param: easyric.object.Pix4D
      # the Pix4D configure class
  from_img_name: str
      # the raw image name of given polygon
      e.g. 'DJI_0198.JPG'
  pixels: np.ndarray
      # the 2d pixel coordinate of polygon
      e.g. np.array[[h1, v1],
                    [h2, v2],
                    ...
                    [hn, vn]]
  json_path=None: str
      None: # not saving to json file
      str: # the json file path to save results
  
  Returns
  -------
  out_dict: dict
      e.g. {'DJI_0198.JPG': np.array([[px1, py1],[px2, py2],...]),
            'DJI_0200.JPG': np.array([[px1, py1],[px2, py2],...]),
            ...}
  ```
  
