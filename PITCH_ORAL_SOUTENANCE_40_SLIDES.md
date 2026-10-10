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

## [SLIDE 2 - Contexte : L'entreprise] (25 secondes)

"ELITECOM est une entreprise spécialisée dans les solutions numériques pour le secteur financier, avec une expertise en intelligence artificielle et cybersécurité.

Le projet sur lequel j'ai travaillé s'appelle **BankMatch** : une plateforme SaaS d'intelligence financière qui vise à automatiser le rapprochement bancaire intelligent.

Comme vous pouvez le voir sur le dashboard, cette plateforme offre une vue d'ensemble complète des opérations financières avec des capacités d'analyse avancées."

---

## [SLIDE 3 - Contexte : Mon périmètre] (20 secondes)

"Mon périmètre de travail s'est concentré sur le développement from scratch de **deux modules clés** en 8 semaines de développement intensif.

Ma mission était d'intégrer le machine learning et l'analyse relationnelle, en passant de la conception à la mise en production."

---

## [SLIDE 4 - Problématique : Le problème] (30 secondes)

"Le défi technique majeur que j'ai dû résoudre est celui de **l'hétérogénéité des formats bancaires**.

Les banques utilisent des formats très disparates : CSV, CAMT.053, MT940, PAIN.001... avec des structures différentes pour les mêmes données bancaires.

Cela créait un chaos informatique : traitement manuel complexe, risque d'erreurs, perte de temps et incohérences potentielles."

---

## [SLIDE 5 - Problématique : La solution] (25 secondes)

"Ma solution a été de développer un **moteur de normalisation** vers un schéma pivot unique standardisé.

J'ai implémenté un parsing multi-format automatisé et intelligent, avec une validation stricte et une analyse de risque en temps réel, assurant une traçabilité complète et la détection d'anomalies."

---

## [SLIDE 6 - Architecture microservices] (45 secondes)

"J'ai conçu une architecture microservices avec un périmètre de développement bien défini.

Pour le **service Multi-Banking (port 8010)**, j'ai développé from scratch :
- Le parsing multi-format pour CSV, CAMT.053, MT940 et partiellement PAIN.001
- La normalisation vers le schéma PivotTransaction
- La validation avec détection de doublons
- Une API FastAPI complète

Pour le **service Fraud Detection (port 8005)**, j'ai réalisé l'intégration et l'extension :
- L'intégration des modèles ML existants
- Le développement d'un Rules Engine avec 9+ règles métier
- L'implémentation de l'authentification JWT et du retry exponentiel
- L'intégration de SHAP pour l'explicabilité et de Neo4j pour l'analyse relationnelle

Le frontend Angular (port 4200) était hors de mon périmètre de développement."

---

## [SLIDE 7 - Ma contribution : Multi-Banking] (30 secondes)

"Sur le module **Multi-Banking**, que j'ai développé from scratch :
- J'ai implémenté les parsers CSV, CAMT.053 et MT940
- J'ai réalisé l'intégration partielle du parser PAIN.001
- J'ai créé la normalisation PivotTransaction
- J'ai développé la validation avec détection de doublons via hash SHA-256
- J'ai construit l'API Multi-Banking FastAPI complète
- J'ai écrit 28 tests unitaires qui passent tous"

---

## [SLIDE 8 - Ma contribution : Fraud Detection] (30 secondes)

"Sur le module **Fraud Detection**, en intégration et extension :
- J'ai créé le service Fraud Detection FastAPI
- J'ai intégré les modèles ML existants
- J'ai développé le Rules Engine avec 9+ règles métier
- J'ai intégré SHAP pour l'explicabilité
- J'ai implémenté JWT et le retry exponentiel
- J'ai écrit 71 tests unitaires qui passent tous"

---

## [SLIDE 9 - Résultats chiffrés] (25 secondes)

"Au total, j'ai réalisé **134 tests automatisés validés**, livrant 2 modules fonctionnels avec un pipeline complet opérationnel supportant 4 formats bancaires.

