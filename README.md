# 折印 Fold90

**可折叠的模块化 3D 打印机**　·　Foldable Modular 3D Printer

层出三维 LayerSpring 3D

[看 30 秒短片《一张 A4》](https://raw.githubusercontent.com/CodyNing-desi/foldable-printer-showcase/main/public/fold90/Fold90-A4.mp4)　·　[阅读 16 页使用手册](public/fold90/Fold90_A5.pdf)　·　[体验 15 种构型的筛选过程](https://codyning-desi.github.io/foldable-printer-showcase/)

![折印 Fold90 展开状态，双柱龙门横跨打印床](public/fold90/01_hero.jpg)

## 把桌面留给下一步

画草图、打样、装配，常常都在同一张桌子上完成。打印机只在打样时工作，高高的机架却一直占着位置。Fold90 把打印头设计成可拆换的模块，取下打印头后，龙门可以向后放平，再沿底座向前滑回，方便整机收进低矮的储物空间。

| 放平龙门 | 滑回底座 |
| :---: | :---: |
| ![卸下打印头后，双柱龙门绕柱脚向后翻转](public/fold90/02_middle.jpg) | ![放平后的龙门沿滑轨回到收纳位](public/fold90/03_end.jpg) |
| 后倒 90° | 回滑 196 mm |

图中为设计渲染，角度和行程为设计值。重新展开后，两侧柱脚靠止挡定位，再锁紧滑座。多次折展后的复位精度仍待测量。

## 一台主机，两种打印头 · MODULAR SYSTEM

| 标配 · PLA 打印头 | 扩展 · 蜡烛打印头 |
| :---: | :---: |
| <img src="public/fold90/05_unit.jpg" alt="装上常规 PLA 打印头的主机渲染图" width="320"> | <img src="public/fold90/20_wax.jpg" alt="蜡烛打印头专用滑车与推料机构渲染图" width="270"> |
| 工程样机已完成 PLA 首层、校准方块和 3DBenchy 小船打印。 | 使用专用滑车。当前仅作冷态试配，整机蜡材打印待验证。 |

两个模块共用主机和运动系统，一次安装一个。换头前需先冷却、断电，装回后重新检查喷嘴高度与限位。**机外独立干燥箱**负责备料和导丝，收纳时与主机分开。

## 从构型筛选到实物

[交互展示站](https://codyning-desi.github.io/foldable-printer-showcase/)保留了早期 15 种构型的取舍。可以转动模型、回看折叠轨迹，比较小体积与结构刚度之间的取舍。最终样机采用双柱龙门。配套的 Fold90 Studio 提供切片预设和设备控制入口，整机联调仍在进行。

**课程团队**　主机与电控由第 11 组负责，蜡烛打印头由第 8 组负责，耗材干燥与理线由第 7 组负责。

[下载使用手册 PDF](https://codyning-desi.github.io/foldable-printer-showcase/fold90/Fold90_A5.pdf)　·　[查看筛选依据](public/evidence/)　·　[运行展示站源码](docs/SHOWCASE_DEVELOPMENT.md)
