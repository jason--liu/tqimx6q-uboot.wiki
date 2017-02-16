Welcome to the tqimx6q-uboot wiki!  
##从SD卡启动系统成功
今天花了大半天的功夫，终于让tqimx6q从SD卡正常启动了。在此作个小结。
- root=/dev/mmcblk1p1 rootwait 后面不能再加rw，否则挂不上文件系统，这个我调了好久，才发现问题，但不知道为什么在公司的板子上加了rw照样能正常启动。在调试过程中，不必直接制定bootargs和bootcmd，可以这样做，进入u-boot命令模式。  

> setenv bootargs noinitrd console=ttymxc0,115200  root=/dev/mmcblk1p1 rootwait  
> mmc read 0x12000000 0x800 0x4000;mmc read 0x18000000 0x5000 0xc8;bootz 0x12000000 - 0x18000000

其中/dev/mmcblk1p1对应板子的SD卡上的文件系统。
但u-boot还有个问题，网络不通，我比较喜欢用网络的方式来调后面的内核驱动，所以争取尽快把u-boot网络调通。
