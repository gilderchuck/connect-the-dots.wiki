## Quick reference for Amazon (Lab126) device types
A brief lookup table with labels and other IDs each device type has. Use your browser's Find in Page function.  
These are purely technical identifiers only, for hackers/researchers. It is meant to be an extension of the great reference tables once hosted on [WikiDevi.com](https://web.archive.org/web/20191003002922/https://wikidevi.com/wiki/Amazon_Echo_Devices)  

* I'm looking for a bigger open-source project willing to adopt this reference page, please reach out of interested. (I can't see yet how the 3 WikiDevi backups will solve the content synchronisation issue.)
* Contributions are welcome: if you have access to device(s) which have missing or incorrect info then please try editing or open an issue so we can discuss.  


### Notes
* 90% in a row means I haven't found more than one source for a piece of information so I have not been able to cross-check it.  
* GA/release dates are for the US market, might not be 100% accurate as devices could often be pre-ordered/were invite-only earlier.  
* Please note that a few retail names have changed over time (they seem to be language-specific anyway).  
* Also found that DSN prefixes _usually_ correlate with device types/colour variants but that's not _always_ the case.  
* Amazon started putting certification labels from non-US telco regulator agencies on recent devices. (These seem to be less practical than the FCC ones but might help to determine the type of a device anyway.)  


