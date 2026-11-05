# PG 

## Чистка данных 
Вначале проверим работы от Антона, т.к. этого комментария не было на этапе предварительного анализа.     

_Вот эти статьи не распознались из-за ö, ä, ô, é. Первые две особенно важные и включение их должно создать ветку исследований неравенства_

1. Völker, B., & Flap, H. (1999). Getting ahead in the GDR: Social capital and status attainment under communism. Acta sociologica, 42(1), 17-34.
- **Есть в массиве данных** (нахожу по названию), в сети есть узел `VГ¶LKER_B(1999)42:17`. Эту статью мы добавляли специально во время saturation search. Нужно поправить в написании, чтобы было как другие (`VOLKER`). 

2. Hällsten, M., Edling, C., & Rydgren, J. (2015). The effects of specific occupations in position generator measures of social capital. Social Networks, 40, 55-63.
- **Есть в массиве данных** (нахожу по названию) - видимо, она попала сразу по ключевым словам; в сети есть узел `HГ¤LLSTE_M(2015)40:55`. Нужно поправить в написании, чтобы было как другие (`HALLSTEN`) и сделать merge. 

3. Côté, R. R., & Erickson, B. H. (2009). Untangling the roots of tolerance: How forms of social capital shape attitudes toward ethnic minorities and immigrants. American Behavioral Scientist, 52(12), 1664-1689.
- По названию в массиве не нахожу. В файле на добавление saturation search тоже не нахожу. Есть в файле с сетью узел под именем `"CГґTГ©_R(2009)52:1664"` (значит только цитируемая статья в поле CR). 

4. Hällsten, M., Edling, C., & Rydgren, J. (2017). Social capital, friendship networks, and youth unemployment. Social Science Research, 61, 234-250.
- По названию в массиве не нахожу. Есть в файле с сетью узел под именем `"HГ¤LLSTE_M(2017)61:234"` (значит только цитируемая CR)     

_Вопрос: нужно ли добавить в массив статьи 3 и 4?_

_Главы книг в порядке локальной цитируемости. я бы сначала поправил статьи и посмотрел, что получается. первая тут довольно цитируемая, остальные меньше_

5. Enns, S., Malinick, T., & Matthews, R. (2008). It’s not only who you know, it’s also where they are: Using the position generator to investigate the structure of access to embedded resources. In: Social capital: An international research program, 255-281.
- Эту работу мы пытались добавить во время saturation search, но мы не нашли ее полное описание. Она появляется в списке цитируемых работ: `Enns Sandra., 2008, SOCIAL CAPITAL INT R, P255`. В сети тоже есть узел `"ENNS_S(2008):255"`. 

6. Flap, H. D., & Völker, B. G. M. (2008). Social, cultural and economic resources and job attainment: the position generator as a measure of cultural and economic resources. In Social Capital: Advances in Research (pp. 65-80). Oxford University Press.
- Эту работу мы пытались добавить во время saturation search, но мы не нашли ее полное описание. В файле есть в списке цитируемых работ `Flap Henk., 2008, Social Capital: An International Research Program, P65, DOI [DOI 10.1093/ACPROF:OSO/9780199234387.003.0030, 10.1093/acprof:oso/9780199234387.003.0030]`, а в сети есть узел `"FLAP_H(2008):65"`. 

7. McDonald, S., & Mair, C. A. (2010, June). Social capital across the life course: age and gendered patterns of network resources 1. In Sociological Forum (Vol. 25, No. 2, pp. 335-359). Oxford, UK: Blackwell Publishing Ltd.    
- В файле есть описание в списке цитируемых работ `McDonald S, 2010, SOCIOL FORUM, V25, P335, DOI 10.1111/j.1573-7861.2010.01179.x`, а в сети есть узел `MCDONALD_S(2010)25:335`. 

_Комментарий: если это главы в книгах, то добавить их полные описания проблематично_    

