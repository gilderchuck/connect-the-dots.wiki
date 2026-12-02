## Quick reference for Amazon (Lab126) device types
A brief lookup table with labels and other IDs each device type has. Use your browser's Find in Page function.  
These are purely technical identifiers only, for hackers/researchers. It is meant to be an extension of the great reference tables once hosted on [WikiDevi.com](https://web.archive.org/web/20191003002922/https://wikidevi.com/wiki/Amazon_Echo_Devices)  

* I'm looking for a bigger open-source project willing to adopt this reference page, please reach out of interested. (I don't have time to keep all 3 WikiDevi successors in sync.)
* Contributions are welcome: if you have access to device(s) which have missing or incorrect info then please open an issue or a discussion topic. For further info see [here](Data-acquisition).  


### Notes
* 90% in a row means I haven't found more than one source for a piece of information so I have not been able to cross-check it.  
* GA/release dates are for the US market, might not be 100% accurate as devices can often be pre-ordered/are invite-only initially.  
* Please note that a few retail names have changed over time (they seem to be language-specific anyway).  
* Also found that DSN prefixes _usually_ correlate with device types/colour variants but that's not _always_ the case.  
* Amazon started putting certification labels from non-US telco regulator agencies on recent devices. These seem to be less practical than the FCC ones but can help to determine the device type anyway.  


