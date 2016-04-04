With this tutorial anybody can make a complete LoRa gateway with about 200€ in parts. This project is not intended for a design and manufacture of a comercial gateway in big quantities.

A LoRa gateway runs around SX1301. This chip is not for sale in single unit quantities, and sell to qualified customers only. The only way is to buy an already made gateway board.

There are three boards in the market:
* Semtech LoRa IOT starter kit, sell to qualified customers only:

![](https://www.dropbox.com/s/yoe93aj3fz5t8at/iot868stk.png?dl=1)

* IMST iC880A, about 189€:

![IMST iC880A](http://www.elektroniknet.de/uploads/media_uploads/images/1423131419-29-4a-301imstde2015-01.jpg)

* Multitech mCard-LoRa, about 156€:

![mCard LoRa](http://media.digikey.com/Photos/Multi-Tech%20Photos/MTAC-LORA-915.jpg)

* Link Labs LoRaWAN Raspberry Pi Gateway Board, 225$:

![](http://cdn.shopify.com/s/files/1/0714/7123/products/IMG_5207_copy.jpg?v=1453238882)

* Cisco LoRa card, sold with Cisco IR900 router only:

![](https://www.dropbox.com/s/4eknqlxa31t1m01/lora_card.jpg?dl=1)

So, just the mCard fits to the budget, as the rest of the hardware needed is far cheaper.

mCard-LoRa is an add-on board intended for the Multitech MultiConnect Conduit router. No documentation is provided with this Mini-PCIe card because it is plug'n'play. But if we want to use it in different hardware we should reverse engineer it.

The rest of the hardware needed for a complete LoRa gateway is an embedded Linux Host like a Raspberry-Pi, 25€:
![](https://cdn.sparkfun.com//assets/parts/7/4/9/7/11546-04.jpg) 

and a [USB to Mini-PCIe](http://www.ebay.com/itm/201503323017) converter, 5€:
![](http://i.ebayimg.com/00/s/MTAwMFgxMDAw/z/-1kAAOSw9N1VkTH4/$_57.JPG)

There is still budget for power adapter, cables and antenna.

In [Part 2](https://github.com/mirakonta/lora_gateway/wiki/Part-2:-Hardware-modifications) we will investigate the mCard an the hardware modifications needed.