[[static/easyidp_head.svg]]

<p align="center">
  <img alt="GitHub code size in bytes" src="https://img.shields.io/github/languages/code-size/UTokyo-FieldPhenomics-Lab/EasyIDP?style=plastic">
  <img alt="GitHub" src="https://img.shields.io/github/license/UTokyo-FieldPhenomics-Lab/EasyIDP?style=plastic">
  <img alt="GitHub top language" src="https://img.shields.io/github/languages/top/UTokyo-FieldPhenomics-Lab/EasyIDP?style=plastic">
</p>

# EasyIDP | 中间数据处理助手 | 中間処理ツール
EasyIDP (Easy Intermediate Data Processor), A tool to build a bridge from structure from motion (SfM)  outputs, including point cloud data(PCD), orthomosaic (digital ortho maps, DOM), digital surface model(DSM), to plant phenotyping inputs. Currently, Pix4D projects are supported and Agisoft or other open source software adaptation is on the way. This package is under heavy construction, thus do not use it in productive codes. However, playing with it is totally welcome now, and it will be great to receive your issues, suggestions and pull requests

> EasyIDP(中间数据处理助手)是一个用来对接植物表型处理与`运动恢复结构`(SfM)三维重建软件的各类输出文件的工具，如点云、`正射影像`(DOM)、`数字高程模型`(DSM)等。目前暂时支持Pix4D，Agisoft和其他开源重建软件的适配尚在计划中。目前这个包还在频繁的重构中，因此不要把它应用在生产环境里，但是很欢迎没事玩玩它，也很容易能收到你们的issue、建议和修改请求。

**Core features | 特性**

* Support several file formats (GIS \*.shp, annotation \*.json, 3D polygon \*.dxf) as region of interest (ROI)

  > 支持shp、json和3D dxf 文件作为`兴趣区域`(ROI)的标记的输入文件

* Transform ROI on DOM, DSM, and PCD to correspond position on raw images.

  > 能把DOM、DSM和点云上的兴趣区域，找到在原始图片上对应的位置

* Clip or segment DOM, DSM, and PCD to given size grids or given ROI sectors.

  > 能把DOM、DSM和点云按照给定大小的栅格或兴趣区域裁剪为小块

**Contribute | 贡献代码**

EasyIDP is open-source and welcome community supports. You can contribute to this project in several ways as follows:

>   EasyIDP是一个开源项目，并且欢迎社区支持，你可以通过以下方式来对该项目贡献代码：

- Implement new features (实现新功能)
- Help test new features (帮助测试新特性)
- Report bugs/problems (汇报bug和问题)
- Write wiki documentation (编写帮助文档)

Currently, you can contribute codes via GitHub：

>   目前，你可以通过Github平台来贡献代码：

1. Clone (Fork) or download from project GitHub pages.

    >   从项目Github界面下载或克隆项目

2. Create new features in your fork, write comment and unit tests.

    >   在你克隆的分支项目中修改代码，并书写代码注释和单元测试

3. Pull request to the master branch.

    >   提交合并请求

4.  And waiting for review process.

    >   等待项目组检查该修改

**Reference | 引用**

Please cite this paper if this project helps you

> 如果您的研究受益于该项目，请引用我们的论文(尚在准备中)

```bib
@Article{wang_easyidp_2021,
AUTHOR = {Wang, Haozhou and Duan, Yulin and Shi, Yun and Kato, Yoichiro and Ninomiya, Seish and Guo, Wei},
TITLE = {EasyIDP: A Python Package for Intermediate Data Processing in UAV-Based Plant Phenotyping},
JOURNAL = {Remote Sensing},
VOLUME = {13},
YEAR = {2021},
NUMBER = {13},
ARTICLE-NUMBER = {2622},
URL = {https://www.mdpi.com/2072-4292/13/13/2622},
ISSN = {2072-4292},
ABSTRACT = {Unmanned aerial vehicle (UAV) and structure from motion (SfM) photogrammetry techniques are widely used for field-based, high-throughput plant phenotyping nowadays, but some of the intermediate processes throughout the workflow remain manual. For example, geographic information system (GIS) software is used to manually assess the 2D/3D field reconstruction quality and cropping region of interests (ROIs) from the whole field. In addition, extracting phenotypic traits from raw UAV images is more competitive than directly from the digital orthomosaic (DOM). Currently, no easy-to-use tools are available to implement previous tasks for commonly used commercial SfM software, such as Pix4D and Agisoft Metashape. Hence, an open source software package called easy intermediate data processor (EasyIDP; MIT license) was developed to decrease the workload in intermediate data processing mentioned above. The functions of the proposed package include 1) an ROI cropping module, assisting in reconstruction quality assessment and cropping ROIs from the whole field, and 2) an ROI reversing module, projecting ROIs to relative raw images. The result showed that both cropping and reversing modules work as expected. Moreover, the effects of ROI height selection and reversed ROI position on raw images to reverse calculation were discussed. This tool shows great potential for decreasing workload in data annotation for machine learning applications.},
DOI = {10.3390/rs13132622}
}
```

The source code of LaTeX paper (论文的​LaTeX​源代码): https://github.com/HowcanoeWang/EasyIDP.paper 

# Getting Started | 开始

* [[Environment Setup]] (环境搭建)

* [[Installing from PyPi]] (从PyPi安装)

* [[Using Source Codes]] (直接使用源码)


# Description | 说明

* [[Data Preparation]] (数据准备)
  
* [[Package Usage]] (包使用方法)

# Python API | 接口

The latest version of `easyidp` is under rebuild, and most of the APIs of `easyric` will be deprecated (but won't be removed).

>   最新版`easyidp`正在进行底层重构，目前大部分的`easyric`接口都会被弃用(但不会被移除)

Previous version (较老的版本):

- [[easyric.calculate]]
- [[easyric.caas_lite]]
- [[easyric.external]]
- [[easyric.io]]
- [[easyric.objects]]