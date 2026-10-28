# Поисковые запросы 
Ниже описан финальный вариант по сбору и обработки данных (6), а дальше идет описание по тому, как развивалась наша мысль (1-5). 

## Итерация 6. Почищенный полный финальный набор 

Уже на этапе анализа выяснилось, что в каждом из трех наборов данных содержатся нерелевантные публикации из других областей, где также встречаются наши ключевые слова. В связи с этим было принято решение почистить датасеты и построить сетевые файлы заново. 

| Файл | До удаления | Удалено | После удаления |
|---|---:|---:|---:|
| NG | 237 | 9 | 228 |
| PG | 102 | 13 | 89 |
| RG | 73 | 13 | 60 |
| **Итого** | **412** | **35** | **377** |

### NG 

```
started: Tue Oct 27 17:10:24 2026

100 : MATOUS_P(2010)22:133  -  2026-10-27 17:10:28.947000
200 : GAUSMAN_J(2021)11:bmjopen-2020-047615  -  2026-10-27 17:10:33.427000
228 : HAMMER_M(1984)6:341  -  2026-10-27 17:10:34.287000
>>> End of processing of WoS file
number of works      =  8773
number of authors    =  5880
number of journals   =  1768
number of keywords   =  1205
number of records    =  228
number of duplicates =  0
clean WoS data  : clean.WoS
works + titles  : titles.csv
works index file: vtxIndex.txt
```
```
*** FILES:
year of publication partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/NG_cleaned\Year.clu
described / cited only partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/NG_cleaned\DC.clu
number of pages vector: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/NG_cleaned\NP.vec
citation network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/NG_cleaned\Cite.net
works X journals network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/NG_cleaned\WJ.net
works X keywords network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/NG_cleaned\WK.net
works X authors  network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/NG_cleaned\WA.net
finished: Tue Oct 27 17:10:35 2026
time used:  0:00:11.005000
```
### PG 
  
```
started: Tue Oct 27 17:13:59 2026
  
  89 : MCDONALD_S(2009)56:385  -  2026-10-27 17:14:05.871000
  >>> End of processing of WoS file
  number of works      =  3658
  number of authors    =  2492
  number of journals   =  816
  number of keywords   =  591
  number of records    =  89
  number of duplicates =  0
  clean WoS data  : clean.WoS
  works + titles  : titles.csv
  works index file: vtxIndex.txt
```
```  
  *** FILES:
  year of publication partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/PG_cleaned\Year.clu
  described / cited only partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/PG_cleaned\DC.clu
  number of pages vector: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/PG_cleaned\NP.vec
  citation network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/PG_cleaned\Cite.net
  works X journals network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/PG_cleaned\WJ.net
  works X keywords network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/PG_cleaned\WK.net
  works X authors  network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/PG_cleaned\WA.net
  finished: Tue Oct 27 17:14:06 2026
  time used:  0:00:06.497000
```

### RG

```
started: Tue Oct 27 17:16:07 2026

60 : MARTIN_J(2011):  -  2026-10-27 17:16:12.072000
>>> End of processing of WoS file
number of works      =  2504
number of authors    =  1890
number of journals   =  748
number of keywords   =  502
number of records    =  60
number of duplicates =  0
clean WoS data  : clean.WoS
works + titles  : titles.csv
works index file: vtxIndex.txt
```
```
*** FILES:
year of publication partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/RG_cleaned\Year.clu
described / cited only partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/RG_cleaned\DC.clu
number of pages vector: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/RG_cleaned\NP.vec
citation network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/RG_cleaned\Cite.net
works X journals network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/RG_cleaned\WJ.net
works X keywords network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/RG_cleaned\WK.net
works X authors  network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/5_Cleaned full dataset/RG_cleaned\WA.net
finished: Tue Oct 27 17:16:12 2026
time used:  0:00:05.393000
```

## Итерация 1 
### Поиск по широким запросам
Дарья: 
* "ego-network*" OR "ego network* = 851 запись   
* "ego-network*" OR "ego network* OR "personal network*"  = 3 768 записей        

Но: проблема в том, что разные исследователи называют эго-сетевой анализ по-разному, и поэтому возможно нужно добавлять ключевые слова `ego-centric network* / ego-centered network* / ego network* / egonet` (не только egocentric, иначе мы уходим в психологию личности). 

### Поиск по узким запросам 
Антон: 
* "name generator" = 216 документов      
* "resource generator" = 73 документа      
* "position generator" = 95 документов           