### Echo smart speakers & audio devices
|BuildModel / Codename | amznDtid | Model no | FCC ID |Retail name|SoC|Misc|
|---             |---             |---     |---             |---  |---  |--- |
|?/doppler?      |AB72C64C86AW2   |SK705DI |ZWJ-0823        |Echo (1st Gen) |TI DM3725CUS100 |2015Q3 / MLB 30-000791 + MIC 30-000790 + IOB 30-000785 / DSN B0F007 / 90%|
|?/pancake       |AKNO1N0KSFN8L   |S04WQR  |2ABDW-1229      |Echo Dot (1st Gen) |TI DM3725CUS100 |2016Q1 / MLB 30-001678 + MIC 30-000790 / DSN G0B0H5 / 90%|
|AEOBC/biscuit   |A3S5BH2HU6VAYF  |RS03QR  |2AHSE-2045      |Echo Dot 2nd Gen |Mediatek MT8163V |2016Q4 / FireOS5, FireOS6 / linux-3.18.19 / MLB 30-002148 + MIC 30-002149 / DSN G090L9:White, G090LF:Black / *Biscuit|
|?/?             |A38949IHXHRQ5P  |PW3840KL|2AET6-0610      |Amazon Tap |Freescale i.MX6SL |2017Q2 / MLB 30-001778 / DSN G0M0HF / 90%|
|AEORD/radar     |A7WXQPH584YP    |XC56PY  |2ALWB-7232      |Echo 2nd Gen |Mediatek MT8163V |2017Q4 / MLB 30-002527 + MIC 30-002419 + AMP 30-002657 / DSN G090P3, G090QU, G2A0RF|
|AEOSN/sonar     |A2M35JJZWCQOMZ  |ZE39KL  |2AHUF-6294      |Echo Plus (1st Gen) |Mediatek MT8163V |2017Q4 / MLB 30-002508 + MIC 30-002374 + AMP 30-002504 / DSN G090NV |
|AEORK/rook      |A10A33FOX2NUBK  |VN94DQ  |2ALBE-0301      |Echo Spot (1st Gen) |Mediatek MT8163V |2017Q4 / FireOS5 / MLB 30-002804 + MIC ? / DSN G070RR:Black, G070RQ |
|AEODN/donut     |A32DOYMUN6DTXA  |D9N29T  |2AOAG-3668      |Echo Dot 3rd Gen (rev1) |Mediatek MT8516BAAA |2018Q4 / FireOS6 / IC:23819-3668 / R:201-180346 / T:D18 0058 201 / MLB 30-003912 / MLB 30-004073 + MIC 30-004047 / DSN G090U5:Charcoal, G090U6, G090VC / *DonutCrumpet|
|?/lidar         |A18O6U1UQFJ0XK  |L9D29R  |2AOAI-5432      |Echo Plus 2nd Gen |Mediatek MT8516B|2018Q4 / MIC 30-003945 + AMP 30-003941 / DSN G2A0U2:Grey, G2A0WK|
|?/sapphire      |A27VEYGQBW3YR5  |SXP16E  |2AP68-7277      |Echo Link |Mediatek MT8516B |2018H2 / DSN G2A0VG / 90%|
|?/pablo         |A3SSG6GR8UU7SN  |P5B83L  |2AP65-7225      |Echo Sub |Mediatek MT8516B |2018H2 / IC:24059-7225 / R:201-180503 / T:D18 0111 201 / IFETEL RCPAMP518-1936|
|AEOCK/cupcake       |A1JJ0KFC4ZPNJ3  |C1125P  |2AP64-2872  |Echo Input |Mediatek MT8516BAAA |2018Q4 / linux-4.4.22 / FireOS6 / IC:24026-2872 / MLB 30-004100 / DSN G090VP:Black, G090VV:White|
|?/kyanite       |A2RU4B77X9R9NZ  |K9Y29E  |2AP67-5926      |Echo Link Amp |Mediatek MT8516B |2019H1 / DSN G2A0VF|
|?/pascal        |A3FX4UWTP28V1P  |R9P2A5  |2AS3Y-6275      |Echo 3rd Gen |Mediatek MT8516 |2019Q4 / linux-4.4.22 / R:201-190312 / MLB 30-004831? + MIC 30-004455 + AMP 30-004670 / DSN G2A0V7:Sandstone, G2A14Q:Charcoal, G2A14R, G2A17X:TwilightBlue|
|?/octave        |A3RBAYBE7VM004  |O2T2V3  |2ARGE-6383      |Echo Studio (rev1) ||2019Q4 / linux-4.4.22 / IC:24393-6383 / MLB 30-004702 + MIC 30-004706 + IOB 30-004707 + PSU PCB7317 / DSN G2A0XL:Charcoal / 90%|
|AEOCP/crumpet   |A1RABVCI4QCIKC  |C78MP8  |2ARIW-2778      |Echo Dot 3rd Gen (rev2) |Mediatek MT8516BAAA |2019Q4 / linux-4.4.22 / FireOS6 / IC:24412-2778 / R:201-190099 / T:D19 0025 201 / MLB 30-004397 + MIC 30-004398 / DSN G090XG, G0911M, G0911W:HeatherGray, G091B0:Plum, G0913G:KidsEditionRainbow?, G09174:KidsEditionRainbow, G09175:KidsEditionFrostBlue / *DonutCrumpet|
|?/doebrite      |A30YDR2MK8HMRV  |36EBT3  |2ASD2-7483      |Echo Dot with Clock (3rd Gen) |Mediatek MT8516BAAA |2019Q4 / linux-4.4.22 / FireOS6 / IC:24723-7483 / R:201-190260 / T:D19 0069 201 / MLB 30-004397 + MIC 30-004398 / DSN G09147:Sandstone / 90%|
|?/croissant     |A3VRME03NAXFUB  |C77A68  |2ASD3-7878      |Echo Flex |Mediatek MT8516BAAA |2019Q4 / linux-4.4.22 / IOB 30-004914 / IC:24722-7878 / DSN G0014C|
|AEOCK/cupcake   |A1JJ0KFC4ZPNJ3  |RA73E6  |-               |Echo Input Portable |Mediatek MT8516 |2019Q4 / BIS R-41138762 / AMP 40-AMASPK-MAE2G / KB-6160 + MLB 30-004100 / DSN G090VP / *InputPortable|
|?/laser         |A3RMGO6LYLH7YN  |L4S3RE  |2AVVJ-5273      |Echo 4th Gen |Mediatek MT8512 (AZ1 NPU)|2020Q4 / IC:25933-5273 / R:201-200235 / MLB 30-005573 + AMP 30-005565 / DSN G2A1A6:Charcoal, G2A1EF|
|?/brownie       |A2U21SRK4QGSE1  |B7W64E  |2ALXK-2767      |Echo Dot 4th Gen |Mediatek MT8512BAAV |2020Q4 / IC:25980-2767 / R:005-102431 / MLB 30-005605 + MIC 30-005669 / DSN G091AA:Charcoal, G091EU, G6G1AA|
|?/ganache?      |A2H4LV5GIZ1JFT  |B7W644  |2ALXK-2768      |Echo Dot 4th Gen with clock |Mediatek MT8512BAAV |2020Q4 / MLB 30-006095 +  MIC 30-005669 / R:005-102432 / DSN G091ET, G091JJ / 90% |
|?/cannoli       |A4ZXE0RM7LQ7A   |C2N6L4  |2A4DH-0821      |Echo Dot 5th Gen |Mediatek MT8519BAAV (AZ2 NPU)|2022Q4 / IC:24273-0821 / R:201-220208 / R-41243728 / MLB 30-007261 + MIC 30-007248 / DSN G0922J, G0922K|
|?/cheesecake?   |A2DS1Q2TPDJ48U  |C4E8S3  |2A4DH-1115      |Echo Dot 5th Gen with clock |Mediatek MT8519BAAV (AZ2 NPU)|2022Q4 / IC:24273-1115 / DSN G0922N / 90%|
|?/octave        |A3RBAYBE7VM004? |O2T2V3  |2ARGE-7432      |Echo Studio (rev2) |Mediatek MT8516 |2022Q4 / HVIN:M4GAL4 / IC:24393-7432 / DSN G2A27K:GlacierWhite / 90% / *Octave2|
|?/churro        |ASQZWP4GPYUT7   |C2H4R9  |2A4DH-4689      |Echo Pop |Mediatek MT8519AAAV (AZ2 NPU) |2023Q2 / linux-5.4.86 / MLB 309000143602 + IOB 309000141629 / IC:24273-4689 / R-41246395 / R:201-220546 / T:D22 0136 201 / DSN G0G2DB:Charcoal, G0G2HN:GlacierWhite, G0G2HP:LavenderBloom, G0G3D4:KidsMarvelsAvengers, G8M2HP, G8M2HQ|
|?/baklava       |A3EH2E0YZ30OD6  |BV84J9  |2A8FA-6743      |Echo Spot (2024 release, 2nd Gen) |Mediatek MT8519AAAV (AZ2 NPU)|2024Q3 / linux-5.4.86 / R:201-230240 / MLB 30-008125 + MIC 30-008139 / KeplerOS / DSN GN42J2:OceanBlue, GN42ML:Black|
|?/macaroon      |A1MR3F8QRZNAXI  |MA49CA  |2A4DH-4935      |Echo Dot Max (2025 release) |Amazon Azma11? (AZ3 NPU)|2025Q4 / R:201-240649 / 90%|
|?/persimmon     |A2O2CEO9STBQID  |P8Z7MN  |2BFXH-1523      |Echo Studio (2025 release, 2nd Gen) |Amazon Azma15? (AZ3 Pro NPU)|2025Q4 / R:201-750145 / 90%|
|?               |A2F3GMPF999TTM  |PE4Z26  |2BFXH-4985      |Echo Studio with Home Camera |2026Q4 / R:201-250076|
|?               |?               |FS738N  |2A4DH-8512      |Echo Time |2026Q4 / R:201-260126|
|?               |?               |LC25P8  |2A4DH-8579      |Echo Dot (2026 release) |2026Q4 / R:201-260119|


