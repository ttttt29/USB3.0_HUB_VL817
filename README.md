# USB3.0_HUB_VL817
基于嘉立创EDA专业版的usb3.0hub，主芯片采用vl817（默认固件）
可以看立创开源平台：https://oshwhub.com/tam29/project_vfsugcdu?jspm=hub.zy.zp.gc1___hub.ex.zp&jlc_vid=TwdaUFYFRlBWUwZSEwddA1xWRVIPUgdVQFYKX10EFgQxVlNfQVFeVlVRRFBXUzsOAxUeFF5JWBYLBUoSFgMMDhBIFA4DSDsOAxUeFF5JWA4dDxMOAgNABAsLSAsDWgwTFU8LHw%3D%3D

具体布局布线技巧参考了立创开源的usb3.0hub

产品需求：
1.电脑拓展接口
2.用于给电脑接2.4G 的键盘鼠标
3.接 ssd 尽量高速
4.学习阻抗匹配画PCB
 
设计的关键
以数据手册为准
Datasheet > Reference Design > 多个实际案例 > 经验
选型不只是参数对比，还有货源 价格 周期等等
 
布线
需要控制阻抗的，先计算好对应的线宽
 
随后在规则里面应用，一定要设置好再布线

上电
贴片过程中因为817没有贴好，导致没有第一时间跑起来，发现引脚没有焊好，不过焊好之后就没有问题了

带载：
测试过程芯片温度在45度以内
ssd 插入，5v 以及 vbus，从5.26到5.17；纹波20mv
跑硬盘测试会有较为明显的波动

未处理问题
1.sy6288下游电容可能过大，数据手册建议150uF但是后级还有4个47uF，328uF可能会导致5V上电充电电流过大，目前实物没有出现问题，也没有工具测量。
2.没有烧入固件到flash，属于冗余设计，可能会影响实际使用；我买回来的817内部自带固件，不需要烧固件


 需要查看更详细的原理图pcb等文件，可以直接把工程文件导入立创EDA。

 

有任何错误，恳请大家帮忙纠错，谢谢

有任何技术相关问题，欢迎评论区友好交流
