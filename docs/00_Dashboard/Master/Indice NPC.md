---
type: Indice
---

```dataview
TABLE file.link
WHERE contains(type, [[PNG]]) OR contains(kind, [[PNG]])
SORT file.name ASC
```