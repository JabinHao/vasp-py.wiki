这一部分介绍一下一些常用的第一性原理计算软件及数据处理软件
# 1. 计算软件
## 1.1 Materials Studio
严格来讲MS并不只是一款计算软件，而是一个集合了多种模块(截止目前已经集成了16个工具包、22个功能模块)的集成软件平台，由BIOVIA公司(原来叫 Accelrys，2014年被法国Dassault Systèmes公司收购后改名为BIOVIA) 开发维护。
>Materials Studio 是一个用于材料模拟和建模的软件，是一个主从式架构的软件包，客户端运行在基于 Microsoft Windows 的个人电脑上，服务器则运行在基于 Windows 或者 Linux 的个人电脑、LinuxIA-64 工作站（如硅谷图形公司（SGI）的 Altix）或是 HP XC 集群上。   

### Materials Studio模块概览：  
**材料可视化工具**
* Materials Visualizer即MS的主界面，强大的可视化及建模工具   

**量子力学方法**
* CASTEP(Cambridge Sequential Total Energy Package)  
预测电子、光学以及结构性质。
* DMol3：原子轨道线性组合方法  
功能与Castep类似，但Dmol除了可以算周期性的结构外，还可以算非周期性的原子团簇、分子、聚合物等等
* QMERA 量子力学 / 分子力学杂化方法
* ONETEP 线性标度方法
* DFTB+ 紧束缚近似方法
* VAMP 原子轨道线性组合方法
* CANTERA 化学反应动力学
* NMR CASEP 预测分子和固态材料的关键磁共振特性，如NMR化学位移和电场梯度张量

**经典模拟方法**  
* COMPASS II 高精度力场
* Forcite Plus 包含各种通用力场
* GULP 包含各种针对无机体系的专用力场
* Amorphous Cell 无定形模型搭建工具
* Adsorption Locator 吸附位、 吸附构象搜索
* Blends 混合体系相容性研究
* Conformers 聚合物构象研究
* Sorption 预测基础性质，比如吸附位、吸附等温线（或加载曲线）和亨利常数
 
**介观模拟方法**  
* Mesocite 耗散粒子动力学、 粗粒化分子动力学
* MesoDyn 平均场密度泛函方法

**有限元模拟** 
* MesoProp 基于位移法的固定网格有限元分析工具

**晶体、 结晶与仪器分析方法**  
* Polymorph Predictor 基于力场找到分子的稳定堆积
* X 射线、 中子、 电子衍射谱解析工具包  
    * Reflex, Reflex Plus, Reflex QPA：辅助衍射数据的解释以确定晶体构型，以及验证实验和计算的数据  
    * X-Cell：指示中等和高质量的粉末衍射数据，包括来自 X 光、中子或是电子辐射源的衍射数据。
* Morphology 预测晶粒形貌
* Motif 分析分子晶体中的连通性信息，提供了氢键拓扑结构的定性和定量分析方法

**定量构效关系分析**  
* QSAR /QSAR Plus：利用光学物理化学性质来鉴定化合物  
* Synthia 基团贡献法预测聚合物性能
<!--
Analytical and Crystallization（分析和结晶化）：观测、预测以及修改晶体结构和晶体生长
Morphology（形态学）
Polymorph Predictor（多晶型预测）
Reflex, Reflex Plus, Reflex QPA：辅助衍射数据的解释以确定晶体构型，以及验证实验和计算的数据。
X-Cell：指示中等和高质量的粉末衍射数据，包括来自 X 光、中子或是电子辐射源的衍射数据。
Quantum and Catalysis（量子和催化）
Adsorption Locator（吸附定位器）：寻找各种材料（如沸石、碳纳米管、二氧化硅凝胶以及活性炭等）最稳定的吸收点。
CASTEP：预测电子、光学以及结构性质。
ONETEP：进行线性标度密度泛函模拟。
DMol3：用于预测材料性质的量子力学方法。
Sorption：预测基础性质，比如吸附等温线（或加载曲线）和亨利常数。
VAMP：分子的一系列物理性质和化学性质的高速计算，比如药物研发中的快速筛选。
QSAR /QSAR Plus：利用光学物理化学性质来鉴定化合物。
Polymers and Classical Simulation（高分子和经典模拟）：构造和描述孤链或大块高分子的模型，并预测它们的性质。
Materials Component Collection（材料组件采集）
Materials Visualizer（材料可视化工具）
-->
---  
MS模块比较多，我只用过Castep、Dmol3、Reflex，因此下面详细介绍一下这三个模块，其他模块的具体内容见：[MS overview](https://github.com/JabinHao/vasp-py/blob/master/docs/materials-studio-overview.pdf)、[MS模块介绍](https://github.com/JabinHao/vasp-py/blob/master/docs/MS总介.pdf)
### 1) Castep
## 1.2 VASP
## 1.3 LAMMPS
# 2. 可视化、建模及分析软件
## 2.1 Visualization Software(可视化及建模)
## 2.2 Analytical Software(计算结果分析)
**Reference**  
1. [https://www.neotrident.com/index.php/product/proinfo/29.html](https://www.neotrident.com/index.php/product/proinfo/29.html)
2. [biovia-materials-studio官网](https://www.3dsbiovia.com/products/collaborative-science/biovia-materials-studio/)