Biscuit: got renamed to biscuit_puffin with the update to FireOS 6.  
DonutCrumpet: the 3rd Gen Dot got a silent internal redesign in 2019 - instead of a single eMCP chip in Donut, the new version Crumpet contained separate DRAM and a smaller capacity raw NAND flash for storage, it also introduced a new I2C bus to drive the LED panel on the clock version.  
InputPortable: product exclusive to India - the housing added a speaker and a rechargeable battery but neither actually communicated with the Echo Input glued to the top.  
Octave2: Amazon clearly made small changes affecting the radio block when releasing the white version as it required the device to be recertified by the FCC.  


### Echo smart displays
|BuildModel / Codename | amznDtid | Model no | FCC ID  | Retail name | SoC | Misc|
|---                   |---       |---       |---      |---          |---  |---  |
|AEOKN/knight    |A1NL4BVLQ4L3N3  |MW46WB  |2AETL-0725 |Echo Show (1st Gen) |Intel Atom x5-Z8350 |2017Q2 / MLB 30-002014 + MIC 30-002018 + PCB 30-002041 / DSN:G000MW|
|AEOBP/bishop    |AWZZ5CVHX2CD    |DW84JL  |2ANZL-2474 |Echo Show 2nd Gen |Intel Atom x5-Z8350 |2018Q4 / MLB 30-003113 + IOB 30-003146 / DSN:G000RA|
|AEOCH/checkers  |A4ZP7ZC4PI6TO   |H23K37  |2ARIV-2425 |Echo Show 5 (1st Gen) |MediaTek MT8163 |2019Q2 / FireOS6 / MLB 010428600-575-G + MIC 0101HB100-42T-G + IOB 0101H7Y00-42T-G / DSN:G0911B |
|AEOCW/crown     |A1Z88NGR2BK6A2  |C7H6N3  |2ARO5-7879 |Echo Show 8 (1st Gen) |MediaTek MT8163 |2019Q4 / FireOS6 / IC:25185-7879 / MLB 30-005003 / R:201-190502 / T:D19 0122 201 / DSN G0916D, G09183:White|
|AEOTA?/theia    |AIPK7MM90V7TB   |T4E4AT  |2AUPE-8959 |Echo Show 10 3rd Gen|Mediatek MT8183V + MT8512BAAV (AZ1 NPU)|2021Q1 / MLB 30-005521 / MLB 30-006916 + IOB 30-005601 / IOB 30-006897 / IC:25487-8959 / R:201-200358 / Anatel 09252-20-01698 / DSN:G0B1GB / 90%|
|AEOCN/cronos    |A1XWJRHALS1REP  |C76N8S  |2AXW2-3476 |Echo Show 5 2nd Gen |MediaTek MT8163 |2021Q2 / FireOS6 / IC:26819-3476 / R:201-210013 / T:D21 0005 201 / Anatel 02910-21-01698 / MLB 01042JN00-35K-G + IOB 01042HD00-42T-G + MIC 01042HE00-42T-G / DSN G091MK, G091P3|
|AEOAT/athena    |A15996VY63BQ2D  |A8H3N2  |2AWTZ-8462 |Echo Show 8 2nd Gen |Mediatek MT8183 |2021Q2 / FireOS7 / MLB 30-006125 / DSN G091GM, G091GG:CertRefurb?|
|AEOHY/hoya      |A1EIANJ7PNB0Q7  |H6Y2A5  |2AXFL-4269 |Echo Show 15 (1st Gen)|Amlogic POP1-C (AZ2 NPU)|2021Q3 / IC:26454-4269 / R:201-210271 / MLB 30-006252 / MLB 30-006507 + IOB 30-006477 / FireOS 7 / DSN G001PJ|
|AEOHP?/hypnos   |A11QM4H9HGV71H  |H97N6S  |2A4DH-1022 |Echo Show 5 3rd Gen |Mediatek MT8169BV (AZ2 NPU)|2023Q2 / IC:24273-1022 / Anatel 01339-23-01698 / R: 201-220197 / T: D22 0048 201 / MLB 30-007639 / MLB 30-007693 + IOB 30-007393 / KeplerOS / DSN G09236:Charcoal, G09237:GlacierWhite, G09238:CloudBlue / 90%|
|AEORH/rhodes    |A2UONLFQW0PADH  |R85SD6  |2A8FC-8523 |Echo Show 8 3rd Gen |Amlogic POP1-R (AZ2 NPU)|2023Q4 / MLB 30-007873 / IC:28953-8523 / R:201-230031 / T:D23 0007 201 / DSN G092MM:Charcoal, G092R4:GlacierWhite|
|?/galileo       |ADMKNMEVNL158   |G6A87E  |2A8UX-2892 |Echo Hub |Mediatek MT8169 |2024Q1 / linux-5.4.86 / IC:29429-2892 / KeplerOS / DSN:G092JK|
|AEOCY/cypress   |AQ24620N8QD5Q   |CP38RE  |2A4DH-3877 |Echo Show 15 2nd Gen |Amlogic POP1-C (AZ2 NPU)|2024Q4 / IC:24273-3877 / R:201-230607 / DSN:G6G323? / 90%|
|AEOSY/sycamore  |AZANTNEUTYY6L  |SY7323  |2A4DH-7323 |Echo Show 21 |Amlogic POP1-C (AZ2 NPU)|2024Q4 / IC:24273-7323 / DSN:G6G3GD |
|?/madeleine     |A345JHMQDGG1M5 |MD6NE4  |2A4DH-6274 |Echo Show 8 (2025 release, 4th Gen) |Amazon Azma15? (AZ3 Pro NPU)|2025Q4 / R:201-240731 / 90%|
|?/electra       |A2LLN0UXRW4N50  |E78T24  |2A4DH-7824 |Echo Show 11 (2025 release) |Amazon Azma15? (AZ3 Pro NPU)|2025Q4 / R:201-240732 / 90%|