Мало документов + судя по всему, часто названия методов в таком виде не используются в публикациях. 
Интересно, что в этих запросах как правило наши ключевые публикации (из итерации 2) не на первых местах.      
Нужно посмотреть locally cited и добавить публикации в seeds? 

## Итерация 2
Принято решение собирать данные по ключевым работам, используемым как seeds.     
Были [выделены](https://docs.google.com/document/d/1fHVCeYOGlpNw_YefSSMHhGly35UFih7aM6Lu-SyPgKw/edit?tab=t.rgjstvvba5us) ключевые работы по трем направлениям (NG, RG, PG). 
* NG - 8 работ, = 3932 документа (1043 дубликата, по данным Biblioshiny) 
* PG - 5 работ, = 1264 документа (137 дубликатов) 
* RG - 2 работы, = 422 документа (36 дубликатов) 

Вопрос: 
1) нужно ли объединить эти наборы с другими? 
Попробовала объединить датасет NG (3932 документов) с набором по запросу "name generator" (216 документов). Получилось 4004 документа (1187 дубликатов - на 144 дубля больше, значит на это число два датасета пересекаются). 

NG (by seeds)       
<img width="974" height="609" alt="image" src="https://github.com/user-attachments/assets/450d2d4b-66a7-48aa-8816-e3108fcb7fc8" />     

NG extended (by 216 “name generator”)       
<img width="974" height="609" alt="image" src="https://github.com/user-attachments/assets/17b9fa29-15c0-440c-aec4-96502d0cd119" />     

2) нужно ли объединить эти наборы в единый набор? 
На этом едином наборе можно посмотреть Main Path 

## Итерация 3 
Поиск дополнительных публикаций на основе мини-наборов данных.     
### Набор NG (216 публикаций) 
Через WoS2Pajek (запуск через Python, ввод кода для импорта строчка за строчкой) построены сети для Pajek. 
```
number of works      =  8784
number of authors    =  7126
number of journals   =  1792
number of keywords   =  1235
number of records    =  216
number of duplicates =  0
```
Место хранения файлов: 
```
*** FILES:
year of publication partition: C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Гранты РНФ\2025 Грант 118\DATA\NG\Networks_NG\Copy\Year.clu
described / cited only partition: C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Гранты РНФ\2025 Грант 118\DATA\NG\Networks_NG\Copy\DC.clu
number of pages vector: C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Гранты РНФ\2025 Грант 118\DATA\NG\Networks_NG\Copy\NP.vec
citation network: C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Гранты РНФ\2025 Грант 118\DATA\NG\Networks_NG\Copy\Cite.net
works X journals network: C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Гранты РНФ\2025 Грант 118\DATA\NG\Networks_NG\Copy\WJ.net
works X keywords network: C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Гранты РНФ\2025 Грант 118\DATA\NG\Networks_NG\Copy\WK.net
works X authors  network: C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Гранты РНФ\2025 Грант 118\DATA\NG\Networks_NG\Copy\WA.net
```

