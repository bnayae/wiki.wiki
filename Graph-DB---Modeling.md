- [Tips and Tricks for Graph Data Modeling](https://www.youtube.com/watch?v=78r0MgH0u0w&list=PLxOjILkIACgABDLlk5lxGjFQhmJ5OVbdT&index=5)

- Semantics
  - Nodes = Things
    - Label = Roles / Groups
  - Relations = Action (create the structure)
  - Properties = Attribute or Meta

- When to split Node into Related Nodes?
  - When the relation has a tuning like a `weight`.
  - When it composed and had a mining of its own, Like a country with its neighbors, GDP, demographic, etc.
  - When The attributes have a relationship by themself, Like Industries that link one to another.
  - Use as a root for many queries, Like the root level of the industries.

- When does a Relation need to represent an intermediate Node?
  - When it should reference more than 2 edges, for example (Mike)-[Emailed]->(Bob) not taking into consideration multiple TOs, CCs or BCCs.

- When to structure as a Linked List (or Tree)
  - When representing a sequence (Event stream, TV series, Job history*)
    - Job history*: because one can work in parallel in multiple jobs, this might be more complicate
  - Linked lists enable a higher structure like first/last hierarchic  
    <img src="https://user-images.githubusercontent.com/3382669/204563376-b5c26754-f855-4b25-8d95-1fc000aa462c.png" width="600"/>

- Versioning 
  - Consideration 
    - Property and Relationship
      ```cypher
      (Mike)<-[Love {from:2013,to:2022}]-(John {v:1,enable:false})-[Prev]->(John {v:2,from:2000,to:2008,enable:true,color:red}) 
      (Nina)<-[Love {from:2010}]---------┘
      ```
  - Convention
    - Diff property
    - Delete property by setting to null
  - Event Sourcing:  
    By using Event Sourcing, we can maintain two different databases, one that has the historical data and the other which represents the current state.

  
