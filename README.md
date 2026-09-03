# Dux Extended 游戏分体键盘

一个使用 [Ergogen](https://ergogen.xyz/) 设计的分体式人体工学游戏键盘，主要面向 FPS、格斗和 2D 游戏。

## 布局

- 左右各有 4×5 主键区
- 左右各有 4 键方向键式拇指区
- 左右内侧各有 2 个功能键
- 右侧带独立方向键区
- 标准 MX 1u 键距：19.05 × 19.05 mm

## 硬件

- Cherry MX 兼容轴体
- MX 热插拔与焊接安装
- 14 × 14 mm 定位板开孔
- nice!nano 控制器
- 每键独立二极管
- TRRS 分体连接
- 可翻转 PCB 封装

## 文件

- `left.yaml`：左半键盘
- `right.yaml`：右半键盘

两份配置均包含按键坐标、PCB、定位板和简单外壳定义。

## 本地生成

需要先安装 Node.js 和 Ergogen：

```powershell
npm install -g ergogen
```

在项目目录执行：

```powershell
ergogen left.yaml -o output/left
ergogen right.yaml -o output/right
```

生成结果包括 SVG 轮廓、KiCad PCB 和外壳模型等文件。

## 打板前检查

在 KiCad 中打开生成的 PCB，并至少完成以下检查：

- 运行 DRC
- 检查 MX 热插拔座与二极管是否碰撞
- 检查板框、安装方向和左右连接
- 以 100% 比例打印定位板，确认手型和键帽间距
- 确认 Gerber、钻孔及定位板厚度符合制造要求

本仓库目前只包含硬件设计，不包含 ZMK/QMK 固件。
