I've found this in my dmesg


<4>[ 5.900997] gp_rknand_info = : 0xde2a4700<4>[ 5.901097] rk30_chip_set:1  
<4>[ 5.901157] request IRQ_NANDC irq , ret=0.........  
<4>[ 5.901202] FTL INFO:Version = 438,Date = 20130620  
<4>[ 5.901304] FlashCopyProgBuf1=0xc1509000  
<4>[ 5.901356] ATime: 40 ns AHB: 140 timming: 1081  
**<4>[ 5.901394] No.1 FLASH INFO:2c 64 44 4b a9  
<4>[ 5.901430] No.3 FLASH INFO:2c 64 44 4b a9**  
<4>[ 5.901883] ATime: 32 ns AHB: 140 timming: 1061  
<4>[ 5.902123] ATime: 32 ns AHB: 140 timming: 1061  
<4>[ 5.902155] randomizer = 2 , EccBits = 28 pSpec->pReadRetrial = bf009d0c  
<4>[ 6.009639] totalLogicBlkRaw = 3944  
<4>[ 6.009678] gBootMedia = 1 gSdmmcFwPartOffset =0!  
<4>[ 6.009720] rknand_buffer.c version: 4.38 20121130!

Hi  

which probably means 2 nands whereas it'll have only "No.1..." for only 1 nand dev. Looking through kernel sources I've found this:

```
/*
v1.0 : ignore
v1.1 : rk610 lvds + rk610 codec + MT5931_MT6622 + light photoresistor + adc/cw2015
v1.2 : lvds + rt5631 + M500 + us5151 + adc
*/
```

here:

https://github.com/mkaluza/linux-rockchip/blob/master/arch/arm/mach-rk3188/board-rk3188-ds1006h.c#L110

so by looking into /sys/devices/platform/ you can tell which board version you have (for 1.2 you'll have us5151 device).