---
type: Personaggio Giocante
id: zanexia
aliases:
  - Zanexia delle Ombre
statblock: true
atlas-template: laguz-6a9c2e
name: Zanexia
level: 1
campagna: "[[La Notte Eterna]]"
livello: 1
giocante: Da compilare
status: Attivo
provenienza: "[[Impero delle Terre Nascoste]]"
ascendenza: "[[Karevi]]"
comunita: "[[Slyborne]]"
classe: "[[Rogue]]"
sottoclasse: "[[Ombra Notturna]]"
tratto_incantatore: Astuzia
immagine: "[[../../04_Risorse/Pictures/karevi_pic.png]]"
hp: 6
evasion: 13
major_threshold: 6
severe_threshold: 12
stress: 6
hope: 2
hope_max: 6
armor: 3
armor_max: 3
equipped_armor: Gambeson
armor_feature: "Flessibile: +1 Evasione"
class: Rogue
subclass: Ombra Notturna
ancestry: Karevi
community: Slyborne
domains: Grazia, Mezzanotte
casting_trait: Astuzia
origin: Impero delle Terre Nascoste
player: Da compilare
description: >-
  Karevi Slyborne addestrata come Rogue dell'Ombra Notturna, con legami con
  l'Impero delle Terre Nascoste e con il culto o la memoria di Garod.
traits:
  agility: 1
  strength: -1
  finesse: 2
  instinct: 0
  presence: 1
  knowledge: 0
experiences:
  - name: Non Oggi
    modifier: 2
  - name: Dio Garod!
    modifier: 2
weapons:
  - id: dagger
    name: Dagger
    trait: finesse
    range: Melee
    hands: 1
    role: Primary
    attack_roll: "+2"
    damage: 1d8+1
    damage_type: physical
  - id: small-dagger
    name: Small Dagger
    trait: finesse
    range: Melee
    hands: 1
    role: Secondary
    attack_roll: "+2"
    damage: 1d8
    damage_type: physical
    feature: Paired; +2 damage to primary weapon against targets in Melee range
domain_cards:
  - name: Estasi
    domain: Grazia
    level: 1
    recall_cost: 0
    cost: Nessuno
    range: Prossima
    roll: "+2"
    text: Tiro Incantesimo contro un bersaglio. In caso di successo, il bersaglio entra temporaneamente in Estasi.
  - name: Pioggia di Lame
    domain: Mezzanotte
    level: 1
    recall_cost: 1
    cost: 1 Speranza
    range: Prossima
    roll: "+2"
    damage: d8+2
    text: Evoca lame contro tutti i bersagli entro portata. I bersagli Vulnerabili subiscono 1d8 danni aggiuntivi.
inventory:
  - name: Torcia
  - name: Corda
    quantity: 20 metri
  - name: Provviste base
  - name: Pozione di Salute Minore
    quantity: 1
  - name: Manciata d'oro
  - name: Set di attrezzi da falsario
currency: Una manciata d'oro
feature_uses:
  - id: shadow-attunement
    name: Sintonia con l'Ombra
    max: 1
    used: 0
  - id: transdimensional-step
    name: Passo Transdimensionale
    max: 1
    used: 0
actions:
  - name: Schivata del Ladro
    source: Classe
    cost: 3 Speranze
    duration: Fino al prossimo riposo o finché un attacco non colpisce
    text: Ottieni +2 Evasione.
  - name: Attacco Furtivo
    source: Classe
    damage: 1d6
    text: Aggiungi 1d6 danni quando sei Ammantata o quando un alleato è in Mischia con il bersaglio.
  - name: Passo Transdimensionale
    source: Ascendenza
    range: Punto visibile entro Vicina
    duration: Una volta per scena
    text: Teletrasportati in un punto visibile.
  - name: Passo dell'Ombra
    source: Sottoclasse
    cost: 1 Stress
    range: Un'altra ombra entro Lontana
    text: Scompari in un'ombra e riappari in un'altra ombra, diventando Ammantata.
  - name: Pioggia di Lame
    source: Mezzanotte
    cost: 1 Speranza
    range: Prossima
    roll: "+2"
    damage: d8+2
    text: Colpisci tutti i bersagli entro Prossima. I bersagli Vulnerabili subiscono 1d8 danni aggiuntivi.
