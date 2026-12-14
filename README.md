# 广东医科大学 · 湛江校区

把校园照片和下面这句话一起发给能下载文件、操作 Blender 的 AI 即可。

```text
请下载广东医科大学湛江校区模型（https://github.com/wwwen8878-maker/GDMU-Zhanjiang/raw/refs/heads/main/model/GDMU-Zhanjiang-V7.1.blend），用 Blender 对照我发的校园照片补全细节。看不清的地方保留原样，告诉我还要从哪个角度补拍。请另存新版并给我看前后对比。
```

[使用许可](LICENSE.md) · 个人免费使用和修改，禁止商用。

**[下载 V7.1 可编辑模型](https://github.com/wwwen8878-maker/GDMU-Zhanjiang/raw/refs/heads/main/model/GDMU-Zhanjiang-V7.1.blend)** · [实景对照与还原说明](V7.1.md) · [历史版本 V5](model/GDMU-Zhanjiang-V5.blend)

V7.1 细化了南门门岗和伸缩门、天虹桥扇形铺砖、综合楼侧窗、湖心亭柱础与栏杆，并校正了运动场球网和标线的位置。使用 Blender 5.1.2 验证。

![V7 八个机位渲染](preview/v7-views.jpg)

上图为 V7 渲染。V7.1 校正了运动场新增构件的朝向，下图为修正后的实景模型渲染。

![V7.1 运动场](preview/v7.1-field.jpg)
## 打开模型

在 GitHub 打开 [GDMU-Zhanjiang-V7.1.blend](https://github.com/wwwen8878-maker/GDMU-Zhanjiang/raw/refs/heads/main/model/GDMU-Zhanjiang-V7.1.blend)，选择下载原始文件。文件约 344.26 MB，内嵌全部 62 个在用图像资源。若下载到的文件只有一百多字节，说明拿到的是 Git LFS 指针，请按下方方式拉取完整文件。

安装 Git LFS 并登录有仓库访问权限的 GitHub 账号后，运行以下命令。

~~~sh
git lfs install
git clone https://github.com/wwwen8878-maker/GDMU-Zhanjiang.git
cd GDMU-Zhanjiang
git lfs pull
~~~

用 Blender 打开 model 目录里的工程。按数字键盘 0 进入相机视图，按空格播放。时间轴为第 1 至 576 帧，每秒 24 帧，包含 8 个分镜机位。场景共 4,412 个物体，保留 27 台相机。部分树木在编辑视图中以线框或边界框显示，渲染时会显示完整几何体。

## V5 历史预览

| 南门 | 湖心亭 |
| --- | --- |
| ![南门模型](preview/gate.jpg) | ![湖心亭模型](preview/pavilion.jpg) |

## 版本与来源

本仓库保留 V5 和 V7.1 校园工程。预览图来自模型渲染。校外楼群、植被和部分建筑尺度经过估算与艺术处理，适合镜头设计与校园漫游，未经校方审定。

- 建筑造型参考[广东医科大学校园风光](https://www.gdmu.edu.cn/xyfg.htm)。
- 校园平面参考 © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，采用 ODbL 1.0。
- 部分天空、材质与植物来自 [Poly Haven](https://polyhaven.com/)，采用 CC0。

[文件校验值](SHA256SUMS)可用于确认下载完整。工程保留原始打包资源和项目中的文件路径，无需另行下载贴图。