### Echo smart speakers & audio devices
|BuildModel/Codename | amznDtid | Model no | FCC ID | GA | Retail name|SoC|Misc|
|---                 |---       |---       |---     |---         |---   |---      |--- |
|?/doppler?      |AB72C64C86AW2   |SK705DI |ZWJ-0823        |2014H2 |Echo (1st Gen) |TI DM3725CUS100 |MLB 30-000791 + MIC 30-000790 + IOB 30-000785 / DSN B0F007 / 90%|
|?/pancake       |AKNO1N0KSFN8L   |S04WQR  |2ABDW-1229      |2016H1 |Echo Dot (1st Gen) |TI DM3725CUS100 |MLB 30-001678 + MIC 30-000790 / DSN G0B0H5 / 90%|
|AEOBC/biscuit   |A3S5BH2HU6VAYF  |RS03QR  |2AHSE-2045      |2016H2 |Echo Dot 2nd Gen |Mediatek MT8163V |linux-3.18.19 / MLB 30-002148 + MIC 30-002149 / DSN G090L9:White, G090LF:Black / *Biscuit|
|?/?             |A38949IHXHRQ5P  |PW3840KL|2AET6-0610      |2017H1 |Amazon Tap |Freescale i.MX6SL |MLB 30-001778 / DSN G0M0HF / 90%|
|AEORD/radar     |A7WXQPH584YP    |XC56PY  |2ALWB-7232      |2017H2 |Echo 2nd Gen ||MLB 30-002527 + MIC 30-002419 + AMP 30-002657 / DSN G090P3, G090QU, G2A0RF|
|AEOSN/sonar     |A2M35JJZWCQOMZ  |ZE39KL  |2AHUF-6294      |2017H2 |Echo Plus (1st Gen) |Mediatek MT8163V |MLB 30-002508 + MIC 30-002374 / DSN G090NV |
|?/rook          |A10A33FOX2NUBK  |VN94DQ  |2ALBE-0301      |2017H2 |Echo Spot (1st Gen) |Mediatek MT8163V |MLB 30-002804 + MIC ? / DSN G070RR:Black, G070RQ |
|AEODN/donut     |A32DOYMUN6DTXA  |D9N29T  |2AOAG-3668      |2018H2 |Echo Dot 3rd Gen (rev1) |Mediatek MT8516BAAA |IC:23819-3668 / R:201-180346 / T:D18 0058 201 / MLB 30-003912 / MLB 30-004073 + MIC 30-004047 / DSN G090U5:Charcoal, G090U6, G090VC / *DonutCrumpet|
|?/lidar         |A18O6U1UQFJ0XK  |L9D29R  |2AOAI-5432      |2018H2 |Echo Plus 2nd Gen ||DSN G2A0U2:Grey, G2A0WK|
|?/sapphire      |A27VEYGQBW3YR5  |SXP16E  |2AP68-7277      |2018H2 |Echo Link ||DSN G2A0VG / 90%|
|?/pablo         |A3SSG6GR8UU7SN  |P5B83L  |2AP65-7225      |2018H2 |Echo Sub ||IC:24059-7225 / R:201-180503 / T:D18 0111 201 / IFETEL RCPAMP518-1936|
|AEOCK/cupcake       |A1JJ0KFC4ZPNJ3  |C1125P  |2AP64-2872  |2018H2 |Echo Input |Mediatek MT8516BAAA |linux-4.4.22 / IC:24026-2872 / PCB 30-004100 / DSN G090VP:Black, G090VV:White|
|?/kyanite       |A2RU4B77X9R9NZ  |K9Y29E  |2AP67-5926      |2019H1 |Echo Link Amp ||DSN G2A0VF|
|?/pascal        |A3FX4UWTP28V1P  |R9P2A5  |2AS3Y-6275      |2019H2 |Echo 3rd Gen |Mediatek MT8516 |linux-4.4.22 / R:201-190312 / MLB 30-004831? + MIC 30-004455 + AMP 30-004670 / DSN G2A0V7:Sandstone, G2A14Q:Charcoal, G2A14R, G2A17X:TwilightBlue|
|?/octave        |A3RBAYBE7VM004  |O2T2V3  |2ARGE-6383      |2019H2 |Echo Studio (rev1) ||linux-4.4.22 / IC:24393-6383 / MLB 30-004702 + MIC 30-004706 + IOB 30-004707 + PSU PCB7317 / DSN G2A0XL:Charcoal / 90%|
|AEOCP/crumpet   |A1RABVCI4QCIKC  |C78MP8  |2ARIW-2778      |2019H2 |Echo Dot 3rd Gen (rev2) |Mediatek MT8516BAAA |linux-4.4.22 / IC:24412-2778 / R:201-190099 / T:D19 0025 201 / MLB 30-004397 + MIC 30-004398 / DSN G090XG, G0911M, G0911W:HeatherGray, G091B0:Plum, G0913G:KidsEditionRainbow?, G09174:KidsEditionRainbow, G09175:KidsEditionFrostBlue / *DonutCrumpet|
|?/doebrite      |A30YDR2MK8HMRV  |36EBT3  |2ASD2-7483      |2019H2 |Echo Dot with Clock (3rd Gen) |Mediatek MT8516BAAA |linux-4.4.22 / IC:24723-7483 / R:201-190260 / T:D19 0069 201 / MLB 30-004397 + MIC 30-004398 / DSN G09147:Sandstone / 90%|
|?/croissant     |A3VRME03NAXFUB  |C77A68  |2ASD3-7878      |2019H2 |Echo Flex |Mediatek MT8516BAAA |linux-4.4.22 / IOB 30-004914 / IC:24722-7878 / DSN G0014C|
|?/?             |                |RA73E6  |-               |2019H2 |Echo Input Portable |Mediatek MT8516 |exclusive to India / BIS R-41138762 / PCB 40-AMASPK-MAE2G / KB-6160 / DSN G090VP|
|?/laser         |A3RMGO6LYLH7YN  |L4S3RE  |2AVVJ-5273      |2020H2 |Echo 4th Gen |Mediatek MT8512 |IC:25933-5273 / R:201-200235 / MLB 30-005573 + AMP 30-005565 / DSN G2A1A6:Charcoal, G2A1EF|
|?/brownie       |A2U21SRK4QGSE1  |B7W64E  |2ALXK-2767      |2020H2 |Echo Dot 4th Gen |Mediatek MT8512BAAV |IC:25980-2767 / R:005-102431 / MLB 30-005605 + MIC 30-005669 / DSN G091AA:Charcoal, G091EU, G6G1AA|
|?/ganache?      |A2H4LV5GIZ1JFT  |B7W644  |2ALXK-2768      |2020H2 |Echo Dot 4th Gen with clock |Mediatek MT8512BAAV |MLB 30-006095 +  MIC 30-005669 / R:005-102432 / DSN G091ET, G091JJ / 90% |
|?/cannoli       |A4ZXE0RM7LQ7A   |C2N6L4  |2A4DH-0821      |2022H2 |Echo Dot 5th Gen |Mediatek MT8519BAAV |IC:24273-0821 / R:201-220208 / R-41243728 / MLB 30-007261 + MIC 30-007248 / DSN G0922J, G0922K|
|?/cheesecake?   |A2DS1Q2TPDJ48U  |C4E8S3  |2A4DH-1115      |2022H2 |Echo Dot 5th Gen with clock |Mediatek MT8519BAAV |IC:24273-1115 / DSN G0922N / 90%|
|?/octave        |A3RBAYBE7VM004? |O2T2V3  |2ARGE-7432      |2022H2 |Echo Studio (rev2) ||HVIN:M4GAL4 / IC:24393-7432 / DSN G2A27K:GlacierWhite / 90% / *Octave2|
|?/churro        |ASQZWP4GPYUT7   |C2H4R9  |2A4DH-4689      |2023H1 |Echo Pop |Mediatek MT8519AAAV |linux-5.4.86 / MLB 309000143602 + IOB 309000141629 / IC:24273-4689 / R-41246395 / R:201-220546 / T:D22 0136 201 / DSN G0G2DB:Charcoal, G0G2HN:GlacierWhite, G0G2HP:LavenderBloom, G0G3D4:KidsMarvelsAvengers, G8M2HP, G8M2HQ|
|?/baklava       |A3EH2E0YZ30OD6  |BV84J9  |2A8FA-6743      |2024H1 |Echo Spot (2024 release) |Mediatek MT8519AAAV |linux-5.4.86 / R:201-230240 / MLB 30-008125 + MIC 30-008139 / DSN GN42J2:OceanBlue, GN42ML:Black|

