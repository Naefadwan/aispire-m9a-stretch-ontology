# Specialty Coffee Roastery Ontology

## Domain

This ontology models a small **specialty coffee roastery catalog** — roasters, origin countries, and the coffees and teas they sell. I chose this domain because the entity types (products, producers, places) and relationships (origin, roast, processing) map naturally to RDF classes and properties, and because coffee naming has real-world ambiguity that SKOS labels handle well (e.g. "Yirgacheffe" vs "Yirga Cheffe").

## Entity types and relationships

```
Beverage
├── Coffee (subclass)
│   ├── producedBy → Roaster
│   ├── originatesFrom → Origin
│   ├── processingMethod (optional literal)
│   ├── cuppingScore (optional literal)
│   └── roastLevel (optional literal)
└── Tea (subclass)
    └── originatesFrom → Origin (optional)

Roaster — independent class (Counter Culture, Onyx)
Origin  — independent class (Ethiopia, Colombia)
```

**Sample relationships:**

- `:Yirgacheffe :producedBy :CounterCulture`
- `:Yirgacheffe :originatesFrom :Ethiopia`
- `:Coffee rdfs:subClassOf :Beverage`
- `:Tea rdfs:subClassOf :Beverage`

## Non-obvious modeling decision

**Both `:Coffee` and `:Tea` are subclasses of `:Beverage` rather than standalone top-level classes.**

This lets a single SPARQL query retrieve *all* drinks — including teas that share an origin with coffees — without unioning separate class patterns. The trade-off is that coffee-specific properties (`:producedBy`, `:cuppingScore`) live on `:Coffee` instances only, not on `:Beverage`. That keeps the type hierarchy honest: you cannot accidentally assert a cupping score on a tea.

## SKOS labels and subclass hierarchy

| Pattern | Where it appears | What it enables |
|---------|------------------|-----------------|
| `rdfs:subClassOf` | `:Coffee` and `:Tea` → `:Beverage` | Subclass-aware queries using `rdfs:subClassOf*` return both coffees and teas when searching for "all beverages," while still allowing coffee-only filters. |
| `skos:prefLabel` + `skos:altLabel` | Class `:Coffee` ("Coffee" / "Café"); instance `:Yirgacheffe` ("Ethiopian Yirgacheffe" / "Yirga Cheffe") | Users can search by either canonical or alternate spellings without duplicating instances. The class-level pair supports French UI labels; the instance-level pair captures a common transliteration variant. |

## Optional properties

Some properties are intentionally omitted on certain instances (OPTIONAL-style in SPARQL terms):

| Property | Present on | Absent on |
|----------|------------|-----------|
| `:cuppingScore` | `:Yirgacheffe` | `:ColombianSupremo`, `:GuatemalanAntigua` |
| `:processingMethod` | `:Yirgacheffe`, `:ColombianSupremo` | `:GuatemalanAntigua` |
| `:roastLevel` | `:GuatemalanAntigua` | all other coffees |
| `:originatesFrom` | `:Yirgacheffe`, `:ColombianSupremo`, `:Sencha` | `:GuatemalanAntigua`, `:Darjeeling` |

This reflects real catalog data where not every field is populated for every product.

## Sample queries

See [queries.md](queries.md) for three SPARQL examples: subclass traversal, SKOS label matching, and a domain-specific roaster/origin join.
