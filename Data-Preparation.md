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

<table>
<thead>
  <tr>
    <th>Default (默认)</th>
    <th>Specify (自定义)</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td valign="top">:page_facing_up:project_name_time.p4d<br />:file_folder:project_name_time<br />:wavy_dash::page_facing_up:project_name_time.log<br />:wavy_dash::file_folder:1_initial<br />:wavy_dash::wavy_dash::file_folder:images<br >:wavy_dash::wavy_dash::file_folder:params<br />:wavy_dash::file_folder:2_densification<br />:wavy_dash::wavy_dash::file_folder:3d_mesh<br />:wavy_dash::wavy_dash::file_folder:point_cloud<br />:wavy_dash::wavy_dash::wavy_dash::page_facing_up:project_name_time_densified_point_cloud.ply<br />:wavy_dash::wavy_dash::file_folder:project_data<br />:wavy_dash::file_folder:3_dsm_ortho<br />:wavy_dash::wavy_dash::file_folder:1_dsm<br />:wavy_dash::wavy_dash::wavy_dash::page_facing_up:project_name_time_dsm.tif<br />:wavy_dash::wavy_dash::file_folder:2_mosaic<br />:wavy_dash::wavy_dash::wavy_dash::page_facing_up:project_name_time_mosaic_group1.tif<br />:wavy_dash::file_folder:4_index<br /></td>
    <td valign="top">:file_folder:time<br />:wavy_dash::file_folder:images<br >:wavy_dash::file_folder:params<br />:wavy_dash::page_facing_up:project_name_time_densified_point_cloud.ply<br />:wavy_dash::page_facing_up:project_name_time_dsm.tif<br />:wavy_dash::page_facing_up:project_name_time_mosaic_group1.tif<br /></td>
  </tr>
</tbody>
</table>


# 2. Region of Interest (ROI) Marking

## 2.1 Marking ROI on digital images

The [LabelMe](https://github.com/wkentaro/labelme) is used to mark ROI on digital images, please refer to [releases](https://github.com/wkentaro/labelme/releases) to download the execuatable file.

>   使用[LabelMe](https://github.com/wkentaro/labelme)来进行普通照片的标注，请参考[releases](https://github.com/wkentaro/labelme/releases)来下载可执行的文件。



the json file could be downloaded [[static/data-preparation/test.json]]

## 2.2 Marking ROI on point cloud

要增加如何读入numpy的代码

提一嘴dxf文件格式

## 2.3 Marking ROI on GIS maps

