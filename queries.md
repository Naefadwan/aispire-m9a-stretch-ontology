# Sample SPARQL Queries

Prefix block used in all queries:

```sparql
PREFIX : <http://example.org/coffee#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
```

## (i) Subclass-aware query — all beverages (coffees and teas)

Uses `rdfs:subClassOf*` so both `:Coffee` and `:Tea` instances match when querying the parent class `:Beverage`, without naming each subclass explicitly.

```sparql
PREFIX : <http://example.org/coffee#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?beverage ?label ?type
WHERE {
  ?beverage a ?type ;
            rdfs:label ?label .
  ?type rdfs:subClassOf* :Beverage .
}
ORDER BY ?label
```

Expected results: five beverages — three coffees and two teas.

## (ii) SKOS-disambiguated query — find Yirgacheffe by any label

Matches the instance whether the user searches for the preferred label or the alternate transliteration.

```sparql
PREFIX : <http://example.org/coffee#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

SELECT ?coffee ?matchedLabel
WHERE {
  ?coffee a :Coffee ;
          ?labelProp ?matchedLabel .
  VALUES ?labelProp { skos:prefLabel skos:altLabel }
  FILTER(LCASE(STR(?matchedLabel)) = "yirga cheffe" ||
         LCASE(STR(?matchedLabel)) = "ethiopian yirgacheffe")
}
```

Expected result: `:Yirgacheffe` with the label that matched.

## (iii) Domain query — roasters and their scored coffees

Joins roasters to coffees and surfaces optional cupping scores. Coffees without a score still appear with an unbound `?score`, mirroring the sparse `:cuppingScore` property in the data.

```sparql
PREFIX : <http://example.org/coffee#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?roaster ?roasterLabel ?coffee ?coffeeLabel ?score
WHERE {
  ?coffee a :Coffee ;
          rdfs:label ?coffeeLabel ;
          :producedBy ?roaster .
  ?roaster rdfs:label ?roasterLabel .
  OPTIONAL { ?coffee :cuppingScore ?score }
}
ORDER BY ?roasterLabel ?coffeeLabel
```

Expected results: three coffee–roaster pairs; only `:Yirgacheffe` binds `?score` to `87`.