### Fire TV streaming devices
A mostly accurate specification comparison table is on Wikipedia: https://en.wikipedia.org/wiki/Template:Amazon_Fire_TV_Models
|BuildModel / Codename | amznDtid | Model no | FCC ID  | Retail name | SoC | Misc |
|---                   |---       |---       |---      |---          |---  |---   |
|AFTB/bueller    |A2E0SNTXJVT7WK  |CL1130  |S59-4891   |Fire TV (1st Gen) |Qualcomm APQ8064T |2014Q2 / MLB 30-000772 / FireOS5 / DSN:709003|
|AFTM/montoya    |ADVBD696BHNV5   |W87CUN  |2ABDU-0509 |Fire TV Stick (1st Gen) |Broadcom BCM28155 |2014Q4 / MLB 30-001113 / FireOS5 / DSN:709405|
|AFTS/sloane     |A12GXV8XMS007S  |DV83WY  |2ADU5-4902 |Fire TV 2nd Gen |Mediatek MT8173C |2015Q3 / MLB 30-001314 / FireOS5 / DSN:G070GV|
|AFTT/tank       |A2LWARUGJLBYEW  |LY73PR  |2AE6S-0948 |Fire TV Stick 2nd Gen |Mediatek MT8127D |2016Q4 / MLB 30-002078 / FireOS6 / DSN:G070L8 / *Dozer|
|AFTN/needle     |A2GFL5ZMWNE0PX  |LDC9WZ  |2ALBL-1731 |Fire TV 3rd Gen (Pendant Design) |Amlogic S905Z|2017Q4 / FireOS6 / DSN:G070NR|
|AFTA/stark      |A3HF4YRA2L7XGC  |EX69VW  |2AJZB-0308 |Fire TV Cube (1st Gen) |Amlogic S905Z |2018Q2 / MLB 30-002759 + MIC 30-002757 / FireOS6 / DSN:G090P0|
|AFTMM/mantis    |AKPGW064GI9HE   |E9L29Y  |2AQIQ-6247 |Fire TV Stick 4K (1st Gen) |Mediatek MT8695 |2018Q4 / PCB 30-004045 / FireOS6 / DSN:G070VM|
|AFTR/raven      |A2JKHJ0PX4J3L3  |A78V3N  |2ASDU-7283 |Fire TV Cube 2nd Gen |Amlogic S922X |2019Q4 / FireOS7 / DSN:G0911X|
|AFTSS/sheldon   |A31DTMEEVDDOIV  |S3L46N  |2AUQI-7436 |Fire TV Stick Lite |Mediatek MT8695D |2020Q3 / MLB 30-005544 / FireOS7 / R:201-200233 / Anatel 09253-20-01698 / DSN:G071CQ / *StickHD|
|AFTSSS/sheldonp |A265XOI9586NML  |S3L46N  |2AUQI-7436 |Fire TV Stick 3rd Gen |Mediatek MT8695D |2020Q3 / MLB 30-005544 / FireOS7 / R:201-200233 / Anatel 09253-20-01698 / DSN:G071EL / *SheldonPlus|
|AFTKA/kara      |A3EVMLQTU6WL1W  |K2R2TE  |2AYZN-5272 |Fire TV Stick 4K Max (1st Gen) |Mediatek MT8696 |2021Q4 / MLB 30-006412 / FireOS7 / DSN:G071R2|
|AFTGAZL/gazelle |A1VGB7MHSIEYFK  |GA5Z9L  |2A4DH-3967 |Fire TV Cube 3rd Gen |Amlogic POP1-G |2022Q4 / MLB 30-007307 + MIC 30-007306 / FireOS7 / DSN G0723H, G4N23H|
|AFTKM/mantra    |A1Q6UGEXJZWJQ0  |M3N6RA  |2A4DH-6392 |Fire TV Stick 4K 2nd Gen |Mediatek MT8696D |2023Q3 / FireOS8 / DSN:G072JN / *Mantra|
|AFTKRT/karat     |A1WZKXFLI43K86  |K3R6AT  |2A4DH-6387 |Fire TV Stick 4K Max 2nd Gen |Mediatek MT8696T |2023Q3 / R:201-230164 / FireOS8 / DSN:G072JM|
|?		 |?		  |L2593C  |2A4DH-8592 |Amazon Signage Stick |Mediatek MT8696T |2024H2 / DSN:G072JM|
|AFTCA002/callie |?		  |CL32P4  |2A4DH-3284 |Fire TV Stick 4K Select |Mediatek MT8698MCM |2025Q4 / KeplerOS aka VegaTvOS 1.1|
|AFTMA08C15/mantra_plus|AZDQ9AW1RNF81 |M3N6RA  |2A4DH-6392 |Fire TV Stick 4K Plus (2025) |Mediatek MT8696D |2025Q4 / FireOS8 / *MantraPlus|
|AFTCL001/calypso|?               |C79G24  |2A4DH-7924 |Fire TV Stick HD 2nd Gen |Mediatek MT8698D |2026Q2 / KeplerOS aka VegaTvOS 1.1|

