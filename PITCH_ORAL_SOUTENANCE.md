# 🎯 PITCH ORAL SOUTENANCE - BANKMATCH (40 SLIDES)

**Auteur :** Oussema NEHDI  
**Projet :** Rapprochement Bancaire - ELITECOM  
**Date :** 8 octobre 2026  
**Durée estimée :** 12-15 minutes  
**Nombre de slides :** 40

---

## [SLIDE 1 - Page de garde] (20 secondes)

"Bonjour Mesdames et Messieurs les membres du jury.

Je m'appelle Oussema NEHDI, étudiant à l'École Nationale des Sciences de l'Informatique.

Aujourd'hui, je vous présente le travail réalisé lors de mon stage de 8 semaines chez ELITECOM, du 7 juillet au 7 septembre 2026, sous la direction de mon encadrant Hedi ZOUARI.

Mon projet porte sur la **conception et le développement de modules intelligents pour une plateforme SaaS d'intelligence financière**, dans le domaine du rapprochement bancaire et de la détection de fraude."

---

## [SLIDE 2 - Contexte innovant] (40 secondes)

"ELITECOM est une entreprise spécialisée dans les solutions numériques pour le secteur financier, avec une expertise en intelligence artificielle et cybersécurité.

Le projet sur lequel j'ai travaillé s'appelle **BankMatch** : une plateforme SaaS d'intelligence financière qui vise à automatiser le rapprochement bancaire intelligent.

Mon périmètre de travail s'est concentré sur le développement from scratch de **deux modules clés** :
- Le module **Multi-Banking** pour l'ingestion et la normalisation des fichiers bancaires
- Le module **Fraud Detection** pour l'analyse et la détection de fraudes

Mon objectif était de passer de la conception à la mise en production en 8 semaines."

---

## [SLIDE 3 - Problématique technique] (50 secondes)

"Le défi technique majeur que j'ai dû résoudre est celui de **l'hétérogénéité des formats bancaires**.

Les banques utilisent des formats très disparates : CSV, CAMT.053, MT940, PAIN.001... avec des structures différentes pour les mêmes données bancaires.

Cela créait un chaos informatique : traitement manuel complexe, risque d'erreurs, perte de temps et incohérences potentielles.

Ma solution a été de développer un **moteur de normalisation** vers un schéma pivot unique standardisé, avec un parsing multi-format automatisé et intelligent, une validation stricte et une analyse de risque en temps réel."

---

## [SLIDE 4 - Architecture microservices] (55 secondes)

"J'ai conçu une architecture microservices avec un périmètre de développement bien défini.

Pour le **service Multi-Banking (port 8010)**, j'ai développé from scratch :
- Le parsing multi-format pour CSV, CAMT.053, MT940 et partiellement PAIN.001
- La normalisation vers le schéma PivotTransaction
- La validation avec détection de doublons
- Une API FastAPI complète

Pour le **service Fraud Detection (port 8005)**, j'ai réalisé l'intégration et l'extension :
- L'intégration des modèles ML existants (XGBoost, Random Forest, Isolation Forest)
- Le développement d'un Rules Engine avec 9+ règles métier
- L'implémentation de l'authentification JWT et du retry exponentiel
- L'intégration de SHAP pour l'explicabilité et de Neo4j pour l'analyse relationnelle

Le frontend Angular (port 4200) était hors de mon périmètre de développement mais j'ai assuré l'intégration complète avec les deux services via une communication sécurisée JWT."

---

## [SLIDE 5 - Ma contribution réelle] (55 secondes)

"Sur le module **Multi-Banking**, que j'ai développé from scratch :
- J'ai implémenté les parsers CSV, CAMT.053 et MT940
- J'ai réalisé l'intégration partielle du parser PAIN.001
- J'ai créé la normalisation PivotTransaction
- J'ai développé la validation avec détection de doublons via hash SHA-256
- J'ai construit l'API Multi-Banking FastAPI complète
- J'ai écrit 28 tests unitaires qui passent tous

Sur le module **Fraud Detection**, en intégration et extension :
- J'ai créé le service Fraud Detection FastAPI
- J'ai intégré les modèles ML existants
- J'ai développé le Rules Engine avec 9+ règles métier
- J'ai intégré SHAP pour l'explicabilité
- J'ai implémenté JWT et le retry exponentiel
- J'ai écrit 71 tests unitaires qui passent tous

