Page flow

```mermaid
---
config:
  look: classic
  theme: default
---
flowchart TD
 subgraph s1["Visiting"]
    direction LR
        n1["Room #1"]
        n2["Room #2"]
        n3["Room #..."]
  end
    A["Welcome"] -- click on Enter --> B("Map of the Museum")
    B -- click on **Start visit** --> s1
    n1 -- click on **Next room** --> n2
    n2 -- click on **<b>Next room**</b> --> n3
    s1 -- click on **End visit** --> n4(["End of visit"])
    n3 -- <b>**Previous room**</b> --> n2
    n2 -- **Previous room** --> n1
```