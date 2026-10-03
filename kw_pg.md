# Keywords 
## WK network 
### WK info 
Информация по сети: 
```
Info on 2-Mode Network 38. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Гранты РНФ\2025 Грант 118\DATA\ДАННЫЕ\4_Full dataset\PG\Networks_PG_full\WK.net [2-Mode] (4920)
==============================================================================
2-Mode Network.
Number of vertices (n): 4920
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  1914              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                 60              0
----------------------------------------------------------

2-Mode Network: Rows=4171, Cols=749
Density [2-Mode] = 0.00061266
Average Degree = 0.77804878
```
Трансформация: 
```
==============================================================================
Info on 2-Mode Network 39. Simplification (Single Line) of N38 (4920)
==============================================================================
2-Mode Network.
Number of vertices (n): 4920
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  1854              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=4171, Cols=749
Density [2-Mode] = 0.00059345
Average Degree = 0.75365854
```
### WK indegree 
Самые часто встречающиеся слова: 
```
26. Input Degree of N39 (4920)
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      4182                     85.0000   social
         2      4173                     75.0000   network
         3      4189                     72.0000   capital
         4      4201                     44.0000   position
         5      4196                     44.0000   generator
         6      4204                     29.0000   inequality
         7      4178                     25.0000   tie
         8      4289                     24.0000   resource
         9      4187                     23.0000   health
        10      4220                     16.0000   access
        11      4251                     14.0000   model
        12      4192                     14.0000   association
        13      4374                     12.0000   occupational
        14      4314                     12.0000   diversity
        15      4198                     12.0000   mobility
        16      4357                     11.0000   measure
        17      4380                     10.0000   personal
        18      4294                     10.0000   job
        19      4288                     10.0000   status
        20      4210                     10.0000   support
        21      4193                     10.0000   participation
        22      4188                     10.0000   adult
        23      4373                      9.0000   performance
        24      4316                      9.0000   occupation
        25      4297                      9.0000   market
        26      4283                      9.0000   class
        27      4634                      8.0000   income
        28      4403                      8.0000   structure
        29      4301                      8.0000   size
        30      4226                      8.0000   analysis
        31      4223                      8.0000   multilevel
        32      4592                      7.0000   control
        33      4496                      7.0000   gender
        34      4416                      7.0000   state
        35      4341                      7.0000   study
        36      4302                      7.0000   use
        37      4259                      7.0000   pattern
        38      4219                      7.0000   self
        39      4202                      7.0000   trust
        40      4179                      7.0000   role
        41      4565                      6.0000   difference
        42      4549                      6.0000   impact
        43      4370                      6.0000   contact
        44      4343                      6.0000   activity
        45      4244                      6.0000   method
        46      4222                      6.0000   life
        47      4217                      6.0000   rate
        48      4203                      6.0000   evidence
        49      4546                      5.0000   structural
        50      4491                      5.0000   germany
--------------------------------------------------------
Sum (all values):                      1854.0000
```
Разделение на группы: 
```
25. Input Degree Partition of N39 (4920)
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      4171   84.7764      4171   84.7764 ALBA_R(1997)31:826
         1       480    9.7561      4651   94.5325 resident
         2       110    2.2358      4761   96.7683 perspective
         3        64    1.3008      4825   98.0691 integration
         4        32    0.6504      4857   98.7195 physical
         5        15    0.3049      4872   99.0244 urban
         6         8    0.1626      4880   99.1870 evidence
         7         9    0.1829      4889   99.3699 role
         8         5    0.1016      4894   99.4715 multilevel
         9         4    0.0813      4898   99.5528 class
        10         6    0.1220      4904   99.6748 adult
        11         1    0.0203      4905   99.6951 measure
        12         3    0.0610      4908   99.7561 mobility
        14         2    0.0407      4910   99.7967 association
        16         1    0.0203      4911   99.8171 access
        23         1    0.0203      4912   99.8374 health
        24         1    0.0203      4913   99.8577 resource
        25         1    0.0203      4914   99.8780 tie
        29         1    0.0203      4915   99.8984 inequality
        44         2    0.0407      4917   99.9390 generator
        72         1    0.0203      4918   99.9593 capital
        75         1    0.0203      4919   99.9797 network
        85         1    0.0203      4920  100.0000 social
 ----------------------------------------------------------------
       Sum      4920  100.0000
```
## Keyword co-occurence networks 

