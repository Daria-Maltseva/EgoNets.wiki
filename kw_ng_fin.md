# Keyword co-occurence networks 
Стратегия анализа: 
1) выделяем топ-слова по WK 
2) стоим сети соприсутствия ключевых слов KK (без нормализации), удаляем ключевые слова social, network, generator, используем line cut по пороговому значению

## Info on network WK 
```
Info on 2-Mode Network 4. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Гранты РНФ\2025 Грант 118\PROCESSING\ANALYSIS\NG_Keywords\WK.net [2-Mode] (9978)
==============================================================================
2-Mode Network.
Number of vertices (n): 9978
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  4401              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=8773, Cols=1205
Density [2-Mode] = 0.00041631
Average Degree = 0.88214071
```
w = 8773      
k = 1205         

### Most used keywords 
```
1. Input Degree of N1 (9978)
==============================================================================
Dimension: 9978
The lowest value:                         0.0000
The highest value:                      215.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      8776                    215.0000   network
         2      8782                    202.0000   social
         3      8777                    126.0000   generator
         4      8799                     61.0000   support
         5      8794                     59.0000   health
         6      8825                     58.0000   personal
         7      8843                     48.0000   tie
         8      8832                     48.0000   survey
         9      8774                     41.0000   core
        10      8939                     38.0000   analysis
        11      8909                     36.0000   model
        12      8866                     34.0000   study
        13      8915                     33.0000   datum
        14      8830                     32.0000   method
        15      9122                     30.0000   behavior
        16      8936                     30.0000   size
        17      8792                     29.0000   community
        18      8911                     28.0000   egocentric
        19      8801                     25.0000   adult
        20      8787                     25.0000   life
        21      8965                     21.0000   use
        22      8921                     21.0000   people
        23      8797                     21.0000   age
        24      9119                     20.0000   activity
        25      9005                     19.0000   ego
        26      8971                     19.0000   context
        27      8845                     19.0000   recall
        28      8814                     19.0000   structure
        29      8994                     18.0000   resource
        30      8978                     18.0000   measure
        31      8789                     18.0000   older
        32      9105                     17.0000   base
        33      8899                     17.0000   capital
        34      8888                     17.0000   important
        35      8855                     17.0000   centrality
        36      8780                     17.0000   discussion
        37      8974                     15.0000   family
        38      8910                     15.0000   travel
        39      8890                     15.0000   matter
        40      8885                     15.0000   general
        41      8836                     15.0000   pattern
        42      8821                     15.0000   friendship
        43      9156                     14.0000   quality
        44      8934                     14.0000   effect
        45      8922                     14.0000   web
        46      8880                     14.0000   contact
        47      8800                     14.0000   participation
        48      9123                     13.0000   time
        49      9114                     13.0000   physical
        50      9028                     13.0000   collection
--------------------------------------------------------
Sum (all values):                      4401.0000
```

## KK network 
Remove loops     
Arcs to Edges - Min / Max    
Remove vertices 3, 4, 9: 
```
Vertex Number and its Label
==============================================================================
9. social

==============================================================================
Vertex Number and its Label
==============================================================================
3. network

==============================================================================
Vertex Number and its Label
==============================================================================
4. generator
```
```
23. Removing vertices [3,4,9] from N26 (1202)
==============================================================================
Number of vertices (n): 1202
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0          24844
Number of lines with value#1              0           3983
----------------------------------------------------------
Total number of lines                     0          28827
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.03990437
Density2 [no loops allowed] = 0.03993760
Average Degree = 47.96505824
```
Removed lines with value lower than 7 = 65 nodes 
<img width="970" height="691" alt="NG_KK" src="https://github.com/user-attachments/assets/d3111b29-0451-4f3b-853c-0820e821adec" />