Biscuit: got renamed to biscuit_puffin with the update to FireOS 6.  
DonutCrumpet: the 3rd Gen Dot got a silent internal redesign in 2019 - instead of a single eMCP chip in Donut, the new version Crumpet used a separate DRAM and a smaller capacity raw NAND flash for storage, also introduced a new I2C bus to drive the LED panel on the clock version.  
Octave2: Amazon clearly made small changes affecting the radio block when releasing the white version as it required the device to be recertified by the FCC.  


### Echo smart displays
|BuildModel/Codename | amznDtid | Model no | FCC ID | DSN prefix | Retail name|Misc|
|---                 |---       |---       |---     |---         |---         |--- |
|?/knight        |A1NL4BVLQ4L3N3  |MW46WB  |2AETL-0725      |G000MW  |Echo Show 1st Gen (2017H1)|Intel Atom x5-Z8350 / MLB 30-002014 + MIC 30-002018 + PCB 30-002041|
|?/bishop        |AWZZ5CVHX2CD    |DW84JL  |2ANZL-2474      |G000RA  |Echo Show 2nd Gen (2018H2)|Intel Atom x5-Z8350 / MLB 30-003113 + IOB 30-003146|
|?/checkers      |A4ZP7ZC4PI6TO   |H23K37  |2ARIV-2425      |G0911B  |Echo Show 5 1st Gen (2019H1)|MLB 010428600-575-G + MIC 0101HB100-42T-G + IOB 0101H7Y00-42T-G|
|?/crown         |A1Z88NGR2BK6A2  |C7H6N3  |2ARO5-7879      |G0916D  |Echo Show 8 1st Gen (2019H2) |IC:25185-7879 / R:201-190502 / T:D19 0122 201 / DSN G0916D, G09183:White|
|?/theia         |AIPK7MM90V7TB   |T4E4AT  |2AUPE-8959      |G0B1GB  |Echo Show 10 3rd Gen (2021H1)|Mediatek MT8183V + MT8512BAAV / MLB 30-005521 / MLB 30-006916 + IOB 30-005601 / IOB 30-006897 / IC:25487-8959 / Anatel 09252-20-01698|
|AEOCN/cronos    |A1XWJRHALS1REP  |C76N8S  |2AXW2-3476      |G091P3  |Echo Show 5 2nd Gen (2021H1) |MediaTek MT8163 / IC:26819-3476 / R:201-210013 / T:D21 0005 201 / Anatel 02910-21-01698 / MLB 01042JN00-35K-G + IOB 01042HD00-42T-G + MIC 01042HE00-42T-G / DSN G091MK|
|AEOAT/athena    |A15996VY63BQ2D  |A8H3N2  |2AWTZ-8462      |G091GM  |Echo Show 8 2nd Gen (2021H1) |Mediatek MT8183 / MLB 30-006125 / DSN G091GG:CertRefurb?|
|AEOHY/hoya      |A1EIANJ7PNB0Q7  |H6Y2A5  |2AXFL-4269      |G001PJ  |Echo Show 15 (2021H2) |Amlogic POP1-C / IC:26454-4269 / R:201-210271 / MLB 30-006252 / MLB 30-006507 + IOB 30-006477 / FireOS 7|
|?/hypnos        |A11QM4H9HGV71H  |H97N6S  |2A4DH-1022      |G09236  |Echo Show 5 3rd Gen (2023H1) |Mediatek MT8169BV / IC:24273-1022 / Anatel 01339-23-01698 / R: 201-220197 / T: D22 0048 201 / DSN G09236:Charcoal, G09237:GlacierWhite, G09238:CloudBlue / MLB 30-007693 + IOB 30-007393|
|?/rhodes        |A2UONLFQW0PADH  |R85SD6  |2A8FC-8523      |G092MM  |Echo Show 8 3rd Gen (2023H2) |Amlogic POP1-R / MLB 30-007873 / IC:28953-8523 / R:201-230031 / T:D23 0007 201 / DSN G092MM:Charcoal, G092R4:GlacierWhite|
|?/galileo       |ADMKNMEVNL158   |G6A87E  |2A8UX-2892      |G092JK  |Echo Hub (2024H1) |Mediatek MT8169 / linux-5.4.86 / IC:29429-2892|
|?/cypress       |?               |CP38RE  |2A4DH-3877      |G6G323? |Echo Show 15 2nd Gen (2024H2) |IC:24273-3877 / 90%|
|?/sycamore      |?               |SY7323  |2A4DH-7323      |G6G3GD  |Echo Show 21 (2024H2) |IC:24273-7323|


