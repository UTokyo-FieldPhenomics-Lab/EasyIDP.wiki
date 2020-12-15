# Contents | 目录

-   [1. SfM-MVS software outputs organization | 三维重建软件输出文件整理](#1-sfm-mvs-software-outputs-organization)
-   [2. Region of Interest \(ROI\) Marking | 感兴趣区域标注](#2-Region-of-Interest-ROI-Marking)
    -   [2.1 Marking ROI on digital images | 普通照片上的ROI标注](#2-1-Marking-ROI-on-digital-images)
    -   [2.2 Marking ROI on point cloud | 点云上的ROI标注](#2-2-Marking-ROI-on-point-cloud)
    -   [2.3 Marking ROI on GIS maps | 地图上的ROI标注](#2-3-Marking-ROI-on-GIS-maps)

# 1. SfM-MVS software outputs organization

The package natively supports using SfM-MVS software project file or folder directly. For better field data management of users, the package also accepts specify the path of required files once user putting those outputs into other folders.

>   目前这个软件包天然的支持原始的三维重建软件项目文件或文件夹的直接识别和导入，并且为了用户更好的数据管理，这个软件包也支持用户给定具体的文件路径，以便用户把三维重建的这些输出分门别类的归类到其他文件夹里面

**Pix4D**

| Default                                                      | Specify |
| ------------------------------------------------------------ | ------- |
| :page_facing_up:project_name_time.p4d<br />:file_folder:project_name_time<br />├─:page_facing_up:project_name_time.log<br />├─:file_folder:1_initial<br />│  ├─:file_folder:images<br >│  ├─:file_folder:params<br />├─:file_folder:2_densification |         |

# 2. Region of Interest (ROI) Marking

## 2.1 Marking ROI on digital images

## 2.2 Marking ROI on point cloud

要增加如何读入numpy的代码

提一嘴dxf文件格式

## 2.3 Marking ROI on GIS maps

