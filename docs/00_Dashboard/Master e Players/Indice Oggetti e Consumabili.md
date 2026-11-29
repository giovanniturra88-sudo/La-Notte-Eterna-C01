---
type: Indice
---

# Indice Oggetti e Consumabili

**Oggetti** (`Item`) e **consumabili** (pozioni, veleni, esche) del vault, da `02_Meccaniche_DaggerHeart/Items/` e `02_Meccaniche_DaggerHeart/Consumabili/`.

## Oggetti

```dataview
TABLE rarity AS "Rarità", roll AS "Tiro"
WHERE contains(type, [[Item]])
SORT rarity ASC, file.name ASC
```

## Consumabili

```dataview
TABLE rarity AS "Rarità", roll AS "Tiro"
WHERE contains(type, [[Consumabile]])
SORT rarity ASC, file.name ASC
```

## Voci correlate
- [[Indice Armi]]
- [[Indice Armature]]
- [[Item]] · [[Consumabile]]
