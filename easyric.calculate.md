**Contents | 目录**

<!-- no toc -->
- [Tutorial | 教程](#tutorial--教程)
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

# Tutorial | 教程

To be continued.

> 待续

# References | 参考

## geo2raw

* **def** external_internal_calc(*param, points, image_name, distort_correct=True*)<a name='external-internal-calc'></a>
  
  ```python
  params
      p4d:        the Pix4D configure class
      points:     the nx3 xyz numpy matrix
      image_name: the string of target projection image name
  return
      2d ndarray, 'lower-left' coordiantes
  example
  >>> from calculate.geo2raw external_internal_calc
  >>> coords = external_internal_calc(param, points=shp_mean_dict['2'], image_name=test_img)
  >>> coords[:5,:]
  array([[205.66042808, 364.060308  ],
         [211.74289725, 366.75581059],
         [220.85402254, 365.72989203],
         [231.23327229, 361.99041811],
         [237.64123696, 356.14638116]])
  
  Parameters
  ----------
  param:
  
  points:
  
  image_name:
  
  distort_correct=True:
  
  Returns
  -------
  
  ```
  
* **def** pmatrix_calc(*param, points, image_name, distort_correct=True*)<a name='pmatrix-calc'></a>
  
  ```python
  params
      p4d:        the Pix4D configure class
      points:     the nx3 xyz numpy matrix, should be the geo_coordinate - offsets
      image_name: the string of target projection image name
  return
      2d ndarray, 'lower-left' coordiantes
  example
  >>> from calculate.geo2raw import pmatrix_calc
  >>> coords = external_internal_calc(param, points=shp['2'], image_name=test_img)
  >>> coords[:5,:]
  array([[205.66042808, 364.060308  ],
         [211.74289725, 366.75581059],
         [220.85402254, 365.72989203],
         [231.23327229, 361.99041811],
         [237.64123696, 356.14638116]])
  
  Parameters
  ----------
  param:
  
  points:
  
  image_name:
  
  distort_correct=True:
  
  Returns
  -------
  
  ```
  
* **def** distortion_correction(*param, u, v, image_name*)<a name='distortion-correction'></a>
  
  ```python
  Convert pix4d produced undistorted images pixel coordinate to original image pixel coordinate
  :param param: p4d class
  :param u: the x pixel coordinate
  :param v: the y pixel coordinate
  :param image_name: the image name of current image
  :return: px, py, the pixel coordinate on the raw image
  
  Parameters
  ----------
  param:
  
  u:
  
  v:
  
  image_name:
  
  Returns
  -------
  
  ```
  
* **def** in_img_boundary(*reprojected_coords, img_size, ignore=None, log=False*)<a name='in-img-boundary'></a>
  
  ```python
  Parameters
  ----------
  reprojected_coords:
  
  img_size:
  
  ignore=None:
  
  log=False:
  
  Returns
  -------
  
  ```
  
* **def** get_img_coords_dict(*param, points, method='pmat', distort_correct=True, ignore=None, log=False*)<a name='get-img-coords-dict'></a>
  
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
  param:
  
  points:
  
  method='pmat':
  
  distort_correct=True:
  
  ignore=None:
  
  log=False:
  
  Returns
  -------
  
  ```
  
* **def** get_shp_result(*p4d, shp_dict, method='pmat', distort_correct=True, json_path=None, ignore=None*)<a name='get-shp-result'></a>
  
  ```python
  Parameters
  ----------
  p4d:
  
  shp_dict:
  
  method='pmat':
  
  distort_correct=True:
  
  json_path=None:
  
  ignore=None:
  
  Returns
  -------
  
  ```
    
## geo2tiff

* **def** shp_clip_geotiff(*shp_path, geotiff_path, out_folder, refresh_folder=False, shp_proj=None, geotiff_proj=None*)<a name='shp-clip-geotiff'></a>
  
  ```python
  Parameters
  ----------
  shp_path:
  
  geotiff_path:
  
  out_folder:
  
  refresh_folder=False:
  
  shp_proj=None:
  
  geotiff_proj=None:
  
  Returns
  -------
  
  ```
  
## raw2raw

* **def** get_another_photo_pixel(*param, from_img_name, to_img_name, xu, yu, z_prime=None*)<a name='get-another-photo-pixel'></a>
  
  ```python
  Parameters
  ----------
  param:
  
  from_img_name:
  
  to_img_name:
  
  xu:
  
  yu:
  
  z_prime=None:
  
  Returns
  -------
  
  ```
  
* **def** get_others_photo_pixels(*param, from_img_name, pixels, json_path=None*)<a name='get-others-photo-pixels'></a>
  
  ```python
  Parameters
  ----------
  param:
  
  from_img_name:
  
  pixels:
  
  json_path=None:
  
  Returns
  -------
  
  ```
  
