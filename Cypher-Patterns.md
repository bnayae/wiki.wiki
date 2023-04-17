## Menu
- [Map & Projection](#map--projection)
- [Grouping](#Grouping)
- [Split Join](#split-join)

## Map & Projection

[Examples of map projections](https://neo4j.com/docs/cypher-manual/current/syntax/maps/#cypher-map-projection-examples)

```cypher
MATCH (actor:Person {name: 'Charlie Sheen'})-[:ACTED_IN]->(movie:Movie)
WITH actor, collect(movie{.title, .year}) AS movies
RETURN actor{.name, .realName, movies: movies}
```

```cypher
MATCH (actor:Person {name: 'Charlie Sheen'})
RETURN actor{.*, .age}
```

## Grouping

```cypher
UNWIND RANGE (1, 10) AS i
WITH COLLECT({ Val: i % 3 }) AS Item
RETURN REDUCE (
    acc = {}, 
    x IN Item | acc {
            .*, 
            V0: CASE x.Val WHEN 0 THEN coalesce(acc.V0 + 1, 1) ELSE acc.V0 END,
            V1: CASE x.Val WHEN 1 THEN coalesce(acc.V1 + 1, 1) ELSE acc.V1 END,
            V2: CASE x.Val WHEN 2 THEN coalesce(acc.V2 + 1, 1) ELSE acc.V2 END 
        }) AS grouping
```

```cypher
UNWIND RANGE(1,15) AS i
  WITH i % 4 AS mod, 1 AS unit
  RETURN DISTINCT mod, count(unit) as unit
```

## Split Join

```cypher
UNWIND [[0, 1, 2],[3,4,5]] AS x
CALL {
  WITH x
  RETURN 'hello' + x AS inner
}
RETURN COLLECT(inner)
```
