# Available URLs and layers of Land and Building Register (EGiB)

The data frame contains the names of counties, their identifiers (TERYT,
4 characters), the URL to the EGiB data (as Web Feature Service) and the
names of available layers.

## Usage

``` r
egib_layers
```

## Format

An object of class `data.frame` with 380 rows and 4 columns.

## Examples

``` r
egib_layers
#>                        NAME TERYT
#> 1             bolesławiecki  0201
#> 2            dzierżoniowski  0202
#> 3                 głogowski  0203
#> 4                  górowski  0204
#> 5                  jaworski  0205
#> 6             jeleniogórski  0206
#> 7            kamiennogórski  0207
#> 8                   kłodzki  0208
#> 9                  legnicki  0209
#> 10                 lubański  0210
#> 11                 lubiński  0211
#> 12                 lwówecki  0212
#> 13                  milicki  0213
#> 14                oleśnicki  0214
#> 15                  oławski  0215
#> 16               polkowicki  0216
#> 17              strzeliński  0217
#> 18                  średzki  0218
#> 19                świdnicki  0219
#> 20               trzebnicki  0220
#> 21               wałbrzyski  0221
#> 22                 wołowski  0222
#> 23               wrocławski  0223
#> 24               ząbkowicki  0224
#> 25              zgorzelecki  0225
#> 26              złotoryjski  0226
#> 27             Jelenia Góra  0261
#> 28                  Legnica  0262
#> 29                  Wrocław  0264
#> 30                Wałbrzych  0265
#> 31           aleksandrowski  0401
#> 32                brodnicki  0402
#> 33                 bydgoski  0403
#> 34               chełmiński  0404
#> 35      golubsko-dobrzyński  0405
#> 36              grudziądzki  0406
#> 37            inowrocławski  0407
#> 38                lipnowski  0408
#> 39               mogileński  0409
#> 40                nakielski  0410
#> 41             radziejowski  0411
#> 42                 rypiński  0412
#> 43               sępoleński  0413
#> 44                  świecki  0414
#> 45                 toruński  0415
#> 46                tucholski  0416
#> 47                wąbrzeski  0417
#> 48               włocławski  0418
#> 49                  żniński  0419
#> 50                Bydgoszcz  0461
#> 51                Grudziądz  0462
#> 52                    Toruń  0463
#> 53                Włocławek  0464
#> 54                  bialski  0601
#> 55              biłgorajski  0602
#> 56                 chełmski  0603
#> 57            hrubieszowski  0604
#> 58                 janowski  0605
#> 59            krasnostawski  0606
#> 60                kraśnicki  0607
#> 61              lubartowski  0608
#> 62                 lubelski  0609
#> 63                łęczyński  0610
#> 64                 łukowski  0611
#> 65                  opolski  0612
#> 66               parczewski  0613
#> 67                 puławski  0614
#> 68                radzyński  0615
#> 69                    rycki  0616
#> 70                świdnicki  0617
#> 71              tomaszowski  0618
#> 72                włodawski  0619
#> 73                 zamojski  0620
#> 74           Biała Podlaska  0661
#> 75                    Chełm  0662
#> 76                   Lublin  0663
#> 77                   Zamość  0664
#> 78                gorzowski  0801
#> 79              krośnieński  0802
#> 80             międzyrzecki  0803
#> 81               nowosolski  0804
#> 82                 słubicki  0805
#> 83   strzelecko-drezdenecki  0806
#> 84               sulęciński  0807
#> 85            świebodziński  0808
#> 86            zielonogórski  0809
#> 87                 żagański  0810
#> 88                   żarski  0811
#> 89                wschowski  0812
#> 90      Gorzów Wielkopolski  0861
#> 91             Zielona Góra  0862
#> 92             bełchatowski  1001
#> 93                kutnowski  1002
#> 94                    łaski  1003
#> 95                 łęczycki  1004
#> 96                  łowicki  1005
#> 97          łódzki wschodni  1006
#> 98               opoczyński  1007
#> 99               pabianicki  1008
#> 100             pajęczański  1009
#> 101             piotrkowski  1010
#> 102              poddębicki  1011
#> 103          radomszczański  1012
#> 104                  rawski  1013
#> 105               sieradzki  1014
#> 106           skierniewicki  1015
#> 107             tomaszowski  1016
#> 108               wieluński  1017
#> 109            wieruszowski  1018
#> 110           zduńskowolski  1019
#> 111                zgierski  1020
#> 112              brzeziński  1021
#> 113                    Łódź  1061
#> 114    Piotrków Trybunalski  1062
#> 115            Skierniewice  1063
#> 116               bocheński  1201
#> 117                 brzeski  1202
#> 118             chrzanowski  1203
#> 119               dąbrowski  1204
#> 120                gorlicki  1205
#> 121               krakowski  1206
#> 122              limanowski  1207
#> 123              miechowski  1208
#> 124              myślenicki  1209
#> 125             nowosądecki  1210
#> 126              nowotarski  1211
#> 127                 olkuski  1212
#> 128             oświęcimski  1213
#> 129             proszowicki  1214
#> 130                   suski  1215
#> 131               tarnowski  1216
#> 132              tatrzański  1217
#> 133               wadowicki  1218
#> 134                wielicki  1219
#> 135                  Kraków  1261
#> 136               Nowy Sącz  1262
#> 137                  Tarnów  1263
#> 138            białobrzeski  1401
#> 139            ciechanowski  1402
#> 140             garwoliński  1403
#> 141             gostyniński  1404
#> 142               grodziski  1405
#> 143                grójecki  1406
#> 144              kozienicki  1407
#> 145             legionowski  1408
#> 146                  lipski  1409
#> 147                 łosicki  1410
#> 148                makowski  1411
#> 149                  miński  1412
#> 150                 mławski  1413
#> 151             nowodworski  1414
#> 152              ostrołęcki  1415
#> 153               ostrowski  1416
#> 154                 otwocki  1417
#> 155            piaseczyński  1418
#> 156                  płocki  1419
#> 157                 płoński  1420
#> 158             pruszkowski  1421
#> 159              przasnyski  1422
#> 160               przysuski  1423
#> 161                pułtuski  1424
#> 162                radomski  1425
#> 163               siedlecki  1426
#> 164               sierpecki  1427
#> 165            sochaczewski  1428
#> 166              sokołowski  1429
#> 167            szydłowiecki  1430
#> 168     warszawski zachodni  1432
#> 169               węgrowski  1433
#> 170              wołomiński  1434
#> 171              wyszkowski  1435
#> 172               zwoleński  1436
#> 173              żuromiński  1437
#> 174             żyrardowski  1438
#> 175               Ostrołęka  1461
#> 176                   Płock  1462
#> 177                   Radom  1463
#> 178                 Siedlce  1464
#> 179                Warszawa  1465
#> 180                 brzeski  1601
#> 181              głubczycki  1602
#> 182 kędzierzyńsko-kozielski  1603
#> 183             kluczborski  1604
#> 184             krapkowicki  1605
#> 185             namysłowski  1606
#> 186                   nyski  1607
#> 187                  oleski  1608
#> 188                 opolski  1609
#> 189               prudnicki  1610
#> 190              strzelecki  1611
#> 191                   Opole  1661
#> 192            bieszczadzki  1801
#> 193              brzozowski  1802
#> 194                 dębicki  1803
#> 195             jarosławski  1804
#> 196               jasielski  1805
#> 197            kolbuszowski  1806
#> 198             krośnieński  1807
#> 199                leżajski  1808
#> 200             lubaczowski  1809
#> 201                łańcucki  1810
#> 202                mielecki  1811
#> 203                niżański  1812
#> 204               przemyski  1813
#> 205              przeworski  1814
#> 206  ropczycko-sędziszowski  1815
#> 207              rzeszowski  1816
#> 208                 sanocki  1817
#> 209           stalowowolski  1818
#> 210             strzyżowski  1819
#> 211            tarnobrzeski  1820
#> 212                   leski  1821
#> 213                  Krosno  1861
#> 214                Przemyśl  1862
#> 215                 Rzeszów  1863
#> 216              Tarnobrzeg  1864
#> 217             augustowski  2001
#> 218             białostocki  2002
#> 219                 bielski  2003
#> 220               grajewski  2004
#> 221               hajnowski  2005
#> 222               kolneński  2006
#> 223               łomżyński  2007
#> 224                moniecki  2008
#> 225               sejneński  2009
#> 226             siemiatycki  2010
#> 227                sokólski  2011
#> 228                suwalski  2012
#> 229        wysokomazowiecki  2013
#> 230              zambrowski  2014
#> 231               Białystok  2061
#> 232                   Łomża  2062
#> 233                 Suwałki  2063
#> 234                bytowski  2201
#> 235               chojnicki  2202
#> 236             człuchowski  2203
#> 237                 gdański  2204
#> 238                kartuski  2205
#> 239              kościerski  2206
#> 240              kwidzyński  2207
#> 241                lęborski  2208
#> 242               malborski  2209
#> 243             nowodworski  2210
#> 244                   pucki  2211
#> 245                 słupski  2212
#> 246            starogardzki  2213
#> 247                tczewski  2214
#> 248             wejherowski  2215
#> 249                sztumski  2216
#> 250                  Gdańsk  2261
#> 251                  Gdynia  2262
#> 252                  Słupsk  2263
#> 253                   Sopot  2264
#> 254               będziński  2401
#> 255                 bielski  2402
#> 256              cieszyński  2403
#> 257           częstochowski  2404
#> 258                gliwicki  2405
#> 259                kłobucki  2406
#> 260             lubliniecki  2407
#> 261              mikołowski  2408
#> 262              myszkowski  2409
#> 263              pszczyński  2410
#> 264              raciborski  2411
#> 265                rybnicki  2412
#> 266             tarnogórski  2413
#> 267     bieruńsko-lędziński  2414
#> 268            wodzisławski  2415
#> 269           zawierciański  2416
#> 270                żywiecki  2417
#> 271           Bielsko-Biała  2461
#> 272                   Bytom  2462
#> 273                 Chorzów  2463
#> 274             Częstochowa  2464
#> 275        Dąbrowa Górnicza  2465
#> 276                 Gliwice  2466
#> 277        Jastrzębie-Zdrój  2467
#> 278                Jaworzno  2468
#> 279                Katowice  2469
#> 280               Mysłowice  2470
#> 281         Piekary Śląskie  2471
#> 282             Ruda Śląska  2472
#> 283                  Rybnik  2473
#> 284    Siemianowice Śląskie  2474
#> 285               Sosnowiec  2475
#> 286          Świętochłowice  2476
#> 287                   Tychy  2477
#> 288                  Zabrze  2478
#> 289                    Żory  2479
#> 290                   buski  2601
#> 291            jędrzejowski  2602
#> 292             kazimierski  2603
#> 293                kielecki  2604
#> 294                 konecki  2605
#> 295               opatowski  2606
#> 296             ostrowiecki  2607
#> 297              pińczowski  2608
#> 298            sandomierski  2609
#> 299               skarżyski  2610
#> 300           starachowicki  2611
#> 301              staszowski  2612
#> 302            włoszczowski  2613
#> 303                  Kielce  2661
#> 304             bartoszycki  2801
#> 305              braniewski  2802
#> 306             działdowski  2803
#> 307                elbląski  2804
#> 308                   ełcki  2805
#> 309                 giżycki  2806
#> 310                 iławski  2807
#> 311              kętrzyński  2808
#> 312              lidzbarski  2809
#> 313               mrągowski  2810
#> 314                nidzicki  2811
#> 315             nowomiejski  2812
#> 316                  olecki  2813
#> 317              olsztyński  2814
#> 318               ostródzki  2815
#> 319                   piski  2816
#> 320            szczycieński  2817
#> 321               gołdapski  2818
#> 322             węgorzewski  2819
#> 323                  Elbląg  2861
#> 324                 Olsztyn  2862
#> 325              chodzieski  3001
#> 326 czarnkowsko-trzcianecki  3002
#> 327            gnieźnieński  3003
#> 328               gostyński  3004
#> 329               grodziski  3005
#> 330              jarociński  3006
#> 331                 kaliski  3007
#> 332                kępiński  3008
#> 333                  kolski  3009
#> 334                koniński  3010
#> 335              kościański  3011
#> 336            krotoszyński  3012
#> 337             leszczyński  3013
#> 338           międzychodzki  3014
#> 339             nowotomyski  3015
#> 340               obornicki  3016
#> 341               ostrowski  3017
#> 342           ostrzeszowski  3018
#> 343                  pilski  3019
#> 344              pleszewski  3020
#> 345               poznański  3021
#> 346                 rawicki  3022
#> 347                słupecki  3023
#> 348             szamotulski  3024
#> 349                 średzki  3025
#> 350                 śremski  3026
#> 351                 turecki  3027
#> 352             wągrowiecki  3028
#> 353             wolsztyński  3029
#> 354              wrzesiński  3030
#> 355               złotowski  3031
#> 356                  Kalisz  3061
#> 357                   Konin  3062
#> 358                  Leszno  3063
#> 359                  Poznań  3064
#> 360            białogardzki  3201
#> 361            choszczeński  3202
#> 362                 drawski  3203
#> 363             goleniowski  3204
#> 364                gryficki  3205
#> 365               gryfiński  3206
#> 366               kamieński  3207
#> 367             kołobrzeski  3208
#> 368             koszaliński  3209
#> 369             myśliborski  3210
#> 370                 policki  3211
#> 371                pyrzycki  3212
#> 372              sławieński  3213
#> 373             stargardzki  3214
#> 374            szczecinecki  3215
#> 375              świdwiński  3216
#> 376                 wałecki  3217
#> 377                 łobeski  3218
#> 378                Koszalin  3261
#> 379                Szczecin  3262
#> 380             Świnoujście  3263
#>                                                                                      URL
#> 1               https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/0201
#> 2                                               https://geoportal.pow.dzierzoniow.pl/ggp
#> 3                                     https://glogow.geoportal2.pl/map/geoportal/wfs.php
#> 4                                       https://gora.geoportal2.pl/map/geoportal/wfs.php
#> 5                                      https://jawor.geoportal2.pl/map/geoportal/wfs.php
#> 6                                           https://wms.podgik.jgora.pl/jeleniagora-egib
#> 7                                         https://wms.kamienna-gora.pl/kamiennagora-egib
#> 8                                                https://geoportal.powiat.klodzko.pl/ggp
#> 9                                                https://legnicki-wms.webewid.pl/iip/ows
#> 10                                               https://iegib.powiatluban.pl/luban-egib
#> 11                                               https://lubinski-wms.webewid.pl/iip/ows
#> 12                                     https://ikerg.powiatlwowecki.pl/lwowekslaski-egib
#> 13                                                https://milicki-wms.webewid.pl/iip/ows
#> 14                                             https://olesnicki.webewid.pl:4444/iip/ows
#> 15                                          https://ewid.starostwo.olawa.pl:4444/iip/ows
#> 16                                             https://polkowicki-wms.webewid.pl/iip/ows
#> 17                                            https://strzelinski-wms.webewid.pl/iip/ows
#> 18              https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/0218
#> 19                                              https://swidnicki-wms.webewid.pl/iip/ows
#> 20                                             https://trzebnicki-wms.webewid.pl/iip/ows
#> 21                                             https://walbrzyski-wms.webewid.pl/iip/ows
#> 22                                               https://wolowski-wms.webewid.pl/iip/ows
#> 23                                                         https://wms.wrosip.pl/iip/ows
#> 24                                             https://zabkowicki.webewid.pl:444/iip/ows
#> 25                                      https://iegib.powiat.zgorzelec.pl/zgorzelec-egib
#> 26                                        https://wms.powiat-zlotoryja.pl/zlotoryja-egib
#> 27                                                  https://geoportal.jeleniagora.pl/ggp
#> 28                                                        https://wms.legnica.eu/iip/ows
#> 29                                              https://iwms.zgkikm.wroc.pl/wroclaw-egib
#> 30                                              https://walbrzych-wms.webewid.pl/iip/ows
#> 31                                     https://mapa.aleksandrow.pl/map/geoportal/wfs.php
#> 32                                    https://mapa.brodnica.com.pl/map/geoportal/wfs.php
#> 33              https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/0403
#> 34                                           https://chelminski.webewid.pl:44316/iip/ows
#> 35                                    https://golubsko-dobrzynski-wms.webewid.pl/iip/ows
#> 36              https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/0406
#> 37                                          https://inowroclawski-wms.webewid.pl/iip/ows
#> 38                                     https://lipno.geoportal2.pl/map/geoportal/wfs.php
#> 39                                            https://mogilenski.webewid.pl:4444/iip/ows
#> 40                                            https://nakielski.webewid.pl:62627/iip/ows
#> 41                                 https://radziejow.geoportal2.pl/map/geoportal/wfs.php
#> 42                                     http://rypin.geoportal2.pl/map/geoportal/wfse.php
#> 43              https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/0413
#> 44                                                            https://wms.csw.pl/iip/ows
#> 45                                               https://torunski-wms.webewid.pl/iip/ows
#> 46                                              https://tucholski-wms.webewid.pl/iip/ows
#> 47                                 https://wabrzezno.geoportal2.pl/map/geoportal/wfs.php
#> 48                                 https://wloclawek.geoportal2.pl/map/geoportal/wfs.php
#> 49                                                https://zninski-wms.webewid.pl/iip/ows
#> 50              https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/0461
#> 51                                                    https://geoportal.grudziadz.pl/ggp
#> 52                                                 https://mtorun-wms.webewid.pl/iip/ows
#> 53                                  https://geoportal.wloclawek.eu/map/geoportal/wfs.php
#> 54                             https://powiatbialski.geoportal2.pl/map/geoportal/wfs.php
#> 55                               https://bilgorajski.geoportal2.pl/map/geoportal/wfs.php
#> 56                                               https://chelmski-wms.webewid.pl/iip/ows
#> 57                                https://hrubieszow.geoportal2.pl/map/geoportal/wfs.php
#> 58                                     https://janow.geoportal2.pl/map/geoportal/wfs.php
#> 59                       https://powiatkrasnostawski.geoportal2.pl/map/geoportal/wfs.php
#> 60                                              https://krasnicki-wms.webewid.pl/iip/ows
#> 61                         https://powiatlubartowski.geoportal2.pl/map/geoportal/wfs.php
#> 62                            https://powiatlubelski.geoportal2.pl/map/geoportal/wfs.php
#> 63                                    https://leczna.geoportal2.pl/map/geoportal/wfs.php
#> 64                            https://powiatlukowski.geoportal2.pl/map/geoportal/wfs.php
#> 65                            https://opolelubelskie.geoportal2.pl/map/geoportal/wfs.php
#> 66                                    http://parczew.geoportal2.pl/map/geoportal/wfs.php
#> 67                                    https://pulawy.geoportal2.pl/map/geoportal/wfs.php
#> 68                           https://powiatradzynski.geoportal2.pl/map/geoportal/wfs.php
#> 69                                      https://ryki.geoportal2.pl/map/geoportal/wfs.php
#> 70                             https://powiatswidnik.geoportal2.pl/map/geoportal/wfs.php
#> 71                          https://tomaszowlubelski.geoportal2.pl/map/geoportal/wfs.php
#> 72                                                https://wms.epodgik.pl/cgi-bin/wlodawa
#> 73                            https://powiatzamojski.geoportal2.pl/map/geoportal/wfs.php
#> 74                             https://bialapodlaska.geoportal2.pl/map/geoportal/wfs.php
#> 75                                                 https://wms.epodgik.pl/cgi-bin/mchelm
#> 76                                                    https://gis.lublin.eu/opendata/wfs
#> 77                                    https://zamosc.geoportal2.pl/map/geoportal/wfs.php
#> 78                           https://powiatgorzowski.geoportal2.pl/map/geoportal/wfs.php
#> 79                                          https://wms.powiatkrosnienski.pl/krosno-egib
#> 80                      https://powiat-miedzyrzecki.geoportal2.pl/map/geoportal/wfse.php
#> 81                                         https://wms.powiat-nowosolski.pl/nowasol-egib
#> 82                                   https://slubice.geoportal2.pl/map/geoportal/wfs.php
#> 83                                      https://fsd.geoportal2.pl/map/geoportal/wfse.php
#> 84                                   https://sulecin.geoportal2.pl/map/geoportal/wfs.php
#> 85                                https://giportal2.powiat.swiebodzin.pl/swiebodzin-egib
#> 86                             https://giportal.powiat-zielonogorski.pl/zielonagora-egib
#> 87                                               https://zaganski-wms.webewid.pl/iip/ows
#> 88                                      https://zary.geoportal2.pl/map/geoportal/wfs.php
#> 89                                   http://wschowa.geoportal2.pl/map/geoportal/wfse.php
#> 90                              https://geoportal.wms.um.gorzow.pl/map/geoportal/wfs.php
#> 91               https://gis.um.zielona-gora.pl/arcgis/services/zielona_gora_egib/serwer
#> 92                                  http://belchatow.geoportal2.pl/map/geoportal/wfs.php
#> 93                               https://powiatkutno.geoportal2.pl/map/geoportal/wfs.php
#> 94                                      https://lask.geoportal2.pl/map/geoportal/wfs.php
#> 95                                  https://leczycki.geoportal2.pl/map/geoportal/wfs.php
#> 96                                    https://lowicz.geoportal2.pl/map/geoportal/wfs.php
#> 97                            https://lodzkiwschodni.geoportal2.pl/map/geoportal/wfs.php
#> 98                                   https://opoczno.geoportal2.pl/map/geoportal/wfs.php
#> 99                                 https://pabianice.geoportal2.pl/map/geoportal/wfs.php
#> 100                                 https://pajeczno.geoportal2.pl/map/geoportal/wfs.php
#> 101                                 https://piotrkow.geoportal2.pl/map/geoportal/wfs.php
#> 102                                 http://poddebice.geoportal2.pl/map/geoportal/wfs.php
#> 103                          https://radomszczanski.geoportal2.pl/map/geoportal/wfse.php
#> 104                                                  https://wms.powiatrawski.pl/iip/ows
#> 105                                  https://sieradz.geoportal2.pl/map/geoportal/wfs.php
#> 106                      https://powiat-skierniewice.geoportal2.pl/map/geoportal/wfs.php
#> 107                       https://powiat-tomaszowski.geoportal2.pl/map/geoportal/wfs.php
#> 108                                   https://wielun.geoportal2.pl/map/geoportal/wfs.php
#> 109                                https://wieruszow.geoportal2.pl/map/geoportal/wfs.php
#> 110             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/1019
#> 111                                          https://zgierski-wms.webewid.pl:743/iip/ows
#> 112                                  http://brzeziny.geoportal2.pl/map/geoportal/wfs.php
#> 113                                                       https://mapa.lodz.pl/OGC/EGiB/
#> 114                                              https://ikerg.piotrkow.pl/piotrkow-egib
#> 115                             https://skierniewice.geoportal2.pl/map/geoportal/wfs.php
#> 116                                             https://bochenski-wms.webewid.pl/iip/ows
#> 117                                  https://brzesko.geoportal2.pl/map/geoportal/wfs.php
#> 118                                         https://chrzanowski.webewid.pl:22443/iip/ows
#> 119                                             https://dabrowski-wms.webewid.pl/iip/ows
#> 120             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/1205
#> 121                                            https://wms.powiat.krakow.pl:1518/iip/ows
#> 122                                            https://limanowski-wms.webewid.pl/iip/ows
#> 123                                  https://miechow.geoportal2.pl/map/geoportal/wfs.php
#> 124             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/1209
#> 125                                                   https://wms.nowosadecki.pl/iip/ows
#> 126                               https://nowotarski.geoportal2.pl/map/geoportal/wfs.php
#> 127                                              https://olkuski.webewid.pl:4434/iip/ows
#> 128                                          https://oswiecimski.webewid.pl:4422/iip/ows
#> 129             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/1214
#> 130                              https://powiatsuski.geoportal2.pl/map/geoportal/wfs.php
#> 131                                       https://webewid.powiat.tarnow.pl:20443/iip/ows
#> 132                                            https://tatrzanski-wms.webewid.pl/iip/ows
#> 133                                           https://wadowicki.webewid.pl:20443/iip/ows
#> 134                                              https://wielicki-wms.webewid.pl/iip/ows
#> 135                                        https://geodezja.eco.um.krakow.pl/krakow-egib
#> 136                                                   https://wms.nowosadecki.pl/iip/ows
#> 137                                                    https://wms.umt.tarnow.pl/iip/ows
#> 138                              https://bialobrzegi.geoportal2.pl/map/geoportal/wfs.php
#> 139                                https://ciechanow.geoportal2.pl/map/geoportal/wfs.php
#> 140                         https://garwolinski.geoportal2.pl:8443/map/geoportal/wfs.php
#> 141                                 https://gostynin.geoportal2.pl/map/geoportal/wfs.php
#> 142                                     https://imapa.podgik-grodziskm.pl/grodziski-egib
#> 143                                   https://grojec.geoportal2.pl/map/geoportal/wfs.php
#> 144                          https://kozienicepowiat.geoportal2.pl/map/geoportal/wfs.php
#> 145                        http://powiat-legionowski.geoportal2.pl/map/geoportal/wfs.php
#> 146                             https://powiatlipsko.geoportal2.pl/map/geoportal/wfs.php
#> 147                                   https://losice.geoportal2.pl/map/geoportal/wfs.php
#> 148                                    https://makow.geoportal2.pl/map/geoportal/wfs.php
#> 149                                                 https://wms.epodgik.pl/cgi-bin/minsk
#> 150                            https://powiatmlawski.geoportal2.pl/map/geoportal/wfs.php
#> 151                              http://nowodworski.geoportal2.pl/map/geoportal/wfse.php
#> 152                         http://powiatostrolecki.geoportal2.pl/map/geoportal/wfse.php
#> 153                                https://ostrowmaz.geoportal2.pl/map/geoportal/wfs.php
#> 154                          https://powiat-otwocki.geoportal2.pl/map/geoportal/wfse.php
#> 155                                             https://wms.epodgik.pl/cgi-bin/piaseczno
#> 156                             https://powiat-plock.geoportal2.pl/map/geoportal/wfs.php
#> 157                                  https://plonski.geoportal2.pl/map/geoportal/wfs.php
#> 158                                              https://wms.epodgik.pl/cgi-bin/pruszkow
#> 159                                https://przasnysz.geoportal2.pl/map/geoportal/wfs.php
#> 160                                 http://przysucha.geoportal2.pl/map/geoportal/wfs.php
#> 161                           https://powiatpultuski.geoportal2.pl/map/geoportal/wfs.php
#> 162                                   https://radom.geoportal2.pl/map/geoportal/wfse.php
#> 163                          https://powiatsiedlecki.geoportal2.pl/map/geoportal/wfs.php
#> 164                                   https://sierpc.geoportal2.pl/map/geoportal/wfs.php
#> 165                                https://sochaczew.geoportal2.pl/map/geoportal/wfs.php
#> 166                        https://powiat-sokolowski.geoportal2.pl/map/geoportal/wfs.php
#> 167                         https://szydlowiecpowiat.geoportal2.pl/map/geoportal/wfs.php
#> 168                                                           https://wms.pwz.pl/iip/ows
#> 169                                                https://wms.epodgik.pl/cgi-bin/wegrow
#> 170                                               https://wms.epodgik.pl/cgi-bin/wolomin
#> 171                        https://powiat-wyszkowski.geoportal2.pl/map/geoportal/wfs.php
#> 172                             https://zwolenpowiat.geoportal2.pl/map/geoportal/wfs.php
#> 173                           https://zuromin-powiat.geoportal2.pl/map/geoportal/wfs.php
#> 174                                              https://wms.epodgik.pl/cgi-bin/zyrardow
#> 175                                https://ostroleka.geoportal2.pl/map/geoportal/wfs.php
#> 176                                                https://wms-ggk.plock.eu:4443/iip/ows
#> 177             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/1463
#> 178                                 https://siedlce.geoportal2.pl/map/geoportal/wfse.php
#> 179                                        https://wms2.um.warszawa.pl/geoserver/wfs/wfs
#> 180                                             https://imapa.brzeg-powiat.pl/brzeg-egib
#> 181                             https://ikerg.powiatglubczycki.pl/cgi-bin/glubczyce-egib
#> 182             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/1603
#> 183                                                 http://185.108.68.134/kluczbork-egib
#> 184                                   https://ikerg.powiatkrapkowicki.pl/krapkowice-egib
#> 185             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/1606
#> 186                                            https://wms-egib.powiat.nysa.pl/nysa-egib
#> 187                                            https://ikerg.powiatoleski.pl/olesno-egib
#> 188                                                https://geodezja.powiatopolski.pl/ggp
#> 189                                       https://ikerg2.powiatprudnicki.pl/prudnik-egib
#> 190                                                 https://mapy.powiatstrzelecki.pl/ggp
#> 191                                                   https://wms.um.opole.pl/opole-egib
#> 192                                     https://bieszczadzki-wms.webewid.pl:4434/iip/ows
#> 193                                           https://brzozowski.webewid.pl:4443/iip/ows
#> 194                                   https://debica.geoportal2.pl/map/geoportal/wfs.php
#> 195                                           https://jaroslawski-wms.webewid.pl/iip/ows
#> 196                                             https://jasielski-wms.webewid.pl/iip/ows
#> 197                               https://kolbuszowa.geoportal2.pl/map/geoportal/wfs.php
#> 198                                           https://krosnienski-wms.webewid.pl/iip/ows
#> 199                                  https://lezajsk.geoportal2.pl/map/geoportal/wfs.php
#> 200                                https://lubaczow.geoportal2.pl/map/geoportal/wfse.php
#> 201                                   https://lancut.geoportal2.pl/map/geoportal/wfs.php
#> 202                                   https://mielec.geoportal2.pl/map/geoportal/wfs.php
#> 203                             https://powiat-nisko.geoportal2.pl/map/geoportal/wfs.php
#> 204                          https://powiat-przemysl.geoportal2.pl/map/geoportal/wfs.php
#> 205                                          https://sip.powiatprzeworsk.pl:4443/iip/ows
#> 206                               https://spropczyce.geoportal2.pl/map/geoportal/wfs.php
#> 207                         https://powiatrzeszowski.geoportal2.pl/map/geoportal/wfs.php
#> 208                                              https://sanocki.webewid.pl:8443/iip/ows
#> 209                              https://stalowawola.geoportal2.pl/map/geoportal/wfs.php
#> 210                              https://strzyzowski.geoportal2.pl/map/geoportal/wfs.php
#> 211                             https://tarnobrzeski.geoportal2.pl/map/geoportal/wfs.php
#> 212                                    https://lesko.geoportal2.pl/map/geoportal/wfs.php
#> 213                                                https://krosno-wms.webewid.pl/iip/ows
#> 214                                 https://przemysl.geoportal2.pl/map/geoportal/wfs.php
#> 215                                    https://osrodek.erzeszow.pl/map/geoportal/wfs.php
#> 216                              https://tarnobrzeg.geoportal2.pl/map/geoportal/wfse.php
#> 217                              https://augustowski.geoportal2.pl/map/geoportal/wfs.php
#> 218                                https://bialystok.geoportal2.pl/map/geoportal/wfs.php
#> 219                            https://powiatbielski.geoportal2.pl/map/geoportal/wfs.php
#> 220                          http://starostwograjewo.geoportal2.pl/map/geoportal/wfs.php
#> 221                                 https://hajnowka.geoportal2.pl/map/geoportal/wfs.php
#> 222                                             https://kolnenski-wms.webewid.pl/iip/ows
#> 223                                                                                 <NA>
#> 224                                    https://monki.geoportal2.pl/map/geoportal/wfs.php
#> 225                                    https://sejny.geoportal2.pl/map/geoportal/wfs.php
#> 226                                    https://geoportal.siemiatycze.pl/siemiatycze-egib
#> 227                          https://powiatsokolski.geoportal2.pl/map/geoportal/wfse.php
#> 228             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/2012
#> 229                         http://wysokomazowiecki.geoportal2.pl/map/geoportal/wfse.php
#> 230                         https://powiatzambrowski.geoportal2.pl/map/geoportal/wfs.php
#> 231                                          https://webewid-wms.um.bialystok.pl/iip/ows
#> 232                                                                                 <NA>
#> 233                                                  https://geoportal.um.suwalki.pl/ggp
#> 234                                             https://bytowski.webewid.pl:4433/iip/ows
#> 235                                             https://chojnicki-wms.webewid.pl/iip/ows
#> 236             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/2203
#> 237                                               https://gdanski-wms.webewid.pl/iip/ows
#> 238                                              https://kartuski-wms.webewid.pl/iip/ows
#> 239                                            https://koscierski-wms.webewid.pl/iip/ows
#> 240                                            https://kwidzynski-wms.webewid.pl/iip/ows
#> 241                                            https://leborski.webewid.pl:44443/iip/ows
#> 242                                             https://malborski-wms.webewid.pl/iip/ows
#> 243             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/2210
#> 244                                                          https://pdp.puck.pl/iip/ows
#> 245                                                 https://wms.powiat.slupsk.pl/iip/ows
#> 246                                               https://wms.powiatstarogard.pl/iip/ows
#> 247                                                  https://wms.powiat.tczew.pl/iip/ows
#> 248                                             https://wms.epodgik.pl/cgi-bin/wejherowo
#> 249             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/2216
#> 250                                               https://ewid-wms.gdansk.gda.pl/iip/ows
#> 251                                                https://pc73.miasto.gdynia.pl/iip/ows
#> 252                                                        https://wms.slupsk.eu/iip/ows
#> 253                                                      https://wms.um.sopot.pl/iip/ows
#> 254                                           https://ikerg.powiat.bedzin.pl/bedzin-egib
#> 255                                               https://bielski-ows.webewid.pl/iip/ows
#> 256                                  https://cieszyn.geoportal2.pl/map/geoportal/wfs.php
#> 257                              https://czestochowa.geoportal2.pl/map/geoportal/wfs.php
#> 258                                             https://gliwicki.webewid.pl:4443/iip/ows
#> 259                                                   https://mapy.powiatklobucki.pl/ggp
#> 260                                                   http://83.17.150.14/lubliniec-egib
#> 261                                     https://mapa.mikolowski.pl/map/geoportal/wfs.php
#> 262                                       https://imapa.powiatmyszkowski.pl/myszkow-egib
#> 263                                            https://pszczynski-wms.webewid.pl/iip/ows
#> 264                                 https://raciborz.geoportal2.pl/map/geoportal/wfs.php
#> 265                                   https://rybnik.geoportal2.pl/map/geoportal/wfs.php
#> 266                                               https://geodane.tarnogorski.pl/iip/ows
#> 267                                                  https://sbl.webewid.pl:8443/iip/ows
#> 268                                   https://imapa.powiatwodzislawski.pl/wodzislaw-egib
#> 269                           https://ikerg.zawiercie.powiat.pl/powiatzawiercianski-egib
#> 270                                              https://zywiecki-wms.webewid.pl/iip/ows
#> 271                                          https://ikerg.bielsko-biala.pl/bielsko-egib
#> 272                                                  https://iwms.um.bytom.pl/bytom-egib
#> 273 https://e-odgik.chorzow.eu/arcgis/services/wfs/chorzow_egib_publ/MapServer/WFSServer
#> 274                        https://geoportal.czestochowa.pl/wfs2464_egib/Service.svc/get
#> 275                                                  https://geoportal-wms.dg.pl/iip/ows
#> 276                                           https://wmswfs-geodezja.gliwice.eu/iip/ows
#> 277                               https://jastrzebie.geoportal2.pl/map/geoportal/wfs.php
#> 278                                              https://jaworzno-wms.webewid.pl/iip/ows
#> 279         https://emapa.katowice.eu/arcgis/services/wms_egib_gugik/MapServer/WFSServer
#> 280                                              https://wms.myslowice.pl/myslowice-egib
#> 281                                              https://wms.sip.piekary.pl/piekary-egib
#> 282                               https://rudaslaska.geoportal2.pl/map/geoportal/wfs.php
#> 283                                           https://geodeta.gpue.rybnik.eu/rybnik-egib
#> 284                             https://siemianowice.geoportal2.pl/map/geoportal/wfs.php
#> 285             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/2475
#> 286                           https://swietochlowice.geoportal2.pl/map/geoportal/wfs.php
#> 287                                                    https://geowms.umtychy.pl/iip/ows
#> 288                                                  https://wms.miastozabrze.pl/iip/ows
#> 289                                    https://geoportal.zory.pl/usluga/iip/wfs/geodezja
#> 290                               https://geodezja.powiat.busko.pl/map/geoportal/wfs.php
#> 291                                https://jedrzejow.geoportal2.pl/map/geoportal/wfs.php
#> 292                              https://kazimierzaw.geoportal2.pl/map/geoportal/wfs.php
#> 293                             https://geoportal.powiat.kielce.pl/map/geoportal/wfs.php
#> 294                                  https://konskie.geoportal2.pl/map/geoportal/wfs.php
#> 295                                   http://opatow.geoportal2.pl/map/geoportal/wfse.php
#> 296                                https://ostrowiec.geoportal2.pl/map/geoportal/wfs.php
#> 297                                  https://pinczow.geoportal2.pl/map/geoportal/wfs.php
#> 298                               https://sandomierz.geoportal2.pl/map/geoportal/wfs.php
#> 299                                 http://skarzysko.geoportal2.pl/map/geoportal/wfs.php
#> 300                             https://starachowice.geoportal2.pl/map/geoportal/wfs.php
#> 301                                  https://staszow.geoportal2.pl/map/geoportal/wfs.php
#> 302                               https://wloszczowa.geoportal2.pl/map/geoportal/wfs.php
#> 303                                                    https://wms.kielce.eu/kielce-egib
#> 304                         https://powiatbartoszyce.geoportal2.pl/map/geoportal/wfs.php
#> 305                          https://powiat-braniewo.geoportal2.pl/map/geoportal/wfs.php
#> 306                        https://powiatdzialdowski.geoportal2.pl/map/geoportal/wfs.php
#> 307                                         https://ikerg.powiat.elblag.pl/elblaski-egib
#> 308                                https://powiatelk.geoportal2.pl/map/geoportal/wfs.php
#> 309                                               https://wms.epodgik.pl/cgi-bin/gizycko
#> 310                                    https://ilawa.geoportal2.pl/map/geoportal/wfs.php
#> 311                         https://powiatketrzynski.geoportal2.pl/map/geoportal/wfs.php
#> 312                         https://powiatlidzbarski.geoportal2.pl/map/geoportal/wfs.php
#> 313                                               https://wms.epodgik.pl/cgi-bin/mragowo
#> 314                           https://powiatnidzicki.geoportal2.pl/map/geoportal/wfs.php
#> 315                       https://powiat-nowomiejski.geoportal2.pl/map/geoportal/wfs.php
#> 316                                   https://olecko.geoportal2.pl/map/geoportal/wfs.php
#> 317                         https://powiatolsztynski.geoportal2.pl/map/geoportal/wfs.php
#> 318                                  https://ostroda.geoportal2.pl/map/geoportal/wfs.php
#> 319                              https://powiatpiski.geoportal2.pl/map/geoportal/wfs.php
#> 320                                  http://szczytno.geoportal2.pl/map/geoportal/wfs.php
#> 321                             https://powiatgoldap.geoportal2.pl/map/geoportal/wfs.php
#> 322                                             https://wms.epodgik.pl/cgi-bin/wegorzewo
#> 323                                            https://wms.geodezja.elblag.eu/elblag-wms
#> 324                                                https://webewidwms.olsztyn.eu/iip/ows
#> 325             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/3001
#> 326                   https://wms.czarnkowsko-trzcianecki.pl/czarnkowskotrzcianecki-egib
#> 327                                          https://wms.geodezjagniezno.pl/gniezno-egib
#> 328                                           https://imapa.powiat.gostyn.pl/gostyn-egib
#> 329                                               https://ikerg.pgw.pl/grodziskwlkp-egib
#> 330                                      https://ikerg.powiat-jarocinski.pl/jarocin-egib
#> 331                                   https://kalisz.geoportal2.pl/map/geoportal/wfs.php
#> 332                                              https://ikerg.powiatkepno.pl/kepno-egib
#> 333                                  https://ikerg.starostwokolskie.pl/powiatkolski-egib
#> 334                                    https://konin.geoportal2.pl/map/geoportal/wfs.php
#> 335                                            https://wms.powiatkoscian.pl/koscian-egib
#> 336             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/3012
#> 337                                           https://leszczynski.webewid.pl:543/iip/ows
#> 338                                            https://wms.epodgik.pl/cgi-bin/miedzychod
#> 339                                     https://wms.powiatnowotomyski.pl/nowytomysl-egib
#> 340             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/3016
#> 341                                        https://ikerg.powiat-ostrowski.pl/ostrow-egib
#> 342                                          https://wms.spostrzeszow.pl/ostrzeszow-egib
#> 343             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/3019
#> 344                                                  https://wms.geo.net.pl/pleszew-egib
#> 345                                         https://ikerg.podgik.poznan.pl/wms-poznanski
#> 346             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/3022
#> 347             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/3023
#> 348                                          https://wms.szamotuly.com.pl/szamotuly-egib
#> 349                                          https://wms.powiatsredzki.pl/srodawlkp-egib
#> 350                                                 https://wms.powiat-srem.pl/srem-egib
#> 351                                     https://iegib.powiat.turek.pl/cgi-bin/turek_egib
#> 352                                            https://ikerg.wagrowiec.pl/wagrowiec-egib
#> 353                                        https://ikerg.powiatwolsztyn.pl/wolsztyn-egib
#> 354                                         https://wms.wrzesnia.powiat.pl/wrzesnia-egib
#> 355                                           https://ikerg.zlotow-powiat.pl/zlotow-egib
#> 356                                               https://ikerg.um.kalisz.pl/kalisz-egib
#> 357                                              https://ikerg.kosit.konin.eu/konin-egib
#> 358                                                 https://imapa.leszno.pl/mleszno-egib
#> 359                                              https://portal.geopoz.poznan.pl/wmsegib
#> 360                                          https://bialogardzki-wms.webewid.pl/iip/ows
#> 361                                   https://ikerg.geopowiatchoszczno.pl/choszczno-egib
#> 362                                               https://drawski-wms.webewid.pl/iip/ows
#> 363                                          https://goleniowski.webewid.pl:6443/iip/ows
#> 364                                          https://ikerg.podgikgryfice.pl/gryfice-egib
#> 365                                            https://gryfinski.webewid.pl:4439/iip/ows
#> 366                                              https://ikerg.powiatkamienski.pl/kamien
#> 367                                           https://kolobrzeski-wms.webewid.pl/iip/ows
#> 368                                           https://koszalinski-wms.webewid.pl/iip/ows
#> 369                                  https://wms.powiatmysliborski.com.pl/mysliborz-egib
#> 370                                                 https://wgkik.policki.pl/police-egib
#> 371                                                https://ikerg.pyrzyce.pl/pyrzyce-egib
#> 372                                           https://slawienski.webewid.pl:4443/iip/ows
#> 373                                    https://ikerg2.powiatstargardzki.eu/stargard-egib
#> 374                                          https://szczecinecki-wms.webewid.pl/iip/ows
#> 375                                            https://swidwinski-wms.webewid.pl/iip/ows
#> 376                                              https://walecki.webewid.pl:4434/iip/ows
#> 377                                              https://wms.powiatlobeski.pl/lobez-egib
#> 378             https://mapy.geoportal.gov.pl/wss/ext/PowiatoweBazyEwidencjiGruntow/3261
#> 379                                      https://wms.e-osrodek.szczecin.pl/szczecin-egib
#> 380                                        https://geo-wms.um.swinoujscie.pl/swinoujscie
#>                                                                                                                                                                                                                                              LAYERS
#> 1                                                                                                                                                                                                                            ms:dzialki, ms:budynki
#> 2                                                                                                                                                                                     WMS:budynki, WMS:dzialki, Osnowa_pozioma, Osnowa_wysokosciowa
#> 3                                                                                                                                                                         ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 4                                                                                                                                                                         ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 5                                                                                                                                                                         ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 6                                                                                                                                                                                      ms:uzytki, ms:kontury_klasyfikacyjne, ms:dzialki, ms:budynki
#> 7                                                                                                                                                                                                                            ms:dzialki, ms:budynki
#> 8                                                                                                                                                                                     dzialki, budynki, WMS:Osnowa_pozioma, WMS:Osnowa_wysokosciowa
#> 9                                                                                                                                                                  ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 10                                                                                                                                                                                                                           ms:dzialki, ms:budynki
#> 11                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 12                                                                                                                                                                                                                           ms:dzialki, ms:budynki
#> 13                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 14                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 15                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 16                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 17                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 18                                                                                                                                                                                                                           ms:dzialki, ms:budynki
#> 19                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 20                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 21                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 22                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 23                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 24                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 25                                                                                                                                                                                                                           ms:dzialki, ms:budynki
#> 26                                                                                                                                                                ms:uzytki, ms:kontury_klasyfikacyjne, ms:dzialki, ms:budynki, ms:punkty_graniczne
#> 27                                                                                                                                                                          budynki, dzialki, punkty_graniczne, Osnowa_pozioma, Osnowa_wysokosciowa
#> 28                                                                                                        ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:miejscowosci, ms:ulice, ms:place, ms:punkty_adresowe, ms:transakcje
#> 29                                                                                                                                                                                                                           ms:dzialki, ms:budynki
#> 30                                                                                                        ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:miejscowosci, ms:ulice, ms:place, ms:punkty_adresowe, ms:transakcje
#> 31                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 32                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 33                                                                                                                                                                                                                           ms:dzialki, ms:budynki
#> 34                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 35                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 36                                                                                                                                                                                                                           ms:dzialki, ms:budynki
#> 37                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 38                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 39                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 40                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 41                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 42                                                                                                                                                                                                                       ewns:budynki, ewns:dzialki
#> 43                                                                                                                                                                                                                           ms:dzialki, ms:budynki
#> 44                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 45                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 46                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 47                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 48                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 49                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 50                                                                                                                                                                                                                           ms:dzialki, ms:budynki
#> 51                                                                                                                                                                            WMS:budynki, WMS:dzialki, WMS:Osnowa_pozioma, WMS:Osnowa_wysokosciowa
#> 52                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 53                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 54                                                                                                                                                                                                                       ewns:budynki, ewns:dzialki
#> 55                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 56                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 57                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 58                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 59                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 60                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 61                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 62                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 63                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 64                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 65                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 66                                                                                                                                                                                                                       ewns:budynki, ewns:dzialki
#> 67                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 68                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 69                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 70                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 71                                                                                                                                                                                                                       ewns:budynki, ewns:dzialki
#> 72                                                                                                                                                                                      ms:jednostki_ewidencyjne, ms:obreby, ms:dzialki, ms:budynki
#> 73                                                                                                                                                                                                                       ewns:budynki, ewns:dzialki
#> 74                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 75                                                                                                                                                                                      ms:jednostki_ewidencyjne, ms:obreby, ms:dzialki, ms:budynki
#> 76                                                                                                                                                                                                                           ms:budynki, ms:dzialki
#> 77                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 78                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 79                                                                                                                                                                                                                           ms:dzialki, ms:budynki
#> 80                                                                                                                                                                                                                       ewns:budynki, ewns:dzialki
#> 81                                                                                                                                                                                                                           ms:dzialki, ms:budynki
#> 82                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 83                                                                                                                                                                                                                       ewns:budynki, ewns:dzialki
#> 84                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 85                                                                                                                                                                                                                           ms:dzialki, ms:budynki
#> 86                                                                                                                                                                                     ms:uzytki, ms:kontury_klasyfikacyjne, ms:dzialki, ms:budynki
#> 87                                                                                                                                                                 ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 88                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 89                                                                                                                                                                                                                       ewns:budynki, ewns:dzialki
#> 90                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 91                                      ms:kontury_klasyfikacyjne, ms:punkty_graniczne, ms:numery_dzialek, ms:budynki, ms:opisy_budynkow, ms:opisy_uzytkow, ms:opisy_konturow_klasyfikacyjnych, ms:dzialki, ms:uzytki, ms:opisy_punktow_granicznych
#> 92                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 93                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 94                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 95                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 96                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 97                                                                                                                                                                                                                                             <NA>
#> 98                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 99                                                                                                                                                                        ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 100                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 101                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 102                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 103                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 104                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 105                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 106                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 107                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 108                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 109                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 110                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 111                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 112                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 113                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 114                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 115                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 116                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 117                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 118                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 119                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 120                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 121                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 122                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 123                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 124                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 125                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 126                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 127                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 128                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 129                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 130                                                                                                                                                                                                 ewns:Osnowa_pozioma, ewns:budynki, ewns:dzialki
#> 131                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 132                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 133                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 134                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 135                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 136                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 137                                                                                                       ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:miejscowosci, ms:ulice, ms:place, ms:punkty_adresowe, ms:transakcje
#> 138                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 139                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 140                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 141                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 142                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 143                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 144                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 145                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 146                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 147                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 148                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 149                                                                                                                                                                                     ms:jednostki_ewidencyjne, ms:obreby, ms:dzialki, ms:budynki
#> 150                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 151                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 152                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 153                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 154                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 155                                                                                                                                                                                     ms:jednostki_ewidencyjne, ms:obreby, ms:dzialki, ms:budynki
#> 156                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 157                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 158                                                                                                                                                                                     ms:jednostki_ewidencyjne, ms:obreby, ms:dzialki, ms:budynki
#> 159                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 160                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 161                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 162                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 163                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 164                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 165                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 166                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 167                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 168                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 169                                                                                                                                                                                     ms:jednostki_ewidencyjne, ms:obreby, ms:dzialki, ms:budynki
#> 170                                                                                                                                                                                     ms:jednostki_ewidencyjne, ms:obreby, ms:dzialki, ms:budynki
#> 171                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 172                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 173                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 174                                                                                                                                                                                     ms:jednostki_ewidencyjne, ms:obreby, ms:dzialki, ms:budynki
#> 175                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 176                                                                                                       ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:miejscowosci, ms:ulice, ms:place, ms:punkty_adresowe, ms:transakcje
#> 177                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 178                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 179                                                                                                                                                                                                                                                
#> 180                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 181                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 182                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 183                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 184                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 185                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 186                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 187                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 188                                                                                                                                                                           WMS:dzialki, WMS:budynki, WMS:Osnowa_pozioma, WMS:Osnowa_wysokosciowa
#> 189                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 190                                                                                                                                                                                                                                            <NA>
#> 191                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 192                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 193                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 194                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 195                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 196                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 197                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 198                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 199                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 200                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 201                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 202                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 203                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 204                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 205                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 206                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 207                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 208                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 209                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 210                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 211                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 212                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 213                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 214                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 215                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 216                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 217                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 218                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 219                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 220                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 221                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 222                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 223                                                                                                                                                                                                                                            <NA>
#> 224                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 225                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 226                                                                                                                                                 ms:gminy, ms:obreby, ms:dzialki, ms:numery_dzialek, ms:budynki, ms:f_bud, ms:uzytki, ms:kontury
#> 227                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 228                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 229                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 230                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 231                                                                                                       ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:miejscowosci, ms:ulice, ms:place, ms:punkty_adresowe, ms:transakcje
#> 232                                                                                                                                                                                                                                            <NA>
#> 233 WMS:powiaty, WMS:budynki, WMS:dzialki, WMS:emuia_miejscowosci, WMS:emuia_miejscowosci_nazwy, WMS:emuia_ulice, WMS:emuia_ulice_nazwy, WMS:Osnowa_pozioma, WMS:Osnowa_pozioma_etykiety, WMS:Osnowa_wysokosciowa, WMS:Osnowa_wysokosciowa_etykiety
#> 234                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 235                                                                                                                                                                                                                                            <NA>
#> 236                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 237                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 238                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 239                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 240                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 241                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 242                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 243                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 244                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 245                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 246                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 247                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 248                                                                                                                                                                                     ms:jednostki_ewidencyjne, ms:obreby, ms:dzialki, ms:budynki
#> 249                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 250                                                                                                                                                                                                                                            <NA>
#> 251                                                                                                       ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:miejscowosci, ms:ulice, ms:place, ms:punkty_adresowe, ms:transakcje
#> 252                                                                       ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:miejscowosci, ms:ulice, ms:place, ms:punkty_adresowe, ms:transakcje, ms:AktPlanowaniaPrzestrzennego
#> 253                                                                                                       ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:miejscowosci, ms:ulice, ms:place, ms:punkty_adresowe, ms:transakcje
#> 254                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 255                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 256                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 257                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 258                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 259                                                                                                                                                                           WMS:budynki, WMS:dzialki, WMS:Osnowa_pozioma, WMS:Osnowa_wysokosciowa
#> 260                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 261                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 262                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 263                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 264                                                                                                                                                                                                                                            <NA>
#> 265                                                                                                                                                                                                                                            <NA>
#> 266                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 267                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 268                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 269                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 270                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 271                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 272                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 273                                                                                                                                                                                    wfs_chorzow_egib_publ:budynki, wfs_chorzow_egib_publ:dzialki
#> 274                                                                                                                                                                                                                    gmgml:dzialki, gmgml:budynki
#> 275                                                                                                       ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:miejscowosci, ms:ulice, ms:place, ms:punkty_adresowe, ms:transakcje
#> 276                                                                                                       ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:miejscowosci, ms:ulice, ms:place, ms:punkty_adresowe, ms:transakcje
#> 277                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 278                                                                                                       ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:miejscowosci, ms:ulice, ms:place, ms:punkty_adresowe, ms:transakcje
#> 279                                                                    wms_egib_gugik:budynki, wms_egib_gugik:numery_dzialek, wms_egib_gugik:dzialki, wms_egib_gugik:uzytki, wms_egib_gugik:kontury_klasyfikacyjne, wms_egib_gugik:punkty_graniczne
#> 280                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 281                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 282                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 283                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 284                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 285                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 286                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 287                                                                                                       ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:miejscowosci, ms:ulice, ms:place, ms:punkty_adresowe, ms:transakcje
#> 288                                                                                                                                                                                                                                            <NA>
#> 289                                                                                                                            granice_obrebow, Osnowa_pozioma, Osnowa_wysokosciowa, budynki, dzialki, granice_gminy, punkty_adresowe, place, ulice
#> 290                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 291                                                                                                                                                                                                 ewns:Osnowa_pozioma, ewns:budynki, ewns:dzialki
#> 292                                                                                                                                                                                        ewns:budynki, ewns:dzialki, ewns:osnowa_p, ewns:osnowa_w
#> 293                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 294                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 295                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 296                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 297                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 298                                                                                                                                                                                                 ewns:Osnowa_pozioma, ewns:budynki, ewns:dzialki
#> 299                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 300                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 301                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 302                                                                                                                                                                                                                      ewns:budynki, ewns:dzialki
#> 303                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 304                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 305                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 306                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 307                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 308                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 309                                                                                                                                                                                     ms:jednostki_ewidencyjne, ms:obreby, ms:dzialki, ms:budynki
#> 310                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 311                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 312                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 313                                                                                                                                                                                     ms:jednostki_ewidencyjne, ms:obreby, ms:dzialki, ms:budynki
#> 314                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 315                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 316                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 317                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 318                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 319                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 320                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 321                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 322                                                                                                                                                                                     ms:jednostki_ewidencyjne, ms:obreby, ms:dzialki, ms:budynki
#> 323                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 324                                                                                                       ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:miejscowosci, ms:ulice, ms:place, ms:punkty_adresowe, ms:transakcje
#> 325                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 326                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 327                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 328                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 329                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 330                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 331                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 332                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 333                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 334                                                                                                                                                                       ewns:Osnowa_pozioma, ewns:Osnowa_wysokosciowa, ewns:budynki, ewns:dzialki
#> 335                                                                                                                                                                                                                 gminy, obreby, dzialki, budynki
#> 336                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 337                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 338                                                                                                                                                                                     ms:jednostki_ewidencyjne, ms:obreby, ms:dzialki, ms:budynki
#> 339                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 340                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 341                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 342                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 343                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 344                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 345                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 346                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 347                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 348                                                                                                                         ms:gminy, ms:obreby, ms:dzialki, ms:numery_dzialek, ms:budynki, ms:budynki_egbil, ms:uzytki, ms:kontury, ms:klasouzytki
#> 349                                                                                                                                                                                     gminy, obreby, dzialki, budynki, budynki_egbil, klasouzytki
#> 350                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 351                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 352                                                                                                                                                                                                ms:jednostki_ewidencyjne, ms:dzialki, ms:budynki
#> 353                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 354                                                                                                                                                                  ms:gminy, ms:obreby, ms:dzialki, ms:numery_dzialek, ms:budynki, ms:klasouzytki
#> 355                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 356                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 357                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 358                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 359                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 360                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 361                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 362                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 363                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 364                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 365                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 366                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 367                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 368                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 369                                                                                                                                                                                    ms:uzytki, ms:kontury_klasyfikacyjne, ms:dzialki, ms:budynki
#> 370                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 371                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 372                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 373                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 374                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 375                                                                                                                                                                                                                                            <NA>
#> 376                                                                                                                                                                ms:dzialki, ms:budynki, ms:Osnowa_pozioma, ms:Osnowa_wysokosciowa, ms:transakcje
#> 377                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 378                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 379                                                                                                                                                                                                                          ms:dzialki, ms:budynki
#> 380                                                                                                                                                                                                                          ms:dzialki, ms:budynki
```