class_features:
  - name: Schivata del Ladro
    text: Spendi 3 Speranze per ottenere +2 Evasione finché un attacco non va a segno o fino al prossimo riposo.
  - name: Ammantata
    text: Invece di diventare Nascosta, diventi Ammantata e resti invisibile finché immobile; l'effetto cessa dopo un attacco o un movimento in linea di vista.
  - name: Attacco Furtivo
    text: Se sei Ammantata o un alleato è in Mischia col bersaglio, aggiungi 1d6 al danno.
ancestry_features:
  - name: Sintonia con l'Ombra
    text: Una volta per scena, in una zona d'ombra, marca 1 Stress per ottenere Vantaggio a un tiro di Astuzia o Istinto.
  - name: Passo Transdimensionale
    text: Una volta per scena puoi teletrasportarti in un punto visibile entro Vicina.
community_features:
  - name: Furfante
    text: Hai Vantaggio per negoziare con criminali, smascherare bugie o trovare un luogo sicuro.
subclass_features:
  - name: Passo dell'Ombra
    text: Marca 1 Stress per passare da un'ombra a un'altra entro Lontana e riapparire Ammantata.
session_log:
  - session: Inizio campagna
    hp: 6/6
    stress: 0/6
    hope: 2/6
    text: Valori iniziali trascritti dalla scansione.
atlas:
  kind: player-character
  collection: La Notte Eterna C01
  token_image: "docs/04_Risorse/Pictures/karevi_pic.png"
  resources:
    hp:
      current: 6
      max: 6
    stress:
      current: 0
      max: 6
    hope:
      current: 2
      max: 6
      starting: 2
    armor:
      current: 3
      max: 3
  defense:
    evasion: 13
    major_threshold: 6
    severe_threshold: 12
  traits:
    agility: 1
    strength: -1
    finesse: 2
    instinct: 0
    presence: 1
    knowledge: 0
  dice:
    duality: 2d12
  range_bands:
    - Melee
    - Very Close
    - Close
    - Far
    - Very Far
  experiences:
    - name: Not Today
      modifier: 2
    - name: Dio Garod!
      modifier: 2
  weapons:
    - id: dagger
      name: Dagger
      trait: finesse
      range: Melee
      hands: 1
      role: Primary
      damage: 1d8+1
      damage_type: physical
      attack_roll: "+2"
    - id: small-dagger
      name: Small Dagger
      trait: finesse
      range: Melee
      hands: 1
      role: Secondary
      damage: 1d8
      damage_type: physical
      attack_roll: "+2"
      feature: Paired; +2 damage to primary weapon against targets in Melee range
  armor:
    id: gambeson
    name: Gambeson Armor
    base_thresholds:
      major: 5
      severe: 11
    armor_score: 3
    feature: +1 Evasion
    level_bonus: 1
    final_thresholds:
      major: 6
      severe: 12
  domain_cards:
    - name: Estasi
      domain: Grazia
      level: 1
      recall_cost: 0
    - name: Pioggia di Lame
      domain: Mezzanotte
      level: 1
      recall_cost: 1
      cost: 1 Speranza
      range: Prossima
      roll: "+2"
      damage: d8+2
  inventory:
    - name: Torcia
    - name: Corda
      quantity: 20 metri
    - name: Provviste base
    - name: Pozione di Salute Minore
      quantity: 1
    - name: Manciata d'oro
    - name: Set di attrezzi da falsario
image: docs/04_Risorse/Pictures/zanexia_token_pic.png
---

# Zanexia

![[../../04_Risorse/Pictures/zanexia_pic.jpeg]]

Karevi [[Slyborne]] addestrata come [[Rogue]] dell'[[Ombra Notturna]], con legami con l'[[Impero delle Terre Nascoste]] e il culto o la memoria di Garod.

> [!info] Stato Atlas
> Scheda Atlas nativa: HP, Stress, Speranza, Armatura, Evasione e soglie. I valori iniziali e le scelte di combattimento provengono dalla scansione del personaggio.

## Identità

| Campo | Valore |
|---|---|
| Ascendenza | [[Karevi]] |
| Comunità | [[Slyborne]] |
| Classe | [[Rogue]] |
| Sottoclasse | [[Ombra Notturna]] |
| Tratto d'incantesimo | **Astuzia** |
| Provenienza | [[Impero delle Terre Nascoste]] |
| Livello | 1 |

## Risorse

