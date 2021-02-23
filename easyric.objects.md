**Contents | 目录**

<!-- no toc -->
- [Description | 说明](#tutorial--教程)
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
  - [class OffSet()](#OffSet)
  - [class ImageSet()](#ImageSet)
  - [class Image()](#Image)

# Description | 说明

This part contains the several self-defined objects, these objects help reaching Pix4D parameters more conveniently. The `Pix4D` class can be viewed as a container of Pix4D project, common users don't need to pay too much attention to other parts.

> 这部分自定义了一些对象，用来帮助更便捷的获取pix4d的参数。`Pix4D`类可以视为是Pix4D项目参数的一个容器，普通的用户不需要过多的关注此文档中的其他内容。

# References | 参考

* **class** Pix4D<a name='Pix4D'></a>
  
  * **def** \_\_init\_\_(*self, project_path, raw_img_path, project_name=None, param_folder=None, dom_path=None, dsm_path=None, ply_path=None*)<a name='--init--'></a>

    A container for pix4d parameters, also including raw images, dom, dsm, and ply path management

    > 一个pix4d项目的参数容器，也包括原始图像、dom、dsm、ply文件的路径管理
    
    ```python
    Parameters
    ----------
    project_path: str
        # the path of project folder
    raw_img_path=None: str
        # the path of folder to contain raw images 
        # or 
        # pix4d produced undistorted images
        #     once not given, automatically find undistorted images in
        #     pix4d project '1_initial/undistorted images' folder
    project_name=None: str
        # the project name of files
        None: # it will automatically use folder name as project name
        str: # user manually specify, when the folder name is not the actual project name
    param_folder=None, 
        # the path to the folder 'params'
        None: # it will automatically find the default route of pix4d projects
        str: # user manually specify once user reorgainze the project folder structure
    dom_path=None, 
        None: # automatically find the default path in pix4d project structure
        str: # manually given dom path
    dsm_path=None, 
        None: # automatically find the default path in pix4d project structure
        str: # manually given dsm path
    ply_path=None
        # the path of point cloud data (*.ply only)
        None: # automatically find the default path in pix4d project structure
        str: # manually given point cloud path
    
    Returns
    -------
    None
    ```

    The parameters can be accessed by:
    ```python
    >>> p4d.offset.x
    368109.00
    >>> p4d.Py
    3.9716578516421746
    >>> p4d.img[0].name
    'DJI_0172.JPG'
    >>> p4d.img['DJI_0172.JPG']
    <class Image>
    >>> p4d.img[0].pmat
    pmat_ndarray
    ```
      
  * **def** _original_specify(*self*)<a name='-original-specify'></a>
    
    A inner function to automatically find files in pix4d original project structure

    > 一个用来自动寻找原始pix4d项目结构文件的内部函数
    
  * **def** _manual_specify(*self, param_folder, dom_path=None, dsm_path=None, ply_path=None*)<a name='-manual-specify'></a>
    
    A inner function to deal with those manual defined file paths.

    > 一个用来处理手动给定文件路径的内部函数
    
  * **def** _check_end(*folder, ext*)<a name='-check-end'></a>
    
    A inner function to check whether file suffix suits the given path string

    > 一个用来检查文件后缀是否符合给定字符串的内部函数
    
  * **def** _get_full_path(*short_path*)<a name='-get-full-path'></a>
    
    A inner function to convert path string to absolute path.

    > 一个把给定路径字符串转换为绝对路径的内部函数
    
  * **def** _get_offsets(*self*)<a name='-get-offsets'></a>
    
    A wrapper of `easyric.io.pix4d.read_xyz()`
    
  * **def** _get_pmat_dict(*self*)<a name='-get-pmat-dict'></a>
    
    A wrapper of `easyric.io.pix4d.read_pmat()`
    
  * **def** _get_ccp_dict(*self*)<a name='-get-ccp-dict'></a>
    
    A wrapper of `easyric.io.pix4d.read_ccp()`
    
  * **def** _get_cicp_dict(*self*)<a name='-get-cicp-dict'></a>
    
    A wrapper of `easyric.io.pix4d.read_cicp()`
    
  * **def** read_shp2d(*self, shp_path, shp_proj=None, geotiff_proj=None*)<a name='read-shp2d'></a>
    
    A wrapper of `easyric.io.shp.read_shp2d()`
    
  * **def** read_shp3d(*self, shp_path, get_z_by='mean', shp_proj=None, geotiff_proj=None*)<a name='read-shp3d'></a>
    
    A wrapper of `easyric.io.shp.read_shp3d()`
  
* **class** OffSet<a name='OffSet'></a>
  
  * **def** \_\_init\_\_(*self, offsets*)

    Provide a wrapper for `offset.xyz` data

    > 提供了一个`offset.xyz`数据的封装
    
    ```python
    Parameters
    ----------
    offsets: np.1darray
      # the outputs of `easyric.io.pix4d.read_xyz()`
    
    Returns
    -------
    None

    Example
    -------
    >>> OffSet.x
    >>> OffSet.y
    >>> OffSet.z
    >>> OffSet.np
    ```
    
* **class** ImageSet<a name='ImageSet'></a>
  
  * **def** \_\_init\_\_(*self, img_path, pmat_dict, ccp_dict*)
    
    A wrapper for raw image management

    > 一个原始图片库管理的封装

    ```python
    >>> p4d.img[0].name
    'DJI_0172.JPG'
    >>> p4d.img['DJI_0172.JPG']
    <class Image>
    ```
    
* **class** Image<a name='Image'></a>

  * **def** \_\_init\_\_(*self, name, path, w, h, pmat, cam_matrix, rad_distort, tan_distort, cam_pos, cam_rot*)

    A wrapper for single raw image

    > 一个单张图片信息管理的封装
    
    ```python
    >>> p4d.img[0].name
    'DJI_0172.JPG'
    >>> p4d.img[0].pmat
    pmat_ndarray
    >>> p4d.img[0].w
    >>> p4d.img[1].path
    ```
    
