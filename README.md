# Mini-boutique React

La mini-boutique refaite avec React et TypeScript : catalogue, panier, recherche et filtre par catégorie.

## Lancer le projet

```bash
npm install
npm run dev
```

## Comparaison des deux ateliers

**1. Combien de fois écrivait-on afficherPanier() ou afficherCatalogue() ?**
Dans l'atelier 1 (partie 1), j'appelais afficherPanier() 3 fois et afficherCatalogue() 1 fois, en plus des 2 écouteurs de recherche et de catégorie. Dans l'atelier 2, aucune fois : React réaffiche la page quand l'état change.

**2. Quels fichiers sont identiques, et pourquoi ?**
types.ts, catalogue.ts, outils.ts et panier.ts. Ils contiennent les données et les calculs, sans toucher à la page.

**3. Un avantage et une difficulté**
Avantage : je n'ai plus besoin de mettre à jour l'écran moi-même.
Difficulté : comprendre comment les props font passer les données et les fonctions d'un composant à l'autre.