_Вот эти распознаны, но не попали в ключевые пути. Ожидается, что после включения статей выше, они появятся. Это для проверки выписал:_

8. Erickson, B. H. (1996). Culture, class, and connections. American journal of Sociology, 102(1), 217-251.
- есть полное библиографическое описание в файле, узел в сети `ERICKSON_B(1996)102:217`.

9. Van Tubergen, F., & Volker, B. (2015). Inequality in access to social capital in the Netherlands. Sociology, 49(3), 521-538.
- есть полное библиографическое описание в файле, узел в сети `VANTUBER_F(2015)49:521`. 

10. McDonald, S., N. Lin and D. Ao (2009), ‘Networks of opportunity: gender, race, and job leads’, Social  
Problems, 56, 385–402.
- есть полное библиографическое описание в файле, узел в сети `MCDONALD_S(2009)56:385`. 

_Распознана, но не цитирует никого нашего (только книгу Нана Лина, ее мы не берем), но эту статью много цитируют. Возможно, она после включения статей выше хвостиком повиснет, что было бы хорошо:_
11. Li, Y., Savage, M., & Warde, A. (2008). Social mobility and social capital in contemporary Britain. The British journal of  sociology, 59(3), 391-411.    
- есть полное библиографическое описание в файле, узел в сети `LI_Y(2008)59:391`. 

По сетевому файлу решение - привести все имена к одному виду:       
* Völker: VГ¶LKER (а есть VOLKER)      
* Hällsten: HГ¤LLSTE_M (а есть HALLSTEN_M)       
      
Знак Г¶ ->  ö (o). 
- RГ¶ZER - Rözer - Rozer 
- KГ¶PPE - Köppe - Koppe      
      
Знак Г¤ -> a: 
- HГ¤LLSTE - HALLSTEN

### Трансформация сети 
После разговора с Антоном зафиксировали, что мы делаем правки в файле `Cite.net`.     
- Все вхождения Г¶ меняю на O.     
- Все вхождения Г¤ меняю на A.      
Проверяем:   
VOLKER   
```
Input: VOLKER
Possible Matching: VOLKER_B(1999)42:17 (370) (та самая работа) 

Input: VOLKER
Possible Matching: VOLKER_B(2008)SH-48:325 (420)

Input: VOLKER
Possible Matching: VOLKER_B(2008): (752)

Input: VOLKER
Possible Matching: VOLKER_B(2016)47:47 (753)

Input: VOLKER
Possible Matching: VOLKER_B(2020)8:313 (756)

Input: VOLKER
Possible Matching: VOLKER_B(2008)47:525 (1366)

Input: VOLKER
Possible Matching: VOLKER_B(2001)13:397 (1988)

Input: VOLKER
Possible Matching: VOLKER_B(2003):172 (2521)

Input: VOLKER
Possible Matching: VOLKER(0):000169939904200102 (3410)

Input: VOLKER
Possible Matching: VOLKER(0):B (3411)

Input: VOLKER
Possible Matching: VOLKER(0):a018217 (3574)

Input: VOLKER
Possible Matching: VOLKER_B(1995)4:629 (3575)

Input: VOLKER
Possible Matching: VOLKER_B(1997): (3576)

Input: VOLKER
Possible Matching: VOLKER(0):B. (3577)
```
Другой работы 1999 года (которая раньше писалась через О, выходит, нет).      

HALLSTEN     
```
Input: HГ¤LLSTE - не находится 

Input: HALLSTE
Possible Matching: HALLSTE_M(2015)40:55 (581)

Input: HALLSTE
Possible Matching: HALLSTE_M(2017)61:234 (942)

Input: HALLSTE
Possible Matching: HALLSTEN_M(2017):1 (2474)

Input: HALLSTE
Possible Matching: HALLSTE(0):002 (3449)
```
Можно обратить внимание, что есть два варианта имени в названиях узлов - HALLSTE и HALLSTEN. Это связано с тем, что в названии указывается 8 знаков имени (HГ¤LLSTE = 8 знаков, после замены стало 7).     