В Pajek сеть цитирований Cite - поиск наиболее цитируемых работ (hits and cited only). 
Input degree partition: 
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       123    1.4645       123    1.4645 SADRI_A(2018)90:1377
         1      6925   82.4503      7048   83.9148 BONIKOWS_B(2006):
         2       712    8.4772      7760   92.3920 FISCHER_C(2005)27:155
         3       244    2.9051      8004   95.2971 BEARMAN_P(2004)94:89
         4       115    1.3692      8119   96.6663 HILL_R(2003)14:53
         5        72    0.8572      8191   97.5235 BERNARD_H(1982)11:30
         6        51    0.6072      8242   98.1307 BERKMAN_L(1979)109:186
         7        36    0.4286      8278   98.5594 MCPHERSO_J(1992)57:153
         8        25    0.2977      8303   98.8570 COSTENBA_E(2003)25:283
         9        16    0.1905      8319   99.0475 BREWER_D(1995)6:379
        10         5    0.0595      8324   99.1070 FU_Y(2005)27:169
        11        10    0.1191      8334   99.2261 HURLBERT_J(2000)65:598
        12         7    0.0833      8341   99.3094 BURT_R(1986)8:149
        13         4    0.0476      8345   99.3571 BERNARD_H(1984)13:495
        14         6    0.0714      8351   99.4285 BURT_R(1997)19:355
        15         7    0.0833      8358   99.5118 LAUMANN_E(1966):
        16         2    0.0238      8360   99.5357 MATZAT_U(2010)32:105
        17         6    0.0714      8366   99.6071 MOORE_G(1990)55:726
        19         6    0.0714      8372   99.6785 MARSDEN_P(2005):8
        20         4    0.0476      8376   99.7262 COLEMAN_J(1988)94:S95
        22         2    0.0238      8378   99.7500 PAIK_A(2013)78:339
        23         1    0.0119      8379   99.7619 VANDERPO_M(1993)15:49
        25         1    0.0119      8380   99.7738 BURT_R(1992):
        26         1    0.0119      8381   99.7857 MARSDEN_P(2003)25:1
        30         1    0.0119      8382   99.7976 STRAITS_B(2000)22:123
        31         1    0.0119      8383   99.8095 RUAN_D(1998)20:247
        32         1    0.0119      8384   99.8214 BREWER_D(2000)22:29
        33         1    0.0119      8385   99.8333 WELLMAN_B(1990)96:558
        36         2    0.0238      8387   99.8571 WELLMAN_B(1979)84:1201
        38         1    0.0119      8388   99.8690 CAMPBELL_K(1991)13:203
        39         3    0.0357      8391   99.9048 BAILEY_S(1999)21:287
        41         1    0.0119      8392   99.9167 BEARMAN_P(2004)83:535
        45         1    0.0119      8393   99.9286 FISCHER_C(1982):
        54         1    0.0119      8394   99.9405 MCPHERSO_M(2006)71:353
        60         1    0.0119      8395   99.9524 GRANOVET_M(1973)78:1360
        72         1    0.0119      8396   99.9643 MARIN_A(2007)19:163
        74         1    0.0119      8397   99.9762 MARIN_A(2004)26:289
        78         1    0.0119      8398   99.9881 BURT_R(1984)6:293
        80         1    0.0119      8399  100.0000 MARSDEN_P(1987)52:122
 ----------------------------------------------------------------
       Sum      8399  100.0000