Dozer: was also sold as Fire TV Stick Basic Edition with a non-voice remote CV98LM in specific regions.  
SheldonPlus: the software loaded on the Stick 3rd Gen had Dolby Audio _decoding_ enabled, apart from that license and the different remote it was the same physical device as the Stick Lite.  
StickHD: in 2024 Amazon changed the retail product name to Fire TV Stick HD, came with an upgraded IR-capable remote PA38CA.  
Mantra: software build is common with AFTKRT/karat, has a stub version of Ambient Experience installed, which might be managed by TiramisuBootSupport?  
MantraPlus: in 2025Q4 the Fire TV Stick 4K got rebranded to 4K Plus to differentiate from the entry-level 4K Select model  


### Single Kindle e-ink reader
These were not in scope while compiling this table. For specifications see a terrific comparison table here: https://comparisontabl.es/e-readers/  
Found a list of Kindle device type IDs here: https://github.com/NiLuJe/KindleTool/blob/master/tools/kindle_model_sort.py#L42
|BuildModel / Codename | amznDtid | Model no | FCC ID | Retail name| SoC | Misc |
|---                 |---       |---       |---     |---         |---  |---   |
|KFBJWI/eanab	|A24H326H7TXQ18	|SY69JL |2AE6T-5782 |Kindle X Migu |Freescale i.MX6SL |2017Q3 / PCB 30-001931 / R:201-160093 / Anatel 00965-16-01698 / DSN:G000MR / *Migu|