La répartition est la suivante : 28 tests pour Multi-Banking, 71 tests pour Fraud Detection, et 35 tests Frontend-Backend."

---

## [SLIDE 10 - Multi-Banking : Formats supportés] (35 secondes)

"Le cœur du module Multi-Banking est le parsing intelligent multi-format.

J'ai développé des parsers opérationnels pour trois formats principaux : CSV, CAMT.053 et MT940, avec une intégration partielle pour PAIN.001.

Toutes les transactions sont normalisées vers un schéma PivotTransaction unique qui contient : l'IBAN du compte, la date de valeur, le montant, la devise, la référence, le format source, et les soldes avant et après."

---

## [SLIDE 11 - Multi-Banking : Traçabilité] (30 secondes)

"Pour garantir la traçabilité, j'ai implémenté un hash SHA-256 pour chaque transaction, permettant une déduplication intra-batch et inter-fichiers avec une tolérance de ±0.02€ pour gérer les arrondis bancaires.

J'ai également corrigé un bug technique important sur le parser MT940 : la regex `\w` qui perdait le premier chiffre a été remplacée par `[A-Za-z]` pour une extraction correcte des données."

---

## [SLIDE 12 - Validation : 4 niveaux] (30 secondes)

"La validation se fait en cascade sur 4 niveaux : IBAN, date, montant et doublon.

Les contrôles implémentés vérifient :
- La présence obligatoire d'un IBAN au format SEPA
- La validité de la date au format ISO
- La présence d'un montant non nul
- La détection de doublons exacts
- La vérification de l'historique avec tolérance

Cette validation rigoureuse garantit la qualité des données avant leur transmission au module de détection de fraude."

---

## [SLIDE 13 - Fraud Detection : Approche hybride] (40 secondes)

"Pour la détection de fraude, j'ai adopté une approche hybride intelligente combinant trois piliers.

Le premier pilier concerne les **composants ML** que j'ai intégrés :
- XGBoost calibré pour la classification
- Random Forest comme benchmark
- Isolation Forest pour la détection d'anomalies
- SHAP pour l'explicabilité des décisions

Le deuxième pilier est le **Rules Engine** que j'ai développé, avec 9+ règles métier et un scoring pondéré pour indicateurs comportementaux dynamiques.

Le troisième pilier est **Neo4j**, intégré pour l'analyse relationnelle des transactions et la détection de réseaux de fraude complexes."

---

## [SLIDE 14 - Rules Engine : Règles métier] (35 secondes)

"Le Rules Engine que j'ai développé implémente des règles métier avec des poids de risque.

Les règles les plus critiques, avec un poids de 100, incluent le seuil réglementaire (>10 000€) et les mots-clés sensibles.

Les règles à haut risque (poids 80-90) détectent le fractionnement suspect, les changements de géolocalisation, les retraits cash importants et les changements de device.

Les règles à risque moyen (poids 60-75) identifient les montants anormaux et exceptionnels, les paiements répétitifs et la vélocité anormale."

---

## [SLIDE 15 - Rules Engine : Indicateurs] (20 secondes)

"J'ai également développé des indicateurs comportementaux dynamiques comme les comptes dormants, les nouveaux IBAN bénéficiaires et les paiements répétitifs suspects.

Ces indicateurs permettent de détecter des patterns de comportement qui pourraient indiquer une activité frauduleuse."

---

## [SLIDE 16 - Neo4j : Analyse relationnelle] (35 secondes)

"L'intégration de Neo4j repose sur un principe clé : une transaction isolée peut sembler normale, mais son réseau de relations peut révéler une anomalie.

La base de données graphe permet de détecter des schémas de fraude que l'analyse transactionnelle classique ne peut pas voir.

Cette approche permet de détecter les réseaux de fraude organisée, les paiements circulaires, la collusion entre comptes et les comptes mules (money mules)."

---

## [SLIDE 17 - Module Reporting : Capacités] (30 secondes)

