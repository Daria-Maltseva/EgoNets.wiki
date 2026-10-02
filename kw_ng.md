# Keywords co-occurence network (NG) 
## Info on network 
Multiple lines - set to 1 

```
Info on 2-Mode Network 2. Simplification (Single Line) of N1 (10585)
==============================================================================
2-Mode Network.
Number of vertices (n): 10585
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  4497              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=9331, Cols=1254
Density [2-Mode] = 0.00038432
Average Degree = 0.84969296
```
Всего у нас 1254 ключевых слова. Посмотрим на partition и топ по indegree: 

### Indegree 
Топ-50 узлов: 
```
Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      9334                    217.0000   network
         2      9340                    202.0000   social
         3      9335                    126.0000   generator
         4      9357                     61.0000   support
         5      9352                     59.0000   health
         6      9383                     58.0000   personal
         7      9401                     48.0000   tie
         8      9390                     48.0000   survey
         9      9332                     41.0000   core
        10      9497                     39.0000   analysis
        11      9467                     37.0000   model
        12      9473                     35.0000   datum
        13      9424                     34.0000   study
        14      9388                     33.0000   method
        15      9680                     30.0000   behavior
        16      9494                     30.0000   size
        17      9350                     29.0000   community
        18      9469                     28.0000   egocentric
        19      9359                     25.0000   adult
        20      9345                     25.0000   life
        21      9523                     22.0000   use
        22      9479                     21.0000   people
        23      9355                     21.0000   age
        24      9677                     20.0000   activity
        25      9529                     20.0000   context
        26      9563                     19.0000   ego
        27      9403                     19.0000   recall
        28      9372                     19.0000   structure
        29      9663                     18.0000   base
        30      9552                     18.0000   resource
        31      9536                     18.0000   measure
        32      9347                     18.0000   older
        33      9457                     17.0000   capital
        34      9446                     17.0000   important
        35      9413                     17.0000   centrality
        36      9338                     17.0000   discussion
        37      9532                     15.0000   family
        38      9468                     15.0000   travel
        39      9448                     15.0000   matter
        40      9443                     15.0000   general
        41      9394                     15.0000   pattern
        42      9379                     15.0000   friendship
        43      9714                     14.0000   quality
        44      9492                     14.0000   effect
        45      9480                     14.0000   web
        46      9438                     14.0000   contact
        47      9358                     14.0000   participation
        48      9681                     13.0000   time
        49      9672                     13.0000   physical
        50      9586                     13.0000   collection
--------------------------------------------------------
Sum (all values):                      4497.0000
```
Разделение: 
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      9331   88.1530      9331   88.1530 BAILEY_S(1999)21:287
         1       673    6.3581     10004   94.5111 decade
         2       211    1.9934     10215   96.5045 connectedness
         3       112    1.0581     10327   97.5626 ecology
         4        52    0.4913     10379   98.0538 marital
         5        42    0.3968     10421   98.4506 trend
         6        33    0.3118     10454   98.7624 education
         7        21    0.1984     10475   98.9608 national
         8        14    0.1323     10489   99.0931 status
         9        13    0.1228     10502   99.2159 state
        10        10    0.0945     10512   99.3103 isolation
        11        12    0.1134     10524   99.4237 distance
        12         6    0.0567     10530   99.4804 accuracy
        13         8    0.0756     10538   99.5560 reliability
        14         5    0.0472     10543   99.6032 participation
        15         6    0.0567     10549   99.6599 friendship
        17         4    0.0378     10553   99.6977 discussion
        18         4    0.0378     10557   99.7355 older
        19         3    0.0283     10560   99.7638 structure
        20         2    0.0189     10562   99.7827 context
        21         2    0.0189     10564   99.8016 age
        22         1    0.0094     10565   99.8111 use
        25         2    0.0189     10567   99.8299 life
        28         1    0.0094     10568   99.8394 egocentric
        29         1    0.0094     10569   99.8488 community
        30         2    0.0189     10571   99.8677 size
        33         1    0.0094     10572   99.8772 method
        34         1    0.0094     10573   99.8866 study
        35         1    0.0094     10574   99.8961 datum
        37         1    0.0094     10575   99.9055 model
        39         1    0.0094     10576   99.9150 analysis
        41         1    0.0094     10577   99.9244 core
        48         2    0.0189     10579   99.9433 survey
        58         1    0.0094     10580   99.9528 personal
        59         1    0.0094     10581   99.9622 health
        61         1    0.0094     10582   99.9717 support
       126         1    0.0094     10583   99.9811 generator
       202         1    0.0094     10584   99.9906 social
       217         1    0.0094     10585  100.0000 network
 ----------------------------------------------------------------
       Sum     10585  100.0000