Судя по всему, никаких параллельных узлов (с одной и той же работой, но различающихся в наименовании) у нас не было, иначе мы бы увидели одинаковые названия узлов с разными номерами. 

## Описание сети 
```
53. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Гранты РНФ\2025 Грант 118\PROCESSING\ANALYSIS\PG\Cleaned\Cite_corr.txt (3658)
==============================================================================
Number of vertices (n): 3658
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  5157              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                 11              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00038540
Density2 [no loops allowed] = 0.00038550
Average Degree = 2.81957354

```
Удаляем множественные связи: 
```
54. PG_Simplification (Single Line) of N53 (3658)
==============================================================================
Number of vertices (n): 3658
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  5146              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00038458
Density2 [no loops allowed] = 0.00038468
Average Degree = 2.81355932
```

## Indegree 
Топ-50 
```
21. Input Degree of N54 (3658)
==============================================================================
Dimension: 3658
The lowest value:                         0.0000
The highest value:                       52.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1       134                     52.0000   LIN_N(1986)8:365
         2       125                     33.0000   GRANOVET_M(1973)78:1360
         3       124                     28.0000   COLEMAN_J(1988)94:S95
         4       155                     25.0000   VANDER_G(2008):27
         5       135                     25.0000   LIN_N(1999)25:467
         6       403                     24.0000   MCPHERSO_M(2001)27:415
         7       139                     24.0000   LIN_N(2001):14691930410550381
         8       399                     23.0000   LIN_N(2008):1
         9       137                     22.0000   LIN_N(2001):CBO9780511815447
        10        47                     20.0000   LIN_N(2001):57
        11        86                     20.0000   LIN_N(2001):
        12       149                     20.0000   PORTES_A(1998)24:1
        13       494                     18.0000   BURT_R(1992):
        14       506                     17.0000   GANZEBOO_H(1996)25:201
        15       110                     17.0000   LI_Y(2008)59:391
        16       384                     17.0000   ERICKSON_B(1996)102:217
        17       325                     16.0000   LIN_N(2000):
        18       644                     16.0000   VERHAEGH_P(2015):166
        19       299                     16.0000   VANDER_G(2005)27:1
        20       581                     15.0000   HALLSTE_M(2015)40:55
        21       287                     15.0000   LIN_N(2000)29:785
        22       183                     14.0000   BOURDIEU_P(1984):CH15
        23       293                     13.0000   PUTNAM_R(2000):
        24       238                     12.0000   VANDER_G(2005):
        25       117                     11.0000   BOURDIEU_P(1986):241
        26       914                     11.0000   VANTUBER_F(2015)49:521
        27        94                     11.0000   PUTNAM_R(1993):
        28       157                     11.0000   SONG_L(2009)50:149
        29       551                     11.0000   GRANOVET_M(1974):
        30       503                     10.0000   ENNS_S(2008):255
        31       370                     10.0000   VOLKER_B(1999)42:17
        32       667                     10.0000   LIN_N(2008):107
        33       154                     10.0000   TREIMAN_D(1977):
        34        52                      9.0000   MOORE_S(2009)31:175
        35        50                      9.0000   MOORE_S(2011)17:536
        36       805                      9.0000   CONTRERA_D(2019)58:59
        37       389                      9.0000   GANZEBOO_H(1992)21:1
        38       668                      9.0000   MOUW_T(2003)68:868
        39       588                      9.0000   LIN_N(1982):131
        40       547                      9.0000   ERICKSON_B(2004):
        41       119                      8.0000   BURT_R(1984)6:293
        42       937                      8.0000   FLAP_H(2008):65
        43       402                      8.0000   MCDONALD_S(2009)56:385
        44        93                      8.0000   PUTNAM_R(1999):
        45       604                      8.0000   SAPIN_M(2020)50:1
        46       143                      8.0000   MARSDEN_P(1987)52:122
        47       138                      8.0000   LIN_N(2008):50
        48       273                      8.0000   ERICKSON_B(2004):27
        49       505                      7.0000   FELD_S(1981)86:1015
        50       504                      7.0000   ERICKSON_C(2003)2:25
```
7 цитирований и более = 63 узла. 