"J'ai également développé un module reporting complet avec des analytiques avancées.

Le tableau de bord dynamique offre la distribution des transactions par niveau de risque, l'évolution temporelle des alertes, le top 10 des comptes suspects et l'analyse géographique des transactions.

Les types de graphiques incluent des histogrammes de distribution, des courbes d'évolution, des graphiques circulaires et des heatmaps géographiques."

---

## [SLIDE 18 - Module Reporting : Export] (30 secondes)

"Le module d'export offre trois formats complets.

L'export CSV permet d'exporter les données brutes, compatibles avec Excel et Google Sheets.

L'export PDF génère des rapports formatés professionnellement avec une mise en page automatique.

L'export synthèse produit un résumé exécutif en une page, avec les KPIs clés mis en avant, prêt pour une présentation au management."

---

## [SLIDE 19 - Module Reporting : API] (20 secondes)

"J'ai implémenté plusieurs endpoints API pour le module reporting : rapports complets, export PDF, export CSV, breakdown des catégories et séries temporelles.

Ces endpoints permettent une intégration facile avec d'autres systèmes et automatisent la génération de rapports."

---

## [SLIDE 20 - Module Trésorerie : Introduction] (25 secondes)

"Le module trésorerie a été développé en collaboration avec l'équipe technique.

Mes collègues ont travaillé sur l'interface frontend et les visualisations, ainsi que sur l'intégration avec le dashboard principal.

Ce module permet une gestion financière intelligente intégrée à la plateforme."

---

## [SLIDE 21 - Module Trésorerie : Flux] (25 secondes)

"Le module trésorerie offre des fonctionnalités de visualisation des entrées et sorties, des prévisions de trésorerie et des alertes de solde bas.

Ces capacités permettent aux utilisateurs de suivre leur trésorerie en temps réel et d'anticiper les besoins de financement."

---

## [SLIDE 22 - Module Trésorerie : KPIs] (20 secondes)

"Les indicateurs clés incluent le solde actuel en temps réel, les variations journalières et les tendances sur 30, 60 et 90 jours.

Ces KPIs permettent une vision synthétique de la santé financière et des tendances à moyen terme."

---

## [SLIDE 23 - Scénarios de détection : Introduction] (15 secondes)

"Je vais maintenant vous présenter quelques scénarios de détection illustratifs.

Ces scénarios sont détectés automatiquement par le Rules Engine. Ce ne sont pas des modules séparés, mais des capacités intégrées du système."

---

## [SLIDE 24 - Scénario 1 : Fraude structurée] (25 secondes)

"Le premier scénario détecte la fraude structurée par fractionnement de gros montants avec transactions multiples vers le même bénéficiaire.

Cela déclenche une alerte automatique avec un blocage optionnel, basé sur la règle FRACTIONNEMENT_SUSPECT du Rules Engine."

---

## [SLIDE 25 - Scénario 2 : Changement géographique] (25 secondes)

"Le deuxième scénario identifie les changements géographiques suspects avec vérification du device et de l'IP.

Si le pays n'est pas habituel pour l'utilisateur, un score de risque élevé est attribué, basé sur la règle CHANGEMENT_GEOLOC."

---

## [SLIDE 26 - Scénario 3 : Retrait cash] (25 secondes)

"Le troisième scénario détecte les retraits cash importants avec vérification de l'historique utilisateur.

Si le montant dépasse un seuil configurable et est hors des habitudes de l'utilisateur, une alerte est déclenchée via la règle RETRAIT_CASH_IMPORTANT."

---

## [SLIDE 27 - Scénario 4 : Activité nocturne] (25 secondes)

"Le quatrième scénario surveille l'activité nocturne atypique entre 1h et 5h.

Un score de risque modéré est attribué et une vérification supplémentaire est recommandée, basée sur la règle HORAIRE_ATYPIQUE."

---

## [SLIDE 28 - Sécurité : Authentification] (30 secondes)