| Risorsa | Corrente | Massimo |
|---|---:|---:|
| Punti Ferita | 6 | 6 |
| Stress | 0 | 6 |
| Speranza | 2 | 6 |
| Slot Armatura | 3 | 3 |

| Evasione | Soglia Maggiore | Soglia Grave |
|---:|---:|---:|
| 13 | 6 | 12 |

## Tratti

| Agilità | Forza | Astuzia | Istinto | Presenza | Conoscenza |
|---:|---:|---:|---:|---:|---:|
| +1 | -1 | +2 | 0 | +1 | 0 |

## Esperienze

- **Non Oggi +2**
- **Dio Garod! +2**

## Scheda interattiva Atlas

```atlas-statblock
```

## Attacco principale

### Dagger

- **Tiro:** Astuzia, `2d12 + 2`
- **Portata:** Mischia
- **Danno:** `1d8 + 1` fisico
- **Mani:** 1

## Arma secondaria

### Small Dagger

- **Tiro:** Astuzia, `2d12 + 2`
- **Portata:** Mischia
- **Danno:** `1d8` fisico
- **Mani:** 1
- **In Coppia:** aggiunge +2 al danno dell'arma primaria contro bersagli in Mischia.

## Armatura

### Gambeson

- **Soglie base:** 5 Maggiore / 11 Grave
- **Punteggio di Armatura:** 3
- **Flessibile:** +1 all'Evasione
- **Livello:** +1 a entrambe le soglie
- **Soglie finali:** **6 / 12**
- **Evasione finale:** 12 base + 1 del Gambeson = **13**

## Carte dominio

### Grazia

- [[Estasi]]
  - **Richiamo:** 0
  - Tiro Incantesimo contro un bersaglio entro Prossima. Se ha successo, il bersaglio entra temporaneamente in Estasi: concentra l'attenzione su Zanexia, restringe il campo visivo e non sente altri suoni oltre alla sua voce.

### Mezzanotte

- [[Pioggia di Lame]]
  - **Richiamo:** 1
  - **Portata:** Prossima
  - Spendi 1 Speranza per effettuare un Tiro Incantesimo ed evocare lame contro tutti i bersagli entro Prossima. I bersagli colpiti subiscono `d8+2` danni magici; se sono Vulnerabili, subiscono `1d8` danni aggiuntivi.

## Capacità

### Classe

- **Schivata del Ladro:** spendi 3 Speranze per ottenere +2 all'Evasione finché un attacco non va a segno contro Zanexia o fino al prossimo riposo.
- **Ammantata:** quando sarebbe Nascosta, è invece Ammantata. Resta invisibile se immobile quando un avversario raggiunge una posizione da cui normalmente potrebbe vederla; cessa dopo un attacco o un movimento in sua linea di vista.
- **Attacco Furtivo:** quando colpisce mentre è Ammantata, oppure quando un alleato è in Mischia con il bersaglio, aggiunge `1d6` al danno.

### Ascendenza

- **Sintonia con l'Ombra:** una volta per scena, in una zona d'ombra, può marcare 1 Stress per ottenere Vantaggio a un tiro d'azione di Astuzia o Istinto.
- **Passo Transdimensionale:** una volta per scena può teletrasportarsi in un punto visibile entro Vicina.

### Comunità

- **Furfante:** ha Vantaggio sui tiri per negoziare con criminali, smascherare bugie o trovare un luogo sicuro dove nascondersi.

### Sottoclasse

- **Passo dell'Ombra:** quando si sposta in un'area di oscurità o nell'ombra di una creatura o oggetto, può marcare 1 Stress, scomparire e riapparire in un'altra ombra entro Lontana. Riapparendo, diventa Ammantata.

## Inventario

- Torcia
- 20 metri di corda
- Provviste base
- Pozione di Salute Minore
- Manciata d'oro
- Set di attrezzi da falsario

## Tracciamento sessione

| Sessione | HP | Stress | Speranza | Note |
|---|---:|---:|---:|---|
| Inizio campagna | 6/6 | 0/6 | 2/6 | Valori iniziali trascritti dalla scansione |

## Collegamenti

- Background iniziale: [[04 - Karevi delle Ombre]]
- Ascendenza: [[Karevi]]
- Classe: [[Rogue]]
- Sottoclasse: [[Ombra Notturna]]
- Campagna: [[La Notte Eterna]]
