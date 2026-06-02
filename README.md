# jaka_GRCNN
JAKA+GRCNN+realsense435+DH-Robotics PGEA夹爪
所有文件在master文件夹下
本项目是基于b站，哈萨克斯坦x 视觉抓取进行改装，https://space.bilibili.com/395939636
哈萨克斯坦用的是UR机械臂，本项目用JAKA机械臂，DH-Robotics PGEA夹爪
整体代码结构与哈萨克斯坦相同，不再赘述
要注意的是，项目要在jaka_ros2驱动包下运行，需要下载好jaka_ros2驱动后，在文件夹新建GRCNN_Link
最后控制夹取概括代码都在real文件夹下，我也不知道为什么，哈萨克斯坦就是这么做的，所以需要你 cd GRCNN    然后  python3 real/**.py