"Pour garantir la robustesse du système, j'ai implémenté une sécurité JWT et une résilience opérationnelle.

L'authentification inter-services utilise JWT HS256 avec un secret partagé, des tokens internes de 30 minutes d'expiration et un secret FRAUD_INTERNAL_SECRET sécurisé."

---

## [SLIDE 29 - Sécurité : Retry exponentiel] (25 secondes)

"Le retry exponentiel permet 3 tentatives maximum avec un délai initial de 0.5s, un backoff multiplicatif par 2 à chaque tentative et un délai maximum de 2s.

Cela assure la résilience du système en cas de défaillance temporaire d'un service."

---

## [SLIDE 30 - Sécurité : Logging] (20 secondes)

"Le logging structuré en JSON avec request_id (UUID) assure une traçabilité cross-service, avec X-Request-ID dans les responses.

Cela permet de suivre une requête à travers tous les services pour le debugging et l'audit."

---

## [SLIDE 31 - Sécurité : Monitoring] (20 secondes)

"Des health checks et un monitoring actif des services sont configurés avec Docker HEALTHCHECK pour des alertes automatiques.

Cela permet de détecter rapidement les problèmes et d'assurer la disponibilité du système."

---

## [SLIDE 32 - Tests : Répartition] (25 secondes)

"Pour valider rigoureusement mon travail, j'ai développé 134 tests automatisés.

La répartition est la suivante : 28 tests pour Multi-Banking, 71 tests pour Fraud Detection, et 35 tests Frontend-Backend."

---

## [SLIDE 33 - Tests : Réalisé] (25 secondes)

"J'ai réussi à rendre opérationnels 3 formats principaux, avec 134 tests passés et un pipeline complet Multi-Banking vers Fraud Detection intégrant JWT, ML, règles, graphes et SHAP, avec un reporting complet fonctionnel."

---

## [SLIDE 34 - Tests : Limites] (25 secondes)

"Cependant, je reconnais certaines limites que j'assume honnêtement :
- PAIN.001 est partiellement intégré
- Les tests E2E réels ne sont pas couverts (tests avec mocks)
- Le retry/backoff est partiellement testé
- BankMatch est désactivé en attente de finalisation du contrat API

Cette transparence sur les limites montre mon souci de rigueur et d'honnêteté scientifique."

---

## [SLIDE 35 - Démonstration : Multi-Banking] (15 secondes)

"Voici une démonstration de l'interface Multi-Banking avec l'import et le parsing multi-format, avec une validation en temps réel et un feedback utilisateur."

---

## [SLIDE 36 - Démonstration : Fraud Detection] (15 secondes)

"Cette capture présente le dashboard Fraud Detection avec le scoring hybride intelligent et l'analyse SHAP pour l'explicabilité des décisions."

---

## [SLIDE 37 - Démonstration : Neo4j] (15 secondes)

"Cette illustration montre le graphe Neo4j avec la visualisation des réseaux relationnels et la détection de patterns de fraude complexes."

---

## [SLIDE 38 - Démonstration : Reporting] (15 secondes)

"Enfin, cette capture illustre le module Reporting avec les tableaux de bord, les graphiques dynamiques et l'export multi-format CSV/PDF/Synthèse."

---

## [SLIDE 39 - Compétences acquises] (30 secondes)

"Ce stage m'a permis d'acquérir de nombreuses compétences techniques :

En backend : Python, FastAPI, Docker, architecture microservices et authentification JWT.

En machine learning : XGBoost, Isolation Forest, SHAP pour l'explicabilité et Neo4j pour les bases de données graphe.

En DevOps : Docker Compose, testing avec pytest et logging structuré."

---

## [SLIDE 40 - Bilan & Perspectives] (30 secondes)

"Pour conclure, les réussites de ce stage incluent 2 modules fonctionnels, 134 tests automatisés et une architecture microservices robuste.

Les pistes d'évolution futures incluent la complétion de PAIN.001, des tests E2E réels, l'intégration BankMatch complète et des améliorations de sécurité avec RS256.