## Outdegree 
Топ-50: 
```
23. Output Degree of N54 (3658)
==============================================================================
Dimension: 3658
The lowest value:                         0.0000
The highest value:                      167.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      3058                    167.0000   DUBASH_S(2026):21568693261447786
         2       921                    152.0000   MARSDEN_P(2023)109:102816
         3      1129                    106.0000   XU_Y(2016)39:498
         4       402                     96.0000   MCDONALD_S(2009)56:385
         5      2816                     94.0000   JUNG_J(2025)101:323
         6       901                     93.0000   STOCKMAN_D(2020)63:70
         7      3221                     93.0000   GONZГЎLE_F(2026)84:186
         8      1758                     92.0000   HONG_W(2016)41:243
         9      1680                     84.0000   AHN_S(2022)105:2923
        10      1591                     84.0000   CARRASCO_J(2023)72:59
        11      3110                     84.0000   YANG_S(2026)67:307
        12      3269                     83.0000   RUIZ_F(2025)36:1089
        13      1501                     83.0000   BOUCHILL_B(2021)39:1056
        14      2572                     83.0000   CEBULA_M(2022)32:501
        15       756                     81.0000   VOLKER_B(2020)8:313
        16      1264                     81.0000   MATHEWS_M(2021)146:105541
        17       980                     80.0000   ALECU_A(2022)73:505
        18      1585                     79.0000   XU_Y(2011)34:910
        19       923                     77.0000   ALECU_A(2021)66:91
        20      3333                     76.0000   LIEDL_B(2020)45:115
        21      1911                     75.0000   CHILD_S(2020)34:150
        22       540                     75.0000   TINDALL_D(2012)34:387
        23       805                     73.0000   CONTRERA_D(2019)58:59
        24       483                     72.0000   CHEN_W(2013)31:404
        25      1185                     72.0000   ANDERSSO_A(2021)71:100580
        26      1033                     72.0000   CEPIC_D(2020)62:33
        27      2259                     71.0000   KEBEDE_G(2014)3:357
        28      2136                     70.0000   WANG_Z(2023)72:70
        29      1993                     68.0000   OTERO_G(2024)40:493
        30      1499                     68.0000   ZOLTГЎN_K(2018)55:116
        31      2464                     67.0000   SON_J(2024)39:375
        32      2171                     67.0000   MA_S(2021)13:su132212398
        33      2654                     66.0000   CEBULA_M(2024)67:173
        34      2629                     66.0000   CEBULA_M(2020):41
        35      1314                     64.0000   MANDELBA_J(2020)257:023
        36       423                     62.0000   VERHAEGH_P(2015)40:174
        37      2039                     60.0000   RUNGO_P(2022)164:773
        38       246                     60.0000   VERHAEGH_P(2012)75:349
        39      2506                     60.0000   MIETHING_A(2017)190:207
        40      2416                     59.0000   KUO_H(2021)64:194
        41      1130                     58.0000   ANDERSSO_A(2018)69:99
        42      2209                     58.0000   WU_Y(2018)64:726
        43      2385                     57.0000   ANDERSSO_A(2021)65:8
        44       604                     56.0000   SAPIN_M(2020)50:1
        45       699                     55.0000   BENTON_R(2016)44:209
        46      1613                     54.0000   DEDERICH_K(2024)76:42
        47       370                     52.0000   VOLKER_B(1999)42:17
        48      1368                     51.0000   VANTUBER_F(2016)45:45
        49      2522                     51.0000   MARSDEN_P(2024)79:34
        50      3142                     50.0000   WANG_Z(2026)28:076161
--------------------------------------------------------
Sum (all values):                      5146.0000
```
Сохраняем 50-* = 52 узла. 

