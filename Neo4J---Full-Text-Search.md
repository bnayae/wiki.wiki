### [Full Text Index](https://www.youtube.com/watch?v=TFXoYQBHl4Q)

- Find **supported analyzers**:  
  ```cypher
  CALL db.index.fulltext.listAvailableAnalyzers
  ```
- **Term** query 
  ```cypher
  CALL db.index.fulltext.queryNodes("index_name", 'some toys')
  ```
  will look for `some` or `toys`  
- **Phrase** query 
  ```cypher
  CALL db.index.fulltext.queryNodes("index_name", '"some toys"')
  ```
  will look for a phrase like `some toys`
  - **Distance** between words query 
    ```cypher
    CALL db.index.fulltext.queryNodes("index_name", '"some toys"~3')
    ```
    will look for a phrase like `some toys` or 'some great toys'
- **AND / OR** query 
  ```cypher
  CALL db.index.fulltext.queryNodes("index_name", 'some AND toys~ OR great~ AND toys~')
  ```
  will look for `some toys` or `great toys`  
- **Limit** results: 
  ```cypher
  CALL db.index.fulltext.queryNodes("index_name", 'vet*', {limit:50})
  ```
- Search for a specific field within the index: 
  ```cypher
  CALL db.index.fulltext.queryNodes("index_name", 'title: health')
  ```
- Search for a **multi-field** within the index: 
  ```cypher
  CALL db.index.fulltext.queryNodes("index_name", 'title: health~ desc:test~')
  ```
- Add **Weight** for a field: 
  ```cypher
  CALL db.index.fulltext.queryNodes("index_name", 'title: vet*^3 desc:*test*')
  ```
- **Star**: 
  ```cypher
  CALL db.index.fulltext.queryNodes("index_name", '*Health*')
  ```
- **Fuzzy**: 
  ```cypher
  CALL db.index.fulltext.queryNodes("index_name", 'Helth~')
  ```
  - **Override Fuzzy threshold**:  
    ```cypher
    CALL db.index.fulltext.queryNodes("index_name", 'Helth~0.7')
    ```
    default minimum term similarity set for the FuzzyQuery which is 0.5,  
    you can override the default with your own minimum by specifying it after the tilde