Je tiens à remercier profondément mon encadrant Hedi ZOUARI et toute l'équipe ELITECOM pour leur accompagnement.

Je suis maintenant à votre disposition pour répondre à vos questions. Merci de votre attention."

---

# 💡 CONSEILS POUR LA PRÉSENTATION

## Points clés à souligner oralement

- **"From scratch"** : Insistez sur le développement complet from zéro (slides 7-8)
- **"134 tests"** : Mettez en avant la validation rigoureuse (slides 9, 32-34)
- **"Approche hybride"** : Expliquez la combinaison règles + ML + graphe (slide 13)
- **"Explicabilité SHAP"** : Insistez sur la transparence (slide 13)
- **"Limites assumées"** : Soyez honnête sur ce qui n'est pas encore fait (slide 34)
- **"Travail collaboratif"** : Mentionnez clairement le travail de l'équipe pour la trésorerie (slides 20-22)
- **"Capacités du système"** : Clarifiez que les scénarios ne sont pas des modules séparés (slide 23)

## Gestion du temps

- Total estimé : 12-15 minutes pour 40 slides
- Temps moyen par slide : 18-22 secondes
- Parlez lentement et articulez
- Faites des pauses entre les sections
- Regardez le jury, pas seulement l'écran
- Préparez des transitions fluides entre slides

## Sections clés à bien préparer

1. **Slides 4-5** : Problématique (contrasterez bien problème vs solution)
2. **Slides 6-9** : Architecture et contribution (montrez votre périmètre clairement)
3. **Slides 13-16** : Approche hybride (expliquez les 3 piliers)
4. **Slides 20-22** : Trésorerie (soyez honnête sur le travail collaboratif)
5. **Slides 23-27** : Scénarios (clarifiez que ce sont des capacités du Rules Engine)
6. **Slides 32-34** : Tests (soyez transparent sur les limites)
7. **Slides 35-38** : Démonstrations (pointez rapidement les éléments clés)

## Réponses aux questions anticipées

1. **"Qu'avez-vous vraiment fait ?"**  
   → Réponse : Slides 7-9 détaillées - distinction claire développement vs intégration

2. **"Pourquoi Float vs Decimal pour les montants ?"**  
   → Réponse : Compatibilité ML, tolérance ±0.02 EUR gère les erreurs d'arrondi

3. **"Pourquoi HS256 vs RS256 pour JWT ?"**  
   → Réponse : Simplicité développement, RS256 recommandé en production (slide 40)

4. **"Pourquoi intégration BankMatch désactivée ?"**  
   → Réponse : Contrat API en cours de finalisation (slide 34)

5. **"Comment gérer la montée en charge ?"**  
   → Réponse : Docker Compose prêt, scaling horizontal possible

6. **"Quelles sont les fonctionnalités de reporting ?"**  
   → Réponse : Slides 17-19 - Analytics avancées, export CSV/PDF/synthèse, KPIs en temps réel

7. **"Comment le module trésorerie s'intègre-t-il ?"**  
   → Réponse : Slides 20-22 - Travail collaboratif avec l'équipe, dashboard dédié

8. **"Quels scénarios sont couverts ?"**  
   → Réponse : Slides 23-27 - Capacités du Rules Engine, pas des modules séparés

9. **"Quel est votre rôle dans la trésorerie ?"**  
   → Réponse : Slide 20 - Module développé en collaboration, équipe sur frontend

---

## Synchronisation avec les documents

Ce pitch oral est **complètement synchronisé** avec :
- ✅ Présentation Canva Finale (PROMPT_FINAL_PRESENTATION_CANVA.md) - 40 slides
- ✅ Rapport LaTeX (rapport_projet.tex)
- ✅ Documentation technique (ANALYSE_TECHNIQUE_COMPLETE.md)
- ✅ README du projet

---

**Bon courage pour votre soutenance ! 🚀**