## Boundary network 
```
61. Binarized C57 [2-*] (3658)
==============================================================================
Dimension: 3658
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      3131   85.5932      3131   85.5932 ALBA_R(1997)31:826
         1       527   14.4068      3658  100.0000 BIAN_Y(2004)3:136
 ----------------------------------------------------------------
       Sum      3658  100.0000
```
DC: 
```
62. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Гранты РНФ\2025 Грант 118\DATA\ДАННЫЕ\5_Cleaned full dataset\PG_cleaned\DC.clu (3658)
==============================================================================
Dimension: 3658
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      3569   97.5670      3569   97.5670 ALBA_R(1997)31:826
         1        89    2.4330      3658  100.0000 YUE_Z(2013)50:1704
 ----------------------------------------------------------------
       Sum      3658  100.0000
```
Max: 
```
63. Max of C61 and C62 (3658)
==============================================================================
Dimension: 3658
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      3079   84.1717      3079   84.1717 ALBA_R(1997)31:826
         1       579   15.8283      3658  100.0000 BIAN_Y(2004)3:136
 ----------------------------------------------------------------
       Sum      3658  100.0000
```
Сохраняем сеть как CiteB.net. 

### Удаляем анонимов: 
```
66. Vertex Labels Matching Regular Expression "ANON" in N57 (579)
==============================================================================
Dimension: 579
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       566   97.7547       566   97.7547 BIAN_Y(2004)3:136
         1        13    2.2453       579  100.0000 [ANONYMO(2011):
 ----------------------------------------------------------------
       Sum       579  100.0000
```


## SPC weights 
Проверяем наличие компонентов - их нет.    

### Main path 
18 узлов (тот же самый результат) 
<img width="970" height="691" alt="MP" src="https://github.com/user-attachments/assets/fd435148-a65f-4e89-9fca-eb136ec52e27" />

### Key routes 
56 узлов (тот же самый результат) 
<img width="970" height="691" alt="KR" src="https://github.com/user-attachments/assets/1b2d07ff-eaae-4f7d-ae82-dadc5bf6e5e2" />

### Main path through

Посмотрим, где относительно основного пути находятся статьи, отобранные Антоном - 4 главные:     

* VOLKER_B(1999)42:17 (132 в CiteB - Citation weights)  
* HALLSTE_M(2015)40:55 (194 в CiteB - Citation weights)       
* CГґTГ©_R(2009)52:1664 (125 в CiteB - Citation weights); тут я не поменяла символы, но он такой один встречается    
* HALLSTE_M(2017)61:234 (942 - только в полной сети, в сокращенной сети этой работы нет)    

Для того, чтобы выделить эти узлы в кластер: 
```
Partition - Create constant partition [0] 
Открываем Partition и меняем номера для узлов 125, 132, 194 
Partition - Make cluster - Vertices from selected cluster [1]
Acyclic network - ... - Through vertices in cluster [1]
```
Получаем результат - 28 узлов (MP_through cluster_1): 
<img width="970" height="691" alt="MP_through cluster_1" src="https://github.com/user-attachments/assets/21bba987-3bd9-4756-a573-13ee6515a3ed" />

А теперь найдем все статьи, которые мы упоминали в части 1 (номера по сети CiteB - Citation weights):     
* VOLKER_B(1999)42:17 (132)     
* HALLSTE_M(2015)40:55 (194)       
* CГґTГ©_R(2009)52:1664 (125) 
* ENNS_S(2008):255 (173) 
* FLAP_H(2008):65 (288) 
* MCDONALD_S(2010)25:335 (147) 
* ERICKSON_B(1996)102:217 (139) 
* VANTUBER_F(2015)49:521 (281) - 
* MCDONALD_S(2009)56:385 (148) 
* LI_Y(2008)59:391 (41)    
Получаем сеть из 74 узлов (MP_through cluster_2)
<img width="970" height="691" alt="MP_through cluster_2" src="https://github.com/user-attachments/assets/d3989ba7-d801-445a-acd4-fa7b56c40df8" />

