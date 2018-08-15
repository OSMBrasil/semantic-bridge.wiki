**Argentina** is the [`Q414` Wikidata item](https://www.wikidata.org/wiki/Q414) and the **`AR`** ISO abbreviation. Database dumps collected in July 2018.

## Wikidata dumps
...

## OSM dumps
[OSM sources at *geofabrik.de*](https://download.geofabrik.de/south-america/argentina.html).

The filtered elements with the [`wikidata` tag](https://wiki.openstreetmap.org/wiki/Key:wikidata) (a Wikidata-ID value `wd_id`) showed the foloweing profile, about "**direct use** of the wikidata-tag". 

 element_type | Elements with wd_id | With distinct wd_id | % distincts 
--------------|---------------------|---------------------|-------------
 n            |                6362 |                5733 |          90
 r            |                2965 |                2827 |          95
 w            |                1089 |                 787 |          72

The most common reason for `wd_id` duplication is by tagging fragments, that is, the parts instead the whole. The most common element type edited with this part/whole confusion is *way* element (`w`).

Way (`w`) and relation (`r`) elements with members that have wikidata-tag, represents indirect use. The "feature type" is expressed by [`type`](https://wiki.openstreetmap.org/wiki/Key:type) and [`higthway`](https://wiki.openstreetmap.org/wiki/Key:highway) tags, splitting the profile:

 osm_type |   feature_type   | n_direct | n_total | Directs 
----------|------------------|----------|---------|---------
 n        |                  |     6360 |    6360 | 100%
 r        | boundary         |     2343 |    2748 | 85%
 r        | multipolygon     |      322 |     323 | 100%
 r        | route            |      205 |     235 | 87%
 r        | waterway         |       64 |      64 | 100%
 r        | public_transport |       14 |      14 | 100%
 r        | route_master     |        8 |       8 | 100%
 w        |                  |     1010 |   29617 | 3%
 w        | trunk            |       38 |    7434 | 1%
 w        | primary          |       25 |    7109 | 0%
 w        | secondary        |       14 |    4156 | 0%
 w        | residential      |        1 |    4467 | 0%
 w        | motorway         |        0 |    1999 | 0%
 w        | tertiary         |        0 |    1877 | 0%

## Prepare
Procedures described by [simple-osmWd2csv](https://github.com/OSMBrasil/simple-osmWd2csv):

```sh
wget https://download.geofabrik.de/south-america/argentina-latest.osm.pbf

osmium tags-filter argentina-latest.osm.pbf nwr/wikidata -o AR_wd.osm

sh src/step1-osmWd2csv_pre.sh < AR_wd.osm | php src/step2-osmWd2csv.php > /tmp/AR_wd.raw.csv

psql -U postgres work < src/step0-osmWd_lib.sql

psql -U postgres work < src/step3-osmWd_parseRaw.sql
```

## Extra reports

Pontos próximos (nodes) e com mesmo Wikidata ID.
 <table border="1">
   <tr><th>commom_wd_id</th><th>osm_ids</th></tr>
   <tr><td><a href="http://wikidata.org/entity/Q55855" target="_black">Q55855</a></td><td><a href="https://www.openstreetmap.org/node/198440694" target="_black">198440694</a>, <a href="https://www.openstreetmap.org/node/3034787796" target="_black">3034787796</a></td></tr>
   <tr><td><a href="http://wikidata.org/entity/Q388990" target="_black">Q388990</a></td><td><a href="https://www.openstreetmap.org/node/4423992775" target="_black">4423992775</a>, <a href="https://www.openstreetmap.org/node/198403525" target="_black">198403525</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q647026" target="_black">Q647026</a></td><td><a href="https://www.openstreetmap.org/node/1016712477" target="_black">1016712477</a>, <a href="https://www.openstreetmap.org/node/3917009298" target="_black">3917009298</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q737967" target="_black">Q737967</a></td><td><a href="https://www.openstreetmap.org/node/429492560" target="_black">429492560</a>, <a href="https://www.openstreetmap.org/node/3072668925" target="_black">3072668925</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q1748963" target="_black">Q1748963</a></td><td><a href="https://www.openstreetmap.org/node/3812078274" target="_black">3812078274</a>, <a href="https://www.openstreetmap.org/node/198437444" target="_black">198437444</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q2706121" target="_black">Q2706121</a></td><td><a href="https://www.openstreetmap.org/node/3995759475" target="_black">3995759475</a>, <a href="https://www.openstreetmap.org/node/198439470" target="_black">198439470</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q2878316" target="_black">Q2878316</a></td><td><a href="https://www.openstreetmap.org/node/5240238444" target="_black">5240238444</a>, <a href="https://www.openstreetmap.org/node/198437578" target="_black">198437578</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q2883376" target="_black">Q2883376</a></td><td><a href="https://www.openstreetmap.org/node/3960783709" target="_black">3960783709</a>, <a href="https://www.openstreetmap.org/node/3796222211" target="_black">3796222211</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q2883376" target="_black">Q2883376</a></td><td><a href="https://www.openstreetmap.org/node/4253645391" target="_black">4253645391</a>, <a href="https://www.openstreetmap.org/node/3239717478" target="_black">3239717478</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q2883376" target="_black">Q2883376</a></td><td><a href="https://www.openstreetmap.org/node/3222744000" target="_black">3222744000</a>, <a href="https://www.openstreetmap.org/node/3648161631" target="_black">3648161631</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q2883376" target="_black">Q2883376</a></td><td><a href="https://www.openstreetmap.org/node/3122499055" target="_black">3122499055</a>, <a href="https://www.openstreetmap.org/node/4281587590" target="_black">4281587590</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q2883574" target="_black">Q2883574</a></td><td><a href="https://www.openstreetmap.org/node/5078098951" target="_black">5078098951</a>, <a href="https://www.openstreetmap.org/node/5078098952" target="_black">5078098952</a>, <a href="https://www.openstreetmap.org/node/2874454999" target="_black">2874454999</a>, <a href="https://www.openstreetmap.org/node/5078098948" target="_black">5078098948</a>, <a href="https://www.openstreetmap.org/node/5078098949" target="_black">5078098949</a>, <a href="https://www.openstreetmap.org/node/2874455000" target="_black">2874455000</a>, <a href="https://www.openstreetmap.org/node/5078098950" target="_black">5078098950</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q3998421" target="_black">Q3998421</a></td><td><a href="https://www.openstreetmap.org/node/3283261912" target="_black">3283261912</a>, <a href="https://www.openstreetmap.org/node/198430992" target="_black">198430992</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q4796249" target="_black">Q4796249</a></td><td><a href="https://www.openstreetmap.org/node/3834780235" target="_black">3834780235</a>, <a href="https://www.openstreetmap.org/node/3822128007" target="_black">3822128007</a>, <a href="https://www.openstreetmap.org/node/198439583" target="_black">198439583</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q5032679" target="_black">Q5032679</a></td><td><a href="https://www.openstreetmap.org/node/2309056361" target="_black">2309056361</a>, <a href="https://www.openstreetmap.org/node/198441892" target="_black">198441892</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q5299139" target="_black">Q5299139</a></td><td><a href="https://www.openstreetmap.org/node/4987424373" target="_black">4987424373</a>, <a href="https://www.openstreetmap.org/node/198447108" target="_black">198447108</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q5401351" target="_black">Q5401351</a></td><td><a href="https://www.openstreetmap.org/node/3054645982" target="_black">3054645982</a>, <a href="https://www.openstreetmap.org/node/3054645974" target="_black">3054645974</a>, <a href="https://www.openstreetmap.org/node/3054645975" target="_black">3054645975</a>, <a href="https://www.openstreetmap.org/node/3054645976" target="_black">3054645976</a>, <a href="https://www.openstreetmap.org/node/3054645977" target="_black">3054645977</a>, <a href="https://www.openstreetmap.org/node/3054645978" target="_black">3054645978</a>, <a href="https://www.openstreetmap.org/node/3054645979" target="_black">3054645979</a>, <a href="https://www.openstreetmap.org/node/3054645980" target="_black">3054645980</a>, <a href="https://www.openstreetmap.org/node/3054645981" target="_black">3054645981</a>, <a href="https://www.openstreetmap.org/node/3054645983" target="_black">3054645983</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q5753360" target="_black">Q5753360</a></td><td><a href="https://www.openstreetmap.org/node/198442340" target="_black">198442340</a>, <a href="https://www.openstreetmap.org/node/5160055350" target="_black">5160055350</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q5840743" target="_black">Q5840743</a></td><td><a href="https://www.openstreetmap.org/node/221481693" target="_black">221481693</a>, <a href="https://www.openstreetmap.org/node/493827412" target="_black">493827412</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q5845001" target="_black">Q5845001</a></td><td><a href="https://www.openstreetmap.org/node/4484420682" target="_black">4484420682</a>, <a href="https://www.openstreetmap.org/node/2592106528" target="_black">2592106528</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q5935137" target="_black">Q5935137</a></td><td><a href="https://www.openstreetmap.org/node/198452404" target="_black">198452404</a>, <a href="https://www.openstreetmap.org/node/198417783" target="_black">198417783</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q5995326" target="_black">Q5995326</a></td><td><a href="https://www.openstreetmap.org/node/534651082" target="_black">534651082</a>, <a href="https://www.openstreetmap.org/node/534651085" target="_black">534651085</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q6117528" target="_black">Q6117528</a></td><td><a href="https://www.openstreetmap.org/node/2641231811" target="_black">2641231811</a>, <a href="https://www.openstreetmap.org/node/300958077" target="_black">300958077</a></td></tr><tr><td><a href="http://wikidata.org/entity/Q10862986" target="_black">Q10862986</a></td><td><a href="https://www.openstreetmap.org/node/1909481129" target="_black">1909481129</a>, <a href="https://www.openstreetmap.org/node/1909481128" target="_black">1909481128</a></td></tr>
   <tr>
     <td><a href="http://wikidata.org/entity/Q12178806" target="_black">Q12178806</a></td>
     <td><a href="https://www.openstreetmap.org/node/4929696644" target="_black">4929696644</a>, <a href="https://www.openstreetmap.org/node/198456004" target="_black">198456004</a></td>
   </tr>
   <tr><td><a href="http://wikidata.org/entity/Q16540032" target="_black">Q16540032</a></td>
     <td><a href="https://www.openstreetmap.org/node/5207361769" target="_black">5207361769</a>, <a href="https://www.openstreetmap.org/node/4619278785" target="_black">4619278785</a></td>
   </tr>
 </table>


