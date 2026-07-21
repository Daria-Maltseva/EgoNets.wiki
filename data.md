# Поисковые запросы 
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
### Набор NG (217 публикаций) 
Через WoS2Pajek (запуск через Python) построены сети для Pajek. В Pajek сеть цитирований Cite - поиск наиболее цитируемых работ (hits and cited only), 10+ цитирований, получается таблица: 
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

Дальше стратегия: отобрать работы без описаний выше порогового значения, найти их в WoS, добавить в массив. 

