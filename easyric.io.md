**Contents | 目录**

- [Tutorial](#tutorial)
- [References](#references)
  - [geotiff](#geotiff)
    - [Functions](#functions)
  - [json](#json)
    - [Functions](#functions-1)
  - [pcd](#pcd)
    - [Functions](#functions-2)
  - [pix4d](#pix4d)
    - [Functions](#functions-3)
  - [plot](#plot)
    - [Functions](#functions-4)
  - [shp](#shp)
    - [Functions](#functions-5)

# Tutorial

To be continued.

# References

## geotiff

### Functions

* **def** get_header(*geotiff_path*)

  a function to get the geotiff meta information.

  ```python
  Parameters
  ----------
  geotiff_path: str
    # the path string of target splitting geotiff file
    e.g.: 'C:/path/to/geotiff.tif'

  Returns
  -------
  header: dict
    # a dictionary contains keys of geotiff meta data. 
    e.g.: {'width': None, 'length': None, 'scale': None, 'tie_point': None, 'nodata': None, 'proj': None}
  ```

* **def** get_imarray(*geotiff_path, geo_head=None*)

  a function to get geotiff image RGB matrix

  ```python
  Parameters
  ----------
  geotiff_path: str
    # the path string of target splitting geotiff file
    e.g. = 'C:/path/to/geotiff.tif'

  geo_head: dict [optional]
    # once the geo_head has been readed before, using this to specify the outputs of get_header() to avoid read it again. If giving None, it will using get_header to read again.
    e.g.: header = get_header('C:/path/to/geotiff.tif')

  Returns
  -------
  data: np.ndarray
    # the numpy matrix with shape of (height, width, dimention) to represents the RGB image data
    e.g.: >>> data.shape
          (10876, 4578, 3)
          >>> data[0,0,:]
          array([255, 255, 0])
  ```

* **def** point_query(*geotiff, point_hv, geo_head=None*)

* **def** mean_values(*geotiff_path, polygon='all', geo_head=None*)

* **def** percentile_min(*data*)

* **def** min_values(*geotiff_path, polygon='all', geo_head=None*)

* **def** geo2pixel(*points_hv, geo_head*)

* **def** pixel2geo(*points_hv, geo_head*)

* **def** imarray_clip(*imarray, polygon_hv*)

* **def** clip_roi(*roi_polygon_hv, geotiff, is_geo=False, geo_head=None*)

## json

### Functions

* **def** dict2json(*given_dict, json_path*)

## pcd

### Functions

* **def** read_ply(*file_path, unit='m'*)

## pix4d

### Functions

* **def** read_xyz(*xyz_path*)

* **def** read_pmat(*pmat_path*)

* **def** read_cicp(*cicp_path*)

* **def** read_ccp(*ccp_path*)

## plot

### Functions

* **def** draw_polygon_on_img(*param, img_name, img_coord, img_correct=None, title=None, file_name=None, show=False, color='red', alpha=0.5, dpi=72*)

* **def** draw_polygon_on_imgs(*param, img_coord_dict, out_folder, coord_prefix, img_correct_dict=None, color='red', alpha=0.5, dpi=72*)

## shp

### Functions

* **def** read_proj(*prj_path*)

* **def** read_shp2d(*shp_path, shp_proj=None, geotiff_proj=None, name_field=None, encoding='utf-8'*)

* **def** read_shp3d(*shp_path, dsm_path, get_z_by='mean', shp_proj=None, geotiff_proj=None, geo_head=None*)