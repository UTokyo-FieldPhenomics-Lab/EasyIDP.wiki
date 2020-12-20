**Contents | 目录**

<!-- no toc -->
- [Tutorial | 教程](#tutorial--教程)
- [References | 参考](#references--参考)
  - [class Pix4D()](#Pix4D)
    - [def \_\_init\_\_()](#--init--)
    - [def _original_specify()](#-original-specify)
    - [def _manual_specify()](#-manual-specify)
    - [def _check_end()](#-check-end)
    - [def _get_full_path()](#-get-full-path)
    - [def _get_offsets()](#-get-offsets)
    - [def _get_pmat_dict()](#-get-pmat-dict)
    - [def _get_ccp_dict()](#-get-ccp-dict)
    - [def _get_cicp_dict()](#-get-cicp-dict)
    - [def read_shp2d()](#read-shp2d)
    - [def read_shp3d()](#read-shp3d)
  - [class PhotoScan()](#PhotoScan)
  - [class OpenSfM()](#OpenSfM)
  - [class OffSet()](#OffSet)
  - [class ImageSet()](#ImageSet)
  - [class Image()](#Image)

# Tutorial | 教程

To be continued.

> 待续

# References | 参考

* **class** Pix4D<a name='Pix4D'></a>
  
  ```python
  Parameters
  ----------
  Returns
  -------
  
  ```
  
  * **def** \_\_init\_\_(*self, project_path, raw_img_path, project_name=None,
*)<a name='--init--'></a>
    
    ```python
    Parameters
    ----------
    project_path:
    
    raw_img_path:
    
    project_name=None:
    
    Returns
    -------
    
    ```
      
  * **def** _original_specify(*self*)<a name='-original-specify'></a>
    
    ```python
    Parameters
    ----------
    Returns
    -------
    
    ```
    
  * **def** _manual_specify(*self, param_folder, dom_path=None, dsm_path=None, ply_path=None*)<a name='-manual-specify'></a>
    
    ```python
    Parameters
    ----------
    param_folder:
    
    dom_path=None:
    
    dsm_path=None:
    
    ply_path=None:
    
    Returns
    -------
    
    ```
    
  * **def** _check_end(*folder, ext*)<a name='-check-end'></a>
    
    ```python
    Parameters
    ----------
    folder:
    
    ext:
    
    Returns
    -------
    
    ```
    
  * **def** _get_full_path(*short_path*)<a name='-get-full-path'></a>
    
    ```python
    Parameters
    ----------
    short_path:
    
    Returns
    -------
    
    ```
    
  * **def** _get_offsets(*self*)<a name='-get-offsets'></a>
    
    ```python
    Parameters
    ----------
    Returns
    -------
    
    ```
    
  * **def** _get_pmat_dict(*self*)<a name='-get-pmat-dict'></a>
    
    ```python
    Parameters
    ----------
    Returns
    -------
    
    ```
    
  * **def** _get_ccp_dict(*self*)<a name='-get-ccp-dict'></a>
    
    ```python
    Parameters
    ----------
    Returns
    -------
    
    ```
    
  * **def** _get_cicp_dict(*self*)<a name='-get-cicp-dict'></a>
    
    ```python
    Parameters
    ----------
    Returns
    -------
    
    ```
    
  * **def** read_shp2d(*self, shp_path, shp_proj=None, geotiff_proj=None*)<a name='read-shp2d'></a>
    
    ```python
    Parameters
    ----------
    shp_path:
    
    shp_proj=None:
    
    geotiff_proj=None:
    
    Returns
    -------
    
    ```
    
  * **def** read_shp3d(*self, shp_path, get_z_by='mean', shp_proj=None, geotiff_proj=None*)<a name='read-shp3d'></a>
    
    ```python
    Parameters
    ----------
    shp_path:
    
    get_z_by='mean':
    
    shp_proj=None:
    
    geotiff_proj=None:
    
    Returns
    -------
    
    ```
    
* **class** PhotoScan<a name='PhotoScan'></a>
  
  ```python
  Parameters
  ----------
  Returns
  -------
  
  ```
  
* **class** OpenSfM<a name='OpenSfM'></a>
  
  ```python
  Parameters
  ----------
  Returns
  -------
  
  ```
  
* **class** OffSet<a name='OffSet'></a>
  
  ```python
  Parameters
  ----------
  Returns
  -------
  
  ```
  
  * **def** \_\_init\_\_(*self, offsets*)<a name='--init--'></a>
    
    ```python
    Parameters
    ----------
    offsets:
    
    Returns
    -------
    
    ```
    
* **class** ImageSet<a name='ImageSet'></a>
  
  ```python
  Parameters
  ----------
  Returns
  -------
  
  ```
  
  * **def** \_\_init\_\_(*self, img_path, pmat_dict, ccp_dict*)<a name='--init--'></a>
    
    ```python
    Parameters
    ----------
    img_path:
    
    pmat_dict:
    
    ccp_dict:
    
    Returns
    -------
    
    ```
    
  * **def** __getitem__(*self, key*)<a name='--getitem--'></a>
    
    ```python
    Parameters
    ----------
    key:
    
    Returns
    -------
    
    ```
    
* **class** Image<a name='Image'></a>
  
  ```python
  Parameters
  ----------
  Returns
  -------
  
  ```
  
  * **def** \_\_init\_\_(*self, name, path, w, h, pmat, cam_matrix, rad_distort, tan_distort, cam_pos, cam_rot*)<a name='--init--'></a>
    
    ```python
    Parameters
    ----------
    name:
    
    path:
    
    w:
    
    h:
    
    pmat:
    
    cam_matrix:
    
    rad_distort:
    
    tan_distort:
    
    cam_pos:
    
    cam_rot:
    
    Returns
    -------
    
    ```
    
