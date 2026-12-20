![七里滨步行模拟器](logo.png)

# 七里滨步行模拟器

以七里滨 V5.4 为底本的步行漫游与 Blender 场景资源。Godot Windows 可执行版与 Blender 工程一并发布；交接资料未上传。

![海滩场景](docs/beach_anime.png)

## 下载

| 内容 | 文件 | 大小 |
| --- | --- | --- |
| Blender 场景 | [Shonan_V5.4_Blender.zip](https://github.com/buyimeng/shichirigahama-walking-simulator/releases/download/v2.0.0/Shonan_V5.4_Blender.zip) | 1.84 GB |
| 游戏核心（exe / pck / 说明 / 截图 / Credits） | [Shonan_V5.4_Game_Core.zip](https://github.com/buyimeng/shichirigahama-walking-simulator/releases/download/v2.0.0/Shonan_V5.4_Game_Core.zip) | 328 MB |
| 游戏数据 A（data 根目录文件） | [Shonan_V5.4_Game_Data_A.zip](https://github.com/buyimeng/shichirigahama-walking-simulator/releases/download/v2.0.0/Shonan_V5.4_Game_Data_A.zip) | 1.63 GB |
| 游戏数据 B + 地图（data 子目录 / map） | [Shonan_V5.4_Game_Data_B_Map.zip](https://github.com/buyimeng/shichirigahama-walking-simulator/releases/download/v2.0.0/Shonan_V5.4_Game_Data_B_Map.zip) | 1.49 GB |

把 3 个 Game 压缩包解压到**同一目录**，即可还原完整的 `Shonan_V5.4_动画漫游` 文件夹。Blender 包单独解压即可。

![校门场景](docs/gate_anime.png)

## 游玩操作

- `从海滩开始.cmd`：从向海机位进入；`Shonan.exe`：从原版西门进入。
- WASD 移动，鼠标环顾，滚轮调视野，按下滚轮恢复。
- F6 切换动画 / 原有着色，F 切换画质，F3 看帧率，G 为灰度检查（正常游玩保持关闭）。
- N 自由飞行（空格上升、Ctrl 下降），H 隐藏界面，B 导览，F7 下一站，Esc 暂停后 Q 退出。

## Blender 场景

打开 `Shonan_V5.4.blend`，图像已打包进工程。米制单位，X 向东、Y 向北、Z 向上。小键盘 0 切相机视图，时间轴输入帧号查看地点：20 海岸、40 校名、60 教室、80 西门、100 站前、120–160 沿线路段、180 河口、220 沿线全貌。

## 制作与标注

制作：本人与朋友 JJ。辅助模型：GPT 6.3 Astra。

非官方作品，不表示沿线单位参与或认可。地理数据来自神奈川县航空激光测绘数据（CC BY 4.0）、PLATEAU 3D 城市模型、国土地理院地理院瓦片；材质与天空来自 Poly Haven（CC0）；字体与 Godot 许可全文见游戏包内 `Credits/`。请勿用作实地导航、施工测绘或商业素材。

## 免责声明

- 本作为非官方个人作品，不表示沿线单位、铁路、车站或学校等相关方参与或认可；标志与名称仅作地点识别。
- 仅供个人学习、研究、欣赏与非商业体验。未经相关权利人许可，不得用于商业用途、商业素材或商业分发。
- 场景为艺术近似，不作为实地导航、乘车指引、施工测绘、线路安全依据或某一时点的真实状态证明。
- 附件为原始工程与 Godot 导出文件，未附加安装器、捆绑软件或恶意脚本；`Shonan.exe` 是 Godot 游戏本体，建议下载后自行做安全扫描。
- 地理数据与材质来源见包内 `Credits/`：神奈川县航空激光测绘数据（CC BY 4.0）、PLATEAU、国土地理院、Poly Haven（CC0）等。
发布页：[v2.0.0](https://github.com/buyimeng/shichirigahama-walking-simulator/releases/tag/v2.0.0)
