# 广东医科大学 · 湛江校区

广东医科大学湛江校区的可编辑三维外景模型，包含南门、天虹桥、映月湖、湖心亭、综合楼、图书馆与运动场。使用 Blender 5.1.2 打开验证。

![湛江校区模型鸟瞰](preview/campus.jpg)

## 打开模型

在 GitHub 打开 [GDMU-Zhanjiang-V5.blend](model/GDMU-Zhanjiang-V5.blend)，选择下载原始文件。文件约 247 MB，内嵌全部 59 个在用图像资源。若下载到的文件只有一百多字节，说明拿到的是 Git LFS 指针，请按下方方式拉取完整文件。

安装 Git LFS 并登录有仓库访问权限的 GitHub 账号后，运行以下命令。

~~~sh
git lfs install
git clone https://github.com/wwwen8878-maker/GDMU-Zhanjiang.git
cd GDMU-Zhanjiang
git lfs pull
~~~

用 Blender 打开 model 目录里的工程。按数字键盘 0 进入相机视图，按空格播放。时间轴为第 1 至 576 帧，每秒 24 帧，包含 8 个分镜机位。场景共 4,403 个物体，保留 27 台相机。部分树木在编辑视图中以线框或边界框显示，渲染时会显示完整几何体。

| 南门 | 湖心亭 |
| --- | --- |
| ![南门模型](preview/gate.jpg) | ![湖心亭模型](preview/pavilion.jpg) |

## 版本与来源

本仓库收录 V5 校园工程。预览图来自模型渲染。校外楼群、植被和部分建筑尺度经过估算与艺术处理，适合镜头设计与校园漫游，未经校方审定。

- 建筑造型参考[广东医科大学校园风光](https://www.gdmu.edu.cn/xyfg.htm)。
- 校园平面参考 © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，采用 ODbL 1.0。
- 部分天空、材质与植物来自 [Poly Haven](https://polyhaven.com/)，采用 CC0。

[文件校验值](SHA256SUMS)可用于确认下载完整。工程保留原始打包资源和项目中的文件路径，无需另行下载贴图。
