
## Dumps
Em portugues seria:

```sparQL
SELECT DISTINCT ?iso2 ?qid ?qidLabel
WHERE {
  ?qid wdt:P297 _:b0.
  OPTIONAL { ?qid wdt:P1448 ?name .}
  OPTIONAL { ?qid wdt:P297 ?iso2 .}
  SERVICE wikibase:label { bd:serviceParam wikibase:language "pt-BR,pt,es,en" . }
}
ORDER BY ?iso2
```

O que estamos usando é 
```sh
curl --header "Accept: text/csv"  -G 'https://query.wikidata.org/sparql' --data-urlencode query='
SELECT DISTINCT ?iso2 ?qid ?qidLabel
WHERE {
  ?qid wdt:P297 _:b0.
  OPTIONAL { ?qid wdt:P1448 ?name .}
  OPTIONAL { ?qid wdt:P297 ?iso2 .}
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en,[AUTO_LANGUAGE]" . }
}
ORDER BY ?iso2'
```
