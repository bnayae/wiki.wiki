# Conditional modification

- [Using FOREACH for write-only Cypher](https://neo4j.com/developer/kb/conditional-cypher-execution/#_using_foreach_for_write_only_cypher)
  ```cypher
  MATCH p =(begin)-[*]->(last)
  WHERE begin.name = 'A' AND last.name = 'D'
  FOREACH (n IN nodes(p) | SET n.marked = TRUE)
  ```

  ```cypher
  MATCH (node:Node {id:12345})
  FOREACH (i in CASE WHEN node.needsUpdate THEN [1] ELSE [] END |
    SET node.newProperty = 5678
    REMOVE node.needsUpdate
    SET node:Updated)
  ...
  ```
## APOC

- Convention:
  - apoc.do.? = write query (because of the do)
  - apoc.? = read query

- [APOC conditional procedures](https://neo4j.com/developer/kb/conditional-cypher-execution/#_apoc_conditional_procedures)
  - apoc.do.when 
    ```cypher
    MATCH (bruceWayne:Person {name:'Bruce Wayne'})
    CALL apoc.do.when(bruceWayne.isOrphan, 
       "MERGE (batman:Hero {name:'Batman'}) CREATE (bruce)-[:SuperheroPersona]->(batman) RETURN bruce", 
       "SET bruce.name = 'Bruce NOT BATMAN Wayne' RETURN bruce", 
       {bruce:bruceWayne}) YIELD value
    ...
    ```
  
  - [`CALL apoc.do.case ([condition, 'query', condition, 'query',...], 'else-query', {param1:1, param2:2}) YIELD value`](https://www.youtube.com/watch?v=HvTvy4G9uJk) (Write Query)
    ```cypher
    MATCH (m:Movie)
    CALL apoc.do.case([
        m.released >= 1955 AND m.released<1977, 'SET m.era = "changes" RETURN m',
        m.released >= 1977 AND m.released<2000, 'SET m.era = "blockbuster" RETURN m',
        `SET m.era = "netflix" RETURN m`
      ]) YIELD value
    RETURN value.m.title AS Title, value.m.era 
    ORDER BY Title
    ...
    ```

  - [`CALL apoc.case ([condition, 'query', condition, 'query',...], 'else-query', {param1:1, param2:2}) YIELD value`](https://www.youtube.com/watch?v=HvTvy4G9uJk) (Read Query)
    ```cypher
    MATCH (m:Movie)
    CALL apoc.do.case([
        m.released = "changes", 'RETURN "Old time" AS TIME',
        m.released = "blockbuster", 'RETURN "Evolve time" AS TIME',
        m.released = "netflix", 'RETURN "Modern time" AS TIME',
        ``
      ]) YIELD value
    RETURN value.m.title AS Title, value.m.era 
    ORDER BY Title
    ...
    ```