**Contents | 目录**

<!-- no toc -->
- [Tutorial | 教程](#tutorial--教程)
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

# Tutorial | 教程

To be continued.

> 待续

# References | 参考

* **class** TiffSpliter<a name='TiffSpliter'></a>
  
  ```python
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
  
  Parameters
  ----------
  Returns
  -------
  
  ```
  
  * **def** \_\_init\_\_(*self, tif_path, grid_w, grid_h, extend=False*)<a name='--init--'></a>
    
    ```python
    Parameters
    ----------
    tif_path: str
        the path string of target splitting geotiff file
    grid_w: int
        the width (pixel) of grid
    grid_h: int
        the height (pixel) of grid
    extend: bool
        if the last grid doesn't fit (grid_w, grid_h), extend the grid to the given size
            e.g. grid_w = 1000, grid_h=800, however, the last grid only 400x300
                True:  the last grid with display on a 1000x800 image
                False: the last grid will save to 400x300 image
    
    Parameters
    ----------
    tif_path:
    
    grid_w:
    
    grid_h:
    
    extend=False:
    
    Returns
    -------
    
    ```
    
  * **def** make_grid(*self*)<a name='make-grid'></a>
    
    ```python
    Split the images into several rectangle grids by given grid width and height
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
    
    Parameters
    ----------
    Returns
    -------
    
    ```
    
  * **def** search_grid(*self, pixel_w, pixel_h*)<a name='search-grid'></a>
    
    ```python
    Return the index of grid, for self.hgrid_st, wgrid_st, hgrid_len, wgrid_len use
    
    Parameters
    ----------
    pixel_h: int
        the pixel height (vertical)
    pixel_w: int
        the pixel width (horizontal)
    
    Returns
    -------
    grid_id: tuple (w_id, h_id)
        e.g.
              0       1       2       3
        0 | (0,0) | (1,0) | (2,0) | (3,0) |
        1 | (0,1) |       |       |       |
        2 | (0,2) |       |       |       |
    
    Parameters
    ----------
    pixel_w:
    
    pixel_h:
    
    Returns
    -------
    
    ```
    
  * **def** id2name(*w_id, h_id*)<a name='id2name'></a>
    
    ```python
    Parameters
    ----------
    w_id:
    
    h_id:
    
    Returns
    -------
    
    ```
    
  * **def** name2id(*tiffname*)<a name='name2id'></a>
    
    ```python
    Parameters
    ----------
    tiffname:
    
    Returns
    -------
    
    ```
    
  * **def** pixel2geo(*self, points_hv*)<a name='pixel2geo'></a>
    
    ```python
    convert geotiff pixel coordinate (horizontal, vertical) 
    to 
    geology coordinate (horizontal_longtitue, vertical_latitude)
    
    Parameters
    ----------
    points_hv: numpy nx2 array
        [horizontal, vertical] pixel points -> (width, height)
    Returns
    -------
    geo_hv: The ndarray geo coordiantes of these points (horizontal, vertical)
    
    Parameters
    ----------
    points_hv:
    
    Returns
    -------
    
    ```
    
  * **def** geo2pixel(*self, geo_hv*)<a name='geo2pixel'></a>
    
    ```python
    convert geo coordinate (horizontal, vertical)
    to 
    geotiff pixel coordinate (horizontal, vertical) 
    
    Parameters
    ----------
    geo_hv: numpy nx2 array
        [horizontal, vertical] geo points
    Returns
    -------
    pixel_hv: The ndarray pixel coordiantes of these points (horizontal, vertical)
    
    Parameters
    ----------
    geo_hv:
    
    Returns
    -------
    
    ```
    
  * **def** get_crop(*self, page, i0, j0, h, w*)<a name='get-crop'></a>
    
    ```python
    Extract a crop from a TIFF image file directory (IFD).
    Modified from: 
    https://gist.github.com/rfezzani/b4b8852c5a48a901c1e94e09feb34743#file-get_crop-py-L60
    Only the tiles englobing the crop area are loaded and not the whole page.
    This is usefull for large Whole slide images that can't fit int RAM.
    
    Parameters
    ----------
    page : TiffPage
        TIFF image file directory (IFD) from which the crop must be extracted.
    i0, j0: int
        Coordinates of the top left corner of the desired crop.
    h: int
        Desired crop height.
    w: int
        Desired crop width.
        
    Returns
    -------
    out : ndarray of shape (h, w, sampleperpixel)
        Extracted crop.""
    
    Parameters
    ----------
    page:
    
    i0:
    
    j0:
    
    h:
    
    w:
    
    Returns
    -------
    
    ```
    
  * **def** _get_tiled_crop(*page, i0, j0, h, w*)<a name='-get-tiled-crop'></a>
    
    ```python
    The submodule of self.get_crop() for those tiled geotiff
    
    Parameters
    ----------
    page:
    
    i0:
    
    j0:
    
    h:
    
    w:
    
    Returns
    -------
    
    ```
    
  * **def** _get_untiled_crop(*page, i0, j0, h, w*)<a name='-get-untiled-crop'></a>
    
    ```python
    The submodule of self.get_crop(), for those untiled geotiff
    
    Parameters
    ----------
    page:
    
    i0:
    
    j0:
    
    h:
    
    w:
    
    Returns
    -------
    
    ```
    
  * **def** _make_empty_container(*self, h, w, layer_num=None*)<a name='-make-empty-container'></a>
    
    ```python
    Produce a empty image, suit the requirement for nodata
    
    Parameters
    ----------
    h:
    
    w:
    
    layer_num=None:
    
    Returns
    -------
    
    ```
    
  * **def** is_empty_image(*self, img_array*)<a name='is-empty-image'></a>
    
    ```python
    Judge if current img_array is empty grids, e.g. dsm=-10000, rgb=[255,255,255], [0,0,0],
                                                    and RGBA with full empty alpha layer
    
    Parameters
    ----------
    img_array: np.ndarray
        the outputs of self.get_crop()
    
    Returns
    -------
    bool: True is empty image.
    
    
    Parameters
    ----------
    img_array:
    
    Returns
    -------
    
    ```
    
  * **def** save_one_grid(*self, save_path, w_id, h_id, page=None, extend=False, skip_empty=True*)<a name='save-one-grid'></a>
    
    ```python
    Clip one grid to 4 layer geotiff file
    
    Parameters
    ----------
    save_path: str
        the path/image_name.tiff
    w_id: int
        the id of self.wgrid_*
    h_id: int
        the id of self.hgrid_*
    page : TiffPage
        TIFF image file directory (IFD) from tifffile.TiffFile.pages[0]
    extend: bool
        True: when cropped image is smaller than grid size, fill with empty data
    skip_empty: bool
        True: when cropped part is empty, ignore save processing
        
    Returns
    -------
    bool, True: succefully write, False: skipeed
    
    Parameters
    ----------
    save_path:
    
    w_id:
    
    h_id:
    
    page=None:
    
    extend=False:
    
    skip_empty=True:
    
    Returns
    -------
    
    ```
    
  * **def** save_all_grids(*self, save_folder, extend=False, skip_empty=True*)<a name='save-all-grids'></a>
    
    ```python
    Save all grid to geotiff tile
    
    Parameters
    ----------
    save_folder: str
        the folder path that save those grid geotiff files
    ingore_empty: bool
        determine whether ignore those image with nodata (or white background)
    
    Returns
    -------
    ignored_grid_list: list, the empty grids are ignored. items are "x_y" grid id string
    
    Parameters
    ----------
    save_folder:
    
    extend=False:
    
    skip_empty=True:
    
    Returns
    -------
    
    ```
    
  * **def** get_shp_fields(*shp_path, encoding='utf-8'*)<a name='get-shp-fields'></a>
    
    ```python
    Read shp field data to pandas.DataFrame, for further json metadata usage
    
    Parameters
    ----------
    shp_path: str, the file path of *.shp
    encoding: str, default is 'utf-8', however, or some chinese characters, 'gbk' is required
    
    Returns
    -------
    field_df: pandas.DataFrame, all shp field records
    
    
    Parameters
    ----------
    shp_path:
    
    encoding='utf-8':
    
    Returns
    -------
    
    ```
    
  * **def** read_proj(*prj_path*)<a name='read-proj'></a>
    
    ```python
    read *.prj file to pyproj object
    
    Parameters
    ----------
    prj_path: str, the file path of shp *.prj
    
    Returns
    -------
    proj: the pyproj object
    
    Parameters
    ----------
    prj_path:
    
    Returns
    -------
    
    ```
    
  * **def** read_shp(*self, shp_path, name_field=None, shp_proj=None, encoding='utf-8'*)<a name='read-shp'></a>
    
    ```python
    read shp file to python numpy object, and also provide the geo coordinate transfrom based on pyproj package
    
    Parameters
    ----------
    shp_path: str, the file path of *.shp
    name_field: str or int, the id or name of shp file fields as output dictionary keys
    shp_proj: pyproj object, default will read automatically from prj file, or given by
              >>> read_shp(..., shp_proj=pyproj.CRS.from_epsg(4326), ...)
    encoding: str, default is 'utf-8', however, or some chinese characters, 'gbk' is required
    
    Returns
    -------
    shp_dict: dict, the dictionary with read numpy polygon coordinates
              {'id1': np.array([[x1,y1],[x2,y2],...]),
               'id2': np.array([[x1,y1],[x2,y2],...]),...}
    
    Parameters
    ----------
    shp_path:
    
    name_field=None:
    
    shp_proj=None:
    
    encoding='utf-8':
    
    Returns
    -------
    
    ```
    
  * **def** get_grid_polygon(*self, h_id, w_id*)<a name='get-grid-polygon'></a>
    
    ```python
    Make a grid to shapely.geometry.Polygon object for intersection use
    
    Parameters
    ----------
    h_id: the id of self.hgrid_*
    w_id: the id of self.wgrid_*
    
    Returns
    -------
    img_bound: shapely.geometry.Polygon object of specified grid
    
    
    Parameters
    ----------
    h_id:
    
    w_id:
    
    Returns
    -------
    
    ```
    
  * **def** crop_polygon_on_grids(*self, polygon_ndarray*)<a name='crop-polygon-on-grids'></a>
    
    ```python
    Clip one polygon by grids
    
    Parameters
    ----------
    polygon_ndarray: np.ndarray
       the polygon described by pixel coordinates
       in the format like [[x_pix1, y_pix1],  # horizontal, vertical order
                           [x_pix2, y_pix2], ...]
    
    Returns
    -------
    out_dict: dict, 
        contains the relationship between grid_name and clipped polygon
        e.g. out_dict = {'grid_x1_y1.tif': [poly1, poly2], 
                         'grid_x2_y1.tif': [poly1], ...}
                where poly1 is the same structrue like previous polygon_ndarray
    
    
    Parameters
    ----------
    polygon_ndarray:
    
    Returns
    -------
    
    ```
    
  * **def** exam_crop_polygon_result(*self, out_dict, tiff_folder, save_name=False, show=False, dpi=300, size_rate=1*)<a name='exam-crop-polygon-result'></a>
    
    ```python
    Exam the accuracy of previous out_dict = self.crop_polygon_on_grids()
    not so necessary and current only support square girds
    
    Parameters
    ----------
    out_dict: dict
        the result of self.crop_polygon_on_grids()
    tiff_folder: str
        the folder path that contains the clipped gird tiff files
    save_name: str or False
        str: the imgpath and name of output file, e.g. 'D:/xxxx/xxxx.jpg'
        False: doesn't save file
    show: bool
        True: show in jupyter-notebook
        False：doesn't show figures
    
    Parameters
    ----------
    out_dict:
    
    tiff_folder:
    
    save_name=False:
    
    show=False:
    
    dpi=300:
    
    size_rate=1:
    
    Returns
    -------
    
    ```
    
  * **def** shp_dict_clip_grids(*self, shp_dict, save_exam=False*)<a name='shp-dict-clip-grids'></a>
    
    ```python
    Clip all polygons by grids, and integrate them to a pandas.DataFrame table
    
    Parameters
    ----------
    shp_dict: dict
        the polygon read result of self.read_shp()
    save_exam: bool
        whether save exam images of clip_grids results by self.exam_crop_polygon_result()
        it will auto load the self.save_folder path defined in previous self.save_all_grids()
    
    Returns
    -------
    grid_df: pandas.DataFrame object
        a dataframe to record the result of clip, like the following table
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
    
    Parameters
    ----------
    shp_dict:
    
    save_exam=False:
    
    Returns
    -------
    
    ```
    
  * **def** dataframe_add_shp_tags(*self, grid_df, field_df, align_field, tag_field*)<a name='dataframe-add-shp-tags'></a>
    
    ```python
    Add label to polygon result of self.shp_dict_clip_grids(), 
       the label data comes from field_df = self.get_shp_fields():
    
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
    
    Parameters
    ----------
    grid_df: pandas.DataFrame
        The shp file clipped by grids result, the output of self.shp_dict_clip_grids()
        with columns of [dict_key, grid_name, polygon_list]
    field_df: pandas.DataFrame
        the shp file field data, the output of self.get_shp_fields()
    align_field: str
        the column key of shp_field, for example:
            Shp fields: {'ID': 0, 'MASSIFID': 1, 'CROPTYPE': 2, 'CROPDATE': 3, ...}
        which is the same data of "dict_key",
            which produced by self.read_shp(..., name_field= "ID" | 0)
    tag_field: str
        the column key of shp_field, for exampe, previous CROPTYPE key
        
    Returns
    -------
    grid_tagged: pandas.DataFrame object
        The 4 column dataframe shows in this function introduction, sorted by "grid_name"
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
    
    Parameters
    ----------
    grid_df:
    
    field_df:
    
    align_field:
    
    tag_field:
    
    Returns
    -------
    
    ```
    
  * **def** dict2json(*clip_dict, json_path, indent=0*)<a name='dict2json'></a>
    
    ```python
    Convert dict to the same structure json file
    
    Parameters
    ----------
    clip_dict: dict
        the dict object want to save as json file
    json_path: str
        the path including json file name to save the json file
        e.g. "D:/xxx/xxxx/save.json"
    
    Parameters
    ----------
    clip_dict:
    
    json_path:
    
    indent=0:
    
    Returns
    -------
    
    ```
    
  * **def** save_jsons(*self, grid_tagged, json_folder, minimize=True*)<a name='save-jsons'></a>
    
    ```python
    Save the tagged shp polygon clip result to json file, for deeplearing use
        The single json file has the following structure:
            {
              "version": "4.5.6",  # the Labelme.exe version, optional
              "flags": {},
              "imagePath": "xxxx.tiff",
              "imageHeight": 1000,
              "imageWidth": 1000,
              "imageData": null,
              "shapes": [{ }, { }, { }]
            }             |    |    |
        for each {} items in shapes:
            {
              "label": "field",
              "group_id": null,
              "shape_type": "polygon",
              "flags": {},
              "points": [[x1, y1], [x2, y2], [x3, y3]]  # with or without the first point
            }
    
    Parameters
    ----------
    grid_tagged: pandas.DataFrame
        the output of self.dataframe_add_shp_tags()
    json_folder: str
        the folder or path to save those json files
    minimize: bool
        True:  {"name":"lucy","sex":"boy"}
        False：
               {
                  "name":"lucy",
                  "sex":"boy"
               } 
    
    Parameters
    ----------
    grid_tagged:
    
    json_folder:
    
    minimize=True:
    
    Returns
    -------
    
    ```