```

## Co-occurence KK network 

### KK regular 
KK = (WK)T * WK 
```
4. Multiplying N3 * N2 [1-Mode] (1254)
==============================================================================
Number of vertices (n): 1254
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          54919              0
Number of lines with value#1          11389              0
----------------------------------------------------------
Total number of lines                 66308              0
----------------------------------------------------------
Number of loops                        1254              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.04216682
Average Degree = 105.75438596
```
Arcs to Edges, Bidirected only, MIN    
Remove loops 
```
6. Deleted loops in N5 (1254)
==============================================================================
Number of vertices (n): 1254
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0          27123
Number of lines with value#1              0           5404
----------------------------------------------------------
Total number of lines                     0          32527
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.04136937
Density2 [no loops allowed] = 0.04140239
Average Degree = 51.87719298
```
* Remove lines with values lower then... 10: 
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/6175cdb7-0467-486b-ab75-881d9b155099" />

* Islands 
[2, 50] - 3 острова (44, 2 и 2 узла) 
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/a3db3aef-bc9c-4101-9357-42fff414b395" />

## KK normalized 
Normalize via norm2 (указать 9331)    
Transpose     

KKn = (WKn)T * WKn 
```
15. Multiplying N14 * N13 [1-Mode] (1254)
==============================================================================
Number of vertices (n): 1254
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1          66308              0
----------------------------------------------------------
Total number of lines                 66308              0
----------------------------------------------------------
Number of loops                        1254              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.04216682
Average Degree = 105.75438596
```
Loops    
Arcs to Edges - Bidirected - SUM  
```
17. Bidirected Arcs to Edges (SUM) of N16 (1254)
==============================================================================
Number of vertices (n): 1254
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0          32527
----------------------------------------------------------
Total number of lines                     0          32527
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.04136937
Density2 [no loops allowed] = 0.04140239
Average Degree = 51.87719298
```
Islands [2, 100] =   100, 7, 2. Если увеличивать верхнюю границу до 200, получается 200. 

```
Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      1145   91.3078      1145   91.3078 ecology
         1         2    0.1595      1147   91.4673 domain
         2         7    0.5582      1154   92.0255 learning
         3       100    7.9745      1254  100.0000 core
 ----------------------------------------------------------------
       Sum      1254  100.0000
```
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/c0dcc04e-3bce-4db4-b44c-23013be44dee" />

Удалим здесь слова network (номер 3) и social (9), и посмотрим, что получается без них: 
```
23. Islands [Line Weights] in N35 [2,50] (1252, Islands=11)
==============================================================================
Dimension: 1252
The lowest value:   0
The highest value: 11

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      1169   93.3706      1169   93.3706 ecology
         1         2    0.1597      1171   93.5304 area
         2         3    0.2396      1174   93.7700 child
         3         2    0.1597      1176   93.9297 urban
         4         3    0.2396      1179   94.1693 identity
         5         2    0.1597      1181   94.3291 need
         6         8    0.6390      1189   94.9681 generation
         7         2    0.1597      1191   95.1278 domain
         8         7    0.5591      1198   95.6869 learning
         9        49    3.9137      1247   99.6006 core
        10         2    0.1597      1249   99.7604 informant
        11         3    0.2396      1252  100.0000 exploration
 ----------------------------------------------------------------
       Sum      1252  100.0000
```

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/cf65a38c-fddd-40f8-9fa3-b119a77d4c0a" />


## KK Newman normalization 
Networks: 
1) WK normalized -> Transpose    
2) WK Newman normalized    
(WK normalized)T * WKnn   
KKnn = (WKn)T * WKnn      

Loops    
Arcs to Edges - Bidirected - SUM    
```
15. Islands [Line Weights] in N27 [2,200] (1254, Islands=3)
==============================================================================
Dimension: 1254
The lowest value:  0
The highest value: 3

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      1045   83.3333      1045   83.3333 ecology
         1       200   15.9490      1245   99.2823 core
         2         2    0.1595      1247   99.4418 domain
         3         7    0.5582      1254  100.0000 learning
 ----------------------------------------------------------------
       Sum      1254  100.0000
```
Получается то же самое: 

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/bf9836b6-7ae3-4f4e-9b19-44927c090c08" />


Дальше можно попробовать удалить основные ключевые слова: 
- network - 3
- social - 9     

После их удаления получается так: 
```
20. Islands [Line Weights] in N32 [2,50] (1252, Islands=12)
==============================================================================
Dimension: 1252
The lowest value:   0
The highest value: 12

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      1166   93.1310      1166   93.1310 ecology
         1         2    0.1597      1168   93.2907 area
         2         3    0.2396      1171   93.5304 child
         3         2    0.1597      1173   93.6901 urban
         4         3    0.2396      1176   93.9297 identity
         5         2    0.1597      1178   94.0895 need
         6         8    0.6390      1186   94.7284 generation
         7         2    0.1597      1188   94.8882 state
         8         2    0.1597      1190   95.0479 domain
         9         7    0.5591      1197   95.6070 learning
        10        50    3.9936      1247   99.6006 core
        11         2    0.1597      1249   99.7604 informant
        12         3    0.2396      1252  100.0000 exploration
 ----------------------------------------------------------------
       Sum      1252  100.0000
```
Получается так: 
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/afa23576-08b4-4ba3-ae5c-89fa30fa07d5" />
