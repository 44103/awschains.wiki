# Class Diagram

```mermaid
%%{init: {
   'theme': 'neutral',
   'themeVariables': {
      'fontSize': '12px'
   },
   'classDiagram': {
      'curve' : 'stepBefore'
   }
} }%%

classDiagram
   class AccessorBase {
      <<abstract>>
      # table _table
      # enum[str] _return_consumed_capacity

      # __init__(table)
      + return_consumed_capacity()* self
      + run()*
   }
   class ReadBase {
      <<abstract>>
      # key _key_condition_exp
      # List[str] _projection_exps
      # bool _consistent_read

      + key_condition_exp(key): self
      + projection_exp(str): self
      + consistent_read(bool): self
   }
   class WriteBase {
      <<abstract>>
      # key _condition_exp
      # enum[str] _return_values

      + condition_exp(key): self
      + return_values(): self
   }
   class MultiReadBase {
      <<abstract>>
      # key _filter_exp
      # int _limit
      # str _exclusive_start_key

      + limit(int): self
      # _create_requests(): dict
      + iter()* List[dict]
      + run(): List[dict]
   }
   class Scan {
      + iter(): List[dict]
   }
   class Query {
      # bool _scan_index_forward

      + asc(): self
      + desc(): self
      + iter(): List[dict]
   }

   AccessorBase <|-- ReadBase
   ReadBase <|-- GetItem
   ReadBase <|-- MultiReadBase
   MultiReadBase <|-- Scan
   MultiReadBase <|-- Query
   AccessorBase <|-- WriteBase
   WriteBase <|-- PutItem
   WriteBase <|-- UpdateItem
   WriteBase <|-- DeleteItem
```