Migu: China exclusive version, same device as the Kindle 8th Gen but runs a different software stack (Android)


### Kindle Fire tablets
(Older models might have had multiple device type IDs: one for each device storage capacity and for cellular network type.)
|BuildModel / Codename | amznDtid | Model no | FCC ID | Retail name| SoC | Misc |
|---                   |---       |---       |---     |---         |---  |---   |
|"Kindle Fire"/otter	|		|D01400?|	    |Kindle Fire (1st Gen) |TI OMAP4430HS |2011H2 / DSN prefix: D01E / blaze?|
|KFTT/tate		|		|X43Z60 |YJM-0725   |Kindle Fire HD 7 (2nd Gen) |TI OMAP4460HS |2012H2 / Anatel 00797-13-07031|
|KFJWA/jem		|		|	|	    |Kindle Fire HD 8.9 WAN (2nd Gen) |TI OMAP4470HS |2012H2|
|KFJWI/jem		|		|3HT7G  |XSX-1013?  |Kindle Fire HD 8.9 Wi-Fi (2nd Gen) |TI OMAP4470HS |2012H2 / Anatel 00796-13-07031|
|KFOT/otter2		|		|D01400?|ZEV-1229   |Kindle Fire (2nd Gen) |TI OMAP4430HS |2012H2 / DSN prefix: D026 (Model & FCC ID ZEV-1229 at the back of device)|
|KFSOWI/soho		|		|P48WVB4|S55-1210   |Kindle Fire HD 7 (3rd Gen) |TI OMAP4470HS |2013H2 / MLB 30-000661 / IC: 10908A-1210 / Anatel 02864-13-07031|
|KFTHWA/thor		|		|	|	    |Kindle Fire HDX 7 WAN (3rd Gen) |Qualcomm APQ8074 |2013H2|
|KFTHWI/thor		|A2VZ790DVVI91K	|C9R6QM |S2F-8560   |Kindle Fire HDX 7 Wi-Fi (3rd Gen) |Qualcomm APQ8074 |2013H2 / IC: 10888A-8560 / Anatel 03047-13-07031|
|KFAPWA/apollo		|		|	|	    |Kindle Fire HDX 8.9 WAN (3rd Gen) |Qualcomm APQ8074 |2013H2 / TBD: see if models match specific markets GX034QT => S5R-3490, GL056ZE => S5R-4940, GR043KL => S5R-5580|
|KFAPWI/apollo    	|		|GU045RW|S5R-2670   |Kindle Fire HDX 8.9 Wi-Fi (3rd Gen) |Qualcomm APQ8074 |2013H2|
|KFSAWA/saturn		|		|       |	    |Fire HDX 8.9 WAN (4th Gen) |Qualcomm MSM8084 |2014H2|
|KFSAWI/saturn		|		|GPZ45RW|2ABO6-1210 |Fire HDX 8.9 Wi-Fi (4th Gen) |Qualcomm MSM8084 |2014H2|
|KFARWI/ariel		|		|PW98VM |2ABO8-1210 |Fire HD 6 (4th Gen) |Mediatek MT8135V |2014H2|
|KFASWI/aston		|		|SQ46CW |2ABPA-3916 |Fire HD 7 (4th Gen) |Mediatek MT8135V |2014H2/ IC: 11677A-3916 / Anatel 01989-14-01812|
|KFFOWI/ford		|A2M4YX06LWP8WI	|SV98LN |2AETF-1013 |Fire (7) (5th Gen) |Mediatek MT8127|2015H2|
|KFMEWI/memphis		|		|SG98EG |2ADU6-8274 |Fire HD 8 (5th Gen) |Mediatek MT8135V|2015|
|KFTBWI/thebes		|A1S15DUFSI8AUG |SR87CV	|2ACBF-6708 |Fire HD 10 (5th Gen) |Mediatek MT8135V |2015H2 / initial version in plastic shell|
|KFTBWI/thebes		|A1S15DUFSI8AUG |SR87MC |2AE26-1229 |Fire HD 10 (5th Gen) |Mediatek MT8135V |2016H1 / updated version in metal shell|
|KFGIWI/giza		|		|PR53DC |2AETH-1210 |Fire HD 8 (6th Gen) |Mediatek MT8163V/B |2016|
|KFAUWI/austin		|A1J16TEDOYCZTN	|SR043KL|2AIP3-8320 |Fire 7 (7th Gen) |Mediatek MT8127 |2017H1|
|KFDOWI/douglas		|A38EHHIB10L47V	|SX034QT|2AIP4-4639 |Fire HD 8 (7th Gen) |Mediatek MT8163V/B |2017H1|
|KFSUWI/suez		|A3R9S4ZZECZ6YL |SL056ZE|2AIP5-3975 |Fire HD 10 (7th Gen) |Mediatek MT8173M |2017|
|KFKAWI/karnak		|A1C66CX2XD756O	|L5S83A |2ANXB-5276 |Fire HD 8 (8th Gen) |Mediatek MT8163V/B |2018 / FireOS7|
|KFKAWI/kayak		|A3R0CL6IWWD2KR |K29A5E	|2ATNY-8330 |Fire HD 8 (8th Gen) |Mediatek MT8163V/B |2018 / non-retail model leaked via unofficial/second-hand channels, runs FireOS6|
|KFMUWI/mustang		|A1Q7QCGNMXAKYW	|M8S26G |2AP7S-6784 |Fire 7 (9th Gen) |Mediatek MT8163V/B |2019H1 / DSN:G0W0X8|
|KFMAWI/maverick	|A1ZB65LA390I4K	|M2V3R5 |2AP7R-6245 |Fire HD 10 (9th Gen) |Mediatek MT8183 |2019 / FireOS7|
|KFONWI/onyx		|AVU7CPPF2ZRAS?	|K72LL3 |2ATUQ-6699 |Fire HD 8 (10th Gen) |Mediatek MT8168 |2020 / R:201-190788 / 90%|
|KFONWI/onyx		|AVU7CPPF2ZRAS	|K72LL4 |2ATUQ-6698 |Fire HD 8 Plus (10th Gen) |Mediatek MT8168 |2020 / R:201-190788|
|KFTRWI/trona		|ATNLRCEBX3W4P	|T76N2B |2AWRO-8762 |Fire HD 10 (11th gen) |Mediatek MT8183 |2021 / IC: 26254-8762|
|KFTRPWI/trona		|A2N49KXGVA18AR	|T76N2P |2AWRO-8767 |Fire HD 10 Plus (11th gen) |Mediatek MT8183 |2021 / IC: 26254-8767|
|KFQUWI/quartz		|A271DR1789MXDS	|P8AT8Z |2AZSI-7828 |Fire 7 (12th gen) |Mediatek MT8168V/B |2022|
|KFRAWI/raspite		|A1TD5Z1R8IWBHA |R2SP8T |2A4DH-2576 |Fire HD 8 (12th Gen) |Mediatek MT8169A |2022 / IC: 24273-2576 / T:201-2200001|
|KFRAPWI/raspite	|A1DOD0Z74XEFYC |R2SP9T |2A4DH-2578 |Fire HD 8 Plus (12th Gen) |Mediatek MT8169A |2022|
|KFTUWI/tungsten	|A2V9UEGZ82H4KZ	|TG425K |2A4DH-4258 |Fire HD 10 (13th Gen) |Mediatek MT8186A |2023 / IC: 24273-4258|
|KFSNWI/sunstone	|A2QCPPMSOLGVZE |SU8NST |2A4DH-0808 |Fire Max 11 (13th Gen) |Mediatek MT8188J |2023|
|KFRASWI/raspite	|A17AIVOKIKR4QQ |R24SB8	|2A4DH-2576 |Fire HD 8 (12th Gen, 2024 release) |Mediatek MT8169A |2024 / IC: 24273-2576 / T: 201-240205|

