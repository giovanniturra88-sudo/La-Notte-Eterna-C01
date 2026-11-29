---
type: Indice
---

```dataview
TABLE file.frontmatter.source
WHERE contains(type, [[Origine]])
SORT file.frontmatter.source ASC, file.name ASC
```