### Discussion 
По результатам этого анализа возникло сомнение: 
```
В key routs по кластеру (самая последняя картинка) Erickson 1996 и Volker & Flap 1999 не связаны с Lin & Dumin 1986, хотя они его, конечно, цитируют... Есть ощущение, что какие-то связи в основании ключевого пути по неравенству все еще пропущены.
```
* VOLKER_B(1999)42:17 (132) (370 в большой сети)       
* ERICKSON_B(1996)102:217 (139) (384 в большой сети)       
* LIN_N(1986)8:365 (54)      
По идее, это все статьи с полным описанием, т.к. они оранжевые, и от них отходят узлы фиолетового цвета. 

Для VOLKER:     
Файл с данными:     
```
   LIN, N, 1981, SOC FORCES, V59, P1163, DOI 10.2307/2577987
   LIN, N, 1986, SOC NETWORKS, V8, P365, DOI 10.1016/0378-8733(86)90003-1
   LIN N, 1989, UNPUB STATUS ATTAINM 
```
Сеть:
<img width="1294" height="160" alt="image" src="https://github.com/user-attachments/assets/8c122edc-c131-426b-8c9b-b42b356638ea" />

То есть получается, что эти статьи корректно не перевелись в короткие записи. 

Для ERICKSON:    
Файл с данными: 
```
LIN, N, 1986, SOC NETWORKS, V8, P365, DOI 10.1016/0378-8733(86)90003-1
   Lin, Nan., 1982, Social Structure and Network Analysis, P131
```
Сеть:    
<img width="1610" height="144" alt="image" src="https://github.com/user-attachments/assets/e89791c9-ae66-4bcf-bfbc-0b4c46a6816a" />

Вот такая ерунда.     

Добавим эти связи в сети `CiteB_anon.net`.         
132 54 1         
139 54 1         

В таком случае Main path получается тот же самый, а Key Routes чуть меняется (MP_2): 
<img width="970" height="691" alt="KR_2" src="https://github.com/user-attachments/assets/346d2560-24cf-48dd-8c44-12e8ccd0fcf2" /> 

### Правка картинки 
Т.к. работы "в подвале" ссылаются на одну и ту же работу Лина, то мы объединим два узла:    
* LIN_N(2001): (4)
* LIN_N(2001):CBO9780511815447 (8)
Получаем узел #LIN_N(2001): (1)  

Дальше выстроим потерянные связи на основе информации от Антона: 
<img width="1007" height="904" alt="image" src="https://github.com/user-attachments/assets/f6b876dc-9dbb-4d33-b779-40839492c337" />

```
Input: MOORE_S(2009)
Possible Matching: MOORE_S(2009)31:175 (3)

Input: MOORE_S(2009)
Possible Matching: MOORE_S(2009)15:1071 (19)

Input: SONG_L(2009)
Possible Matching: SONG_L(2009)50:149 (10)

Input: BEHTOUI_A(2007)
Possible Matching: BEHTOUI_A(2007)9:383 (29)

Input: VOLKER_B(1999)
Possible Matching: VOLKER_B(1999)42:17 (28)

Input: ERICKSON_B(1996)
Possible Matching: ERICKSON_B(1996)102:217 (30)

Input: LIN_N(1986)
Possible Matching: LIN_N(1986)8:365 (7)
```
Добавим связи: 
```
3 1 1
19 1 1
10 1 1 
29 1 1 
1 28 1 
```
<img width="970" height="691" alt="KR_2_upd" src="https://github.com/user-attachments/assets/f28a32e7-65d3-4586-b1a3-ea8285dc235a" />

Если удалить все узлы с outdegree = 0, получается так: 
<img width="970" height="691" alt="KR_2_upd_Outdeg0" src="https://github.com/user-attachments/assets/2a7ea6ec-4cb9-431b-94d9-971cc87c490d" />
