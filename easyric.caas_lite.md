**Contents | 目录**

<!-- no toc -->
- [Description | 说明](#tutorial--教程)
- [References | 参考](#references--参考)
  - [class TiffSpliter()](#TiffSpliter)
    - [def \_\_init\_\_()](#--init--)
    - [def make_grid()](#make-grid)
    - [def search_grid()](#search-grid)
    - [def id2name()](#id2name)
    - [def name2id()](#name2id)
    - [def pixel2geo()](#pixel2geo)
    - [def geo2pixel()](#geo2pixel)
    - [def get_crop()](#get-crop)
    - [def is_empty_image()](#is-empty-image)
    - [def save_one_grid()](#save-one-grid)
    - [def save_all_grids()](#save-all-grids)
    - [def get_shp_fields()](#get-shp-fields)
    - [def read_proj()](#read-proj)
    - [def read_shp()](#read-shp)
    - [def get_grid_polygon()](#get-grid-polygon)
    - [def crop_polygon_on_grids()](#crop-polygon-on-grids)
    - [def exam_crop_polygon_result()](#exam-crop-polygon-result)
    - [def shp_dict_clip_grids()](#shp-dict-clip-grids)
    - [def dataframe_add_shp_tags()](#dataframe-add-shp-tags)
    - [def dict2json()](#dict2json)
    - [def save_jsons()](#save-jsons)

# Description | 说明

This module is a specify version of easyric package made for the goetiff processing kernel of Chinese Academy of Agriculture, the product of "FarmWatch". When doing this project, the robustness limitation of current package was exposed, then decided to rebuild the full packages.

> 这个模块是中国农科院“视田”(视田-农田信息采集系统)的地图处理内核的EasyRIC特供版，在开发这个产品的过程中，也暴露了目前版本的可拓展性的限制，因此随后决定对整个包进行底层重构。

For the integrity of kernel, several functions were duplicated and has some small modifications from `easyric` packages, and will be integrated in the future release.

> 为了内核的完整性，对一些原来`easyric`包里面的函数进行了复制或细微的修改，这些修改也会整合到后续版本中。

# References | 参考

* **class** TiffSpliter<a name='TiffSpliter'></a>
  
  ```
  The coordinates of this program as follows, starts at lower left
  
  ##########################
  #              x         #
  # North O------------->  #
  #       |  ________      #
  #       | |        |     #
  #       | |  img   |     #
  #       | |________|     #
  #       v                #
  ##########################
  
  x: horizontal,  width, longitude
  y:   vertical, height,  latitude
  
  the default order of this package is (x, y) order
  
  ###############################################################
  but in numpy matrix and tiff tile system, they use (y, x) order
  ###############################################################
  ```
  
  * **def** \_\_init\_\_(*self, tif_path, grid_w, grid_h, extend=False, grid_buffer=0*)<a name='--init--'></a>
    
    ```python
    Parameters
    ----------
    tif_path: str
        # the path string of target splitting geotiff file
    grid_w: int
        # the width (pixel) of grid
    grid_h: int
        # the height (pixel) of grid
    extend: bool
        # if the last grid doesn't fit (grid_w, grid_h), extend the grid to the given size
        #   e.g. grid_w = 1000, grid_h=800, however, the last grid only 400x300
        #       True:  the last grid with display on a 1000x800 image
        #       False: the last grid will save to 400x300 image
    grid_buffer: int
        # the extend part length of each grid, default is 0 which is no extend
        #  _____ __
        # |     |  |
        # |     |  |
        #  -----   |
        # | buffer |
        #  --------
    ```
    
  * **def** make_grid(*self*)<a name='make-grid'></a>
    
    Split the images into several rectangle grids by given grid width and height, this function produces the index of this grids
    
    > 给定网格大小，把图片分成几个矩形网格，这个函数生成了网格的一些索引

    ```python
    Parameters
    ----------
    self.img_w, self.img_h, self.grid_h, self.grid_w
        e.g. image width=30, height=31, split to grids width=7, height=8
    
    Returns
    -------
    self.wgrid_st: a numpy array of each grid horizontal (width) start pixel
        e.g. [ 0,  7, 14, 21, 28]
    self.hgrid_st: a numpy array of each grid vertical (height) start pixel
        e.g. [ 0,  8, 16, 24]
    self.wgrid_len: a numpy array of each grid horizontal (width) length
        e.g. [ 7,  7,  7,  7,  2]
    self.hgrid_len: a numpy array of each grid vertical (height) length
        e.g. [ 8,  8,  8,  7]
    ```
    
  * **def** search_grid(*self, pixel_w, pixel_h*)<a name='search-grid'></a>

    Return the index of grid, for `self.hgrid_st`, `self.wgrid_st`, `self.hgrid_len`, `self.wgrid_len` use

    > 返回网格的索引,供之后的`self.hgrid_st`, `self.wgrid_st`, `self.hgrid_len`, `self.wgrid_len`使用
    
    ```python
    Parameters
    ----------
    pixel_h: int
        # the pixel height (vertical)
    pixel_w: int
        # the pixel width (horizontal)
    
    Returns
    -------
    grid_id: tuple (w_id, h_id)
        e.g.
              0       1       2       3
        0 | (0,0) | (1,0) | (2,0) | (3,0) |
        1 | (0,1) |       |       |       |
        2 | (0,2) |       |       |       |
    ```
    
  * **def** id2name(*w_id, h_id, format='tif'*)<a name='id2name'></a>
    
    Convert grid id to geotiff output file name

    > 把网格的id转换为保存的geotiff文件名

    ```python
    Parameters
    ----------
    w_id: int
        # the id of width 
    h_id: int
        # the id of height
    format: str
        # the image type suffix
    
    Returns
    -------
    name: str
        e.g. 'grid_x2_y3.tif'
    ```
    
  * **def** name2id(*grid_name, format='tif'*)<a name='name2id'></a>
    
    Convert geotiff output file name to grid id 

    > 把保存的geotiff文件名转换为网格的id

    ```python
    Parameters
    ----------
    grid_name: str
        e.g.: 'grid_x2_y3.tif'
    format: str
        # the image type suffix
    
    Returns
    -------
    w_id: int
        e.g.: 2

    h_id: int
        e.g.: 3
    ```
    
  * **def** pixel2geo(*self, points_hv*)<a name='pixel2geo'></a>

    Please also check [[easyric.io#pixel2geo]]

    > 等价于[[easyric.io#pixel2geo]]
    
    ```python
    convert geotiff pixel coordinate (horizontal, vertical) 
    to 
    geology coordinate (horizontal_longtitue, vertical_latitude)
    
    Parameters
    ----------
    points_hv: np.ndarray
        # numpy nx2 array
        # [horizontal, vertical] pixel points -> (width, height)

    Returns
    -------
    geo_hv: The ndarray geo coordiantes of these points (horizontal, vertical)
    ```
    
  * **def** geo2pixel(*self, geo_hv*)<a name='geo2pixel'></a>

    Please also check [[easyric.io#geo2pixel]]

    > 等价于[[easyric.io#geo2pixel]]
    
    ```python
    convert geo coordinate (horizontal, vertical)
    to 
    geotiff pixel coordinate (horizontal, vertical) 
    
    Parameters
    ----------
    geo_hv: np.ndarray
        # nx2 array
        # [horizontal, vertical] geo points

    Returns
    -------
    pixel_hv: The ndarray pixel coordiantes of these points (horizontal, vertical)
    ```
    
  * **def** get_crop(*self, page, i0, j0, h, w*)<a name='get-crop'></a>

    Extract a crop from a TIFF image file directory (IFD).
    Modified from this [github gist](https://gist.github.com/rfezzani/b4b8852c5a48a901c1e94e09feb34743#file-get_crop-py-L60)

    > 从地图图像中直接裁剪一小块，从这个[github gist](https://gist.github.com/rfezzani/b4b8852c5a48a901c1e94e09feb34743#file-get_crop-py-L60)改编而来

    Only the tiles englobing the crop area are loaded and not the whole page. This is usefull for large Whole slide images (4GB+) that can't fit int RAM.

    > 只有裁剪区域的部分被读取了，而不是先读取一整张地图然后再做裁剪，这对于大地图文件(4GB+)非常有帮助而不必全部读入内存中
    
    ```python
    Parameters
    ----------
    page : TiffPage
        # TIFF image file directory (IFD) from which the crop must be extracted.
    i0, j0: int
        # Coordinates of the top left corner of the desired crop.
    h: int
        # Desired crop height.
    w: int
        # Desired crop width.
        
    Returns
    -------
    out: np.ndarray
        # ndarray of shape (h, w, sampleperpixel)Extracted crop.
    ```
    
  * **def** is_empty_image(*self, img_array*)<a name='is-empty-image'></a>

    Judge if current img_array is empty grids, e.g. dsm=-10000, rgb=[255,255,255], [0,0,0], and RGBA with full empty alpha layer

    > 判断目前的这个切块是否为空网格，体现为DSM的值=-10000， rgb全为纯白色或纯黑色，或者RGBA的alpha层的值都是0
    
    ```python    
    Parameters
    ----------
    img_array: np.ndarray
        the outputs of self.get_crop()
    
    Returns
    -------
    is_empty: bool
        # True is empty image
    ```
    
  * **def** save_one_grid(*self, save_path, w_id, h_id, page=None, extend=False, skip_empty=True*)<a name='save-one-grid'></a>

    Clip one grid to 4 layer geotiff file

    > 把一个网格从4图层的geotiff地图文件中切出来

    in common case, need call this function in a for loop, so the geotiff file keeps open in order to avoid too frequently open and close file in the disk. however, this function should also be called individually.

    > 正常情况下，需要在一个for循环里不停的调用这个函数，所以地图图片常常需要保持开启来避免频繁的打开和关闭带来的读写开销。但是单次打开和关闭地图图片也是另一种应用场景。
    
    so need open geotiff at the begining of this function (by `tif = tf.TiffFile(self.tif_path);page = tif.pages[0]`), and close at the end of this function (by `tif.close()`) that is why specify the `page_given` value

    > 因此，在调用这个函数之前，需要手动写代码先把地图文件打开(`tif = tf.TiffFile(self.tif_path);page = tif.pages[0]`)，然后这个函数操作完成后，手动写一个文件关闭的代码(`tif.close()`)，这也是为啥需要给定`page_given`这个变量
    
    ```python
    Parameters
    ----------
    save_path: str
        e.g. 'C:/path/image_name.tiff'
    w_id: int
        # the id of self.wgrid_*
    h_id: int
        # the id of self.hgrid_*
    page : TiffPage
        # TIFF image file directory (IFD) from tifffile.TiffFile.pages[0]
    extend: bool
        # True: when cropped image is smaller than grid size, fill with empty data
    skip_empty: bool
        # True: when cropped part is empty, ignore save processing
        
    Returns
    -------
    bool
        # True: succefully write
        # False: skipeed
    ```
    
  * **def** save_all_grids(*self, save_folder, extend=False, skip_empty=True, format='tif'*)<a name='save-all-grids'></a>

    Save all grid to image file (jpg, png, geotiff)

    > 把所有的网格都保存为图片文件
    
    ```python
    Parameters
    ----------
    save_folder: str
        # the folder path that save those grid geotiff files
    ingore_empty: bool
        # determine whether ignore those image with nodata (or white background)
    format: str
        # the image type want to save to disk
    
    Returns
    -------
    ignored_grid_list: list
        # the empty grids are ignored. items are "x_y" grid id string
    ```
    
  * **def** get_shp_fields(*shp_path, encoding='utf-8'*)<a name='get-shp-fields'></a>
    
    Read shp field data to `pandas.DataFrame`, for further json metadata usage

    > 把shp数据读为`pandas.DataFrame`的表格格式，方便后续作为json头文件使用

    ```python
    Parameters
    ----------
    shp_path: str
        # the file path of *.shp
    encoding: str
        # default is 'utf-8', however, or some chinese characters, 'gbk' is required
    
    Returns
    -------
    field_df: pandas.DataFrame
        # all shp field records
    ```
    
  * **def** read_proj(*prj_path*)<a name='read-proj'></a>

    read *.prj file to pyproj object, please refer to [[easyric.io#read-proj]]

    > 把*.prj文件读成pyproj包的地图投影坐标，请参考[[easyric.io#read-proj]]
    
    ```python
    Parameters
    ----------
    prj_path: str
        # the file path of shp *.prj
    
    Returns
    -------
    proj: pyproj.CRS
    ```
    
  * **def** read_shp(*self, shp_path, name_field=None, shp_proj=None, encoding='utf-8'*)<a name='read-shp'></a>

    read shp file to python numpy object, and also provide the geo coordinate transfrom based on pyproj package, please refer [[easyric.io#read-shp]]

    > 把shp文件读成python的numpy对象，然后也提供了不同地图投影坐标的转换，请参考[[easyric.io#read-shp]]
    
    ```python
    Parameters
    ----------
    shp_path: str
        # the file path of *.shp
    name_field: str | int
        # the id or name of shp file fields as output dictionary keys
    shp_proj: pyproj object
        # default will read automatically from prj file, or given by
            e.g. >>> read_shp(..., shp_proj=pyproj.CRS.from_epsg(4326), ...)
    encoding: str
        # default is 'utf-8', however, or some chinese characters, 'gbk' is required
    
    Returns
    -------
    shp_dict: dict
        # the dictionary with read numpy polygon coordinates
            e.g. {'id1': np.array([[x1,y1],[x2,y2],...]),
                  'id2': np.array([[x1,y1],[x2,y2],...]),
                  ...}
    ```
    
  * **def** get_grid_polygon(*self, h_id, w_id*)<a name='get-grid-polygon'></a>

    Make a grid to `shapely.geometry.Polygon` object for intersection use

    > 获取一个网格的`shapely.geometry.Polygon`对象，用于之后的相交裁剪运算
    
    ```python
    Parameters
    ----------
    h_id: int
        # the id of self.hgrid_*
    w_id: int
        # the id of self.wgrid_*
    
    Returns
    -------
    img_bound: shapely.geometry.Polygon
        # specified grid boundary polygon
    ```
    
  * **def** crop_polygon_on_grids(*self, polygon_ndarray*)<a name='crop-polygon-on-grids'></a>
    
    Clip one polygon by grids

    > 通过网格来裁剪多边形
    
    ```python
    Parameters
    ----------
    polygon_ndarray: np.ndarray
        # the polygon described by pixel coordinates
        # in the format like 
            e.g. [[x_pix1, y_pix1],  # horizontal, vertical order
                  [x_pix2, y_pix2], ...]
    
    Returns
    -------
    out_dict: dict, 
        # contains the relationship between grid_name and clipped polygon
            e.g. out_dict = {'grid_x1_y1.tif': [poly1, poly2], 
                             'grid_x2_y1.tif': [poly1], ...}
                # where poly1 is the same structrue like previous polygon_ndarray
    ```
    
  * **def** exam_crop_polygon_result(*self, out_dict, tiff_folder, save_name=False, show=False, dpi=300, size_rate=1*)<a name='exam-crop-polygon-result'></a>
    
    Exam the accuracy of previous `out_dict = self.crop_polygon_on_grids()`by plotting, not so necessary and current only support square girds

    > 通过图片来检测之前的`out_dict = self.crop_polygon_on_grids()`准确性，不是非常的必须，然后目前只支持正方形网格

    [[static/easyric.caas-lite/crop.png)]]

    ```python
    Parameters
    ----------
    out_dict: dict
        # the result of self.crop_polygon_on_grids()
    tiff_folder: str
        # the folder path that contains the clipped gird tiff files
    save_name: str | False
        str: # the imgpath and name of output file, e.g. 'D:/xxxx/xxxx.jpg'
        False: # doesn't save file
    show: bool
        True: # show in jupyter-notebook
        False：# doesn't show figures
    dpi=300: int
        # the dpi of produced image
    size_rate=1:
        # the zoom ratio of final image

    Returns
    -------
    plt: matplotlib.pyplot
        # a image to display the result
    ```
    
  * **def** shp_dict_clip_grids(*self, shp_dict, save_exam=False*)<a name='shp-dict-clip-grids'></a>

    Clip all polygons by grids, and integrate them to a `pandas.DataFrame` table

    > 裁剪所有的多边形网格，然后整合结果到`pandas.DataFrame`表格里
    
    ```python
    Parameters
    ----------
    shp_dict: dict
        # the polygon read result of self.read_shp()
    save_exam: bool
        # whether save exam images of clip_grids results by self.exam_crop_polygon_result()
        # it will auto load the self.save_folder path defined in previous self.save_all_grids()
    
    Returns
    -------
    grid_df: pandas.DataFrame object
        # a dataframe to record the result of clip, like the following table
        +----------+------------------+---------------------+
        | dict_key |     grid_name    |    polygon_list     |
        |----------|------------------|---------------------|
        | 'key1'   | 'grid_x1_y1.tif' | [poly1, poly2, ...] |
        | 'key1'   | 'grid_x2_y1.tif' | [poly1, poly2, ...] |
        | 'key1'   | 'grid_x1_y2.tif' | [poly1, poly2, ...] |
        |   ...    |      ...         |         ...         |
        | 'key2'   | 'grid_x1_y1.tif' | [poly1, poly2, ...] |
        | 'key2'   | 'grid_x3_y2.tif' | [poly1, poly2, ...] |
        +----------+------------------+---------------------+
    ```
    
  * **def** dataframe_add_shp_tags(*self, grid_df, field_df, align_field, tag_field*)<a name='dataframe-add-shp-tags'></a>

    Add label to polygon result of `self.shp_dict_clip_grids()`, the label data comes from `field_df = self.get_shp_fields()`:

    > 给上面`self.shp_dict_clip_grids()`的结果增加一个标签栏，这个标签栏的数据来自于`field_df = self.get_shp_fields()`

    ```
       ===== grid_df = self.shp_dict_clip_grids() =====    === field_df ===
    +----------+------------------+---------------------+     +-------+
    | dict_key |     grid_name    |    polygon_list     |     |  ???  |
    |----------|------------------|---------------------|     |-------|
    | 'key1'   | 'grid_x1_y1.tif' | [poly1, poly2, ...] |     | field |
    | 'key1'   | 'grid_x2_y1.tif' | [poly1, poly2, ...] |  +  | field |
    | 'key1'   | 'grid_x1_y2.tif' | [poly1, poly2, ...] |     | field |
    |   ...    |      ...         |         ...         |     |  ...  | 
    | 'key2'   | 'grid_x1_y1.tif' | [poly1, poly2, ...] |     | crops |
    | 'key2'   | 'grid_x3_y2.tif' | [poly1, poly2, ...] |     | crops |
    +----------+------------------+---------------------+     +-------+
    ```
    
    ```python
    Parameters
    ----------
    grid_df: pandas.DataFrame
        # The shp file clipped by grids result, the output of self.shp_dict_clip_grids()
        # with columns of [dict_key, grid_name, polygon_list]
    field_df: pandas.DataFrame
        # the shp file field data, the output of self.get_shp_fields()
    align_field: str
        # the column key of shp_field, for example:
            # Shp fields: {'ID': 0, 'MASSIFID': 1, 'CROPTYPE': 2, 'CROPDATE': 3, ...}
        # which is the same data of "dict_key",
            # which produced by self.read_shp(..., name_field= "ID" | 0)
    tag_field: str
        # the column key of shp_field, for exampe, previous CROPTYPE key
        
    Returns
    -------
    grid_tagged: pandas.DataFrame object
        # The 4 column dataframe shows in this function introduction, sorted by "grid_name"
        +------------------+----------+---------------------+-------+
        |     grid_name    | dict_key |    polygon_list     |  tag  |
        |------------------|----------|---------------------|-------|
        | 'grid_x1_y1.tif' | 'key1'   | [poly1, poly2, ...] | field |
        | 'grid_x1_y1.tif' | 'key2'   | [poly1, poly2, ...] | crops |
        | 'grid_x1_y2.tif' | 'key1'   | [poly1, poly2, ...] | field |
        | 'grid_x2_y1.tif' | 'key1'   | [poly1, poly2, ...] | field |
        | 'grid_x3_y2.tif' | 'key2'   | [poly1, poly2, ...] | crops |
        |      ...         |   ...    |         ...         |  ...  | 
        +------------------+----------+---------------------+-------+
    ```
    
  * **def** dict2json(*clip_dict, json_path, indent=0*)<a name='dict2json'></a>

    Convert dict to the same structure json file, please refer [[easyric.io#dict2json]]

    > 把python的dict对象转换为json文件,请参考[[easyric.io#dict2json]]
    
    ```python
    Parameters
    ----------
    clip_dict: dict
        # the dict object want to save as json file
    json_path: str
        # the path including json file name to save the json file
            e.g. "D:/xxx/xxxx/save.json"
    indent=0:
        # the space number of align
        
    Returns
    -------
    None
    ```
    
  * **def** save_jsons(*self, grid_tagged, json_folder, minimize=True*)<a name='save-jsons'></a>

    Save the tagged shp polygon clip result to json file, for deeplearing use

    > 把打了标签的shp多边形裁剪结果保存到json文件，当作深度学习的训练集
    
    ```python
    Parameters
    ----------
    grid_tagged: pandas.DataFrame
        # the output of self.dataframe_add_shp_tags()
    json_folder: str
        # the folder or path to save those json files
    minimize: bool
        True:  {"name":"lucy","sex":"boy"}
        False：
               {
                  "name":"lucy",
                  "sex":"boy"
               } 
    ```

    The single `LabelMe.json` file has the following structure:
    ```json
    {
        "version": "4.5.6",
        "flags": {},
        "imagePath": "xxxx.tiff",
        "imageHeight": 1000,
        "imageWidth": 1000,
        "imageData": null,
        "shapes": [{ }, { }, { }]
    }
    ```

    for each `{ }` items in `"shapes"`:
    ```javascript
    {
        "label": "field",
        "group_id": null,
        "shape_type": "polygon",
        "flags": {},
        "points": [[x1, y1], [x2, y2], [x3, y3], ...]
    }
    ```
