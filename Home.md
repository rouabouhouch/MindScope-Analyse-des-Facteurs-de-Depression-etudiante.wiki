# Document de cadrage

Ce document a pour objectif de :

- Finaliser le cadrage du projet (sujet, disponibilité des données, approche, etc.)
- Identifier les travaux importants liés au projet
- Proposer les premières pistes de conception
- Valider vos choix techniques
- Mettre ce document en ligne sur une page dédiée du wiki de votre projet GitHub (public). Mettre ce lien dans la feuille de suivi de projet. Ce document servira de base à un autre groupe pour vous faire des retours.

---

## 1. Quel est le problème abordé / à quel besoin répondez-vous ?

Le projet vise à analyser et comprendre les facteurs influençant la dépression chez les étudiants à partir du Student Depression Dataset de Kaggle. L'objectif principal est d’identifier à la fois les facteurs de risque (vulnérabilité) et les facteurs protecteurs (résilience), ainsi que de comprendre comment différents profils d'étudiants sont affectés par cette problématique de santé publique croissante.

Ce projet répond à un besoin critique des institutions académiques et des professionnels de la santé : celui de mieux caractériser les populations étudiantes les plus vulnérables et de fournir des informations exploitables pour des interventions préventives ou un suivi plus ciblé. En mettant en lumière les patterns complexes (relations non-linéaires, interactions de facteurs, profils atypiques), nous cherchons à dépasser la simple statistique descriptive pour guider des actions concrètes.


## 2. À qui s’adresse la visualisation et quelles tâches seront effectuées ?

### Public Cible

Le public principal est double :

* **Administrations Universitaires / Services de Santé Étudiante :** Pour orienter les politiques de prévention et allouer les ressources.
* **Psychologues / Chercheurs en Santé Mentale :** Pour approfondir la compréhension des relations entre variables et valider de nouvelles hypothèses d'intervention.

| Tâche Clé | Pourquoi cette tâche est importante |
| :--- | :--- |
| **1. Modélisation de Profils de Risque (Interactif)** | Permettre à l'utilisateur de **simuler l'impact** d'une combinaison de facteurs (ex. : Sleep Duration faible + Financial Stress élevé) pour estimer la probabilité de dépression. Ceci est crucial pour la **sensibilisation** et la **prédiction personnalisée**. |
| **2. Identification des Facteurs Prioritaires par Sous-Groupe** | Permettre à l'utilisateur de **filtrer la population** (ex. : uniquement les étudiants en Master) et de voir le **classement dynamique** des facteurs qui influencent le plus ce sous-groupe. Cela guide les **interventions ciblées** (Réponse aux questions 2, 5, 8). |
| **3. Exploration des "Points de Bascule" et des Outliers** | Offrir la possibilité d'interagir avec les **seuils critiques** ou les **cas atypiques** pour comprendre les conditions extrêmes. Ceci est essentiel pour **détecter les non-linéarités** dans les données et identifier des **leviers d'action inattendus** (Réponse aux questions 6, 9). |
---

## 3. Sources de données choisies

