# Analyse de l'Accidentalité Routière en France — Tableau

Étude exploratoire de l'accidentalité routière en France à partir des données ouvertes [data.gouv.fr](https://www.data.gouv.fr/), déclinée en **3 tableaux de bord Tableau** offrant des insights décisionnels pour orienter les politiques de prévention routière.

---

## Tableaux de bord

### 1. Concentration des accidents en France

**Carte de densité géographique** exploitant la latitude et la longitude pour cartographier la répartition des accidents sur le territoire français.

- **Mesure** : densité d'accidents calculée par comptage distinct des identifiants d'accidents (`CPTD(Num_Acc)`), agrégée par localisation départementale
- **Encodage visuel** : dégradé chromatique (bleu) encodant l'intensité de la densité pour une identification rapide des zones à risque

> **Conclusion** : La carte révèle une forte inégalité territoriale de l'accidentalité routière. Les zones de forte densité se concentrent dans les **grandes métropoles** (Île-de-France, Lyon, Marseille) et le long des **principaux axes autoroutiers**, reflétant l'intensité du trafic et l'exposition au risque. Cette répartition souligne la nécessité d'adapter les politiques de prévention aux spécificités locales.

---

### 2. Analyse temporelle des accidents (Hors agglomération)

**Heatmap temporelle** permettant d'identifier les créneaux les plus accidentogènes de la semaine.

- **Axe horizontal** : heures de la journée
- **Axe vertical** : jours de la semaine
- **Intensité chromatique** : volume d'accidents (bleu foncé = forte accidentalité)
- **Champs calculés** : `Jour de la semaine` et `Localisation` (agglomération / hors agglomération) créés pour affiner l'analyse
- **Filtres interactifs** : lieu et gravité

> **Conclusion** : Les accidents corporels surviennent majoritairement en **fin d'après-midi**, avec un pic d'incidence entre **17h et 19h**, quel que soit le jour de la semaine.

---

### 3. Répartition des accidents selon les conditions météorologiques (2024)

**Graphique en camembert** exploitant une dimension qualitative catégorielle (conditions météorologiques) et une mesure quantitative discrète (nombre d'accidents).

- **Mesure** : comptage distinct des identifiants d'accidents (`CPTD(Num_Acc)`)
- **Calcul de table rapide** : « Pourcentage du total » pour transformer les valeurs absolues en proportions

> **Conclusion** : Contrairement aux idées reçues, **76,8% des accidents** surviennent dans des conditions météorologiques normales — et non lors de neige ou de brouillard — ce qui suggère que d'autres facteurs que la météo sont prépondérants dans la survenue des accidents.

---

## Source des données

- **data.gouv.fr** — Données ouvertes sur les accidents corporels de la circulation routière en France

## Technologies

| Outil | Utilisation |
|-------|------------|
| **Tableau** | Création des 3 classeurs de visualisation |
| **data.gouv.fr** | Source de données ouvertes |
| **Champs calculés** | Jour de la semaine, Localisation agglomération |
| **Calculs de table** | Pourcentage du total |

## Fichier

- `PROJET_DATA_VIZ_accident.twbx` — Classeur Tableau packagé contenant les 3 tableaux de bord

## Auteur

**Hassan Alaoui Taibi**