Au total, j'ai réalisé **134 tests automatisés validés**, livrant 2 modules fonctionnels avec un pipeline complet opérationnel supportant 4 formats bancaires."

---

## [SLIDE 6 - Multi-Banking - Parsing intelligent] (1 minute)

"Le cœur du module Multi-Banking est le parsing intelligent multi-format.

J'ai développé des parsers opérationnels pour trois formats principaux : CSV, CAMT.053 et MT940, avec une intégration partielle pour PAIN.001.

Toutes les transactions sont normalisées vers un schéma PivotTransaction unique qui contient : l'IBAN du compte, la date de valeur, le montant, la devise, la référence, le format source, et les soldes avant et après.

Pour garantir la traçabilité, j'ai implémenté un hash SHA-256 pour chaque transaction, permettant une déduplication intra-batch et inter-fichiers avec une tolérance de ±0.02€ pour gérer les arrondis bancaires.

J'ai également corrigé un bug technique important sur le parser MT940 : la regex `\w` qui perdait le premier chiffre a été remplacée par `[A-Za-z]` pour une extraction correcte des données."

---

## [SLIDE 7 - Validation intelligente] (40 secondes)

"La validation se fait en cascade sur 4 niveaux : IBAN, date, montant et doublon.

Le hash SHA-256 assure une traçabilité complète avec un identifiant unique par transaction. La déduplication fonctionne à la fois intra-batch et inter-fichiers, avec une tolérance mathématique de |montant1 - montant2| ≤ 0.02 EUR.

Les contrôles implémentés vérifient :
- La présence obligatoire d'un IBAN au format SEPA
- La validité de la date au format ISO
- La présence d'un montant non nul
- La détection de doublons exacts
- La vérification de l'historique avec tolérance

Cette validation rigoureuse garantit la qualité des données avant leur transmission au module de détection de fraude."

---

## [SLIDE 8 - Fraud Detection - Approche hybride] (1 minute 10 secondes)

"Pour la détection de fraude, j'ai adopté une approche hybride intelligente combinant trois piliers.

Le premier pilier concerne les **composants ML** que j'ai intégrés :
- XGBoost calibré pour la classification
- Random Forest comme benchmark
- Isolation Forest pour la détection d'anomalies
- SHAP pour l'explicabilité des décisions

Le deuxième pilier est le **Rules Engine** que j'ai développé, avec 9+ règles métier et un scoring pondéré pour indicateurs comportementaux dynamiques.

Le troisième pilier est **Neo4j**, intégré pour l'analyse relationnelle des transactions et la détection de réseaux de fraude complexes.

Les scores des trois piliers sont fusionnés : Rules → ML → Neo4j → Score Final, pour une approche hybride offrant une meilleure précision de détection."

---

## [SLIDE 9 - Rules Engine] (50 secondes)

"Le Rules Engine que j'ai développé implémente des règles métier avec des poids de risque.

Les règles les plus critiques, avec un poids de 100, incluent :
- Le seuil réglementaire (>10 000€)
- Les mots-clés sensibles (Casino, Paris...)

Les règles à haut risque (poids 80-90) détectent :
- Le fractionnement suspect structuré
- Les changements de géolocalisation
- Les retraits cash importants
- Les changements de device

Les règles à risque moyen (poids 60-75) identifient :
- Les montants anormaux et exceptionnels
- Les paiements répétitifs
- La vélocité anormale

Et les règles à faible risque (poids 25-40) détectent :
- Les horaires atypiques (1h-5h)

J'ai également développé des indicateurs comportementaux dynamiques comme les comptes dormants, les nouveaux IBAN bénéficiaires et les paiements répétitifs suspects."

---

## [SLIDE 10 - Neo4j - Analyse relationnelle] (45 secondes)

"L'intégration de Neo4j repose sur un principe clé : une transaction isolée peut sembler normale, mais son réseau de relations peut révéler une anomalie.

La base de données graphe permet de détecter des schémas de fraude que l'analyse transactionnelle classique ne peut pas voir.

Par exemple, un réseau suspect peut se présenter comme une chaîne de transactions entre plusieurs comptes qui, individuellement, semblent normaux, mais collectivement forment un réseau de fraude organisée.

Les nœuds du graphe représentent les comptes, transactions et alertes, avec des relations comme SENT, RECEIVED_BY et FLAGS.

Cette approche permet de détecter les réseaux de fraude organisée, les paiements circulaires, la collusion entre comptes et les comptes mules (money mules)."

---

## [SLIDE 11 - Module Reporting] (45 secondes)