```
У 82% публикаций всего 1 цитирование; 123 работы не процитированы вообще (это работы-хиты без цитирований).     

Смотрим на 10+ цитирований (это около 1% публикаций), получается таблица: 
```
name	Число цит	Номер по убыванию	Номер узла 	WoSline	author	title	journal	year	code	
MARSDEN_P(1987)52:122	80	1	13	NA	NA	NA	NA	1987	NA	
BURT_R(1984)6:293	78	2	3	NA	NA	NA	NA	1984	NA	
MARIN_A(2004)26:289	74	3	11	1203	Marin					 A; Are respondents more likely to list alters with certain characteristics? Implications for name generator data;SOC NETWORKS;2004;1
MARIN_A(2007)19:163	72	4	47	559	Marin					 A; Simplifying the personal network name generator: Alternatives to traditional multiple and single name generators;FIELD METHOD;2007;1
GRANOVET_M(1973)78:1360	60	5	8	NA	NA	NA	NA	1973	NA	
MCPHERSO_M(2006)71:353	54	6	21	3	McPherson					 M; Social isolation in America: Changes in core discussion networks over two decades;AM SOCIOL REV;2006;1
FISCHER_C(1982):	45	7	6	NA	NA	NA	NA	1982	NA	
BEARMAN_P(2004)83:535	41	8	2	955	Bearman					 P; Cloning headless frogs and other important matters: Conversation topics and network structure;SOC FORCES;2004;1
BAILEY_S(1999)21:287	39	10	1	1956	Bailey					 S; Interpretation and interview context: examining the General Social Survey name generator using cognitive methods;SOC NETWORKS;1999;1
MCPHERSO_M(2001)27:415	39	9	14	NA	NA	NA	NA	2001	NA	
MARSDEN_P(1990)16:435	39	11	37	NA	NA	NA	NA	1990	NA	
CAMPBELL_K(1991)13:203	38	12	38	476	CAMPBELL					 KE; NAME GENERATORS IN SURVEYS OF PERSONAL NETWORKS;SOC NETWORKS;1991;1
WELLMAN_B(1979)84:1201	36	14	20	NA	NA	NA	NA	1979	NA	
MCCALLIS_L(1978)7:131	36	13	59	NA	NA	NA	NA	1978	NA	
WELLMAN_B(1990)96:558	33	15	19	NA	NA	NA	NA	1990	NA	
BREWER_D(2000)22:29	32	16	57	NA	NA	NA	NA	2000	NA	
RUAN_D(1998)20:247	31	17	17	4777	Ruan					 DC; The content of the General Social Survey discussion networks: an exploration of General Social Survey discussion name generator in a Chinese context;SOC NETWORKS;1998;1
STRAITS_B(2000)22:123	30	18	18	2765	Straits					 BC; Ego's important discussants or significant people: an experiment in varying the wording of personal network name generators;SOC NETWORKS;2000;1
MARSDEN_P(2003)25:1	26	19	43	2320	Marsden					 PV; Interviewer effects in measuring network size using a single name generator;SOC NETWORKS;2003;1
BURT_R(1992):	25	20	22	NA	NA	NA	NA	1992	NA	
VANDERPO_M(1993)15:49	23	21	46	NA	NA	NA	NA	1993	NA	
PAIK_A(2013)78:339	22	23	28	1389	Paik					 A; Social Isolation in America: An Artifact;AM SOCIOL REV;2013;1
LAUMANN_E(1973):	22	22	30	NA	NA	NA	NA	1973	NA	
COLEMAN_J(1988)94:S95	20	26	23	NA	NA	NA	NA	1988	NA	
FELD_S(1981)86:1015	20	25	24	NA	NA	NA	NA	1981	NA	
BELL_D(2007)29:279	20	24	63	NA	NA	NA	NA	2007	NA	
FISCHER_C(2009)74:657	20	27	65	NA	NA	NA	NA	2009	NA	
MARSDEN_P(2005):8	19	31	12	NA	NA	NA	NA	2005	NA	
CHRISTAK_N(2007)357:370	19	32	49	NA	NA	NA	NA	2007	NA	
MCCARTY_C(2007)29:300	19	30	52	NA	NA	NA	NA	2007	NA	
BRASHEAR_M(2011)33:331	19	28	60	3523	Brashears					 ME; Small networks and high isolation? A reexamination of American discussion networks;SOC NETWORKS;2011;1
VEHOVAR_V(2008)30:213	19	29	61	4560	Vehovar					 V; Measuring ego-centered social networks on the web: Questionnaire design issues;SOC NETWORKS;2008;1
PERRY_B(2018):9781316443255	19	33	78	NA	NA	NA	NA	2018	NA	
MOORE_G(1990)55:726	17	35	15	NA	NA	NA	NA	1990	NA	
VANDER_G(2005)27:1	17	38	32	NA	NA	NA	NA	2005	NA	
HOGAN_B(2007)19:116	17	37	33	374	Hogan					 B; Visualizing personal networks: Working with participant-aided sociograms;FIELD METHOD;2007;1
MARSDEN_P(1984)63:482	17	36	44	NA	NA	NA	NA	1984	NA	
WASSERMA_S(1995):CBO9780511815478	17	34	56	NA	NA	NA	NA	1995	NA	
BERNARD_H(1990)12:179	17	39	64	NA	NA	NA	NA	1990	NA	
MATZAT_U(2010)32:105	16	41	73	5762	Matzat					 U; Does the online collection of ego-centered network data reduce data quality? An experimental comparison;SOC NETWORKS;2010;1
MARSDEN_P(2011):370	16	40	76	NA	NA	NA	NA	2011	NA	
LAUMANN_E(1966):	15	44	26	NA	NA	NA	NA	1966	NA	
MCPHERSO_M(2009)74:670	15	43	27	NA	NA	NA	NA	2009	NA	
LIN_N(1986)8:365	15	46	42	NA	NA	NA	NA	1986	NA	
MCCARTY_C(1997)19:303	15	45	45	NA	NA	NA	NA	1997	NA	
SMALL_M(2013)35:470	15	42	62	1282	Small					 ML; Weak ties and the core discussion network: Why people regularly discuss important matters with unimportant alters;SOC NETWORKS;2013;1
PUSTEJOV_J(2009)31:221	15	48	67	3436	Pustejovsky					 JE; Question-order effects in social network name generators;SOC NETWORKS;2009;1
FISCHER_C(1982)3:287	15	47	69	NA	NA	NA	NA	1982	NA	
BURT_R(1997)19:355	14	54	5	NA	NA	NA	NA	1997	NA	
FREEMAN_L(1987)89:310	14	49	7	NA	NA	NA	NA	1987	NA	
CORNWELL_B(2008)73:185	14	52	25	101	Cornwell					 B; The social connectedness of older adults: A national profile;AM SOCIOL REV;2008;1
CORNWELL_B(2009)64:I47	14	53	50	832	Cornwell					 B; Social Networks in the NSHAP Study: Rationale
SMITH_K(2008)34:405	14	51	54	NA	NA	NA	NA	2008	NA	
HAMPTON_K(2011)14:130	14	50	66	NA	NA	NA	NA	2011	NA	
BERNARD_H(1984)13:495	13	58	34	NA	NA	NA	NA	1984	NA	
BERKMAN_L(2000)51:843	13	55	48	NA	NA	NA	NA	2000	NA	
PERRY_B(2010)32:345	13	56	53	NA	NA	NA	NA	2010	NA	
BIDART_C(2011)23:266	13	57	70	2946	Bidart					 C; How to Generate Personal Networks: Issues and Tools for a Sociological Perspective;FIELD METHOD;2011;1
BURT_R(1986)8:149	12	64	4	NA	NA	NA	NA	1986	NA	
KILLWORT_P(1990)12:289	12	60	36	NA	NA	NA	NA	1990	NA	
BREWER_D(1999)21:361	12	61	39	NA	NA	NA	NA	1999	NA	
COHEN_S(1985)98:310	12	62	40	NA	NA	NA	NA	1985	NA	
FREEMAN_L(1979)1:215	12	59	51	NA	NA	NA	NA	1979	NA	
VALENTE_T(2010):	12	65	55	NA	NA	NA	NA	2010	NA	
LIN_N(2001):CBO9780511815447	12	63	68	NA	NA	NA	NA	2001	NA	
HURLBERT_J(2000)65:598	11	72	9	NA	NA	NA	NA	2000	NA	
LIN_N(2001):	11	75	10	NA	NA	NA	NA	2001	NA	
PUTNAM_R(2000):	11	71	16	NA	NA	NA	NA	2000	NA	
KRACKHAR_D(1987)9:109	11	70	29	NA	NA	NA	NA	1987	NA	
LIN_N(2001):14691930410550381	11	68	31	NA	NA	NA	NA	2001	NA	
HAMMER_M(1984)6:341	11	74	35	NA	NA	NA	NA	1984	NA	
MARSDEN_P(1993)15:399	11	66	58	NA	NA	NA	NA	1993	NA	
LOZAR_V(2004)1:295	11	67	75	NA	NA	NA	NA	2004	NA	
CARRASCO_J(2008)35:961	11	73	77	NA	NA	NA	NA	2008	NA	
BURT_R(2012)21:992	11	69	79	6007	Burt					 RS; What's in a name generator? Choosing the right name generators for social network surveys in healthcare quality and safety research;BMJ QUAL SAF;2012;1
FU_Y(2005)27:169	10	77	41	NA	NA	NA	NA	2005	NA	
CHRISTAK_N(2008)358:2249	10	80	71	NA	NA	NA	NA	2008	NA	
BORGATTI_S(2002):	10	78	72	NA	NA	NA	NA	2002	NA	
WASSERMA_S(1994):CBO9780511815478	10	76	74	NA	NA	NA	NA	1994	NA	
MCCARTY_C(2019):	10	79	80	NA	NA	NA	NA	2019	NA	
```
Почти все работы без описаний - наши работы из [списка](https://docs.google.com/document/d/1fHVCeYOGlpNw_YefSSMHhGly35UFih7aM6Lu-SyPgKw/edit?tab=t.rgjstvvba5us). Одна работа из списка (Marin, 2007) относится к хитам, работа Kogovšek (2005) не находится в списке топ-цитируемых работ.     
Файл сохранен как `titles_NG_MostCited.xls`.     

Дальше стратегия: отобрать работы без описаний выше порогового значения, найти их в WoS, добавить в массив. 

### Набор PG (95 публикаций) 

```
number of works      =  3743
number of authors    =  2632
number of journals   =  899
number of keywords   =  737
number of records    =  95
number of duplicates =  0
```
```
*** FILES:
year of publication partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/PG/Networks_PG\Year.clu
described / cited only partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/PG/Networks_PG\DC.clu
number of pages vector: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/PG/Networks_PG\NP.vec
citation network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/PG/Networks_PG\Cite.net
works X journals network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/PG/Networks_PG\WJ.net
works X keywords network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/PG/Networks_PG\WK.net
works X authors  network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/PG/Networks_PG\WA.net
```
В сети цитирований 3743 работ. Input degree partition: 
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        54    1.4427        54    1.4427 YUE_Z(2013)50:1704
         1      3166   84.5846      3220   86.0273 ALBA_R(1997)31:826
         2       305    8.1485      3525   94.1758 BIAN_Y(2004)3:136
         3        81    2.1640      3606   96.3398 ABBOTT_S(2008)13:874
         4        34    0.9084      3640   97.2482 LIN_N(2002):
         5        25    0.6679      3665   97.9161 BERKMAN_L(2000)51:843
         6        15    0.4007      3680   98.3169 HAINES_V(2011)52:58
         7        15    0.4007      3695   98.7176 CARPIANO_R(2011)17:606
         8         8    0.2137      3703   98.9313 PUTNAM_R(1999):
         9         7    0.1870      3710   99.1184 MOORE_S(2011)17:536
        10         5    0.1336      3715   99.2519 TREIMAN_D(1977):
        11         4    0.1069      3719   99.3588 PUTNAM_R(1993):
        12         1    0.0267      3720   99.3855 VANDER_G(2005):
        13         1    0.0267      3721   99.4122 PUTNAM_R(2000):
        14         1    0.0267      3722   99.4390 BOURDIEU_P(1984):CH15
        15         2    0.0534      3724   99.4924 LIN_N(2000)29:785
        16         4    0.1069      3728   99.5993 VANDER_G(2005)27:1
        17         3    0.0801      3731   99.6794 LI_Y(2008)59:391
        19         1    0.0267      3732   99.7061 LIN_N(2001):
        20         2    0.0534      3734   99.7596 LIN_N(2001):57
        22         1    0.0267      3735   99.7863 LIN_N(2001):CBO9780511815447
        23         1    0.0267      3736   99.8130 LIN_N(2008):1
        24         2    0.0534      3738   99.8664 LIN_N(2001):14691930410550381
        25         2    0.0534      3740   99.9199 LIN_N(1999)25:467
        28         1    0.0267      3741   99.9466 COLEMAN_J(1988)94:S95
        33         1    0.0267      3742   99.9733 GRANOVET_M(1973)78:1360
        52         1    0.0267      3743  100.0000 LIN_N(1986)8:365
 ----------------------------------------------------------------
       Sum      3743  100.0000
```
85% работ процитированы 1 раз, 54 работs (хиты) не имеют цитирований.     
Только 27 работ имеют более 10 цитирований (но это 0.6 всех работ). Чтобы был также ~ 1%, возьмем 8+ цитирований = 48 работ.    
```
(Binarized partition based on threshold) 
Operations - Network + Partition - Extract [1]
(Vector - Input degree) 
Operations - Vector + Partition - Extract [1]
(Vector - Show +48) 
(Save network PG_Cite_MostCited) 
```
Работаем с сетью `PG_Cite_MostCited`. Используем [код в R](https://github.com/Daria-Maltseva/useful/wiki#get-data-out-of-titles-file), чтобы получить описания работ. Получаем файл `PG_titles_MC.xls`. В сети узлы расположены по порядку, от 1 до конечного (в данном случае 48). Чтобы добавить к ним значения по цитированиям, берем получившийся файл с titles (где узлы по номерам, по возрастанию) и добавляем туда табличку из Vector - Show - +48 (показываем верхние значения по количеству узлов в сети), которую предварительно сортируем по значению Vertex (можно потом проверить, что узлы называются одинаково, через формулу ... = ...). Затем уже табличку сортируем по числу цитирований.     
В табличку `PG_titles_MC.xls` нужно добавить полные названия работ.     

### Набор RG (73 публикации) 

```
number of works      =  3010
number of authors    =  2292
number of journals   =  881
number of keywords   =  609
number of records    =  73
number of duplicates =  0
```
```
*** FILES:
year of publication partition: C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Гранты РНФ\2025 Грант 118\DATA\RG\Networks_RG\Year.clu
described / cited only partition: C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Гранты РНФ\2025 Грант 118\DATA\RG\Networks_RG\DC.clu
number of pages vector: C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Гранты РНФ\2025 Грант 118\DATA\RG\Networks_RG\NP.vec
citation network: C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Гранты РНФ\2025 Грант 118\DATA\RG\Networks_RG\Cite.net
works X journals network: C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Гранты РНФ\2025 Грант 118\DATA\RG\Networks_RG\WJ.net
works X keywords network: C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Гранты РНФ\2025 Грант 118\DATA\RG\Networks_RG\WK.net
works X authors  network: C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Гранты РНФ\2025 Грант 118\DATA\RG\Networks_RG\WA.net
```
Input degree partition: 
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        44    1.4618        44    1.4618 VANDERGA_M(2005)27:1
         1      2612   86.7774      2656   88.2392 BAKKER_B(1997)40:1
         2       224    7.4419      2880   95.6811 [ANONYMO(1947):
         3        50    1.6611      2930   97.3422 ERICKSON_B(1996)102:217
         4        26    0.8638      2956   98.2060 CAMPBELL_K(1991)13:203
         5        13    0.4319      2969   98.6379 FLAP_H(1999)20:5
         6        13    0.4319      2982   99.0698 COLEMAN_J(1990):
         7         3    0.0997      2985   99.1694 BURT_R(1992):
         8         5    0.1661      2990   99.3355 MARSDEN_P(1987)52:122
         9         4    0.1329      2994   99.4684 SNIJDERS_T(1999)XX:27
        10         2    0.0664      2996   99.5349 MCPHERSO_M(2001)27:415
        12         3    0.0997      2999   99.6346 LIN_N(1999)25:467
        13         2    0.0664      3001   99.7010 LIN_N(2001):
        14         3    0.0997      3004   99.8007 LIN_N(2001):CBO9780511815447
        15         1    0.0332      3005   99.8339 MCCALLIS_L(1978)7:131
        18         2    0.0664      3007   99.9003 GRANOVET_M(1973)78:1360
        23         1    0.0332      3008   99.9336 COLEMAN_J(1988)94:S95
        36         1    0.0332      3009   99.9668 WEBBER_M(2007)65:481
        46         1    0.0332      3010  100.0000 VANDER_G(2005)27:1
 ----------------------------------------------------------------
       Sum      3010  100.0000
```
87% работ процитированы 1 раз, 44 работы не процитированы ни разу. Чтобы было около 1% цитируемых работ, можем взять пороговое значение 6+ = 41 работа. 
Создала таблицу `RG_titles_MC.xls`.      

Вопросы на текущий момент:     
- Что если работы в списке цитируют работы из другого направления? 
- Что если работы цитируют общие работы (Грановетер 1973)? 

# Итерация 4 
Мы просмотрели вручную публикации из топ-цитирований и отобрали работы, которые нужно добавить в наш датасет (для saturation search). Положила в папку "2025 Грант 118\DATA\ДАННЫЕ\Saturation search" (списки с комментариями и выгрузки дополнительных статей). Для отбора статьи были закодированы (theory, network method, NG empiric, NG methodology - было принято решение брать статьи из последних двух категорий).       
    
Идея заключалась в том, чтобы к имеющимся 3 наборам данных добавить дополнительные статьи, и дальше делать анализ на полученных массивах. Но при обсуждении на встрече выяснилось, что по аналогичным запросам в WoS находится другое количество статей (больше). В связи с этим возникла потребность сравнить попарно наборы данных, чтобы понять, что в них изменилось. Это делается ниже. 

## Сравнение наборов данных 
Самое простое - сравнить наборы данных по годам публикации, т.к. есть гипотеза, что большее количество статей в более поздних наборах связано с индексацией недавних работ. Файлы с данными в папке "Гранты РНФ\2025 Грант 118\DATA\ДАННЫЕ" (Initial / Updated Search). 

### Name generator 
NG = 216 публикаций     
NG_upd = 317 публикаций      
Во втором массиве более ранние публикации (до 1991 г.) + больше публикаций за недавнее время (за каждый год есть прирост).      

<img width="1144" height="632" alt="image" src="https://github.com/user-attachments/assets/c5bc7d89-4f8d-4ff2-84bc-eb78bf950890" />

### Position generator 
PG = 95 публикаций     
PG_upd = 146 публикаций      

<img width="1119" height="524" alt="image" src="https://github.com/user-attachments/assets/58ffe7f7-95b1-4761-8b00-89115b6515c7" />
    
Здесь также вижу прирост по годам, первая статья - 1938 год. Но она как будто не относится к теме: 
```
PT J
AU Travis, RC
AF Travis, RC
TI A manual pursuit-oscillator
SO AMERICAN JOURNAL OF PSYCHOLOGY
LA English
DT Article
C1 Western Reserve Univ, Cleveland, OH USA.
C3 University System of Ohio; Case Western Reserve University
CR Koerth W, 1922, PSYCHOL MONOGR, V31, P288, DOI 10.1037/h0093169
   Miles WR, 1920, PSYCHOL REV, V27, P361, DOI 10.1037/h0073920
   TRAVIS RC, 1936, J PSYCHOL, V3, P189
   TRAVIS RC, IN PRESS J EXPER PSY
NR 4
TC 4
Z9 4
U1 0
U2 0
PU UNIV ILLINOIS PRESS
PI CHAMPAIGN
PA 1325 S OAK ST, CHAMPAIGN, IL 61820-6903 USA
SN 0002-9556
EI 1939-8298
J9 AM J PSYCHOL
JI Am. J. Psychol.
PY 1938
VL 51
BP 406
EP 408
DI 10.2307/1415665
PG 3
WC Psychology, Multidisciplinary
WE Science Citation Index Expanded (SCI-EXPANDED); Social Science Citation Index (SSCI)
SC Psychology
GA V01SY
UT WOS:000200116800036
DA 2026-08-26
ER
```

### Resource generator 
RG = 73 публикации      
RG_upd = 150 публикаций 

<img width="1078" height="689" alt="image" src="https://github.com/user-attachments/assets/02ab5179-f165-4fa4-bd73-14253cb28470" />

При этом встречается такое: 
```
PT J
AU HELLER, FJ
AF HELLER, FJ
TI NEW GENERATION
SO PUBLIC ADMINISTRATION REVIEW
LA English
DT Letter
NR 0
TC 1
Z9 1
U1 0
U2 0
PU AMER SOC PUBLIC ADMIN
PI WASHINGTON
PA 1120 G STREET WASHINGTON, DC 20005
SN 0033-3352
J9 PUBLIC ADMIN REV
JI Public Adm. Rev.
PY 1969
VL 29
IS 3
BP 329
EP 330
DI 10.2307/973555
PG 2
WC Public Administration
WE Social Science Citation Index (SSCI)
SC Public Administration
GA Y4995
UT WOS:A1969Y499500024
DA 2026-08-26
ER
```
```
TI NEW GENERATION
SO AMERICAN JOURNAL OF OBSTETRICS AND GYNECOLOGY
...
PY 1970
```
Здесь есть слово generation (сходное с generator).    

Вывод: не совсем понятно, что случилось, но эти файлы с этим обновленным увеличенным количеством статей мы за основу брать не будем. Работаем с файлами, с которыми уже работали на итерации 3 (по первоначальному плану). 

# Итерация 5 
Создаем обновленные наборы данных (из папок Initial и Saturation Search). В папке "4_Full dataset" формируем новые массивы.    

## Name generator 
216 + 40 (в списке 50, но не все нашлись) = 256
```
number of works      =  9331
number of authors    =  6274
number of journals   =  1823
number of keywords   =  1254
number of records    =  256
number of duplicates =  19
clean WoS data  : clean.WoS
works + titles  : titles.csv
works index file: vtxIndex.txt
```

```
*** FILES:
year of publication partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/NG/Networks_NG_full\Year.clu
described / cited only partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/NG/Networks_NG_full\DC.clu
number of pages vector: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/NG/Networks_NG_full\NP.vec
citation network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/NG/Networks_NG_full\Cite.net
works X journals network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/NG/Networks_NG_full\WJ.net
works X keywords network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/NG/Networks_NG_full\WK.net
works X authors  network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/NG/Networks_NG_full\WA.net
```

## Position generator 
95 + 12 = 107 

```
number of works      =  4171
number of authors    =  2891
number of journals   =  928
number of keywords   =  749
number of records    =  107
number of duplicates =  5
clean WoS data  : clean.WoS
works + titles  : titles.csv
works index file: vtxIndex.txt
```

```
*** FILES:
year of publication partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/PG/Networks_PG_full\Year.clu
described / cited only partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/PG/Networks_PG_full\DC.clu
number of pages vector: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/PG/Networks_PG_full\NP.vec
citation network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/PG/Networks_PG_full\Cite.net
works X journals network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/PG/Networks_PG_full\WJ.net
works X keywords network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/PG/Networks_PG_full\WK.net
works X authors  network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/PG/Networks_PG_full\WA.net
finished: Thu Sep  3 23:38:32 2026
```

## Resource generator 
73 + 6 = 79 

```
number of works      =  3252
number of authors    =  2477
number of journals   =  897
number of keywords   =  609
number of records    =  79
number of duplicates =  6
clean WoS data  : clean.WoS
works + titles  : titles.csv
works index file: vtxIndex.txt
```

```
*** FILES:
year of publication partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/RG/Networks_RG_full\Year.clu
described / cited only partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/RG/Networks_RG_full\DC.clu
number of pages vector: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/RG/Networks_RG_full\NP.vec
citation network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/RG/Networks_RG_full\Cite.net
works X journals network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/RG/Networks_RG_full\WJ.net
works X keywords network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/RG/Networks_RG_full\WK.net
works X authors  network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/DATA/ДАННЫЕ/4_Full dataset/RG/Networks_RG_full\WA.net
finished: Thu Sep  3 23:42:50 2026
```
