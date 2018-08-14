[Liechtenstein](https://www.wikidata.org/wiki/Q347): ISO `LI`, [sources](https://download.geofabrik.de/europe/liechtenstein.html).

The filtered elements (`n`=node, `w`=way, `r`=relation) with the [`wikidata` tag](https://wiki.openstreetmap.org/wiki/Key:wikidata) (a Wikidata-ID value `wd_id`), in July 2018, showed the foloweing profile, about "**direct use** of the wikidata-tag". 

element_type  | Elements with wd_id | With distinct wd_id | % distincts 
--------------|---------------------|---------------------|-------------
 n            |                  38 |                  38 |         100
 r            |                  47 |                  47 |         100
 w            |                  10 |                  10 |         100

The most common reason for `wd_id` duplication is by tagging fragments, that is, the parts instead the whole. The most common element type edited with this part/whole confusion is *way* element (`w`)... But here, no problem observed.

Way (`w`) and relation (`r`) elements with members that have wikidata-tag, represents indirect use. The "feature type" is expressed by [`type`](https://wiki.openstreetmap.org/wiki/Key:type) and [`higthway`](https://wiki.openstreetmap.org/wiki/Key:highway) tags, splitting the profile:

 osm_type |  feature_type   | n_direct | n_total 
----------|-----------------|----------|---------
 n        |                 |       38 |      38
 r        | boundary        |       38 |      38
 r        | multipolygon    |        3 |       3
 r        | route           |        3 |       8
 r        | superroute      |        1 |       3
 w        |                 |        9 |     391
 w        | track           |        1 |      21
 w        | path            |        0 |      28
 w        | primary         |        0 |      88
 w        | residential     |        0 |      10
 w        | secondary       |        0 |     157

## Prepare
Procedures described by [simple-osmWd2csv](https://github.com/OSMBrasil/simple-osmWd2csv):

1. `wget https://download.geofabrik.de/south-america/liechtenstein-latest.osm.pbf`
2. `osmium tags-filter liechtenstein-latest.osm.pbf nwr/wikidata -o LI_wd.osm`
3. `sh src/step1-osmWd2csv_pre.sh < LI_wd.osm | php src/step2-osmWd2csv.php > /tmp/LI_wd.raw.csv`
4. `psql -U postgres work < src/step0-osmWd_lib.sql` 
5. `psql -U postgres work < src/step3-osmWd_parseRaw.sql`

