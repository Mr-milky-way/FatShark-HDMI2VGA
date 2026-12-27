# FatShark-HDMI2VGA
This is a reverse engineered VRX bay PCB for the Fatshark HDX FPV goggle series.

The goal of this is to create a viable replacement for the Fatshark HDMI2VGA board which will sometimes break. Fatshark didn't respond when I asked if I could have one, so I just made this instead. This also allows other people to fix theirs.

## About the board
This is a 2 layer PCB made in Eagle (I love my outdated software), It is currently in the prototyping phase, and has not had a successful test run yet.

## CAD
[PCB](/CAD/pcb.step)
[PCB SRC](/CAD/pcb_3d.f3d)
[PCB Stand](/CAD/PCB_STAND.step)
[PCB Stand SRC](/CAD/PCB_STAND.f3z)

## Images
![Render of PCB](/images/pcb_3d_2026-Dec-27_03-08-54AM-000_CustomizedView15905607930.png)

![Image of front of PCB](/images/image.png)

![PCB Back](/images/PCBBack.png)

![PCB schematic](/images/PCBSch.png)

### BOM
> [!NOTE]
> I am from the US, due to current tariffs on chinese goods, I have picked digikey. However, if you want to build this outside of the US I would recommend resourcing the parts.


| Part                | Type | Quantity | Unit price (USD) | Line total (USD) | Link                                                                                               | Vendor     | Funding         | Notes                                                  |
|---------------------|------|----------|------------------|------------------|----------------------------------------------------------------------------------------------------|------------|-----------------|--------------------------------------------------------|
| LM22679TJ-5.0/NOPB  | Part | 1        | 8.21             | 8.21             | https://www.digikey.com/en/products/detail/texas-instruments/LM22679TJ-5-0-NOPB/1951974            | DigiKey    | Paying myself   | Vbat to 5V Reg                                         |
| CH7101B             | Part | 1        | 0.50             | 0.50             | https://www.alibaba.com/product-detail/QFN-40-CH7101B-BFI-Electronics-Parts_1601982218475.html     | Alibaba(?) | Paying myself   | HDMI to VGA                                            |
| TPS62410DRCR        | Part | 1        | 2.79             | 2.79             | https://www.digikey.com/en/products/detail/texas-instruments/TPS62410DRCR/1908086                  | DigiKey    | Paying myself   | 5V to 3.3 and 1.2 Reg                                  |
| 2001-1-2-21-00-BK   | Part | 1        | 2.05             | 2.05             | https://www.digikey.com/en/products/detail/cnc-tech/2001-1-2-21-00-bk/4867021                      | DigiKey    | Paying myself   | Mini HDMI                                              |
| SLED55NCB           | Part | 8        | 0.37             | 2.96             | https://www.digikey.com/en/products/detail/shenzhen-slkormicro-semicon-co-ltd/SLED55NCB/29426814   | DigiKey    | Paying myself   | ESD Diodes                                             |
| SP3010-04UTG        | Part | 2        | 1.55             | 3.10             | https://www.digikey.com/en/products/detail/littelfuse-inc/SP3010-04UTG/2297260                     | DigiKey    | Paying myself   | TVS Diodes                                             |
| SSK02-FPH-254-A9    | Part | 1        | 0.43             | 0.43             | https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/SSK02-FPH-254-A9/28772203 | DigiKey    | Paying myself   | VRX Header                                             |
| 0527461670          | Part | 1        | 1.59             | 1.59             | https://www.digikey.com/en/products/detail/molex/0527461670/965892                                 | DigiKey    | Paying myself   | Ribbon Cable Mount                                     |
| GRM155R71C104KA88J  | Part | 10       | 0.025            | 0.25             | https://www.digikey.com/en/products/detail/murata-electronics/GRM155R71C104KA88J/2610892           | DigiKey    | Paying myself   | C9,C15,C16,C18,C19,C21,C22,C24,C26                     |
| C0402C100K5GACTU    | Part | 10       | 0.026            | 0.26             | https://www.digikey.com/en/products/detail/kemet/C0402C100K5GACTU/2196157                          | DigiKey    | Paying myself   | C1-C8                                                  |
| CL05A105KO5NNNC     | Part | 1        | 0.10             | 0.10             | https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL05A105KO5NNNC/3886725       | DigiKey    | Paying myself   | C31                                                    |
| CC0402MRX5R6BB106   | Part | 10       | 0.221            | 2.21             | https://www.digikey.com/en/products/detail/yageo/CC0402MRX5R6BB106/7164364                         | DigiKey    | Paying myself   | C28,C29 (Fill in's), C10,C14,C17,C20,C23,C25           |
| GMC04X5R226M10NT    | Part | 3        | 1.35             | 4.05             | https://www.digikey.com/en/products/detail/cal-chip-electronics-inc/GMC04X5R226M10NT/23571654      | DigiKey    | Paying myself   | C27,C12,C13                                            |
| C0402C330J5GACTU    | Part | 1        | 0.10             | 0.10             | https://www.digikey.com/en/products/detail/kemet/C0402C330J5GACTU/411019                           | DigiKey    | Paying myself   | C11                                                    |
| SG73S2ATTD1001F     | Part | 2        | 0.17             | 0.34             | https://www.digikey.com/en/products/detail/koa-speer-electronics-inc/SG73S2ATTD1001F/10279896      | DigiKey    | Paying myself   | R1,R15                                                 |
| SG73S2ATTD1004F     | Part | 1        | 0.17             | 0.17             | https://www.digikey.com/en/products/detail/koa-speer-electronics-inc/SG73S2ATTD1004F/10290146      | DigiKey    | Paying myself   | R10                                                    |
| SG73S2ATTD6801F     | Part | 2        | 0.17             | 0.34             | https://www.digikey.com/en/products/detail/koa-speer-electronics-inc/SG73S2ATTD6801F/10279971      | DigiKey    | Paying myself   | R17,R18                                                |
| SG73S2ATTD33R0F     | Part | 2        | 0.17             | 0.34             | https://www.digikey.com/en/products/detail/koa-speer-electronics-inc/SG73S2ATTD33R0F/10292214      | DigiKey    | Paying myself   | R7,R8                                                  |
| SG73S2ATTD4702F     | Part | 2        | 0.14             | 0.28             | https://www.digikey.com/en/products/detail/koa-speer-electronics-inc/SG73S2ATTD4702F/10279942      | DigiKey    | Paying myself   | R2,R3                                                  |
| SG73S2ATTD75R0F     | Part | 3        | 0.14             | 0.42             | https://www.digikey.com/en/products/detail/koa-speer-electronics-inc/SG73S2ATTD75R0F/10279952      | DigiKey    | Paying myself   | R4,R5,R6                                               |
| SG73S2ATTD1800F     | Part | 3        | 0.14             | 0.42             | https://www.digikey.com/en/products/detail/koa-speer-electronics-inc/SG73S2ATTD1800F/10279886      | DigiKey    | Paying myself   | R12,R13,R14                                            |
| TNPW0805806RBEEN    | Part | 1        | 0.71             | 0.71             | https://www.digikey.com/en/products/detail/vishay-dale/TNPW0805806RBEEN/1610478                    | DigiKey    | Paying myself   | R11 (Ideally changed to 810, but 806 is within margin) |
| MLG1005S39NJT000    | Part | 3        | 0.10             | 0.30             | https://www.digikey.com/en/products/detail/tdk/MLG1005S39NJT000/1132492                            | DigiKey    | Paying myself   | L1-L3                                                  |
| LQW15CN3R3M10D      | Part | 1        | 0.41             | 0.41             | https://www.digikey.com/en/products/detail/murata-electronics/LQW15CN3R3M10D/6799055               | DigiKey    | Paying myself   | L4                                                     |
| LSCND1006HKT2R2MF   | Part | 1        | 0.52             | 0.52             | https://www.digikey.com/en/products/detail/taiyo-yuden/LSCND1006HKT2R2MF/27758687                  | DigiKey    | Paying myself   | L5                                                     |
| PLEA67BCA4R7M-1PT00 | Part | 1        | 0.40             | 0.40             | https://www.digikey.com/en/products/detail/tdk/PLEA67BCA4R7M-1PT00/16604769                        | DigiKey    | Paying myself   | L6                                                     |
| BBPY00100505101Y00  | Part | 10       | 0.04             | 0.40             | https://www.digikey.com/en/products/detail/pulse-electronics/BBPY00100505101Y00/16505985           | DigiKey    | Paying myself   | FB1-FB5                                                |
| FS1B5H              | Part | 1        | 0.24             | 0.24             | https://www.digikey.com/en/products/detail/good-ark-semiconductor/FS1B5H/21275283                  | DigiKey    | Paying myself   | D1                                                     |
| EG1206A             | Part | 1        | 0.74             | 0.74             | https://www.digikey.com/en/products/detail/e-switch/EG1206A/251334                                 | DigiKey    | Paying myself   | S1                                                     |
| Total               |      |          |                  | 34.63            |                                                                                                    |            |                 |                                                        |
