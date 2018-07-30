conforme dicas de https://help.openstreetmap.org/questions/65020/

```
[out:csv(::type,::id,wikidata,name)]
[bbox:-53.4586819217,-44.2249978644,-19.6496386376,-25.7428965187];
(  node[wikidata];
   way[wikidata];  
   relation[wikidata];  
);     
out meta;
```
Basta aplicar [URL encode](https://www.urlencoder.org/) e concatenar à URL `http://overpass-api.de/api/interpreter?data=`.  

Neste caso resultou em [neste link](http://overpass-api.de/api/interpreter?data=%5Bout%3Acsv%28%3A%3Atype%2C%3A%3Aid%2Cwikidata%2Cname%29%5D%0D%0A%5Bbbox%3A-53.4586819217%2C-44.2249978644%2C-19.6496386376%2C-25.7428965187%5D%3B%0D%0A%28%20%20node%5Bwikidata%5D%3B%0D%0A%20%20%20way%5Bwikidata%5D%3B%20%20%0D%0A%20%20%20relation%5Bwikidata%5D%3B%20%20%0D%0A%29%3B%20%20%20%20%20%0D%0Aout%20meta%3B).

Algorimo que precisamos:
1. define script overpass, pelo relation ou BBOX ... ideal por cada BBOX de estado, no futuro por cidade.
2. faz urlencode do script
3. puxa os dados em formato TSV
4. reinterpreta cada linha e grava como CSV certinho, será o dump daquele estado.

Relatório que precisamos:
1. inconsistências (esperado e encontrado)
2. Ausentes de OSM na Wikidata 
3. Ausentes de Wikidata no OSM

