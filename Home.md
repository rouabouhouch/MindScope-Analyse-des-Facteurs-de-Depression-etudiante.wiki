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

Public Cible
Le public principal est double :

Administrations Universitaires / Services de Santé Étudiante : Pour orienter les politiques de prévention et allouer les ressources.

Psychologues / Chercheurs en Santé Mentale : Pour approfondir la compréhension des relations entre variables et valider de nouvelles hypothèses d'intervention.

| Tâche Clé | Pourquoi cette tâche est importante |
| :--- | :--- |
| **1. Modélisation de Profils de Risque (Interactif)** | Permettre à l'utilisateur de **simuler l'impact** d'une combinaison de facteurs (ex. : Sleep Duration faible + Financial Stress élevé) pour estimer la probabilité de dépression. Ceci est crucial pour la **sensibilisation** et la **prédiction personnalisée**. |
| **2. Identification des Facteurs Prioritaires par Sous-Groupe** | Permettre à l'utilisateur de **filtrer la population** (ex. : uniquement les étudiants en Master) et de voir le **classement dynamique** des facteurs qui influencent le plus ce sous-groupe. Cela guide les **interventions ciblées** (Réponse aux questions 2, 5, 8). |
| **3. Exploration des "Points de Bascule" et des Outliers** | Offrir la possibilité d'interagir avec les **seuils critiques** ou les **cas atypiques** pour comprendre les conditions extrêmes. Ceci est essentiel pour **détecter les non-linéarités** dans les données et identifier des **leviers d'action inattendus** (Réponse aux questions 6, 9). |
---

## 3. Sources de données choisies

Lister les sources de données identifiées, pour chacune identifier leur intérêt principal et leurs limites potentielles. Clarifier si vous souhaitez en fusionner plusieurs ou pensez privilégier une en particulier. En cas de surprise/problème imprévu lié aux données, quel est votre plan de secours ?


---

## 4. Travaux importants liés au projet

Lister **3 projets ou articles** liés au vôtre. Pour chaque travail :  

- Pourquoi il vous semble intéressant pour votre projet  
- En quoi il pourrait être amélioré  

Exemples : projets avec des jeux de données similaires, projets de visualisation intéressants, articles scientifiques pertinents.

---

## 5. Organisation
Quels moyens de communications avez vous mis en place (email, tracking github, slack...) ?
Quelles sessions de travail avez vous prévu hors du cours d’ici à la soutenance de janvier ?
Quels rôles avez vous identifiés au sein du groupe (design, développement D3, pré-traitement des données, suivi, etc.) ? Ces rôles ne sont pas exclusifs, et il est attendu que tout le monde contribue à la conception et au code des visualisations. Nous utilisons les fonctions de suivi de projet de github pour évaluer en partie la contribution de chacun au projet.
Scan des esquisses finales
Si votre projet a évolué depuis, en créer de nouvelles.