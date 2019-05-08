第一次必须手动烧录一次,烧录完成后,以后可以直接使用[ota在线升级](#ota在线升级)

## 烧录前的准备

### 软件准备

烧录前,你需要下载好固件:见[Release](https://github.com/a2633063/zTC1/releases)，下载后文件应为all.bin

需要下载并安装软件FlashPlus [点这里下载](https://github.com/a2633063/zTC1/blob/master/README/FlashPlus_v1.0.10.msi.zip)

> 注意:现在已经不在直接提供all.bin文件,需要完整包刷机的请加群索要,或是发送邮件给我并能够证明你不是店铺卖家也会单独提供给你完整固件 在武汉的可以来找我免费帮刷

### 硬件准备

不能直接使用在线升级的方式,需要使用烧录器对TC1烧录固件.

需要使用支持swd的烧录器进行烧录.通常来说现在的jlink烧录器都支持swd.可以直接在淘宝搜索swd,看到说支持stm32,应该都可以.下图为一个常用的jlink,就支持swd.

(避免广告,我就不放链接了,一般淘宝上支持swd的jlink应该都可以,购买时卖家应该会提供驱动,在电脑上安装即可,win10可能可以自动安装驱动).图中右下角为一个jtag转swd的转接板.如果你有类似的转接板,板上会清晰的标出我们后面需要用的swdio和swclk和gnd三根线.如果没有看下图:

![jlink](image/jlink.jpg)![swd](image/swd.png)

> 图片来自网络,侵删

jlink为20pin的接口,如上图.蓝色框为jlink接口上的缺口,用来确认方向,红色框出的即为我们需要用的swdio和swclk,gnd随意选择一个即可.



#### TC1拆机与接线烧录

烧录器需要与TC1内电路板接线,需要将TC1拆开.拆开方式如下:卸掉背面垫片下2颗螺丝(螺丝可能与常用螺丝不同,需要使用对应的螺丝刀).然后就可以想帮忙直接送卡扣取下即可.

> 我的方式为将TC1倒过来放,然后在背面垫上一本厚点的书,用拳头捶书,将TC1排插部分震下来了.效果很好,卡扣都没有断裂~

拆开后的样子:(右上角红框内就是后面烧录FW需要处理的位置了)

![图片来着公众号:diydaily,已获授权使用](image/TC1.jpg)



> 文中部分图片来自微信公众号diydaily的拆机评测:https://mp.weixin.qq.com/s/8pxjWlDdObah92j2gPPImQ
>
> 已经获权使用.

如图,总共8个触点,分别为2个GND(任选其一即可) 2个3v3(任选其一即可),clk,dio,tx,rx

![tc1_swd](image/tc1_swd.jpg)

我们需要使用的为dio,clk,gnd,除此之外在烧录时还需要为TC1供电,所以可能会使用到3v3或5V触点.

**gnd与jlink的gnd相连,dio与jlink的swdio相连,clk与jlink的swclk相连**,除此之外.烧录时还需要为排插供电,使用以下3种方法中的**其中一种**即可,不要同时用多个连接防止损坏TC1的电路板.

1. 使用jlink上的3.3v接TC1上的3.3v触点
2. 使用jlink上的5v接TC1上的5v触点
3. 使用排插自带的220V电源.注意:由于电路板上有裸露的220v走线,所以用此方法请务必注意不要接触到电路板,防止触电!

> 如果你无法确认你手上的jlink的vcc是多少v,请不要随意尝试,接错电压可能会损坏TC1的电路板
>
> 以上3种方法任选其一即可,并不要同时连接多个,可能会损坏TC1电路板



连接完成后,检查下接线,确认没有接触不良或短路的问题就可以准备烧录了.



如下图是我自己才处理,(为了方便开发,我将Tx,rx也接出了,仅烧录无需这两根线)

![tc1_swd1](image/tc1_swd1.jpg)



## 烧录



打开安装好的FlashPlus 软件,对照截图,操作步骤如下:

1. 选择Chip :88MW30X
2. 选择Interface:JLINK
3. 选择Flash为External Flash,选择QSPI,选择Otehr
4. 单击PROGRAM按钮
5. Step1:Flash Address中地址输入0
6. Step2:Erase Mode中选择Erase all flash
7. Step3: Options中,建议勾选Verify after programming
8. 单击Browse,选择之前下载好的bin文件(注意:文件名最后应该为all.bin结尾,以ota.bin结尾的文件为ota包!)
9. 点击start开始下载,直到有成功的提示,则烧录完成

整个过程需要点选的按钮截图如下:

![FlashPlus](image/FlashPlus.png)



### 烧录完成

烧录完成后,重新上电.确认没有问题装回壳内即可使用.

接下来就可以[开始使用](https://github.com/a2633063/zTC1/wiki/开始使用).



## ota在线升级

v0.2版本开始,开始支持ota在线升级.

> 注意:从之前版本更新到v0.2版本还是需要使用烧录器进行手动烧录更新

~~ota需要一个web服务器,目前需要自己搭建web服务器,可以使用win自带的iis搭建一个可以访问的目录即可实现.~~ 目前直接使用码云服务器进行ota



在app端设备设置页面,点击当前版本后自动获取最新版本号,如果与当前版本不同会弹窗确认更新固件.



![ota](image/ota.png)