### Misc IDs
(Only put these here so I can confirm newly discovered device type IDs in a single step.)

|amzDtid | App/device | Misc|
|---     |---  | --- |
|A2TF17PFR55MTB	|Alexa  App for Android |com.amazon.dee.app|
|A2IVLV5VM2W81	|Alexa App for iOS |com.amazon.echo|
|A1RTAM01W29CUP |Alexa App for PC |
|A49INBQ3MUKTV	|Amazon Photos for iOS |com.amazon.CloudDrivePhotos|
|A1MPSLFC7L5AFK	|Amazon Shopping App for Android|com.amazon.mShop.android.shopping|
|A287KHUN77EJVL	|AmazonDE Shopping iOS |com.amazon.AmazonDE|
|A1DL2DVDQVK3Q	|Amazon Music for Android |
|A2825NDLA7WDZV	|Amazon Music for iOS |
|A2L44P4OFIRX71	|Goodreads for Android |com.goodreads|
|A32AOYP37E7LDY	|Goodreads for iOS |com.goodreads.Goodreads|
|A2CTZ977SKFQZY	|Kindle Cloud Reader |
|A1FG5NAKX0MRJL	|Kindle for iPad? | 90%|
|AGZZ1ST63LKBW	|Kindle for iPhone? |com.amazon.Lassen, 90%|
|A3BHV8OQ3W90PJ	|Kindle for Mac |
|A2XIMM7ACS4GUS	|Kindle for PC |
|A43PXU4ZN2AL1	|Prime Video for Android |com.amazon.avod.thirdpartyclient|
|AK6OCP5ZLUJI1	|Prime Video for iOS |com.amazon.aiv.AIVApp|
|A3C9PE6TNYLTCH |Echo Multiroom |WHA, WholeHomeAudio|
|A3F1S88NTZZXS9 |Dash Wand 2nd Gen (2016) |PL46MN / FCC:2AETI-0610 / DSN:G030K5|
|AKOAGQTKAS9YB  |Echo Connect (2017) |A05B83 / FCC:2ANCL-2539 / DSN:G2T0T0|
|A303PJF6ISQ7IC |Echo Auto 1st Gen (2018) |BP39CN / FCC:2ALV8-4833 / DSN:G0W0SW|
|A2OV3VSK41OD7X |Echo Glow (2019) |S7RN5S / FCC:2AROU-7887 / DSN:G07131|
|A2YE7SXTS3AREZ |Amazon Halo Band (2020) |C9X87E / FCC:2AP7T-3526 / DSN:G0G13P|
|A2MDL5WTJIU8SZ |Amazon Astro (2021) |V5S83A / FCC:2AVC9-7448|
|A13W6HQIHKEN3Z |Echo Auto 2nd Gen (2022) |G2R8WD / MT7697HN / SA6272B_MLB + SA6272B_MIC / FCC:2A4DH-9453 / DSN:GCC296|