### Fire TV streaming devices
A mostly accurate specification comparison table is on Wikipedia: https://en.wikipedia.org/wiki/Template:Amazon_Fire_TV_Models
|BuildModel/Codename | amznDtid | Model no | FCC ID | DSN prefix | Retail name|Misc|
|---                 |---       |---       |---     |---         |---         |--- |
|AFTB/bueller    |A2E0SNTXJVT7WK  |CL1130  |S59-4891        |709003  |Fire TV 1st Gen (2014H1) |Qualcomm APQ8064T|
|AFTM/montoya    |ADVBD696BHNV5   |W87CUN  |2ABDU-0509      |709405  |Fire TV Stick 1st Gen (2014H2) |Broadcom BCM28155|
|AFTS/sloane     |A12GXV8XMS007S  |DV83WY  |2ADU5-4902      |G070GV  |Fire TV 2nd Gen (2015H2) |Mediatek MT8173C|
|AFTT/tank       |A2LWARUGJLBYEW  |LY73PR  |2AE6S-0948      |G070L8  |Fire TV Stick 2nd Gen (2016H2) |Mediatek MT8127D / *Dozer|
|AFTN/needle     |A2GFL5ZMWNE0PX  |LDC9WZ  |2ALBL-1731      |G070NR  |Fire TV 3rd Gen (Pendant Design, 2017H2) |Amlogic S905Z|
|AFTA/stark      |A3HF4YRA2L7XGC  |EX69VW  |2AJZB-0308      |G090P0  |Fire TV Cube 1st Gen (2018H1) |Amlogic S905Z|
|AFTMM/mantis    |AKPGW064GI9HE   |E9L29Y  |2AQIQ-6247      |G070VM  |Fire TV Stick 4K 1st Gen (2018H2) |Mediatek MT8695|
|AFTR/raven      |A2JKHJ0PX4J3L3  |A78V3N  |2ASDU-7283      |G0911X  |Fire TV Cube 2nd Gen (2019H2) |Amlogic S922X|
|AFTSS/sheldon   |A31DTMEEVDDOIV  |S3L46N  |2AUQI-7436      |G071CQ  |Fire TV Stick Lite (2020H2) |Mediatek MT8695D / *StickHD|
|AFTSSS/sheldonp |A265XOI9586NML  |S3L46N  |2AUQI-7436      |G071EL  |Fire TV Stick 3rd Gen (2020H2) |Mediatek MT8695D / *SheldonPlus|
|AFTKA/kara      |A3EVMLQTU6WL1W  |K2R2TE  |2AYZN-5272      |G071R2  |Fire TV Stick 4K Max 1st Gen (2021H2) |Mediatek MT8696 / PCB 30-006412|
|AFTGAZL/gazelle |A1VGB7MHSIEYFK  |GA5Z9L  |2A4DH-3967      |G0723H  |Fire TV Cube 3rd Gen (2022H2) |Amlogic POP1-G / MLB 30-007307 + MIC 30-007306 / DSN G4N23H|
|AFTKR/karat     |A1WZKXFLI43K86  |K3R6AT  |2A4DH-6387      |G072JM  |Fire TV Stick 4K Max 2nd Gen (2023H2) |Mediatek MT8696T|
|AFTKM/mantra    |A1Q6UGEXJZWJQ0  |M3N6RA  |2A4DH-6392      |G072JN  |Fire TV Stick 4K 2nd Gen (2023H2) |Mediatek MT8696D / *Mantra|
|		 |		  |L2593C  |2A4DH-8592	    |G072JM  |Amazon Signage Stick (2024H2) |Mediatek MT8696T|

