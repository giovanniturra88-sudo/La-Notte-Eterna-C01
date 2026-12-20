---
type: Indice
---

# Indice Armature

Tutte le **armature** del vault, da `02_Meccaniche_DaggerHeart/Armature/`. Soglie e Punteggio di Armatura sono nel frontmatter (`soglie`, `punteggio_armatura`) e mostrati in tabella.

```dataview
TABLE file.link AS "Armatura", tier AS "Rango", soglie AS "Soglie di Danno", punteggio_armatura AS "Punteggio di Armatura"
WHERE contains(type, [[Armatura]])
SORT file.name ASC
```

## Voci correlate
- [[Indice Armi]]
- [[Indice Oggetti e Consumabili]]
- [[Armatura]]
