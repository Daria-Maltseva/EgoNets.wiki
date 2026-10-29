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
     