Dozer: was sold as Fire TV Stick Basic Edition with a non-voice remote CV98LM. (Found no sign whether that had a separate DSN prefix and/or TypeID.)  
StickHD: in 2024 Amazon changed the retail product name to Fire TV Stick HD, came with an upgraded IR capable remote PA38CA.  
SheldonPlus: the software loaded on the Stick 3rd Gen had Dolby Audio _decoding_ enabled, apart from that and the different remote it was the same physical device as the Stick Lite.  
Mantra: software build is common with AFTKR/karat, has a stub version of Ambient Experience installed, which might be managed by TiramisuBootSupport.  


### Single Kindle e-ink reader
These were not in scope while compiling this table. For specifications see a terrific comparison table here: https://comparisontabl.es/e-readers/  
Found a list of Kindle device type IDs here: https://github.com/NiLuJe/KindleTool/blob/master/tools/kindle_model_sort.py#L42
|BuildModel/Codename | amznDtid | Model no | FCC ID | DSN prefix | Retail name|Misc|
|---                 |---       |---       |---     |---         |---         |--- |
|KFBJWI/eanab	|A24H326H7TXQ18	|SY69JL |2AE6T-5782 |G000MR      |Kindle X Migu (2017H1) |Freescale i.MX6SL / PCB 30-001931 / R:201-160093 / Anatel 00965-16-01698 / *Migu|

Migu: China exclusive version, same device as the Kindle 8th Gen but runs a different software stack


