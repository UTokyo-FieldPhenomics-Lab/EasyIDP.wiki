# Background | 背景

In the most cases, the region of interest (ROI) is not perfectly fit the rectangle image boundary, and the other part is not what we need, and "mute" them will make the later analysis easier

> 大部分情况下，感兴趣区域(ROI)并不能完美的符合矩形图片的边界，外部的那些部分是我们不需要的，将它排除可以降低后续数据处理的难度

[[static/Transparency-Geotiff/crop_png.png]]

For GeoTiff, there are two methods to mark the transparency part, for equalized RGB type or reflectance type respectively. Please check [Pix4D | Relectance map vs Orthomosaic](https://support.pix4d.com/hc/en-us/articles/202739409-Reflectance-map-vs-orthomosaic) for more details

1. provide an extra mask layer (channel), like PNG image format does. This suits for RGB GeoTiff type (e.g. Orthomosaic DOM). Their values are equalized and stretched into integer ranging from 0 to 255. This method can represent different transparency strength without lossing original pixel values.
2. change pixel value to -10000 (default, or other no-data value specified in geotiff tag). This method suits for Reflectance GeoTiff type (e.g. DSM, multispectral map). Their values are not stretched, and different layer has different value ranges

> 对于GeoTiff有两种制作透明部分的方法，分别是用来对付RGB类和反射波谱类。查看下面的网站获取更多信息：[Pix4D | Relectance map vs Orthomosaic](https://support.pix4d.com/hc/en-us/articles/202739409-Reflectance-map-vs-orthomosaic) 
>
> 1. 像PNG格式那样使用额外的alpha图层来表示透明度，适合RGB图像类的GeoTiff，如正摄影像DOM等。像素的数值被均衡和拉伸成为0-255范围内的整数。这个方法可以表示不同的透明度程度，并且不会丢失原本的像素信息
> 2. 直接把透明地方的像素值修改为-10000(默认值，或者其他Geotiff无数据标签指定的值)。这个方法适合反射波谱类的Geotiff，如地形图DSM，多光谱图。像素值没有进行任何拉伸处理，不同的图层可以拥有完全不同的数值范围
>

## Check Data | 数据检查

For example, we have 2 different type of Geotiff data, `index_trans.tif` is reflectance map while `mosaic_trans.tif` is RGB map.

> 例如，我们有下面两个不同的Geotiff数据，`index_trans.tif`是反射波谱图而`mosaic_trans.tif`是RGB图


[[static/Transparency-Geotiff/ref_rgb.png]]

The data can be loaded by `tifffile` package or `rasterio`(hard to install sometimes, but please check the docs for more detail about GeoTiff masks: [RasterIO docs | Nodata Masks](https://rasterio.readthedocs.io/en/latest/topics/masks.html))

> 具体的像素数据可以用`tifffile`包，或者比较难安装的`rasterio`包（但请务必查看文档里面的GeoTiff无数据掩膜部分：[RasterIO docs | Nodata Masks](https://rasterio.readthedocs.io/en/latest/topics/masks.html)）

```python
>>> import tifffile as tf
>>> tif_rgb = tf.TiffFile("mosaic_trans.tif")   # RGB map
>>> tif_ref = tf.TiffFile("index_trans.tif")   # Reflectance map
>>> page_rgb = tif_rgb.pages[0]  # read the first page of pyramid 
>>> page_ref = tif_ref.pages[0]  # 读取金字塔的第一层

#######################################
# check Geotiff tags | 检查Geotiff的标签
>>> print(page_ref.tags)
TiffTag 256 ImageWidth @24 SHORT @36 17520
TiffTag 257 ImageLength @44 SHORT @56 19056
...
# This is the nodata tag | 这个就是无数据的标签
TiffTag 42113 GDAL_NODATA @384 ASCII[7] @396 -10000

##########################################
# check Geotiff values | 检查Geotiff像素值
>>> page_rgb.asarray().shape  # RGB
(19056, 17520, 4)
>>> page_ref.asarray().shape  # reflectance
(19056, 17520, 3)

#-------------------------------
# RGB value and its range | RGB的值和范围
>>> page_rgb.asarray()[:,:,2]  # the third layer | 第三图层
array([[0, 0, 0, ..., 0, 0, 0],
       [0, 0, 0, ..., 0, 0, 0],
       [0, 0, 0, ..., 0, 0, 0],
       ...,
       [0, 0, 0, ..., 0, 0, 0],
       [0, 0, 0, ..., 0, 0, 0],
       [0, 0, 0, ..., 0, 0, 0]], dtype=uint8)
>>> page_rgb.asarray()[:,:,2].min()
0
>>> page_rgb.asarray()[:,:,2].max()
255

#-------------------------------
# Reflectance value and its range | 反射波谱的值和范围
>>> page_ref.asarray()[:,:,2]
array([[-10000., -10000., -10000., ..., -10000., -10000., -10000.],
       [-10000., -10000., -10000., ..., -10000., -10000., -10000.],
       [-10000., -10000., -10000., ..., -10000., -10000., -10000.],
       ...,
       [-10000., -10000., -10000., ..., -10000., -10000., -10000.],
       [-10000., -10000., -10000., ..., -10000., -10000., -10000.],
       [-10000., -10000., -10000., ..., -10000., -10000., -10000.]],
      dtype=float32)
>>> page_ref.asarray()[:,:,2].max()
254.93721
```