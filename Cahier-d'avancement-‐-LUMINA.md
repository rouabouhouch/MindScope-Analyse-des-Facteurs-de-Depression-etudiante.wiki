I. Introduction
1. Présentation du projet

Le projet LUMINA est un tableau de bord interactif accessible via navigateur, conçu pour visualiser et analyser les facteurs associés à la dépression chez les étudiants en Inde à partir de données collectées par enquête. Il permet d’identifier des corrélations entre plusieurs dimensions (genre, niveau d’étude, ville, statut dépressif, performances académiques, satisfaction, etc.).

2. Objectifs généraux

Fournir une interface interactive et visuelle facilitant l’exploration des données de santé mentale.

Permettre l’identification des facteurs de risque de dépression selon différents contextes et sous-groupes.

Offrir des visualisations claires des indicateurs clés tels que :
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

3. Publics ciblés

Le site vise à :

- les équipes de recherche en santé mentale
- les responsables pédagogiques et administratifs
- les étudiants intéressés par l’analyse des facteurs de dépression,


II. Données & Paramètres
1. Sources de données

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

Les données doivent être anonymisées pour respecter le RGPD.


2. Format des données

Les fichiers importés doivent être :

au format CSV ou JSON,

contenir toutes les colonnes requises (identifiant, métriques socio-démographiques).
Un processus de nettoyage et de validation des données est requis avant intégration dans le dashboard.

III. Processus de Développement
1. Analyse des besoins

- Finalisation des questions à poser dans le tableau.
- Validation des métriques à afficher.
- Définition des filtres et des dimensions analytiques.
<img width="734" height="747" alt="image" src="https://github.com/user-attachments/assets/affeb91e-eb78-4f4c-b15e-0cd07135cfb5" />
<img width="765" height="747" alt="image" src="https://github.com/user-attachments/assets/06712b15-3c22-4210-a4c4-d2bc8b66c56b" />

2. Pipeline de données

Nettoyage, standardisation et stockage dans un format exploitable (processed_data).
Contrôle qualité des données avant chargement dans les modules de visualisation.

Maquette et choix des données à afficher
<img width="855" height="747" alt="image" src="https://github.com/user-attachments/assets/858fc6a1-3d4d-4f3a-85fc-2e2b6e2a1629" />
<img width="762" height="747" alt="image" src="https://github.com/user-attachments/assets/62e79699-29dd-44e5-977a-02c1735d5136" />


3. Développement frontend
Choix du nom/logo du site : choix du nom "LUMINA" pour le site, ainsi que le logo, minimaliste et simple à retenir. "LUMINA" est inspiré du latin "lumen" qui veut dire "lumière". La dépression reste encore aujourd'hui un sujet sous-estimé, voir tabou, et notre équipe souhaite le reporter en lumière avec des visualisation simple et facilement compréhensible par les utilisateurs.

Menu et navigation :
- Barre de navigation entre les vues principales : vue d’ensemble, profils, comparaisons.
- Menu de filtres persistants (genre, ville, niveau d’étude, statut de dépression).

4. Modules de visualisation
Vue d’ensemble
Graphique du taux de dépression global.
Indicateurs des moyennes (CGPA, satisfaction).
Histogrammes/diagrammes par ville et par niveau d’étude.
Profils
Segmentations avancées par sous-groupes.
Comparateur de métriques entre cohortes d’étudiants.
Comparaisons
Fonction de comparaison côte à côte.
Possibilité de sélectionner plusieurs filtres au même temps.


IV. Conception Visuelle & Ergonomie
1. Identité visuelle

Thème graphique cohérent, couleurs accessibles.
Design responsive et minimaliste pour écrans desktop.
Icônes et légendes claires.

2. Wireframes & maquettes

Le projet nécessitera des maquettes pour chaque section principale :

page d’accueil / filtres,
visualisations principales,
comparateurs.


V. Analyse Fonctionnelle
1. Fonctionnalités clés

Filtres dynamiques qui mettent à jour immédiatement les visualisations.
Visualisations interactives : bar charts, heatmaps, diagrammes.
Affichage des résultats filtrés en temps réel.

2. Critères de performance

Temps de réponse inférieur à 4 secondes.
Support de datasets volumineux.
Affichage fluide des transitions.

3. Contraintes non fonctionnelles

Compatibilité avec Firefox


VI. Résultats Attendus & Livrables
Livrable	Description
Cahier des charges	Document détaillé des spécifications (celui-ci)
Prototype interactif	Site déployé
Code source	Ensemble des fichiers du projet (html, js, csv, ...)





VII. Déroulement
1. Phase 1 — Analyse & conception

Durée : 2 semaines
Choix de la base de données, ainsi que des questions que l'on veut répondre
Première maquette du site, qui a été changé au fur et à mesure de l'avancement
Définition des métriques qu'on veut souligner via notre recherche
Création du projet git et déploiement sur github.io

2. Phase 2 — Développement

Durée : 4 à 6 semaines

Mise en place des modules, choix des bibliothèque et de technologies à utiliser (html, js, d3)
Nettoyage des données, suppression des étudiants avec trop de données manquantes, transformation des données brut en données exploitable

Création de la page Dashboard
Ajout de la barre de Navigation vers les autres pages
Ajout des pages Profil et Comparaison
Ajout des filtres "Genre", "Ville", "Niveau d'étude", "Statut dépression"
Création du piechart montrant le pourcentage d'étudiants déprimés.
Ajout du tableurs des villes, lié au piechart de façon qu'il puisse montrer le taux de dépression selon la ville sélectionnée
Ajout du radar du profil moyen des étudiants
Ajout de la carte de l'inde, interactive et liée aux autres graphes

Création de la page Profil
Affichage de tous les étudiants via la méthode PCA dans un nuage de points
Rajout des méthode T-SNE et UMAP pour différents types d'affichange
Rajout du radar comparatif des cluster et des étudiants
Rajout du filtre des étudiants à affihcer, selon leur cluster, dépression, pensées suicidaires et pression académique
Rajout d'une analyse détaillée de chaque cluster
Vue d'ensemble des clusters sur un graphe sunBurst
Rajout de la matrice de corrélation

Création de la page Comparaison
Création d'une heatmap pouvant faire l'intersection des facteurs et afficher la depréssion pour chaque combinaison
Modification de la barre de navigation si on est sur cette page, de façon a tenir en compte les filtres pour la heatmap
Simulateur de risque à titre indicatif
Insigths automatique
Taux de dépression par categorie

Ajout de fonctionnalités : 
Bouton commentaire, pour avoir des explication sur le graphe
Bouton extraire, pour extraire le dashboard en format pdf
Bouton réinitialisation

Validation du site de la part de toute l'équipe

3. Phase 3 — Tests & Validation

Durée : dernière semaine

Suite à notre présentations, les changements suivant ont été abordés : 
- Changement de la structure de la page : mise en avant des facteur de risque, de façon qu'il soit plus explicite
- Changement de l'affichage des clusters : diminution des étudiants affichés pour éviter la superposition + visualisation T-SNE par default, pour une meilleur compréhension du graphe par la suite

VIII. Subdivision du travail
Le projet a été développé dans une équipe de 4 personnes. La charge de travail a été répartie uniformément entre les quatre membres : Safae AHRARA, Yasmine ATRAOUI, Chaimae EL AMRAOUI, Roua BOUHOUCH

VIII. Conclusion

LUMINA doit offrir une analyse visuelle, pertinente et dynamique des facteurs de dépression chez les étudiants. Ce cahier des charges (inspiré du format Process Book du PDF référencé) établit une structure claire pour la réalisation, le développement, l’analyse et le design du projet.