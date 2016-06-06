首先介绍本界面的主要功能。

下图为界面的可视化窗口部分，其主要功能有监测机械臂实时状态以及规划路径的动画演示：  
![KUKA 机械臂可视化窗口](https://github.com/lppllppl920/Kuka_robot_interface/blob/master/pre_interface_1.png)

下图为界面的功能窗口部分，其主要功能有机械臂的运动控制，NDI光学跟踪设备控制功能以及机械臂和光学跟踪设备相关坐标系的校准功能：  
![功能窗口的机械臂控制部分](https://github.com/lppllppl920/Kuka_robot_interface/blob/master/pre_interface_2.png)  
机械臂控制部分主要具有的详细功能有：1.实时反馈机械臂六轴角度及末端执行器笛卡尔坐标 2.通过指定六轴角度或末端执行器笛卡尔坐标形式的目标位置控制机械臂运动（无NDI反馈）3.机械臂工作区域障碍物动态添加 4.校准机械臂坐标系与NDI光学跟踪设备（后续简称为NDI）坐标系的变换关系 5.校准法兰、标记物以及针尖坐标系之间的变换关系 6.指定末端执行器笛卡尔坐标形式的目标位置控制机械臂运动（有NDI反馈）。

![功能窗口的光学跟踪设备控制部分](https://github.com/lppllppl920/Kuka_robot_interface/blob/master/pre_interface_3.png)
NDI控制部分主要具有的详细功能有：1.实时监测所有已激活端口的标记物位置，并可通过两个下拉菜单选择不同的标记物进行位置信息观察 2.自由向各个端口分配.ROM文件，从而将特定形状标记物与特定端口绑定起来。3.自动检测是否有主动标记物工具连接到NDI设备并自动分配端口 4. 其余部分NDI指令功能，如选择是ASCII形式发送标记物信息还是Binary形式、重启NDI、初始化NDI、开始/停止跟踪标记物等。


下面通过简单的例子，演示部分主要功能如何使用：

**1. 通过指定六轴角度或末端执行器笛卡尔坐标形式的目标位置控制机械臂运动**  
下图为其中一种交互式的目标指定方式，通过拖动图中右界面圆球状标记物至可达位置后，左界面会实时反馈到达其位置所需要的六轴角度或笛卡尔坐标，该种方式优点是交互性好，可以直观地知道机械臂运动到的位置，缺点是精确性差。  
![交互式目标](https://github.com/lppllppl920/Kuka_robot_interface/blob/master/tutorial_interface_1.png)

除了交互式获取目标位置，我们可以通过左界面下方的Copy按钮将机械臂实时状态复制到上方目标位置处（实时状态需连接机械臂控制箱的以太网网线到电脑并在KUKA自带的控制面板上启动机械臂控制接口程序才能够获得并显示），通过略微修改目标位置值可以进行运动；除此之外，还可以通过直接在左界面最右栏的增量运动列表直接输入目标位置相对于当前位置的差量，从而控制机械臂运动。

**2. 机械臂与NDI设备的相关校准**  
下图为机械臂基坐标系和NDI坐标系的变换关系校准界面：  
1.单纯旋转关系校准用于还未校准法兰与标记物的平移关系时，该旋转关系校准后，可以通过控制KUKA机械臂平移运动，使其末端执行器上的NDI所观测的一点到达NDI指定的位置（这一过程通常需要进行迭代反馈运动)。  
2.完整变换关系的校准需在获得法兰与标记物平移关系之后实施，该变换关系包括旋转关系和平移关系，精度相对较高。  
![](https://github.com/lppllppl920/Kuka_robot_interface/blob/master/tutorial_interface_2.png)

下图为校准Tool Center Point(TCP) 与标记物以及法兰的变换关系界面：  
1.ABC 2-Point Calibration用于校准TCP与标记物的完整变换关系和TCP与法兰的旋转关系 
该功能需要在NDI能够观察到主动标记物工具和持针装置的被动标记物，并且机械臂基坐标系和NDI坐标系的旋转关系得到校准。   
校准TCP与标记物的完整变换关系功能需要利用一个主动标记物工具在NDI跟踪下标记三个点， 第一个点为持针装置出针口， 第二个点为入针口， 第三个点为针尖坐标系所在X-Y平面（由于Y轴未确定，所以随意指定某点确定针尖坐标系Y轴方向即可）。为了保证最大化减小NDI测量的随机误差，三个点位置均通过测量数十帧平均的方式进行记录。  
校准TCP与法兰的旋转关系需要利用主动标记物工具指定针尖坐标系X轴上的一点，之后机械臂会将TCP平移至该点，完成校准工作，这种方式是KUKA使用手册自带的ABC 2-point method的校准原理。  
2.XYZ 4-Point Calibration用于校准法兰与TCP的平移关系以及法兰与标记物的平移关系  
法兰与标记物的平移关系校准需要KUKA与NDI旋转关系校准，法兰与TCP的平移关系校准除此之外还需要校准标记物与TCP的变换关系。  
通过KUKA TCP Motion板块的第一个反馈运动方式，即可将标记物或TCP以指定KUKA姿态运动到指定NDI位置，然后利用XYZ 4-Point Calibration的记录功能记录4个不同法兰姿态使得标记物或TCP到达空间中同一点的机械臂状态，即可点击Calibrate进行校准。  
注意如果要校准法兰与TCP的平移关系，需要选中NDI界面的标记物实时监测部分的名称为Use Marker TCP Transform 的选项，这样NDI监测的机械臂位置才是TCP而不是标记物坐标系原点。  
![](https://github.com/lppllppl920/Kuka_robot_interface/blob/master/tutorial_interface_3.png)
![](https://github.com/lppllppl920/Kuka_robot_interface/blob/master/tutorial_interface_4.png)