### KK 
KK = (WK)T * WK

```
66. Bidirected Arcs to Edges (MIN) of N64 (749)
==============================================================================
Number of vertices (n): 749
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0          12419
Number of lines with value#1              0           2012
----------------------------------------------------------
Total number of lines                     0          14431
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.05144732
Density2 [no loops allowed] = 0.05151610
Average Degree = 38.53404539
```
Удаляем узлы ниже порогового значения = 5, получаем сеть из 62 узлов: 
<img width="1262" height="691" alt="KK_LW_5" src="https://github.com/user-attachments/assets/bf675491-d680-46d1-bcd8-b0a685498ab0" />


### KKn 
Сеть соприсутствия ключевых слов с нормализацией:     
KKn = (WKn)T * WKn 
```
42. Multiplying N41 * N40 [1-Mode] (749)
==============================================================================
Number of vertices (n): 749
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1          29611              0
----------------------------------------------------------
Total number of lines                 29611              0
----------------------------------------------------------
Number of loops                         749              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.05278244
Average Degree = 79.06809079
```
Трансформация сети: 
```
45. Bidirected Arcs to Edges (SUM) of N43 (749)
==============================================================================
Number of vertices (n): 749
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0          14431
----------------------------------------------------------
Total number of lines                     0          14431
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.05144732
Density2 [no loops allowed] = 0.05151610
Average Degree = 38.53404539
```
### Поиск островов 
```
27. Islands [Line Weights] in N45 [2,100] (749, Islands=4)
==============================================================================
Dimension: 749
The lowest value:  0
The highest value: 4

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       642   85.7143       642   85.7143 resident
         1         2    0.2670       644   85.9813 training
         2         9    1.2016       653   87.1829 control
         3        94   12.5501       747   99.7330 urban
         4         2    0.2670       749  100.0000 generation
 ----------------------------------------------------------------
       Sum       749  100.0000
```
Картинка: 
<img width="1262" height="691" alt="KKnorm_Islands_full" src="https://github.com/user-attachments/assets/ad12c4cd-fb8a-45b4-b836-7ed2ce08deb9" />

Пробуем удалить самые часто встречающиеся слова: 
```
Vertex Number and its Label
==============================================================================
11. social
2. network
```
Удаляем из полной сети (749 узлов) и рассчитываем острова: 
``` 
31. Islands [Line Weights] in N49 [2,100] (747, Islands=5)
==============================================================================
Dimension: 747
The lowest value:  0
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       632   84.6051       632   84.6051 chinese
         1         2    0.2677       634   84.8728 training
         2         2    0.2677       636   85.1406 economic
         3         2    0.2677       638   85.4083 innovation
         4       100   13.3869       738   98.7952 urban
         5         9    1.2048       747  100.0000 control
 ----------------------------------------------------------------
       Sum       747  100.0000
```
Картинка: 
<img width="1262" height="691" alt="KKnorm_Islands_R_full" src="https://github.com/user-attachments/assets/e74c7b52-384c-4afe-b256-ab0cf9d3ecb7" />

Такой вариант мне понравился меньше, чем полный вариант.     

Также попробовала удалить эти узлы из сети в 107 узлов: 
```
Vertex Number and its Label
2. network
6. social
```
<img width="1262" height="691" alt="KKnorm_Islands_R" src="https://github.com/user-attachments/assets/68c71255-c40c-41b6-9541-63e62651c9f9" />

По этой сети пробовала удалять ниже порогового значения, но мне не понравилось, что получилось. 

## Discussion 
Здесь пишу заметки о данных. В ходе работы заметила, что у нас в датасете есть публикации, которые не относятся к нашей теме (но видимо используют наши ключевые слова, типа eye-position generator): 