List of marketplace IDs:
|PFM |CC |
|--- |---|
|A2VIGQ35RCS4UG |AE|
|A39IBJ37TRP1C6 |AU|
|AMEN7PMS3EDWL |BE|
|A2Q3Y263D00KWC |BR|
|A2EUQ1WTGCTBG2 |CA|
|AAHKV2X7AFYLW |CN|
|A1PA6795UKMFR9 |DE|
|ARBP9OOSHTCHU |EG|
|A1RKKUPIHCS9HS |ES|
|A13V1IB3VIYZZH |FR|
|A28R8C7NBKEWEA |IE|
|A21TJRUUN4KGV |IN|
|APJ6JRA9NG5V4 |IT|
|A1VC38T7YXB528 |JP|
|A1AM78C64UM0Y8 |MX|
|A1805IZSGTT6HS |NL|
|A1C3SOZRARQ6R3 |PL|
|AD2EMQ3L3PG8S |RU|
|A17E79C6D8DWNP |SA|
|A2NODRKZP88ZB9 |SE|
|A19VAU5U5O7RUS |SG|
|A33AVAJ2PDY3EV |TR|
|A1F83G8C2ARO7P |UK|
|ATVPDKIKX0DER |US|
|AE08WJ6YKNBMC |ZA|


### Sources, credits
Kudos for the following websites & projects for supplying endless streams of invaluable input:
 * https://www.aftvnews.com
 * https://www.briandorey.com
 * https://fhem.de
 * https://github.com/alandtse/alexa_media_player
 * https://github.com/Apollon77/ioBroker.alexa2
 * https://github.com/chemelli74/aioamazondevices
 * https://github.com/roastedelectrons/IPSymconEchoRemote
 * https://github.com/tonesto7/echo-speaks
 * https://www.ifixit.com
 * https://wiki.postmarketos.org
 * https://www.techinsights.com (few mentions of SoC IDs in teardown teasers)
 * https://xdaforums.com
 * the three backups of WikiDevi.com after its demise: https://deviwiki.com/wiki https://wikidevi.wi-cat.ru https://techinfodepot.shoutwiki.com/wiki
 * various unboxing videos on YouTube & listings on eBay for DSN prefixes & giving hints on FCC IDs
 * finally Amazon, mostly for their developer portal