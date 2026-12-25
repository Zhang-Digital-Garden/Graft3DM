# Graft3DM

**Rhino 7 / 8 / 9 ↔ Blender 4.0 – 5.3 实时双向桥接与参数化 CAD 标注插件**  
由 **Zhang's Digital Garden** 开发与维护。

---

## 下载最新版本

前往右侧 **[Releases](https://github.com/Zhang-Digital-Garden/Graft3DM/releases/latest)** 页面下载最新加密发行包 **`Graft3DM-v1.0.0-enc.zip`**。

---

## 核心特性（v1.0.0）

- **全版本兼容**：深度兼容 **Rhino 7 / Rhino 8 全 SR（8.0 ~ 8.32+）/ Rhino 9** 与 **Blender 4.0 ~ 5.3**，一键安装与彻底卸载 Rhino 侧插件。
- **实时双向同步 + 纯变换矩阵通道**：
  - 实时同步中移动 / 旋转 / 缩放已推送物件仅发送 4×4 矩阵（KB 级），零重新网格化、彻底消除拖手卡顿；
  - 支持网格、细分（SubD）、NURBS/Bezier 曲线（批量 `.curvepack` 合包）、图块实例、宝石、点云、CageEdit/晶格、参考图、相机与 **Rhino 灯光（点光 / 聚光 / 日光 / 矩形面光）**。
- **非破坏性同步与统一材质桥接**：
  - Rhino 更新几何时自动保留 Blender 侧用户手动添加的修改器（Bevel / Array / Solidify / Geometry Nodes 等）、手改材质节点与手展 UV，并支持一键「强制覆盖材质」；
  - 完整支持 PBR 材质与贴图双向同步，及 `.3dm` 文件直接拖拽导入。
- **可选曲面转细分（QuadRemesh）**：默认保持高保真 NURBS 网格与解析法线；按需开启 Rhino 原生 `QuadRemesh` 输出可控面数的全四边形细分体。
- **参数化 CAD 标注系统**：内置 12 类 CAD 标注（水平/垂直/对齐 + 180° 方向翻转、三轴、角度、直径、椭圆、环距、双线间距、临近/原点距离、引线、文字、中心标记），附带快捷饼菜单（`Ctrl+Shift+D`）与内置离线交互式使用手册。

---

## 快速安装

1. 在 [Releases](https://github.com/Zhang-Digital-Garden/Graft3DM/releases/latest) 下载 `Graft3DM-v1.0.0-enc.zip`（**无需解压**）。
2. 打开 **Blender** → **编辑 (Edit)** → **偏好设置 (Preferences)** → **获取扩展 (Get Extensions)**（或插件安装）→ 右上角下拉菜单选 **从磁盘安装 (Install from Disk...)**，选择下载的 zip 包。
3. 在 **Graft3DM** 插件设置中输入授权序列号激活，点击 **一键安装 / 更新 Rhino 侧插件**，重启 Rhino 即可开始双端互通。
4. 插件内随时点击 **使用手册** 可在浏览器查看完整离线交互教程。

---

## 版权与说明

Copyright © Zhang's Digital Garden. All rights reserved.  
本公开仓库仅用于托管官方发行安装包与更新发布说明。