```
PT J
AU Márquez-Ruiz, J
   Morcuende, S
   Navarro-López, JD
   Escudero, M
AF Marquez-Ruiz, Javier
   Morcuende, Sara
   De Dios Navarro-Lopez, Juan
   Escudero, Miguel
TI Anatomical and pharmacological relationship between acetylcholine and
   nitric oxide in the prepositus hypoglossi nucleus of the cat::
   Functional implications for eye-movement control
SO JOURNAL OF COMPARATIVE NEUROLOGY
LA English
DT Article
DE oculomotor; vestibulo-ocular reflex; ChAT; NOS; neural integrator; gaze
   control
ID CHOLINE-ACETYLTRANSFERASE IMMUNOHISTOCHEMISTRY; OCULOMOTOR NEURAL
   INTEGRATOR; INHIBITORY BURST NEURONS; ALERT SQUIRREL-MONKEY; ABDUCENS
   NUCLEUS; BRAIN-STEM; VESTIBULAR NUCLEI; NMDA RECEPTORS; KAINIC ACID;
   CYCLIC-GMP
AB The prepositus hypoglossi (PH) nucleus has been proposed as a pivotal structure for horizontal eye-position generation in the oculomotor system. Recent studies have revealed that acetylcholine (ACh) in the PH nucleus could mediate the persistent activity necessary for this process, although the origin of this ACh remains unknown. It is also known that nitric oxide (NO) in the PH nucleus plays an important role in the control of velocity balance, being involved in a negative feedback control of tonic signals arriving at the PH nucleus. As it could be expected that neurons taking part in eye-position generation must control their tonic background inputs, the existence of a relationship between nitrergic and cholinergic neurons is hypothesized. In the present study we analyzed the distribution, size, and morphology of choline acetyltransferase-positive neurons, and their relationship with neuronal nitric oxide synthase in the PH nucleus of the cat. As presumed, some 96% of cholinergic neurons were also nitrergic in the PH nucleus, suggesting that NO is regulating the level of ACh released by cholinergic PH neurons. Furthermore, we studied the alterations induced by muscarinic-receptor agonists and antagonists on spontaneous and vestibularly induced eye movements in the alert cat and compared them with those induced in previous studies by modification of NO levels in the same animal preparation. The results suggest that ACh is necessary for the generation of saccadic and vestibular eye-position signals, whereas the NO is stabilizing the eye-position generator by controlling background activity reaching cholinergic neurons in the PH nucleus.
C1 Univ Seville, Fac Biol, E-41012 Seville, Spain.
   UCL, Dept Physiol, London WC1 6BT, England.
C3 University of Sevilla; University of London; University College London
RP Escudero, M (corresponding author), Univ Seville, Fac Biol, Avda Reina Mercedes 6, E-41012 Seville, Spain.
EM mescudero@us.es
RI Márquez-Ruiz, Javier/P-3998-2014; Navarro López, Juan D/Q-9318-2019;
   Morcuende, Sara/G-8672-2015; Escudero, Miguel/E-6335-2010
OI Márquez-Ruiz, Javier/0000-0002-8036-8707; Navarro López, Juan
   D/0000-0002-1877-7833; Morcuende, Sara/0000-0003-1471-7005; Escudero,
   Miguel/0000-0002-0075-8802
CR Aksay E, 2003, J NEUROSCI, V23, P10852
   BAKER RG, 1969, BRAIN RES, V15, P577, DOI 10.1016/0006-8993(69)90189-9
   BARMACK NH, 1993, J COMP NEUROL, V328, P263, DOI 10.1002/cne.903280208
   BARMACK NH, 1992, J COMP NEUROL, V317, P233, DOI 10.1002/cne.903170303
   BARMACK NH, 1992, J COMP NEUROL, V317, P250, DOI 10.1002/cne.903170304
   BELKNAP DB, 1988, J COMP NEUROL, V268, P13, DOI 10.1002/cne.902680103
   Berman AL., 1968, BRAIN STEM CAT CYTOA
   BERTHOZ A, 1989, J PHYSIOL-LONDON, V419, P717, DOI 10.1113/jphysiol.1989.sp017895
   Campos D, 2003, MOL CELL NEUROSCI, V22, P135, DOI 10.1016/S1044-7431(03)00040-X
   CANNON SC, 1987, J NEUROPHYSIOL, V57, P1383, DOI 10.1152/jn.1987.57.5.1383
   Carballo M, 1999, J BIOL CHEM, V274, P17580, DOI 10.1074/jbc.274.25.17580
   CARPENTER MB, 1990, J HIRNFORSCH, V31, P585
   CARPENTER MB, 1987, BRAIN RES, V418, P403, DOI 10.1016/0006-8993(87)90112-0
   Centonze D, 1999, BRAIN RES REV, V31, P1, DOI 10.1016/S0165-0173(99)00018-1
   CHERON G, 1986, J PHYSIOL-LONDON, V372, P75, DOI 10.1113/jphysiol.1986.sp015998
   CHERON G, 1987, J PHYSIOL-LONDON, V394, P267, DOI 10.1113/jphysiol.1987.sp016870
   DELACRUZ RR, 1989, EUR J NEUROSCI, V1, P288
   DELGADOGARCIA JM, 1986, NEUROSCIENCE, V17, P929, DOI 10.1016/0306-4522(86)90072-2
   DELGADOGARCIA JM, 1989, NEUROSCIENCE, V29, P291, DOI 10.1016/0306-4522(89)90058-4
   DELGADOGARCIA JM, 1986, NEUROSCIENCE, V17, P953, DOI 10.1016/0306-4522(86)90073-4
   ESCUDERO M, 1988, EXP BRAIN RES, V71, P218
   ESCUDERO M, 1992, J PHYSIOL-LONDON, V458, P539, DOI 10.1113/jphysiol.1992.sp019433
   FUCHS AF, 1970, J NEUROPHYSIOL, V33, P382, DOI 10.1152/jn.1970.33.3.382
   FUCHS AF, 1966, J APPL PHYSIOL, V21, P1068, DOI 10.1152/jappl.1966.21.3.1068
   GARTHWAITE J, 1988, NATURE, V336, P385, DOI 10.1038/336385a0
   GODAUX E, 1993, J PHYSIOL-LONDON, V472, P459, DOI 10.1113/jphysiol.1993.sp019956
   Goldman MS, 2002, J NEUROPHYSIOL, V88, P659, DOI 10.1152/jn.2002.88.2.659
   Hawkins RD, 1998, PROG BRAIN RES, V118, P155
   HENDERSON Z, 1991, J COMP NEUROL, V314, P147, DOI 10.1002/cne.903140114
   HIKOSAKA O, 1978, EXP BRAIN RES, V33, P337
   Idoux E, 2006, J NEUROPHYSIOL, V96, P175, DOI 10.1152/jn.01355.2005
   IKEDA M, 1992, NEUROSCIENCE, V49, P635, DOI 10.1016/0306-4522(92)90233-R
   JONES BE, 1987, J COMP NEUROL, V261, P15, DOI 10.1002/cne.902610103
   Kaneko CRS, 1997, J NEUROPHYSIOL, V78, P1753, DOI 10.1152/jn.1997.78.4.1753
   KANEKO CRS, 1981, J NEUROPHYSIOL, V46, P387, DOI 10.1152/jn.1981.46.3.387
   KIMURA H, 1981, J COMP NEUROL, V200, P151, DOI 10.1002/cne.902000202
   Lancaster JR, 1997, NITRIC OXIDE-BIOL CH, V1, P18, DOI 10.1006/niox.1996.0112
   LANGER T, 1986, J COMP NEUROL, V245, P379, DOI 10.1002/cne.902450307
   LOPEZBARNEO J, 1982, J NEUROPHYSIOL, V47, P329, DOI 10.1152/jn.1982.47.2.329
   Lucas KA, 2000, PHARMACOL REV, V52, P375
   MAQBOOL A, 1995, J CHEM NEUROANAT, V8, P191
   MCCREA RA, 1985, J COMP NEUROL, V237, P360, DOI 10.1002/cne.902370307
   McCrea RA, 2006, PROG BRAIN RES, V151, P205, DOI 10.1016/S0079-6123(05)51007-0
   MCCREA RA, 1985, J COMP NEUROL, V237, P377, DOI 10.1002/cne.902370308
   MCCREA RA, 1980, EXP BRAIN RES, V40, P468
   MCFARLAND JL, 1992, J NEUROPHYSIOL, V68, P319, DOI 10.1152/jn.1992.68.1.319
   METTENS P, 1994, NEUROREPORT, V5, P1333, DOI 10.1097/00001756-199406000-00010
   METTENS P, 1994, J NEUROPHYSIOL, V72, P785, DOI 10.1152/jn.1994.72.2.785
   Mo E, 2004, J BIOL CHEM, V279, P26149, DOI 10.1074/jbc.M400916200
   Moreno-López B, 1998, J NEUROSCI, V18, P10672
   Moreno-López B, 2002, J PHYSIOL-LONDON, V540, P295, DOI 10.1113/jphysiol.2001.013308
   Moreno-López B, 2001, J COMP NEUROL, V435, P311, DOI 10.1002/cne.1032
   MorenoLopez B, 1996, NEURON, V17, P739, DOI 10.1016/S0896-6273(00)80205-6
   Navarro-López JD, 2005, J NEUROSCI, V25, P9902, DOI 10.1523/JNEUROSCI.2061-05.2005
   Navarro-López JD, 2004, J NEUROSCI, V24, P5109, DOI 10.1523/JNEUROSCI.0235-04.2004
   Robinson DR., 1975, Basic Mechanisms of Ocular Motility and Their Clinical Implications, P337
   RODRIGO J, 1994, PHILOS T R SOC B, V345, P175, DOI 10.1098/rstb.1994.0096
   SATOH K, 1995, NEUROSCIENCE, V66, P685, DOI 10.1016/0306-4522(95)00040-P
   Saxon DW, 2000, J COMP NEUROL, V425, P97, DOI 10.1002/1096-9861(20000911)425:1<97::AID-CNE9>3.0.CO;2-N
   Smith SL, 2003, J NEUROSCI, V23, P367, DOI 10.1523/JNEUROSCI.23-02-00367.2003
   SPENCER RF, 1989, J NEUROSCI, V9, P2718
   STRASSMAN A, 1986, J COMP NEUROL, V249, P337, DOI 10.1002/cne.902490303
   STRASSMAN A, 1986, J COMP NEUROL, V249, P358, DOI 10.1002/cne.902490304
   Tighilet B, 1998, EUR J NEUROSCI, V10, P3115, DOI 10.1046/j.1460-9568.1998.00331.x
   VINCENT SR, 1987, BRAIN RES BULL, V18, P371, DOI 10.1016/0361-9230(87)90015-3
   WOOD J, 1994, NEUROPHARMACOLOGY, V33, P1235, DOI 10.1016/0028-3908(94)90022-1
   WOOD PL, 1990, J NEUROCHEM, V55, P346, DOI 10.1111/j.1471-4159.1990.tb08859.x
   YOSHIDA K, 1982, J NEUROPHYSIOL, V48, P761, DOI 10.1152/jn.1982.48.3.761
NR 68
TC 10
Z9 10
U1 0
U2 8
PU WILEY-BLACKWELL
PI MALDEN
PA COMMERCE PLACE, 350 MAIN ST, MALDEN 02148, MA USA
SN 0021-9967
J9 J COMP NEUROL
JI J. Comp. Neurol.
PD JUL 20
PY 2007
VL 503
IS 3
BP 407
EP 420
DI 10.1002/cne.21397
PG 14
WC Neurosciences; Zoology
WE Science Citation Index Expanded (SCI-EXPANDED)
SC Neurosciences & Neurology; Zoology
GA 174GS
UT WOS:000246930800003
PM 17503470
DA 2026-06-03
ER
```
& 
```
PT J
AU Ftorek, B
   Simon, J
   Kiselev, M
   Vavrús, V
   Vittek, J
AF Ftorek, Branislav
   Simon, Jan
   Kiselev, Michail
   Vavrus, Vladimir
   Vittek, Jan
TI Exploitation of Energy Optimal and Near-Optimal Control for Traction
   Drives with AC Motors
SO SYMMETRY-BASEL
LA English
DT Article
DE energy optimal and energy near-optimal train control; field-oriented
   control; robust control; dynamic lag pre-compensator
AB The main contribution of this paper is the verification of a new train control system applied to the drive with a.c. motors that is energy near optimal with respect to electrical and mechanical energy minimization. All simulations are related to the one traction motor yielding its best exploitation. Load torque treated as a state variable consists of constant, linear, and quadratic components as a function of rotor speed. The required performance of the energy-saving control is rendered straightforward using precomputed energy optimal state variables or a prediction of losses for a symmetrical trapezoidal speed profile as the second alternative. An energy-saving reference position generator provides the state variables, which are faithfully followed by a feedback control based on field orientation, which is completed with a matched zero dynamic lag pre-compensator yielding prescribed closed-loop dynamics. Simulation results mutually compared confirm the capability of an overall drive control system to follow generated state variables for two different service conditions and the possibility of energy savings.
C1 [Ftorek, Branislav; Simon, Jan; Vittek, Jan] Univ Zilina, Fac Mech Engn, Zilina 01026, Slovakia.
   [Kiselev, Michail] Natl Res Univ, Moscow Power Engn Inst, Moscow 111250, Russia.
   [Vavrus, Vladimir] Univ Zilina, Fac Elect Engn & Informat Technol, Zilina 01026, Slovakia.
C3 University of Zilina; Moscow Power Engineering Institute; University of
   Zilina
RP Ftorek, B (corresponding author), Univ Zilina, Fac Mech Engn, Zilina 01026, Slovakia.
EM branislav.ftorek@fstroj.uniza.sk
RI Šimon, Ján/AAJ-3553-2021; Vavrúš, Vladimír/AAF-1551-2021
OI Šimon, Ján/0000-0002-2084-349X; 
FU Cultural and Educational Grant Agency of the Ministry of Education,
   Science, Research, and Sport of the Slovak Republic KEGA [027ZU-4/2020]
FX This research was funded by Cultural and Educational Grant Agency of the
   Ministry of Education, Science, Research, and Sport of the Slovak
   Republic KEGA, grant number 027ZU-4/2020.
CR Bao K, 2017, IEEE INT C INTELL TR
   Butko P, 2017, ELECTR ENG, V99, P1263, DOI 10.1007/s00202-017-0627-y
   Ftorek B, 2021, COMPEL, V40, P309, DOI 10.1108/COMPEL-10-2019-0429
   Larranaga M., 2013, OPTIMIZATION TECHNIQ
   Munahar S, 2021, Mechanical Engineering for Society and Industry, V1, P14, DOI [10.31603/mesi.5263, 10.31603/mesi.5263, DOI 10.31603/MESI.5263]
   Novotny D.W., 1996, Vector Control and Dynamics of AC Drives
   Pontryagin L.S., 1986, Mathematical Theory of Optimal Processes
   Scheepmaker GM, 2017, EUR J OPER RES, V257, P355, DOI 10.1016/j.ejor.2016.09.044
   Shang F, 2020, ENERGIES, V13, DOI 10.3390/en13184933
   TOLLE H, 1975, OPTIMIZATION METHODS
   Urbaniak M, 2019, SYMMETRY-BASEL, V11, DOI 10.3390/sym11091175
   Vittek J, 2017, MATH PROBL ENG, V2017, DOI 10.1155/2017/1857186
   Yihui Wang, 2011, 2011 IEEE International Conference on Service Operations and Logistics and Informatics (SOLI), P589, DOI 10.1109/SOLI.2011.5986629
   Zhu XM, 2019, Periodica Polytechnica Transportation Engineering, V48, P57, DOI [10.3311/pptr.12039, 10.3311/PPtr.12039, DOI 10.3311/PPTR.12039]
NR 14
TC 1
Z9 2
U1 0
U2 7
PU MDPI
PI BASEL
PA ST ALBAN-ANLAGE 66, CH-4052 BASEL, SWITZERLAND
EI 2073-8994
J9 SYMMETRY-BASEL
JI Symmetry-Basel
PD DEC
PY 2022
VL 14
IS 12
AR 2613
DI 10.3390/sym14122613
PG 14
WC Multidisciplinary Sciences
WE Science Citation Index Expanded (SCI-EXPANDED)
SC Science & Technology - Other Topics
GA 7H0XB
UT WOS:000902933700001
OA Green Submitted, gold
DA 2026-06-03
ER
```