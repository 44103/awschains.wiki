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
      # List[str] _projection_exps
      # bool _consistent_read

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
      # Enum[str] _select
      # str _exclusive_start_key

      + limit(int): self
      # _create_requests(): dict
      + iter()* List[dict]
      + count(): int
      + run(): List[dict]
   }
   class Scan {
      + iter(): List[dict]
   }
   class Query {
      # key _key_condition_exp
      # bool _scan_index_forward

      + key_condition_exp(key): self
      + partition_key_exp(key): self
      + sort_key_exp(key): self
      + asc(): self
      + desc(): self
      # _create_requests(): dict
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