### Kindle Fire tablets
(As of 2025-03-02 this is mostly a reformatted version of https://wikidevi.wi-cat.ru/Amazon_Kindle_Devices#Models with a few details added/clarified.)
|BuildModel/Codename | amznDtid | Model no | FCC ID | Retail name|Misc|
|---                 |---       |---       |---     |---         |--- |
|"Kindle Fire"/otter	|		|D01400?|		|Kindle Fire (2011H2, 1st Gen) |TI OMAP4430HS / DSN prefix: D01E / blaze?|
|KFTT/tate		|		|X43Z60 |YJM-0725	|Kindle Fire HD 7 (2012H2, 2nd Gen) |TI OMAP4460HS / Anatel 00797-13-07031|
|KFJWA/jem		|		|	|		|Kindle Fire HD 8.9 WAN (2012H2, 2nd Gen)	|TI OMAP4470HS|
|KFJWI/jem		|		|3HT7G  |XSX-1013?	|Kindle Fire HD 8.9 Wi-Fi (2012H2, 2nd Gen) |TI OMAP4470HS / Anatel 00796-13-07031|
|KFOT/otter2		|		|D01400?|ZEV-1229	|Kindle Fire (2012H2, 2nd Gen) |TI OMAP4430HS / DSN prefix: D026 (Model & FCC ID ZEV-1229 at the back of device)|
|KFSOWI/soho		|		|P48WVB4|S55-1210	|Kindle Fire HD 7 (2013H2, 3rd Gen) |TI OMAP4470HS / IC: 10908A-1210 / Anatel 02864-13-07031|
|KFTHWA/thor		|		|	|		|Kindle Fire HDX 7 WAN (2013H2, 3rd Gen) |Qualcomm APQ8074|
|KFTHWI/thor		|A2VZ790DVVI91	|C9R6QM |S2F-8560	|Kindle Fire HDX 7 Wi-Fi (2013H2, 3rd Gen) |Qualcomm APQ8074 / IC: 10888A-8560 / Anatel 03047-13-07031|
|KFAPWA/apollo		|		|	|		|Kindle Fire HDX 8.9 WAN (2013H2, 3rd Gen) |Qualcomm APQ8074 / TBD: see if models match specific markets GX034QT => S5R-3490, GL056ZE => S5R-4940, GR043KL => S5R-5580|
|KFAPWI/apollo    	|		|GU045RW|S5R-2670	|Kindle Fire HDX 8.9 Wi-Fi (2013H2, 3rd Gen) |Qualcomm APQ8074|
|KFSAWA/saturn		|		|       |		|Fire HDX 8.9 WAN (2014H2, 4th Gen) |Qualcomm MSM8084|
|KFSAWI/saturn		|		|GPZ45RW|2ABO6-1210	|Fire HDX 8.9 Wi-Fi (2014H2, 4th Gen) |Qualcomm MSM8084|
|KFARWI/ariel		|		|PW98VM |2ABO8-1210	|Fire HD 6 (2014H2, 4th Gen) |Mediatek MT8135V|
|KFASWI/aston		|		|SQ46CW |2ABPA-3916	|Fire HD 7 (2014H2, 4th Gen) |Mediatek MT8135V / IC: 11677A-3916 / Anatel 01989-14-01812|
|KFFOWI/ford		|A2M4YX06LWP8WI	|SV98LN |2AETF-1013	|Fire (7) (2015H2, 5th Gen) |Mediatek MT8127|
|KFMEWI/memphis		|		|SG98EG |2ADU6-8274	|Fire HD 8 (2015, 5th Gen) |Mediatek MT8135V|
|KFTBWI/thebes		|A1S15DUFSI8AUG |SR87CV	|2ACBF-6708	|Fire HD 10 (2015H2, 5th Gen) |Mediatek MT8135V / initial version in plastic shell|
|KFTBWI/thebes		|A1S15DUFSI8AUG |SR87MC |2AE26-1229	|Fire HD 10 (2016H1, 5th Gen) |Mediatek MT8135V / updated version in metal shell|
|KFGIWI/giza		|		|PR53DC |2AETH-1210	|Fire HD 8 (2016, 6th Gen) |Mediatek MT8163V/B|
|KFAUWI/austin		|A1J16TEDOYCZTN	|SR043KL|2AIP3-8320	|Fire 7 (2017H1, 7th Gen) |Mediatek MT8127|
|KFDOWI/douglas		|A38EHHIB10L47V	|SX034QT|2AIP4-4639	|Fire HD 8 (2017H1, 7th Gen) |Mediatek MT8163V/B|
|KFSUWI/suez		|A3R9S4ZZECZ6YL |SL056ZE|2AIP5-3975	|Fire HD 10 (2017, 7th Gen) |Mediatek MT8173M|
|KFKAWI/karnak		|A1C66CX2XD756O	|L5S83A |2ANXB-5276	|Fire HD 8 (2018, 8th Gen) |Mediatek MT8163V/B|
|KFKAWI/kayak		|A3R0CL6IWWD2KR |K29A5E	|2ATNY-8330	|Fire HD 8 (2018, 8th Gen) |Mediatek MT8163V/B / non-retail model leaked via unofficial/second-hand channels, runs FireOS6|
|KFMUWI/mustang		|A1Q7QCGNMXAKYW	|M8S26G |2AP7S-6784	|Fire 7 (2019H1, 9th Gen) |Mediatek MT8163V/B|
|KFMAWI/maverick	|A1ZB65LA390I4K	|M2V3R5 |2AP7R-6245	|Fire HD 10 (2019, 9th Gen) |Mediatek MT8183|
|KFONWI/onyx		|AVU7CPPF2ZRAS?	|K72LL3 |2ATUQ-6699	|Fire HD 8 (2020, 10th Gen) |Mediatek MT8168 / R:201-190788 / 90%|
|KFONWI/onyx		|AVU7CPPF2ZRAS	|K72LL4 |2ATUQ-6698	|Fire HD 8 Plus (2020, 10th Gen) |Mediatek MT8168 / R:201-190788|
|KFTRWI/trona		|ATNLRCEBX3W4P	|T76N2B |2AWRO-8762	|Fire HD 10 (2021, 11th gen) |Mediatek MT8183 / IC: 26254-8762|
|KFTRPWI/trona		|A2N49KXGVA18AR	|T76N2P |2AWRO-8767	|Fire HD 10 Plus (2021, 11th gen) |Mediatek MT8183 / IC: 26254-8767|
|KFQUWI/quartz		|A271DR1789MXDS	|P8AT8Z |2AZSI-7828	|Fire 7 (2022, 12th gen) |Mediatek MT8168V/B|
|KFRAWI/raspite		|A1TD5Z1R8IWBHA |R2SP8T |2A4DH-2576	|Fire HD 8 (2022, 12th Gen) |Mediatek MT8169A / IC: 24273-2576 / T:201-2200001|
|KFRAPWI/raspite	|A1DOD0Z74XEFYC |R2SP9T |2A4DH-2578	|Fire HD 8 Plus (2022, 12th Gen) |Mediatek MT8169A|
|KFTUWI/tungsten	|A2V9UEGZ82H4KZ	|TG425K |2A4DH-4258	|Fire HD 10 (2023, 13th Gen) |Mediatek MT8186A / IC: 24273-4258|
|KFSNWI/sunstone	|A2QCPPMSOLGVZE |SU8NST |2A4DH-0808	|Fire Max 11 (2023, 13th Gen) |Mediatek MT8188J|
|KFRASWI/raspite	|A17AIVOKIKR4QQ |R24SB8	|2A4DH-2576	|Fire HD 8 (2024, 12th Gen, 2024 release) |Mediatek MT8169A / IC: 24273-2576 / T: 201-240205|

### Misc IDs
(Only put these here so I can confirm newly discovered device type IDs in a single step.)

|amzDtid | App/device | Misc|
|---     |---  | --- |
|A1MPSLFC7L5AFK	|Amazon Shopping App for Android|
|A1DL2DVDQVK3Q	|Amazon Music for Android|
|A2825NDLA7WDZV	|Amazon Music for iOS|
|A2CTZ977SKFQZY	|Kindle Cloud Reader|
|A1FG5NAKX0MRJL	|Kindle for iOS|
|A3BHV8OQ3W90PJ	|Kindle for Mac|
|A2XIMM7ACS4GUS	|Kindle for PC|
|A43PXU4ZN2AL1	|Prime Video for Android|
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


### Credits
Kudos for the following websites & projects for supplying endless streams of invaluable input:
 * https://www.aftvnews.com
 * https://www.briandorey.com
 * https://fhem.de
 * https://github.com/alandtse/alexa_media_player
 * https://github.com/Apollon77/ioBroker.alexa2
 * https://github.com/roastedelectrons/IPSymconEchoRemote
 * https://github.com/tonesto7/echo-speaks
 * https://www.ifixit.com
 * https://wiki.postmarketos.org
 * https://xdaforums.com
 * the three backups of WikiDevi.com after its demise: https://deviwiki.com/wiki https://wikidevi.wi-cat.ru https://techinfodepot.shoutwiki.com/wiki
 * various unboxing videos on YouTube & listings on eBay for DSN prefixes & giving hints on FCC IDs