# 🦠 Projet COVID-19 — Exploration des Données

## 📌 Objectif

Comprendre la structure du dataset et développer une première stratégie de modélisation pour prédire le résultat du test **SARS-CoV-2** (variable cible : `SARS-Cov-2 exam result`).

---

## 1. Analyse de Forme

| Caractéristique | Détail |
|---|---|
| Dimensions | 5 644 lignes × 111 colonnes |
| Types de variables | `float64` (70), `int64` (4), `object` (37) |
| Valeurs manquantes | Très élevées — au moins **90% de NaN** dans l'ensemble |

**Deux groupes distincts de variables ont été identifiés :**
- **Tests viraux** → ~75% de valeurs manquantes
- **Tests sanguins** → ~89% de valeurs manquantes

---

## 2. Analyse de Fond

### 🎯 Variable cible
Le dataset présente une **classe fortement déséquilibrée** : environ **10% de cas positifs**. Les métriques adaptées sont le **score F1**, la **sensibilité (recall)** et la **précision**.

### 📊 Distribution des variables
- **Variables continues (tests sanguins)** : distribution globalement normale (moyenne ≈ 0, std ≈ 1), avec quelques distributions asymétriques.
- **Variable discrète (âge)** : aucune distribution claire ; les tranches d'âge sont difficiles à interpréter directement.
- **Variables qualitatives (tests viraux)** : toutes binaires (0/1). Le **Rhinovirus/Entérovirus** présente une fréquence élevée. La variable **Parainfluenza 2** a été identifiée comme candidate à l'exclusion (variance nulle).

### 🔗 Relations variables / cible
- **Tests sanguins / COVID** : des taux faibles de *monocytes*, *plaquettes* et *leucocytes* semblent corrélés avec un test COVID positif → **hypothèse à valider**.
- **Âge / COVID** : les individus plus jeunes semblent peu contaminés, mais l'interprétation reste incertaine (âge non précisé, date du dataset inconnue). La variable reste utile en comparaison avec les résultats sanguins.
- **Tests viraux / COVID** : les co-infections sont rares. Les cas **Rhinovirus/Entérovirus positif & COVID négatif** pourraient s'expliquer par une épidémie locale de ce virus, ou par la possibilité d'une infection simultanée — **hypothèse à tester**.

---

## ✅ Conclusion de l'Exploration Initiale

- Dataset fortement contraint : **classe déséquilibrée** + **nombreuses valeurs manquantes** (au mieux ~20% des données exploitables).
- **Aucune variable ne permet à elle seule** de distinguer clairement un cas positif — mais cela ne remet pas en cause la viabilité du projet.
- Deux familles de features bien distinctes : **tests sanguins** et **tests viraux**, qui guideront la stratégie de modélisation.
- **Prochaine étape** : nettoyage, gestion des valeurs manquantes, et construction d'un premier modèle de classification.