| Source de Données | Intérêt Principal | Limites Potentielles | Plan de Secours |
| :--- | :--- | :--- | :--- |
| **Student Depression Dataset ([Kaggle](https://www.kaggle.com/datasets/adilshamim8/student-depression-dataset))**  | Jeu de données complet, ciblé sur notre sujet, incluant des facteurs démographiques, académiques et comportementaux (`Sleep Duration`, `Dietary Habits`, `Financial Stress`, etc.). | Données basées sur un **auto-rapport** (biais de désirabilité sociale possible). La **diversité géographique** pourrait ne pas être représentative (concentrée sur certaines villes). | Si la qualité des données est insuffisante après nettoyage, nous nous concentrerons uniquement sur les variables catégorielles robustes (ex. : `Degree`, `Gender`, `Family History of Mental Illness`) pour des analyses de contraste. |

---

## 4. Travaux importants liés au projet (Focus Data Viz & Actionnabilité)

| Source | Titre & Lien | Intérêt Principal pour votre Projet | En quoi il pourrait être amélioré (Notre plus-value) |
| :--- | :--- | :--- | :--- |
| **1. Outil d'Aide à la Décision** | **A visualization tool for data analysis on higher education dropout: a case study at UFES** (2022) [ResearchGate](https://www.researchgate.net/publication/358261274_A_visualization_tool_for_data_analysis_on_higher_education_dropout_a_case_study_at_UFES) | Valide la pertinence de **créer un outil de visualisation interactif pour les gestionnaires d'institutions** pour définir des politiques de prévention ciblées. | Ce projet se concentre sur le décrochage et les facteurs académiques. Notre projet ajoutera une **couche comportementale/clinique** (sommeil, stress financier) pour affiner la détection de la détresse mentale. |
| **2. Système d'Analyse Web** | **Sentiment Analysis on Students Stress and Depression Due to Online Distance Learning During the COVID-19 Pandemic** (2022) [ResearchGate](https://www.researchgate.net/publication/363020541_Sentiment_Analysis_on_Students_Stress_and_Depression_Due_to_Online_Distance_Learning_During_the_COVID-19_Pandemic) | L’étude utilise l’analyse de sentiment sur des tweets pour évaluer le stress et la dépression des étudiants. Les résultats sont présentés sous forme de **diagramme polar area** pour faciliter la lecture. La mention explicite de “Data Visualization” dans les mots-clés montre l’importance accordée à la visualisation. | La visualisation reste très basique et statique : il ne s’agit pas d’un tableau de bord interactif ni d’une exploration détaillée des facteurs, profils ou combinaisons de variables. L’analyse repose sur du texte brut, alors que notre projet exploite des **données structurées multi‑variables** (sommeil, stress financier, comportements, démographie). Cela nous permet de proposer des visualisations interactives plus poussées, de modéliser des profils de risque, et d’explorer les facteurs protecteurs et vulnérabilités de manière actionnable. |
| **3. Visualisation Santé Mentale** | **VIEWER: an extensible visual analytics framework for enhancing mental healthcare** (2024–2025) [arXiv](https://arxiv.org/pdf/2411.07247) | Cet article présente un outil web interactif combinant visualisation + analyse de données cliniques un framework open‑source d’analyse visuelle pour des données de santé mentale, intégrant à la fois des données structurées et des notes cliniques non structurées. L’outil offre des **dashboards dynamiques**, des vues longitudinales des patients/populations, et permet l’exploration visuelle via des composants comme des graphiques, des coortes, des filtres, des vues “population” ou “individuelle”. | Le contexte diffère sensiblement : l’étude porte sur des étudiants et s’appuie sur des variables comportementales, démographiques, liées au stress et aux habitudes de vie, tout en accordant moins d’importance à la modélisation de profils étudiants.



---

## 5. Organisation

### Moyens de Communication

* **Plateforme Principale :** **GitHub** (pour le suivi du code, la gestion des tâches via les **Issues** et les **Projects**).
* **Communication Rapide :** **Discord** pour les échanges quotidiens et l'organisation des réunions.
* **Documentation :** Le **Wiki GitHub** du projet sera la page d'accueil pour le document de cadrage et le livrable final.

### Sessions de Travail (Hors Cours)

Nous avons planifié les sessions de travail suivantes d'ici la soutenance de janvier. **Chaque session impliquera l'équipe entière** pour garantir l'alignement et la contribution collective aux étapes clés :

| Semaine | Thème de la Session | Durée Estimée | Objectif Principal |
| :--- | :--- | :--- | :--- |
| **Semaine 1** | **Nettoyage & EDA** | 4h | Sélection et validation de la base de données, définition des questions de recherche auxquelles le projet doit répondre. Contrôle de la qualité du database et pré-traitement des données, gestion des valeurs manquantes, et premières analyses exploratoires pour comprendre les distributions, tendances et relations clés, **en équipe**. |
| **Semaine 2** | **Conception V1** | 3h | Conception globale du projet : choix des technologies (HTML/CSS/JavaScript), réalisation des esquisses, définition de la structure du site (components à créer, menu de navigation), répartition des graphiques par page (dashboard, profiling, comparaison, etc.) et mise en place de l’architecture du projet, **en équipe**. |
| **Semaine 3** | **Développement Phase 1** | 2 sessions de 4h | Début du développement des pages principales : dashboard, profiling et comparaison. Mise en place des premiers graphiques, ajout des filtres interactifs, structuration du code JavaScript et premiers développements des algorithmes de clustering pour la création des profils (réponses aux question 1,2,5), **individuel**. |
| **Semaine 4** | **Développement Phase 1** | 2 sessions de 4h | Finalisation des codes JavaScript, implémentation complète des graphiques à partir des scripts développés, implémentation des graphes et filtres avancés (focus dans la page comparaison, réponses aux autres questions), **individuel**|
| **Semaine 5** | **Finalisation** | 5h | Ajout des derniers graphiques, enrichissement des descriptions et interprétations, amélioration du style et de l’ergonomie (CSS, cohérence visuelle), ajustements finaux, tests utilisateurs, correction des bugs et revue finale, **en équipe**. |

### Rôles au sein du Groupe

Notre approche est fondée sur la **collaboration totale et la co-construction**. **Chaque membre du groupe est impliqué dans toutes les étapes du projet :** de l'analyse des données au codage des visualisations, en passant par la conception (UX/UI). Les rôles identifiés ci-dessous servent uniquement à désigner un **point de coordination (Leadership)** pour s'assurer que chaque domaine avance efficacement, mais **l'exécution des tâches sera toujours réalisée ensemble**. Les outils de suivi de projet de GitHub (Issues, commits) seront utilisés pour garantir l'équité des contributions individuelles.

| Rôle Identifié | Membres | Responsabilités Principales (Coordination / Leadership) |
| :--- | :--- | :--- |
| **Gestionnaire de Projet / Suivi** | Safae Ahrara | **Garant du respect du calendrier**, coordination des réunions, gestion du tableau de bord GitHub (Issues, Milestones). |
| **Expert Pré-traitement et Analyse** | Atraoui Yasmine | Leadership sur le **Nettoyage de données** et l'implémentation des algorithmes d'analyse avancée (PCA, Clustering, Modèles de corrélation). |
| **Architecte/Développeur Visualisation D3.js** | Bouhouch Roua | Leadership sur l'**Implémentation technique** des graphiques les plus complexes (D3.js) et l'optimisation de la performance. |
| **Designer UX/UI** | Chaimae El Amraoui  | Leadership sur la **Conception des esquisses finales**, garantie de l'ergonomie et de l'accessibilité de l'interface utilisateur. |



## User Stories

- **En tant qu’utilisateur, je veux filtrer les étudiants par genre, filière ou année**  
  pour explorer comment la dépression varie selon ces sous-groupes.

- **En tant qu’utilisateur, je veux voir les profils types d’étudiants et leurs caractéristiques**  
  pour identifier les groupes les plus vulnérables.

- **En tant qu’utilisateur, je veux explorer les relations entre facteurs de risque et facteurs protecteurs**  
  pour comprendre quelles combinaisons influencent le plus la dépression.

- **En tant qu’utilisateur, je veux visualiser les outliers**  
  pour examiner les cas atypiques et comprendre quelles variables les distinguent.

- **En tant qu’utilisateur, je veux interagir avec des projections PCA/t-SNE/UMAP**  
  pour détecter des clusters inattendus et explorer les données multidimensionnelles.

- **En tant qu’utilisateur, je veux comparer les étudiants à faible et forte dépression**  
  pour identifier les contrastes majeurs dans toutes les dimensions.

- **En tant qu’utilisateur, je veux visualiser comment certaines habitudes de vie (sommeil, alimentation, activité) combinées affectent la dépression**  
  pour identifier des seuils critiques.

- **En tant qu’utilisateur, je veux explorer la différence entre étudiants avec pensées suicidaires et autres dépressifs**  
  pour repérer les facteurs clés et l’effet modérateur des antécédents familiaux.

- **En tant qu’utilisateur, je veux que toutes les visualisations soient interactives et filtrables**  
  pour tester différentes hypothèses et explorer librement le dataset.



## Esquisses des Pages Web

- **Accueil / Contexte**  
  Introduction à la problématique, objectifs et population étudiée.

- **Exploration des facteurs protecteurs et de risque**  
  Bar charts, heatmaps, boxplots pour visualiser l’impact des différentes variables.

- **Profiling des étudiants**  
  Clustering et radar charts pour identifier les profils vulnérables et résilients.

- **Analyse multidimensionnelle**  
  PCA, t-SNE, UMAP interactifs pour explorer les données en plusieurs dimensions.

- **Interactions et combinaisons de facteurs**  
  Heatmaps, surface plots, interaction plots pour étudier l’effet combiné des variables.

- **Focus sur outliers et cas particuliers**  
  Scatter plots interactifs avec détails sur les étudiants atypiques.

- **Comparaison groupes déprimé et pas déprimé**  
  Boxplots et stacked bar charts pour mettre en évidence les contrastes majeurs.

- **Synthèse / Insights**  
  Conclusions visuelles, indicateurs clés et recommandations basées sur les analyses.

 ### Maquette


<img width="1920" height="1080" alt="Presentation - MindScope Analyse des Facteurs" src="https://github.com/user-attachments/assets/e99bde34-e179-404e-b694-e0845b7e27fd" />