"J'ai également développé un module reporting complet avec des analytiques avancées.

Le tableau de bord dynamique offre :
- La distribution des transactions par niveau de risque
- L'évolution temporelle des alertes
- Le top 10 des comptes suspects
- L'analyse géographique des transactions

Les types de graphiques incluent des histogrammes de distribution, des courbes d'évolution, des graphiques circulaires et des heatmaps géographiques.

Les fonctionnalités d'export permettent de générer des rapports en CSV pour les données brutes, en PDF pour des rapports formatés professionnellement, et en synthèse pour un résumé exécutif en une page."

---

## [SLIDE 12 - Export & Rapports] (40 secondes)

"Le module d'export offre trois formats complets.

L'export CSV permet d'exporter les données brutes, compatibles avec Excel et Google Sheets, avec possibilité de traitement batch.

L'export PDF génère des rapports formatés professionnellement avec une mise en page automatique et des headers/footers personnalisables.

L'export synthèse produit un résumé exécutif en une page, avec les KPIs clés mis en avant, prêt pour une présentation au management.

Ces fonctionnalités répondent à des use cases concrets : rapports réglementaires, audits internes, analyse post-incident et reporting aux autorités."

---

## [SLIDE 13 - Module Trésorerie] (35 secondes)

"J'ai également intégré un module trésorerie pour la gestion financière intelligente.

Ce module permet de visualiser les flux de trésorerie avec les entrées et sorties, de générer des prévisions de trésorerie et de configurer des alertes de solde bas.

Les KPIs financiers incluent le solde actuel en temps réel, les variations journalières et les tendances sur 30, 60 et 90 jours.

Les fonctionnalités clés permettent le suivi des comptes multiples, le rapprochement automatique et des alertes personnalisables."

---

## [SLIDE 14 - Use Cases] (45 secondes)

"Pour rendre le système concret, j'ai implémenté plusieurs scénarios d'utilisation réels.

Le premier use case détecte la fraude structurée par fractionnement de gros montants avec transactions multiples vers le même bénéficiaire, déclenchant une alerte automatique avec blocage optionnel.

Le deuxième use case identifie les changements géographiques suspects avec vérification du device et de l'IP, attribuant un score de risque élevé si le pays n'est pas habituel.

Le troisième use case détecte les retraits cash importants avec vérification de l'historique utilisateur et alerte si hors habitudes.

Le quatrième use case surveille l'activité nocturne atypique entre 1h et 5h, avec un score de risque modéré et vérification supplémentaire recommandée."

---

## [SLIDE 15 - Sécurité & Intégration] (45 secondes)

"Pour garantir la robustesse du système, j'ai implémenté une sécurité JWT et une résilience opérationnelle.

L'authentification inter-services utilise JWT HS256 avec un secret partagé, des tokens internes de 30 minutes d'expiration et un secret FRAUD_INTERNAL_SECRET sécurisé.

Le retry exponentiel permet 3 tentatives maximum avec un délai initial de 0.5s, un backoff multiplicatif par 2 à chaque tentative et un délai maximum de 2s.

Le logging structuré en JSON avec request_id (UUID) assure une traçabilité cross-service, avec X-Request-ID dans les responses.

Des health checks et un monitoring actif des services sont configurés avec Docker HEALTHCHECK pour des alertes automatiques."

---

## [SLIDE 16 - Tests & Résultats] (55 secondes)

"Pour valider rigoureusement mon travail, j'ai développé 134 tests automatisés.

La répartition est la suivante : 28 tests pour Multi-Banking, 71 tests pour Fraud Detection, et 35 tests Frontend-Backend.

J'ai réussi à rendre opérationnels 3 formats principaux, avec 134 tests passés et un pipeline complet Multi-Banking vers Fraud Detection intégrant JWT, ML, règles, graphes et SHAP, avec un reporting complet fonctionnel.

Cependant, je reconnais certaines limites que j'assume honnêtement :
- PAIN.001 est partiellement intégré
- Les tests E2E réels ne sont pas couverts (tests avec mocks)
- Le retry/backoff est partiellement testé
- BankMatch est désactivé en attente de finalisation du contrat API

Cette transparence sur les limites montre mon souci de rigueur et d'honnêteté scientifique."

---

## [SLIDE 17 - Démonstration visuelle] (50 secondes)

"Pour conclure sur la partie technique, voici une démonstration visuelle du système.

La première capture montre l'interface Multi-Banking avec l'import et le parsing multi-format, avec une validation en temps réel et un feedback utilisateur.

