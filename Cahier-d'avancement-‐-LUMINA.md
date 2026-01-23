# Cahier d’avancement — Projet LUMINA

---

## I. Introduction

### 1. Présentation du projet

Le projet **LUMINA** est un tableau de bord interactif accessible via navigateur, conçu pour visualiser et analyser les facteurs associés à la dépression chez les étudiants en Inde à partir de données collectées par enquête.  
Il permet d’identifier des corrélations entre plusieurs dimensions (genre, niveau d’étude, ville, statut dépressif, performances académiques, satisfaction, etc.).

### 2. Objectifs généraux

- Fournir une interface interactive et visuelle facilitant l’exploration des données de santé mentale.
- Permettre l’identification des facteurs de risque de dépression selon différents contextes et sous-groupes.
- Offrir des visualisations claires des indicateurs clés tels que :
  - Gender  
  - Age  
  - City  
  - Profession  
  - Academic Pressure  
  - Work Pressure  
  - CGPA  
  - Study Satisfaction  
  - Sleep Duration  
  - Degree  
  - Have you ever had suicidal thoughts ?  
  - Work/Study Hours  
  - Financial Stress  
  - Depression  

### 3. Publics ciblés

Le site vise à :
- les équipes de recherche en santé mentale
- les responsables pédagogiques et administratifs
- les étudiants intéressés par l’analyse des facteurs de dépression

---

## II. Données & Paramètres

### 1. Sources de données

Les données proviennent d’un questionnaire structuré auprès d’étudiants, couvrant :

- id  
- Gender  
- Age  
- City  
- Profession  
- Academic Pressure  
- Work Pressure  
- CGPA  
- Study Satisfaction  
- Job Satisfaction  
- Sleep Duration  
- Dietary Habits  
- Degree  
- Have you ever had suicidal thoughts ?  
- Work/Study Hours  
- Financial Stress  
- Family History of Mental Illness  
- Depression  

Les données doivent être **anonymisées** afin de respecter le **RGPD**.

### 2. Format des données

Les fichiers importés doivent :
- être au format **CSV** ou **JSON**
- contenir toutes les colonnes requises (identifiant, métriques socio-démographiques)

Un processus de **nettoyage et de validation des données** est requis avant intégration dans le dashboard.

---

## III. Processus de Développement

### 1. Analyse des besoins

- Finalisation des questions à poser dans le tableau.
- Validation des métriques à afficher.
- Définition des filtres et des dimensions analytiques.

![Analyse des besoins 1](https://github.com/user-attachments/assets/affeb91e-eb78-4f4c-b15e-0cd07135cfb5)
![Analyse des besoins 2](https://github.com/user-attachments/assets/06712b15-3c22-4210-a4c4-d2bc8b66c56b)

### 2. Pipeline de données

- Nettoyage, standardisation et stockage dans un format exploitable (`processed_data`).
- Contrôle qualité des données avant chargement dans les modules de visualisation.

**Maquettes et choix des données à afficher :**

Première maquette : 
![Maquette 1](https://github.com/user-attachments/assets/858fc6a1-3d4d-4f3a-85fc-2e2b6e2a1629)

Deuxième maquette :
<img width="1920" height="1080" alt="Presentation - MindScope Analyse des Facteurs" src="https://github.com/user-attachments/assets/e99bde34-e179-404e-b694-e0845b7e27fd" />

Choix des données :  
![Maquette 2](https://github.com/user-attachments/assets/62e79699-29dd-44e5-977a-02c1735d5136)

### 3. Développement frontend

**Choix du nom et du logo :**  
Le nom **LUMINA** a été choisi pour son origine latine (*lumen* = lumière).  
La dépression étant encore un sujet sous-estimé et parfois tabou, le projet vise à **mettre en lumière** ces problématiques à travers des visualisations simples et compréhensibles.

**Menu et navigation :**
- Barre de navigation entre les vues principales : *vue d’ensemble*, *profils*, *comparaisons*.
- Menu de filtres persistants :
  - genre
  - ville
  - niveau d’étude
  - statut de dépression

### 4. Modules de visualisation

**Vue d’ensemble**
- Graphique du taux de dépression global
- Indicateurs de moyennes (CGPA, satisfaction)
- Histogrammes / diagrammes par ville et par niveau d’étude

**Profils**
- Segmentations avancées par sous-groupes
- Comparaison de métriques entre cohortes d’étudiants

**Comparaisons**
- Comparaison côte à côte
- Sélection simultanée de plusieurs filtres

---

## IV. Conception Visuelle & Ergonomie

### 1. Identité visuelle

- Thème graphique cohérent
- Couleurs accessibles
- Design responsive et minimaliste
- Icônes et légendes claires

### 2. Wireframes & maquettes

Des maquettes sont prévues pour :
- la page d’accueil et les filtres
- les visualisations principales
- les comparateurs

---

## V. Analyse Fonctionnelle

### 1. Fonctionnalités clés

- Filtres dynamiques avec mise à jour immédiate
- Visualisations interactives (bar charts, heatmaps, diagrammes)
- Affichage en temps réel des résultats filtrés

### 2. Critères de performance

- Temps de réponse inférieur à **4 secondes**
- Support de jeux de données volumineux
- Transitions fluides

### 3. Contraintes non fonctionnelles

- Compatibilité avec **Firefox**

---

## VI. Résultats Attendus & Livrables

| Livrable | Description |
|--------|------------|
| Cahier des charges | Document détaillé des spécifications |
| Prototype interactif | Site déployé |
| Code source | Ensemble des fichiers du projet (HTML, JS, CSV, etc.) |

---

## VII. Déroulement

### 1. Phase 1 — Analyse & conception

**Durée :** 2 semaines

- Choix de la base de données
- Définition des questions de recherche
- Première maquette du site (évolutive)
- Définition des métriques
- Création du dépôt Git et déploiement sur GitHub Pages

### 2. Phase 2 — Développement

**Durée :** 6 semaines, dans l'ordre chronologique

- Mise en place des modules
- Choix des technologies (HTML, JS, D3)
- Nettoyage et transformation des données

**Dashboard**
- Création de la page principale
- Ajout de la navigation
- Filtres (genre, ville, niveau d’étude, statut de dépression)
- Pie chart du taux de dépression
- Tableau des villes lié au pie chart
- Radar du profil moyen
- Carte interactive de l’Inde

**Page Profils**
- PCA, T-SNE, UMAP
- Radar comparatif
- Filtres avancés
- Analyse des clusters
- Sunburst
- Matrice de corrélation

**Page Comparaison**
- Heatmap d’intersection des facteurs
- Adaptation de la navigation
- Simulateur de risque
- Insights automatiques
- Taux de dépression par catégorie

**Fonctionnalités supplémentaires**
- Bouton commentaire
- Export PDF
- Réinitialisation

Validation finale par toute l’équipe.

### 3. Phase 3 — Tests & validation

**Durée :** dernière semaine

- Réorganisation de la page pour mettre en avant les facteurs de risque
- Amélioration de l’affichage des clusters
- T-SNE par défaut pour une meilleure lisibilité

---

## VIII. Subdivision du travail

Le projet a été développé par une équipe de **4 personnes**.  
La charge de travail a été **répartie uniformément** entre les membres :

- Safae AHRARA  
- Yasmine ATRAOUI  
- Roua BOUHOUCH  
- Chaimae EL AMRAOUI  

---

## IX. Conclusion

**LUMINA** vise à offrir une analyse visuelle, pertinente et dynamique des facteurs de dépression chez les étudiants.  
Ce cahier des charges établit une structure claire pour la conception, le développement, l’analyse et le design du projet.
