# What is Wikidata

```SQL
SELECT ?item ?itemLabel 
WHERE 
{
  ?item wdt:P31 wd:Q146.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```
|Item|Cat Name|
|------|--------
|[wd:Q378619](http://www.wikidata.org/entity/Q378619) | CC|
|[wd:Q498787](http://www.wikidata.org/entity/Q498787) | Muezza|
|[wd:Q677525](http://www.wikidata.org/entity/Q677525) | Orangey|
|[wd:Q851190](http://www.wikidata.org/entity/Q851190) | Mrs. Chippy|
|[wd:Q1050083](http://www.wikidata.org/entity/Q1050083) | Catmando|