La deuxième capture présente le dashboard Fraud Detection avec le scoring hybride intelligent et l'analyse SHAP pour l'explicabilité.

La troisième capture illustre le graphe Neo4j avec la visualisation des réseaux relationnels et la détection de patterns de fraude complexes.

La quatrième capture montre le module Reporting avec les tableaux de bord, les graphiques dynamiques et l'export multi-format CSV/PDF/Synthèse."

---

## [SLIDE 18 - Bilan & Perspectives] (40 secondes)

"Ce stage m'a permis d'acquérir de nombreuses compétences techniques : Python/FastAPI, le parsing multi-format, l'intégration ML avec XGBoost et SHAP, les tests automatisés, l'authentification JWT, Neo4j, l'architecture microservices, et le reporting & analytics avancés.

Sur le plan méthodologique, j'ai développé mon autonomie, l'interopérabilité entre services, une documentation technique rigoureuse, le design thinking et une approche agile.

Les perspectives d'évolution incluent la sécurisation JWT avec RS256 pour la production, un CI/CD automatisé avec GitHub Actions, des tests E2E avec services réels, la finalisation de l'intégration BankMatch, une configuration monitoring complète avec Prometheus/Grafana, l'extension du module trésorerie et l'intégration de machine learning avancé avec deep learning."

---

## [SLIDE 19 - Remerciements] (20 secondes)

"Je tiens à remercier profondément mon encadrant professionnel Hedi ZOUARI pour sa guidance technique et son mentorat précieux tout au long de ce stage.

Je remercie également l'équipe technique d'ELITECOM pour son accueil chaleureux, sa disponibilité, son partage d'expertise et sa collaboration.

Je remercie l'ENSI pour ses enseignements de qualité et sa formation rigoureuse et professionnelle.

Enfin, je remercie ma famille et mes proches pour leur soutien continu, leurs encouragements, leur confiance et leur motivation."

---

## [SLIDE 20 - Questions & Réponses]

"Je suis maintenant à votre disposition pour répondre à vos questions. Merci de votre attention."

---

# 💡 CONSEILS POUR LA PRÉSENTATION

## Points clés à souligner oralement

- **"From scratch"** : Insistez sur le développement complet from zéro
- **"134 tests"** : Mettez en avant la validation rigoureuse
- **"Approche hybride"** : Expliquez la combinaison règles + ML + graphe
- **"Explicabilité SHAP"** : Insistez sur la transparence (pas de boîte noire)
- **"Limites assumées"** : Soyez honnête sur ce qui n'est pas encore fait

## Gestion du temps

- Parlez lentement et articulez
- Faites des pauses entre les sections
- Regardez le jury, pas seulement l'écran
- Préparez des transitions fluides entre slides

## Réponses aux questions anticipées

1. **"Qu'avez-vous vraiment fait ?"**  
   → Réponse : Slide 5 détaillée - distinction claire développement vs intégration

2. **"Pourquoi Float vs Decimal pour les montants ?"**  
   → Réponse : Compatibilité ML, tolérance ±0.02 EUR gère les erreurs d'arrondi

3. **"Pourquoi HS256 vs RS256 pour JWT ?"**  
   → Réponse : Simplicité développement, RS256 recommandé en production

4. **"Pourquoi intégration BankMatch désactivée ?"**  
   → Réponse : Contrat API en cours de finalisation

5. **"Comment gérer la montée en charge ?"**  
   → Réponse : Docker Compose prêt, scaling horizontal possible

6. **"Quelles sont les fonctionnalités de reporting ?"**  
   → Réponse : Analytics avancées, export CSV/PDF/synthèse, KPIs en temps réel

7. **"Comment le module trésorerie s'intègre-t-il ?"**  
   → Réponse : Dashboard dédié avec flux de trésorerie et prévisions

8. **"Quels use cases sont couverts ?"**  
   → Réponse : Détection fraude structurée, changement géographique, retrait cash, activité nocturne

---

## Synchronisation avec les documents

Ce pitch oral est **complètement synchronisé** avec :
- ✅ Présentation Canva V4 (PLAN_PRESENTATION_CANVA_V4_AMELIORE.md)
- ✅ Rapport LaTeX (rapport_projet.tex)
- ✅ Documentation technique (ANALYSE_TECHNIQUE_COMPLETE.md)
- ✅ README du projet

---

**Bon courage pour votre soutenance ! 🚀**
