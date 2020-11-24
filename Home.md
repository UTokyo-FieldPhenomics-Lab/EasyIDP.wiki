[[static/easyidp_logo.png]]

# EasyIDP | 数据中转助手
EasyIDP (Easy Intermediate Data Processor), A tool to build a bridge from structure from motion (SfM)  outputs (PCD, point cloud data; orthomosaic (DOM); DSM, digital surface model) to plant phenotyping inputs. Currently, Pix4D project are supported. (Agisoft adaptation is on the way)

```diff
+ EasyIDP(数据中转助手)是一个对接植物表型处理与`运动恢复结构`(SfM)三维重建软件输出文件的工具，包括点云、`正射影像`(DOM)、`数字高程模型`(DSM)等。目前暂时支持Pix4D，Agisoft和其他开源重建软件的适配尚在计划中。+
```

**Core features | 特性**

* Support several file formats (GIS \*.shp, annotation \*.json, 3D polygon \*.dxf) as region of interest (ROI)

  <span style=“color:green;”>支持shp、json和3D dxf 文件作为`兴趣区域`(ROI)的标记的输入文件</span>

* Transform ROI on DOM, DSM, and PCD to correspond position on raw images.

  能把DOM、DSM和点云上的兴趣区域，找到在原始图片上对应的位置

* Clip or segment DOM, DSM, and PCD to given size grids or given ROI sectors.

  能把DOM、DSM和点云按照给定大小的栅格或兴趣区域裁剪为小块

**Reference | 引用**

Please cite this paper if this project helps you

如果您的研究受益于该项目，请引用我们的论文(尚在准备中)

```bib
@article{wang_easyidp_2021,
 author = {Haozhou Wang and Wei Guo},
 title = {EasyIDP: A python package for intermediate data processing of 3D based plant phenotyping},
 journal = {Plant Methods},
 volume = {},
 number = {},
 year = {In perpare},
 pages = {},
 doi = {},
 };
```


# Getting Started | 开始

* [[Environment Setup]] (环境搭建)

* [[Installing from PyPi]] (从PyPi安装)

* [[Using source codes]] (直接使用源码)

# Contribute | 贡献代码 

* [[Contribute]]


# Tutorial | 教程

* [[Basic]]
* [[Advanced]]
* [[Reference]]

# Python API | 接口

Previous version (较老的版本):

- [[easyric.calculation]]
- [[easyric.external]]
- [[easyric.io]]
- [[easyric.objects]]
- [[easyric.ui]]