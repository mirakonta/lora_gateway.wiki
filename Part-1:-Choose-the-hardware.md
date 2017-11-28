With this tutorial anybody can make a complete LoRa gateway with about 200€ in parts. This project is not intended for a design and manufacture of a comercial gateway in big quantities.

A LoRa gateway runs around SX1301. This chip is not for sale in single unit quantities, and sell to qualified customers only. The only way is to buy an already made gateway board.

There are three boards in the market:
* Semtech LoRa IOT starter kit, sell to qualified customers only:

![](https://github.com/mirakonta/lora_gateway/blob/master/iot868stk.png)

* IMST iC880A, about 189€:

![IMST iC880A](http://www.elektroniknet.de/uploads/media_uploads/images/1423131419-29-4a-301imstde2015-01.jpg)

* Multitech mCard-LoRa, about 156€:

![mCard LoRa](http://media.digikey.com/Photos/Multi-Tech%20Photos/MTAC-LORA-915.jpg)

* Link Labs LoRaWAN Raspberry Pi Gateway Board, 225$:

![](http://cdn.shopify.com/s/files/1/0714/7123/products/IMG_5207_copy.jpg?v=1453238882)

* Cisco LoRa card, sold with Cisco IR900 router only:

![](https://github.com/mirakonta/lora_gateway/blob/master/lora_card.jpg)

So, just the mCard fits to the budget, as the rest of the hardware needed is far cheaper.

mCard-LoRa is an add-on board intended for the Multitech MultiConnect Conduit router. No documentation is provided with this Mini-PCIe card because it is plug'n'play. But if we want to use it in different hardware we should reverse engineer it.

The rest of the hardware needed for a complete LoRa gateway is an embedded Linux Host like a Raspberry-Pi, 25€:
![](https://cdn.sparkfun.com//assets/parts/7/4/9/7/11546-04.jpg) 

and a [USB to Mini-PCIe](https://www.aliexpress.com/item/Mini-PCIe-To-USB-Adapter-for-3G-4G-WWAN-and-WiFi-USB-Type-Card-Mini-PCI/32791282970.html?ws_ab_test=searchweb0_0,searchweb201602_3_10152_10065_10151_10068_10136_10137_10060_10138_10155_10062_10156_10154_10056_10055_10054_10059_10099_10103_10102_10096_10148_10147_10109_10052_10053_10142_10107_10050_10143_10051_10084_10083_10119_10080_10082_10081_10110_10111_10176_10112_10113_10114_10037_10032_10078_10079_10077_10073_10070_10123_10120_10124-10120,searchweb201603_9,afswitch_1_afChannel,ppcSwitch_3&btsid=8f9edf4b-ef0b-41f2-a95c-dd76bd03a8d4&algo_expid=7ecb555c-f1ff-48c1-8de1-809a5c8cf5c9-2&algo_pvid=7ecb555c-f1ff-48c1-8de1-809a5c8cf5c9) converter, 5€ [(2)](https://www.aliexpress.com/item/Mini-PCI-Express-pcie-pci-express-PCI-E-Wireless-WWAN-to-USB-Adapter-Card-with-SIM/32799526911.html?ws_ab_test=searchweb0_0,searchweb201602_3_10152_10065_10151_10068_10136_10137_10060_10138_10155_10062_10156_10154_10056_10055_10054_10059_10099_10103_10102_10096_10148_10147_10109_10052_10053_10142_10107_10050_10143_10051_10084_10083_10119_10080_10082_10081_10110_10111_10176_10112_10113_10114_10037_10032_10078_10079_10077_10073_10070_10123_10120_10124-10050_10120,searchweb201603_9,afswitch_1_afChannel,ppcSwitch_3&btsid=8f9edf4b-ef0b-41f2-a95c-dd76bd03a8d4&algo_expid=7ecb555c-f1ff-48c1-8de1-809a5c8cf5c9-31&algo_pvid=7ecb555c-f1ff-48c1-8de1-809a5c8cf5c9) [(3)](https://www.aliexpress.com/item/Mini-PCI-Express-Pcie-Pci-Express-PCI-E-Wireless-WWAN-To-USB-Adapter-Card-with-SIM/32755369263.html?s=p&ws_ab_test=searchweb0_0,searchweb201602_3_10152_10065_10151_10068_10136_10137_10060_10138_10155_10062_10156_10154_10056_10055_10054_10059_10099_10103_10102_10096_10148_10147_10109_10052_10053_10142_10107_10050_10143_10051_10084_10083_10119_10080_10082_10081_10110_10111_10176_10112_10113_10114_10037_10032_10078_10079_10077_10073_10070_10123_10120_10124,searchweb201603_9,afswitch_1_afChannel,ppcSwitch_3&btsid=5e3c4319-be6b-4ac9-bd05-5ac434dad7df&algo_expid=9b125787-bb50-4b48-b920-d7b9131b3c0d-15&algo_pvid=9b125787-bb50-4b48-b920-d7b9131b3c0d) [(4)](https://www.aliexpress.com/item/Mini-PCIe-To-USB-Adapter-for-3G-4G-WWAN-and-WiFi-USB-Type-Card-Mini-PCI/32791282970.html?ws_ab_test=searchweb0_0,searchweb201602_3_10152_10065_10151_10068_10136_10137_10060_10138_10155_10062_10156_10154_10056_10055_10054_10059_10099_10103_10102_10096_10148_10147_10109_10052_10053_10142_10107_10050_10143_10051_10084_10083_10119_10080_10082_10081_10110_10111_10176_10112_10113_10114_10037_10032_10078_10079_10077_10073_10070_10123_10120_10124-10120,searchweb201603_9,afswitch_1_afChannel,ppcSwitch_3&btsid=5e3c4319-be6b-4ac9-bd05-5ac434dad7df&algo_expid=9b125787-bb50-4b48-b920-d7b9131b3c0d-13&algo_pvid=9b125787-bb50-4b48-b920-d7b9131b3c0d) (don't use a USB to mSATA adapter):
![](http://i.ebayimg.com/00/s/MTAwMFgxMDAw/z/-1kAAOSw9N1VkTH4/$_57.JPG)

There is still budget for power adapter, cables and antenna.

Recently there are cheaper options like the [IMST iC880A-SPI](http://shop.imst.de/wireless-modules/lora-products/8/ic880a-spi-lorawan-concentrator-868-mhz?c=7) lowered to €119 or the [RAK Wireless RAK831](https://www.aliexpress.com/item/RAK831-LoRa-LoRaWAN-Gateway-Module-433-868-915MHz-base-on-SX1301-Wireless-Spread-Spectrum-Transmission-range/32832894046.html?ws_ab_test=searchweb0_0,searchweb201602_3_10152_10065_10151_10344_10068_10345_10342_10547_10343_10340_10341_10548_10542_10541_10562_10084_10083_10307_10301_10303_10539_10312_10059_10313_10314_10184_10534_10533_100031_10604_10603_10103_10594_10557_10596_10595_10142_10107,searchweb201603_14,ppcSwitch_5&algo_expid=00015a83-a915-4e73-bec0-d5abf772c2e4-0&algo_pvid=00015a83-a915-4e73-bec0-d5abf772c2e4&rmStoreLevelAB=5) for $120

In [Part 2](https://github.com/mirakonta/lora_gateway/wiki/Part-2:-Hardware-modifications) we will investigate the mCard an the hardware modifications needed.