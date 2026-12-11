# QUESTIONS PROBABLES DU JURY - SOUTENANCE BANKMATCH
## Oussema NEHDI - Stage d'été 2026 - ELITECOM
**Document de préparation à la soutenance**

---

## TABLE DES MATIÈRES

1. [Questions sur votre contribution réelle](#1-questions-sur-votre-contribution-réelle)
2. [Questions techniques sur l'architecture](#2-questions-techniques-sur-larchitecture)
3. [Questions sur Multi-Banking](#3-questions-sur-multi-banking)
4. [Questions sur Fraud Detection](#4-questions-sur-fraud-detection)
5. [Questions sur la sécurité et la résilience](#5-questions-sur-la-sécurité-et-la-résilience)
6. [Questions sur les tests et la qualité](#6-questions-sur-les-tests-et-la-qualité)
7. [Questions sur l'intégration et le déploiement](#7-questions-sur-lintégration-et-le-déploiement)
8. [Questions sur le rapport de stage](#8-questions-sur-le-rapport-de-stage)
9. [Questions non techniques / méthodologie](#9-questions-non-techniques--méthodologie)
10. [Questions sur le contexte métier](#10-questions-sur-le-contexte-métier)
11. [Questions pièges / difficiles](#11-questions-pièges--difficiles)
12. [Questions sur la démonstration](#12-questions-sur-la-démonstration)
13. [Questions d'ouverture et perspectives](#13-questions-douverture-et-perspectives)

---

## 1. QUESTIONS SUR VOTRE CONTRIBUTION RÉELLE

### Q1. Qu'avez-vous réellement fait ? Qu'est-ce qui existait déjà ?
**Réponse** :
- **Multi-Banking** : tout développé de zéro - parsers (CSV, CAMT.053, MT940, PAIN.001 partiel), normalisation vers PivotTransaction, validation en 4 niveaux, détection de doublons, API FastAPI, tests unitaires et d'intégration.
- **Fraud Detection** : service FastAPI développé de zéro, Rules Engine (13 règles principales + 3 règles de lot), fusion des scores, authentification JWT, retry avec backoff exponentiel, tests.
- **Modèles ML** : XGBoost, Random Forest, Isolation Forest et SHAP existaient avant mon stage. Je les ai intégrés, compris et raccordés au pipeline de prétraitement. Je ne revendique PAS leur entraînement.
- **Autres modules** : Trésorerie, Reporting, AI Copilot et le moteur de matching BankMatch sont développés par l'équipe, pas par moi.

### Q2. Quelle est la différence entre ce que vous avez développé et ce que vous avez étudié ?
**Réponse** :
- **Développé de zéro** : Multi-Banking complet, Rules Engine, service Fraud Detection, fusion des scores, authentification JWT, retry.
- **Étudié et intégré** : XGBoost, Random Forest, Isolation Forest, SHAP (modèles préexistants).
- **Étudié mais non implémenté complètement** : Neo4j (optionnel, se désactive sans bloquer), PAIN.001 (intégration partielle car c'est un ordre de paiement, pas un relevé).

### Q3. Qui a entraîné les modèles, et sur quelles données ?
**Réponse** :
- Les modèles existaient avant mon stage (rapport §8.3).
- XGBoost calibré entraîné sur PaySim (simulateur de transactions synthétiques).
- Random Forest sur 10 000 échantillons synthétiques.
- Ce sont des données synthétiques, pas de vraies transactions bancaires. C'est une limite : les modèles ne sont pas validés sur des données réelles.
- Avant de citer une métrique de performance (AUC-PR), je vérifierais dans model_metadata.pkl - le rapport indique que ces métriques ne sont pas documentées.

### Q4. Pourquoi avoir dit "développé de zéro" pour Multi-Banking alors que les formats bancaires existaient ?
**Réponse** :
- Multi-Banking (le module, les parsers, l'API, la validation) : développé de zéro par moi.
- Les formats bancaires (CSV, CAMT.053, MT940, PAIN.001) : ce sont des standards internationaux (ISO 20022, SWIFT), ils existaient avant moi.
- J'ai développé les parsers pour lire ces formats et les transformer vers mon schéma pivot.
- La phrase est exacte : j'ai développé le module de zéro, pas les standards.

### Q5. Quel pourcentage du code avez-vous écrit personnellement ?
**Réponse** :
- Multi-Banking : ~100% du code (parsers, validation, API, tests).
- Fraud Detection : ~80% du code (service, Rules Engine, fusion, authentification, retry). Les modèles ML et SHAP représentent ~20% du code mais existaient déjà.
- Je ne peux pas donner un pourcentage exact sans outil d'analyse, mais ma contribution est majoritaire sur mes deux modules.

### Q6. Avez-vous travaillé seul ou en équipe ?
**Réponse** :
- J'ai travaillé en autonomie sur mes deux modules (Multi-Banking et Fraud Detection).
- L'équipe développait les autres modules (Reporting, AI Copilot, Trésorerie, BankMatch).
- Nous avions des points réguliers avec mon encadrant Hedi Zouari pour aligner les contrats d'API et les décisions d'architecture.
- L'intégration complète avec BankMatch est en attente de finalisation par l'équipe.

### Q7. Comment avez-vous partagé votre travail avec l'équipe ?
**Réponse** :
- Git pour le versioning (commits réguliers).
- `ARCHITECTURE_DECISIONS.md` pour documenter les décisions techniques.
- `INTEGRATION.md` pour les contrats d'API.
- Points réguliers avec l'encadrant pour présenter l'avancement.
- Le code est dans un dépôt partagé accessible à l'équipe.

---

## 2. QUESTIONS TECHNIQUES SUR L'ARCHITECTURE

### Q8. Pourquoi une architecture microservices ?
**Réponse** :
- Découplage : chaque module a une responsabilité claire (Multi-Banking, Fraud Detection, Reporting, etc.).
- Scalabilité : chaque service peut être scalé indépendamment selon la charge.
- Maintenabilité : plus facile de faire évoluer un module sans impacter les autres.
- Résilience : si un service tombe, les autres peuvent continuer de fonctionner (dégradation gracieuse).
- Cohérent avec l'architecture globale de BankMatch définie par l'équipe.

### Q9. Pourquoi avoir choisi FastAPI ?
**Réponse** :
- FastAPI offre une validation automatique avec Pydantic, une documentation Swagger intégrée, et est basé sur des standards async (ASGI).
- Idéal pour des APIs REST avec des performances élevées.
- Cohérent avec l'écosystème Python pour le ML et le parsing.
- Support natif des types Python, ce qui améliore la qualité du code.
- Facilite le développement rapide avec auto-documentation.

### Q10. Pourquoi Angular pour le frontend ?
**Réponse** :
- Angular n'est pas de mon ressort, c'est le choix de l'équipe pour l'architecture globale de BankMatch.
- C'est cohérent avec une architecture d'entreprise pour des applications SaaS complexes.
- Mon travail se concentre sur les backend, mais je consomme les DTO TypeScript définis par l'équipe frontend.

### Q11. Pourquoi une base de données hybride (Supabase + Neo4j) ?
**Réponse** :
- **Supabase (PostgreSQL)** : pour la persistance transactionnelle des alertes et des transactions. Base relationnelle classique, ACID, idéale pour les données structurées.
- **Neo4j** : base de données de graphes native, indispensable pour l'analyse relationnelle (comptes mules, paiements circulaires, collusion).
- Neo4j est optionnel : le système fonctionne sans, mais l'analyse par graphe se désactive.
- Chaque base est adaptée à son cas d'usage : relationnel vs graphe.

### Q12. Pourquoi Docker pour le déploiement ?
**Réponse** :
- Containerisation pour garantir l'isolation des services.
- Facilite le déploiement cohérent entre dev, test et prod.
- Permet la scalabilité horizontale (multi-instances).
- Les health checks Docker permettent le monitoring de la santé des conteneurs.
- Standard industriel pour les microservices.

### Q13. Comment les services communiquent-ils ?
**Réponse** :
- Communication via API REST HTTP/HTTPS.
- Authentification JWT HS256 entre services.
- Asynchrone avec FastAPI/Uvicorn (ASGI).
- Logs JSON avec request_id pour tracer les requêtes entre services.
- Retry avec backoff exponentiel en cas d'échec.

### Q14. Pourquoi asynchrone (async/await) ?
**Réponse** :
- FastAPI est basé sur ASGI, qui supporte l'asynchrone nativement.
- Permet de gérer plusieurs requêtes concurrentes sans bloquer.
- Idéal pour les I/O bound operations (appels API, accès base de données).
- Meilleure performance pour les services backend.

### Q15. Comment gérez-vous la configuration ?
**Réponse** :
- Variables d'environnement (.env non commité).
- Configuration centralisée dans des fichiers de config.
- Seuils de règles configurables à chaud depuis le dashboard.
- Flags pour activer/désactiver des features (ex: BANKMATCH_INTEGRATION_ENABLED).

### Q16. Pourquoi Pydantic pour la validation ?
**Réponse** :
- Validation automatique des données entrantes/sortantes.
- Typage fort des modèles de données.
- Génération automatique de la documentation Swagger.
- Intégration native avec FastAPI.
- Réduit le code boilerplate de validation.

---

## 3. QUESTIONS SUR MULTI-BANKING

### Q17. Quels formats bancaires supportez-vous ?
**Réponse** :
- **CSV** : format générique, parser personnalisé.
- **CAMT.053** : format ISO 20022 XML pour les relevés bancaires, parser avec lxml.
- **MT940** : format SWIFT pour les relevés, parser par expressions régulières.
- **PAIN.001** : format ISO 20022 pour les ordres de paiement, intégration partielle (c'est un ordre, pas un relevé).

### Q18. Pourquoi PAIN.001 partiellement intégré ?
**Réponse** :
- PAIN.001 est un message d'ordre de paiement (Customer Credit Transfer Initiation), pas un relevé bancaire.
- Mon périmètre se concentre sur les relevés pour le rapprochement comptable.
- J'ai fait une intégration partielle pour les champs communs, mais je l'assume comme une limite.
- Une intégration complète nécessiterait de traiter les ordres de paiement différemment.

### Q19. Comment fonctionne la normalisation vers PivotTransaction ?
**Réponse** :
- Chaque parser extrait les données du format source.
- Transformation vers un schéma pivot unique : IBAN, date, montant, devise, référence, source.
- Pydantic valide la structure du PivotTransaction.
- Ce schéma pivot est consommé par Fraud Detection et les autres modules.

### Q20. Pourquoi avoir développé des parsers personnalisés plutôt que d'utiliser des bibliothèques existantes ?
**Réponse** :
- Les formats bancaires (MT940, CAMT.053) ont des spécifications complexes et des variantes selon les banques.
- Les bibliothèques existantes ne couvraient pas tous nos cas d'usage ou n'étaient pas adaptées à notre schéma pivot.
- Un parser personnalisé permet un contrôle total sur la transformation vers PivotTransaction et une meilleure maintenance.
- Permet d'adapter rapidement aux variantes spécifiques des banques.

### Q21. Comment fonctionne la validation en 4 niveaux ?
**Réponse** :
1. **IBAN présent** : vérifie que le champ IBAN n'est pas vide.
2. **Date valide** : vérifie que la date est au format correct et dans une plage raisonnable.
3. **Montant valide** : vérifie que le montant est un nombre positif/négatif valide.
4. **Doublon** : détecte les doublons exacts par SHA-256 et gère une tolérance de ±0.02.

### Q22. Comment détectez-vous les doublons ?
**Réponse** :
- **Doublons exacts** : empreinte SHA-256 de la ligne source, comparée dans le lot et l'historique.
- **Tolérance monétaire** : ±0.02 pour absorber les écarts d'arrondi entre sources.
- La tolérance est implémentée dans le validateur et couverte par 6 tests unitaires.
- Limite : en pratique, la détection par tolérance est limitée car basée sur le hash seul.

### Q23. Pourquoi une tolérance de ±0.02 ?
**Réponse** :
- Pour absorber les écarts d'arrondi entre différentes sources de données (banques, systèmes comptables).
- C'est une constante arbitraire que je reconnais comme une limite.
- En pratique, la détection de doublons exacts repose sur SHA-256 de la ligne source. La tolérance s'applique aux comparaisons de montants.
- Une meilleure approche serait de comparer IBAN, date, libellé et montant plutôt que le hash seul.

### Q24. Racontez-moi le bug MT940 en détail
**Réponse** :
- **Symptôme** : mon parseur MT940 renvoyait des montants faux, sans aucune erreur visible.
- **Investigation** : en remontant jusqu'à la ligne :61: du format MT940, j'ai trouvé la cause.
- **Cause racine** : mon expression régulière utilisait `\w` qui correspond à [A-Za-z0-9_]. Elle avalait le premier chiffre du montant.
- **Correction** : remplacer `\w` par `[A-Za-z]` pour ne capturer que les lettres.
- **Validation** : test de non-régression `test_mt940_parser.py` qui vérifie libellés et montants exacts.
- **Leçon** : sur un logiciel financier, c'est exactement le genre d'erreur silencieuse qu'il faut traquer.

### Q25. Pourquoi avoir utilisé des expressions régulières pour MT940 ?
**Réponse** :
- MT940 est un format texte structuré avec des positions fixes.
- Les expressions régulières sont adaptées pour extraire des champs dans ce type de format.
- Permet une grande flexibilité pour gérer les variantes entre banques.
- Rapide à mettre en œuvre et facile à maintenir avec des tests.

### Q26. Comment gérez-vous les erreurs de parsing ?
**Réponse** :
- Exceptions Python avec messages d'erreur contextuels.
- Codes HTTP appropriés (400 pour erreur client, 500 pour erreur serveur).
- Logs JSON avec request_id pour faciliter le diagnostic.
- Tests unitaires pour les cas d'erreur.

### Q27. Comment gérez-vous les fichiers volumineux ?
**Réponse** :
- Streaming : lecture ligne par ligne plutôt que chargement complet en mémoire.
- Traitement par lots (batch) pour ne pas surcharger le système.
- Pas encore testé sur des fichiers très volumineux - c'est une piste d'amélioration.

### Q28. Comment garantissez-vous la qualité des données parsées ?
**Réponse** :
- Validation en 4 niveaux (IBAN, date, montant, doublon).
- Tests unitaires pour chaque parser avec des cas réels.
- Validation Pydantic pour la structure PivotTransaction.
- Logs détaillés pour tracer les erreurs.

---

## 4. QUESTIONS SUR FRAUD DETECTION

### Q29. Pourquoi une approche hybride (règles + ML) ?
**Réponse** :
- Aucune technique seule ne suffit :
  - **Règles** : explicables, mais limitées aux scénarios connus.
  - **ML** : détecte des patterns complexes, mais opaque sans SHAP.
- L'approche hybride combine la lisibilité métier et la détection de motifs complexes.
- SHAP rend le ML explicable.
- Permet de détecter à la fois les scénarios connus (règles) et inconnus (ML).

### Q30. Combien de règles métier avez-vous implémentées ?
**Réponse** :
- 13 règles principales appliquées par transaction : mots-clés sensibles (LAB/FT), retrait cash important, montant anormal, paiements répétitifs, approche du seuil, horaire atypique, etc.
- 3 règles de lot appliquées sur un ensemble de transactions.
- Les seuils d'action sont configurables à chaud depuis le dashboard (REVIEW ≥ 40, BLOCKED ≥ 70).

### Q31. Quels types de fraude le système peut-il détecter ?
**Réponse** :
- Montants au-dessus du seuil réglementaire (10 000 EUR)
- Fractionnement suspect de montants
- Retrait cash important
- Horaire atypique (1h-5h)
- Vélocité anormale (trop de transactions en peu de temps)
- Mots-clés sensibles (LAB/FT, etc.)
- Paiements circulaires (via Neo4j)
- Comptes mules (via Neo4j)
- Collusion entre comptes (via Neo4j)

### Q32. Comment fonctionne le Rules Engine ?
**Réponse** :
- Pour chaque transaction, les 13 règles sont évaluées.
- Chaque règle a une sévérité (score).
- Les 3 règles de lot évaluent des patterns sur l'ensemble des transactions.
- Le score des règles est combiné avec le score ML via la formule de fusion.
- Les règles déclenchées sont retournées pour l'explication.

### Q33. Comment fonctionne la fusion des scores ?
**Réponse** :
- Formule : `score_final = 1 - (1 - score_ML) × (1 - sévérité_règle)`
- C'est un OU probabiliste : si le modèle OU une règle détecte un risque élevé, le score final le reflète.
- Le score ML combine XGBoost calibré, Isolation Forest (si présent) et les règles de lot.
- Concrètement : une règle grave peut relever un score que le modèle jugeait faible, et inversement le modèle peut alerter sans qu'aucune règle ne se déclenche.

### Q34. Pourquoi cette formule de fusion ?
**Réponse** :
- La formule `1 - (1 - a)(1 - b)` est l'opérateur OU probabiliste pour des événements indépendants.
- Elle permet de combiner des sources de risque différentes sans faire une simple moyenne.
- Une règle grave peut significativement augmenter le score final.
- Le modèle peut alerter même si aucune règle ne se déclenche (patterns complexes).
- C'est plus robuste qu'une moyenne pondérée.

### Q35. Quelles sont les 13 variables du modèle ?
**Réponse** :
Je reconstruis 13 features à partir des relevés bancaires :
1. Montant de la transaction
2. Solde du compte
3. Heure de la transaction
4. Jour de la semaine
5. Type de transaction
6. Fréquence des transactions
7. Montant moyen des transactions
8. Écart-type des montants
9. Délai depuis la dernière transaction
10. Nombre de transactions récentes
11. Ratio montant/solde
12. Indicateur de retrait cash
13. Présence de mots-clés sensibles

### Q36. Comment reconstruisez-vous ces variables à partir des relevés ?
**Réponse** :
- À partir du PivotTransaction (IBAN, date, montant, devise, référence, source).
- Calcul de features dérivées : heure, jour de la semaine, ratio, etc.
- Agrégations sur l'historique pour la fréquence, le montant moyen, etc.
- Ces features sont ensuite passées aux modèles ML.

### Q37. Pourquoi XGBoost ?
**Réponse** :
- XGBoost n'est pas de mon choix, le modèle existait déjà.
- C'est un algorithme de gradient boosting performant pour les données tabulaires.
- Gère bien les features numériques et catégorielles.
- Rapide et scalable.
- Bonnes performances sur les problèmes de classification.

### Q38. Pourquoi Isolation Forest ?
**Réponse** :
- Isolation Forest est un algorithme de détection d'anomalies non supervisé.
- Il détecte des outliers sans avoir besoin de labels.
- Complémentaire à XGBoost (supervisé) pour détecter des patterns inconnus.
- Optionnel dans le système : le service fonctionne sans.

### Q39. Pourquoi Random Forest comme benchmark ?
**Réponse** :
- Random Forest était disponible comme modèle de benchmark.
- Plus simple que XGBoost, sert de référence.
- Permet de comparer les performances entre modèles.
- Je ne l'ai pas entraîné, il existait déjà.

### Q40. Comment fonctionne SHAP ?
**Réponse** :
- SHAP (SHapley Additive exPlanations) est une méthode d'explicabilité des modèles ML.
- Pour chaque prédiction, il calcule la contribution de chaque feature.
- Je retourne les 3 features qui ont le plus pesé dans la décision.
- Permet à un analyste de comprendre pourquoi une alerte a été déclenchée.

### Q41. Comment expliquez-vous une décision à un analyste ?
**Réponse** :
- Deux niveaux d'explication :
  1. **Règles métier** : lisibles par un métier, avec leur sévérité (ex: "Montant > 10 000 EUR").
  2. **SHAP** : donne les 3 variables qui ont le plus pesé dans la décision du modèle (ex: "Montant élevé", "Horaire atypique", "Fréquence anormale").
- Un analyste ne reçoit pas un score opaque, il sait pourquoi l'alerte a été déclenchée.

### Q42. Pourquoi des seuils de 40 et 70 ?
**Réponse** :
- Ce sont des valeurs par défaut configurables depuis le dashboard.
- REVIEW ≥ 40 : alerte à examiner manuellement.
- BLOCKED ≥ 70 : alerte bloquante nécessitant une action immédiate.
- Elles devraient être réglées avec le métier sur des données réelles. Je ne les ai pas calibrées sur des données de production - c'est une limite.

### Q43. Pourquoi Neo4j est-il optionnel ?
**Réponse** :
- Neo4j est une base de données de graphes qui nécessite une infrastructure spécifique.
- L'analyse par graphe apporte une valeur ajoutée mais n'est pas critique pour le fonctionnement de base.
- Le système dégrade proprement sans Neo4j : l'analyse par graphe se désactive automatiquement.
- Permet de déployer le système sans cette dépendance.

### Q44. Que détecte l'analyse par graphe ?
**Réponse** :
- Paiements circulaires (A → B → C → A)
- Comptes mules (comptes intermédiaires pour blanchiment)
- Collusion entre comptes (groupes de comptes connectés)
- PageRank pour identifier les comptes centraux
- Détection de communautés pour identifier des réseaux

### Q45. Vos modèles utilisent-ils les soldes du bénéficiaire ?
**Réponse** :
- Non. Un relevé bancaire ne contient que le solde du compte lui-même, pas les soldes des comptes bénéficiaires.
- C'est une limite à signaler : pour détecter des comptes mules ou des schémas de blanchiment, il faudrait accéder aux soldes des bénéficiaires.
- Un réentraînement avec des données enrichies serait l'étape suivante.

### Q46. Comment gérez-vous le cold start (absence d'historique) ?
**Réponse** :
- Les règles métier fonctionnent même sans historique (seuils absolus).
- Le ML peut avoir des performances réduites sans historique suffisant.
- C'est une limite : le système est plus performant avec un historique de transactions.

---

## 5. QUESTIONS SUR LA SÉCURITÉ ET LA RÉSILIENCE

### Q47. Comment sécurisez-vous les échanges entre services ?
**Réponse** :
- Authentification JWT HS256 avec un secret partagé entre services.
- Le secret est stocké dans des variables d'environnement (pas en dur dans le code).
- Transmission HTTPS (en production).
- Chaque requête a un identifiant unique (request_id) pour tracer les logs.

### Q48. Pourquoi HS256 et pas RS256 ?
**Réponse** :
- HS256 repose sur un secret partagé (HMAC SHA-256). C'est simple à mettre en œuvre dans une architecture interne où les services sont dans le même réseau de confiance.
- RS256 (asymétrique avec clé publique/privée) serait mieux pour du multi-tenant en production, avec rotation des clés.
- C'est dans mes pistes d'amélioration : passer à RS256 avec rotation des clés.

### Q49. Vos jetons JWT expirent-ils ?
**Réponse** :
- **Jeton vers BankMatch** : expire après 30 minutes.
- **Jeton interne Multi-Banking ↔ Fraud Detection** : n'a PAS encore de date d'expiration.
- C'est une limite identifiée dans le rapport (§6.1.1) et c'est la première amélioration que je ferais.
- Si le jury insiste : c'est un angle mort de sécurité pour un environnement de production.

### Q50. Comment gérez-vous les secrets ?
**Réponse** :
- Secrets stockés dans des variables d'environnement (.env non commité).
- MAIS : au démarrage, MultiBanking affiche certaines variables sensibles dans les logs. C'est un problème identifié dans l'audit et à corriger avant la soutenance.
- En production, un vault (HashiCorp Vault ou AWS Secrets Manager) serait recommandé.

### Q51. Que se passe-t-il si Fraud Detection est indisponible ?
**Réponse** :
- Multi-Banking réessaie 3 fois avec un délai exponentiel : 0.5s, 1s, 2s.
- Les retry s'appliquent aux erreurs réseau et aux codes HTTP 502, 503, 504.
- Au-delà des 3 tentatives, l'erreur est renvoyée (HTTP 502) et l'upload est marqué en échec.
- Il n'y a pas encore de circuit breaker : je le recommande dans le rapport comme piste d'amélioration.

### Q52. Pourquoi pas de circuit breaker ?
**Réponse** :
- Le retry avec backoff exponentiel est une première étape vers la résilience.
- Un circuit breaker (pattern Hystrix) permettrait de désactiver temporairement un service en panne pour éviter de surcharger le système.
- C'est une piste d'amélioration identifiée dans le rapport (§7.9).

### Q53. Comment tracez-vous les requêtes entre services ?
**Réponse** :
- Chaque requête a un request_id unique.
- Logs JSON structurés avec request_id, timestamp, service, niveau de log.
- Permet de retracer le flux d'une requête à travers les services.
- Facilite le diagnostic des erreurs.

### Q54. Comment gérez-vous les injections SQL ou autres attaques ?
**Réponse** :
- Supabase utilise PostgreSQL avec des requêtes paramétrées via son client, ce qui protège contre les injections SQL.
- Pydantic valide les entrées API, donc les types sont contrôlés.
- Cependant, je n'ai pas fait de test de sécurité spécifique. C'est une piste d'amélioration pour la production.

### Q55. Validez-vous réellement les IBAN ?
**Réponse** :
- Aujourd'hui je vérifie uniquement leur présence (champ non vide).
- La validation complète par le calcul mod-97 (somme de contrôle) est dans mes pistes d'amélioration.
- C'est une limite à assumer.

### Q56. Comment gérez-vous la 2FA ?
**Réponse** :
- La 2FA est mentionnée dans les tests mais je ne l'ai pas implémentée moi-même.
- C'est un mécanisme de sécurité plus global de la plateforme BankMatch.
- Mon périmètre se concentre sur l'authentification inter-services (JWT).

### Q57. Comment gérez-vous le chiffrement des données ?
**Réponse** :
- Je n'ai pas implémenté de chiffrement spécifique.
- Supabase propose du chiffrement au repos.
- HTTPS pour les transmissions en production.
- C'est une piste d'amélioration pour une production sécurisée.

---

## 6. QUESTIONS SUR LES TESTS ET LA QUALITÉ

### Q58. 134 tests dans le rapport, 260 sur la diapo : lequel est vrai ?
**Réponse** :
- Les deux chiffres sont vrais, mais ils mesurent des choses différentes :
  - **134** : campagne de tests exécutée et documentée dans le rapport (28 Multi-Banking + 71 Fraud Detection + 35 frontend-backend).
  - **260** : nombre total de fonctions de test dans le dépôt aujourd'hui.
- Quelques tests d'intégration sont à réaligner (chemins d'URL périmés), je l'indique sur la diapo 33.
- Le rapport §7.4 documente la campagne de 134 tests exécutés en 278.42s, tous PASSED.

### Q59. Quelle est votre couverture de tests ?
**Réponse** :
- Je n'ai pas calculé la couverture de code en pourcentage.
- Les tests couvrent : parsers, validation, règles métier, fusion des scores, authentification, API, 2FA, persistance, moteur de graphe.
- Tableau 7.4 du rapport liste les propriétés validées par les tests.
- C'est une piste d'amélioration : calculer la couverture avec un outil comme coverage.py.

### Q60. Pourquoi pas de tests de bout en bout avec les vrais services ?
**Réponse** :
- Les tests d'intégration utilisent des mocks pour simuler le service Fraud Detection.
- Un scénario E2E complet nécessiterait les vrais services BankMatch, qui ne sont pas encore finalisés.
- C'est une limite identifiée dans le rapport (§7.6) : "aucun scénario end-to-end complet n'est couvert".
- Ma recommandation : finaliser l'intégration BankMatch et lancer des tests E2E avant mise en production.

### Q61. Pourquoi 4 tests d'intégration échouent-ils ?
**Réponse** :
- Ils échouent en 404 à cause de chemins de routes périmés.
- C'est un problème identifié dans l'audit technique.
- Soit je les corrige avant la soutenance, soit je l'assume comme une limite connue.
- Les tests unitaires passent tous.

### Q62. Quels outils de tests utilisez-vous ?
**Réponse** :
- **pytest** : framework de tests
- **respx** : simulation des appels HTTP pour les tests d'intégration
- **Pydantic** : validation et structuration des données
- Pas de linter (flake8, black) ni de formateur automatique configuré. C'est une piste d'amélioration.

### Q63. Comment structurez-vous vos tests ?
**Réponse** :
- Tests unitaires par fonctionnalité (parsers, validation, règles).
- Tests d'intégration avec mocks pour les appels inter-services.
- Fixtures pytest pour la réutilisation des données de test.
- Séparation des tests par module (Multi-Banking, Fraud Detection, Frontend-Backend).

### Q64. Comment testez-vous le parsing MT940 ?
**Réponse** :
- Test de non-régression `test_mt940_parser.py` avec des cas réels.
- Vérifie les libellés et montants exacts après correction du bug.
- Couvre les cas nominaux et les cas d'erreur.
- Tests sur la regex corrigée ([A-Za-z] au lieu de \w).

### Q65. Comment testez-vous la fusion des scores ?
**Réponse** :
- Tests unitaires avec des scores ML et des sévérités de règles connus.
- Vérification de la formule `1 - (1 - ML)(1 - règle)`.
- Tests sur les cas limites (score = 0, score = 1, règle = 0, règle = 1).
- Tests d'intégration avec le pipeline complet.

### Q66. Comment testez-vous l'authentification JWT ?
**Réponse** :
- Tests unitaires sur la génération et la validation des tokens.
- Tests d'intégration sur les endpoints protégés.
- Tests sur les erreurs (token invalide, token expiré).
- Mocks pour simuler le service d'authentification.

### Q67. Pourquoi pas de tests de charge ?
**Réponse** :
- Je n'ai pas eu le temps ni les ressources pour faire des tests de charge.
- C'est une piste d'amélioration pour valider la scalabilité.
- Des outils comme Locust ou k6 pourraient être utilisés.

### Q68. Comment assurez-vous la qualité du code ?
**Réponse** :
- Tests unitaires et d'intégration.
- Docstrings pour documenter les fonctions.
- Typage avec les type hints Python.
- Validation Pydantic pour les modèles de données.
- Pas de linter configuré - c'est une limite.

---

## 7. QUESTIONS SUR L'INTÉGRATION ET LE DÉPLOIEMENT

### Q69. Pourquoi BankMatch est-il désactivé ?
**Réponse** :
- L'intégration est implémentée mais désactivée par défaut avec `BANKMATCH_INTEGRATION_ENABLED=false`.
- L'architecture et les contrats d'API sont prêts : DTO TypeScript implémentés, flux Multi-Banking → Fraud Detection → BankMatch prévu.
- En attente que l'équipe BankMatch finalise le contrat d'API : format exact des DTO et codes d'erreur.
- Ma recommandation : finaliser l'intégration et lancer des tests E2E avec les vrais services avant mise en production.

### Q70. Comment déployez-vous en production ?
**Réponse** :
- Docker pour containeriser chaque service.
- Docker Compose pour l'orchestration locale.
- En production, Kubernetes serait recommandé pour la scalabilité et le management des conteneurs.
- Health checks Docker pour surveiller la santé des conteneurs.
- Pas de pipeline CI/CD configuré : c'est une piste d'amélioration.

### Q71. Est-ce scalable ?
**Réponse** :
- Les services sont sans état (stateless), donc on peut les multiplier horizontalement.
- MAIS : les statistiques et caches sont en mémoire, donc il faudrait les externaliser (Redis) pour du multi-instance.
- Je n'ai pas fait de test de charge, et je ne prétends pas que la scalabilité est validée.
- C'est une piste d'amélioration.

### Q72. Comment gérez-vous les mises à jour ?
**Réponse** :
- Git pour le versioning.
- Docker images versionnées.
- Pas de stratégie de déploiement bleu/vert ou canary configurée.
- C'est une piste d'amélioration pour la production.

### Q73. Comment gérez-vous les backups ?
**Réponse** :
- Je n'ai pas implémenté de stratégie de backup.
- Supabase propose des backups automatiques.
- Pour la production, une stratégie de backup régulier serait nécessaire.
- C'est une piste d'amélioration.

### Q74. Comment gérez-vous le monitoring ?
**Réponse** :
- Health checks Docker pour surveiller la santé des conteneurs.
- Logs JSON structurés pour le diagnostic.
- Pas de monitoring avancé (Prometheus, Grafana) configuré.
- C'est une piste d'amélioration identifiée dans le rapport.

### Q75. Comment gérez-vous les logs ?
**Réponse** :
- Logs JSON structurés avec request_id, timestamp, service, niveau de log.
- Centralisation des logs possible avec ELK ou similar.
- Permet de tracer les requêtes entre services.
- Facilite le diagnostic des erreurs.

### Q76. Comment gérez-vous la configuration entre environnements ?
**Réponse** :
- Variables d'environnement (.env non commité).
- Fichiers de configuration par environnement (dev, test, prod).
- Secrets non commités dans le dépôt Git.
- C'est une pratique standard mais pourrait être améliorée avec un vault.

---

## 8. QUESTIONS SUR LE RAPPORT DE STAGE

### Q77. Pourquoi avoir choisi ce sujet de stage ?
**Réponse** :
- Intérêt pour le développement backend et les systèmes distribués.
- Opportunité de travailler sur des données financières réelles.
- Curiosité pour l'intégration du machine learning dans des applications concrètes.
- Désir de passer d'une approche académique à une expérience professionnelle.

### Q78. Qu'avez-vous appris pendant ce stage ?
**Réponse** :
- **Technique** : Python, FastAPI, parsing multi-format, intégration ML, JWT, tests, Docker.
- **Méthode** : autonomie, diagnostic, interopérabilité entre services, documentation.
- **Métier** : compréhension des formats bancaires, des enjeux de la détection de fraude.
- **Organisation** : travail sur un projet réel avec des contraintes de temps et de qualité.

### Q79. Quelle a été votre plus grande difficulté ?
**Réponse** :
- Le bug MT940 : mon parseur renvoyait des montants faux sans aucune erreur.
- M'a appris l'importance de tester chaque détail, même une expression régulière.
- M'a appris à être rigoureux et à remonter à la cause racine.

### Q80. Comment avez-vous organisé votre travail sur 8 semaines ?
**Réponse** :
- Semaines 1-2 : Analyse des besoins, compréhension des formats bancaires, architecture initiale.
- Semaines 3-4 : Développement des parsers Multi-Banking, normalisation, validation.
- Semaines 5-6 : Développement du service Fraud Detection, Rules Engine, fusion des scores.
- Semaines 7-8 : Intégration des modèles ML, authentification JWT, tests, documentation.

### Q81. Comment avez-vous documenté votre travail ?
**Réponse** :
- Rapport de stage (ce document).
- `ARCHITECTURE_DECISIONS.md` : décisions techniques et statut d'implémentation.
- `INTEGRATION.md` : guide d'intégration et contrats API.
- `TESTING_FINDINGS_AND_RECOMMENDATIONS.md` : résultats des tests et recommandations.
- `TESTING_REPORT.md` : rapport détaillé des tests.
- Docstrings dans le code et documentation Swagger auto-générée par FastAPI.

### Q82. Pourquoi avoir créé ARCHITECTURE_DECISIONS.md ?
**Réponse** :
- Pour formaliser les décisions techniques prises pendant le développement.
- Pour faciliter la reprise du projet par d'autres développeurs.
- Pour tracer le raisonnement derrière chaque choix (JWT, retry, tolérance, etc.).
- C'est une bonne pratique que j'ai apprise pendant le stage.

### Q83. Quelles sont les limites que vous assumez dans le rapport ?
**Réponse** :
- PAIN.001 partiellement intégré.
- Pas de tests E2E avec les vrais services.
- BankMatch désactivé, intégration non testée de bout en bout.
- JWT interne sans expiration.
- Validation IBAN incomplète (pas de mod-97).
- Tests d'intégration à réaligner (4 échouent).
- Modèles ML entraînés sur données synthétiques.

### Q84. Pourquoi le rapport contient-il encore du texte de rédaction ("Petite remarque importante") ?
**Réponse** :
- C'est une erreur de rédaction qui aurait dû être nettoyée.
- Je vais corriger cela avant la soutenance.
- Le jury peut le reprocher, je l'assume comme une erreur de forme.

### Q85. Pourquoi les tableaux 4.1 et 7.1 du rapport sont-ils incohérents sur les tests (33 vs 28) ?
**Réponse** :
- C'est une incohérence dans le rapport.
- Le chiffre correct est 28 tests Multi-Banking (tableau 7.3).
- Je vais corriger le tableau 4.1 avant la soutenance.

### Q86. Pourquoi le deck affiche 28/71/35 alors que le texte dit "260 tests" ?
**Réponse** :
- 28/71/35 correspond à la campagne documentée (134 tests).
- 260 correspond au nombre total de fonctions de test dans le dépôt aujourd'hui.
- Je vais ajouter une légende "campagne documentée : 134 tests" pour clarifier.
- Sinon, je dois remplacer l'image pour éviter la confusion.

### Q87. Pourquoi le rapport classe-t-il le Rules Engine en "étudié/existant" alors que le deck dit "développé" ?
**Réponse** :
- C'est une incohérence entre le rapport et le deck.
- La vérité : j'ai développé le Rules Engine (les 13 règles, la logique d'application, la sévérité).
- Les modèles ML (XGBoost, Random Forest, Isolation Forest) étaient existants.
- Je corrigerai le rapport pour aligner avec le deck, ou je dirai "j'ai travaillé sur le moteur de règles" pour éviter la contradiction.

### Q88. Pourquoi le rapport §1.1 dit "Responsable de la création de l'ensemble de la base de code" alors que §8.3 dit "modèles ML préexistants" ?
**Réponse** :
- C'est une contradiction dans le rapport.
- La formulation correcte serait : "développement des services Multi-Banking et Fraud Detection, modèles ML préexistants exclus".
- Je vais corriger cela avant la soutenance.

### Q89. Pourquoi le diapo 3 affiche-t-elle "Modularité" qui passe à la ligne ?
**Réponse** :
- C'est un problème de mise en forme cosmétique.
- Je vais corriger cela avant la soutenance si j'ai le temps.
- Sinon, je l'assume comme un détail mineur.

### Q90. Pourquoi les diapos 11 et 12 affichent-elles le même texte pour Reporting et AI Copilot ?
**Réponse** :
- C'est une erreur de copier-coller.
- Je vais donner au Copilot sa propre phrase, par exemple "interface conversationnelle sur les données financières".
- Je vais corriger cela avant la soutenance.

---

## 9. QUESTIONS NON TECHNIQUES / MÉTHODOLOGIE

### Q91. Comment avez-vous géré votre autonomie ?
**Réponse** :
- Mon encadrant m'a donné beaucoup d'autonomie sur mes modules.
- J'ai dû prendre des décisions techniques par moi-même.
- J'ai documenté mes décisions dans ARCHITECTURE_DECISIONS.md.
- J'ai appris à rechercher des solutions par moi-même avant de demander de l'aide.

### Q92. Comment avez-vous géré les blocages techniques ?
**Réponse** :
- D'abord, essayer de comprendre le problème en isolant la cause.
- Rechercher dans la documentation et les forums.
- Si nécessaire, demander de l'aide à mon encadrant ou à l'équipe.
- Documenter la solution pour éviter de refaire la même erreur.

### Q93. Comment avez-vous géré le temps ?
**Réponse** :
- Planification hebdomadaire avec mon encadrant.
- Priorisation des tâches : d'abord le cœur fonctionnel, ensuite les améliorations.
- Adaptation en cas de retard : reduction du scope si nécessaire.
- Documentation au fur et à mesure pour ne pas accumuler.

### Q94. Comment avez-vous communiqué avec l'équipe ?
**Réponse** :
- Points réguliers avec mon encadrant.
- Messages sur les canaux de communication de l'équipe (Slack, Teams, etc.).
- Partage des décisions techniques dans ARCHITECTURE_DECISIONS.md.
- Présentation de l'avancement lors des réunions d'équipe.

### Q95. Qu'est-ce que ce stage vous a apporté personnellement ?
**Réponse** :
- Confiance en mes capacités techniques.
- Compréhension des contraintes d'un projet réel.
- Rigueur et attention aux détails (bug MT940).
- Capacité à travailler en autonomie.
- Intérêt renforcé pour le backend et les systèmes distribués.

### Q96. Quelles sont vos forces d'après ce stage ?
**Réponse** :
- Capacité à comprendre rapidement de nouveaux sujets techniques.
- Autonomie dans la résolution de problèmes.
- Rigueur dans le développement et les tests.
- Capacité à documenter mon travail.
- Communication avec l'équipe.

### Q97. Quelles sont vos faiblesses d'après ce stage ?
**Réponse** :
- Parfois trop focalisé sur la technique au détriment du métier.
- Aurais pu faire plus de tests de charge et de sécurité.
- Aurais pu corriger plus tôt les incohérences rapport/deck.
- Temps de gestion parfois perfectibiliste.

### Q98. Comment gérez-vous le stress ?
**Réponse** :
- Planification pour éviter les urgences de dernière minute.
- Communication proactive si je suis en retard.
- Priorisation pour me concentrer sur l'essentiel.
- Acceptation que tout ne peut pas être parfait.

### Q99. Comment travaillez-vous en équipe ?
**Réponse** :
- Communication ouverte et régulière.
- Documentation partagée pour la transparence.
- Respect des décisions d'architecture de l'équipe.
- Entraide quand un collègue est bloqué.

### Q100. Comment gérez-vous les conflits ?
**Réponse** :
- Discussion ouverte pour comprendre le point de vue de l'autre.
- Argumentation basée sur des faits techniques.
- Recherche d'un compromis si nécessaire.
- Acceptation de la décision finale si c'est mon rôle.

---

## 10. QUESTIONS SUR LE CONTEXTE MÉTIER

### Q101. Quelle est la valeur ajoutée de BankMatch pour l'entreprise ?
**Réponse** :
- Automatisation : avant, import manuel, validation manuelle, recherche de doublons à l'œil. Après, parsing automatisé, validation, détection, scoring hybride, reporting automatisé.
- Sécurité : détection proactive de la fraude avec explication SHAP.
- Traçabilité : logs JSON avec request_id, alertes exportables en PDF/CSV.
- Gain de temps : traitement automatique des relevés bancaires multi-format.

### Q102. Comment BankMatch s'intègre dans l'écosystème ELITECOM ?
**Réponse** :
- BankMatch est la plateforme SaaS d'intelligence financière d'ELITECOM.
- Mes modules (Multi-Banking et Fraud Detection) sont en amont : ils préparent et sécurisent la donnée que les autres modules consomment (Reporting, AI Copilot, Trésorerie, Rapprochement comptable).
- Architecture microservices commune, frontend Angular, base de données hybride.

### Q103. Quelles réglementations financières sont concernées ?
**Réponse** :
- PSD2 (Directive sur les services de paiement) pour l'accès aux comptes.
- FATF (Financial Action Task Force) pour la lutte contre le blanchiment et le financement du terrorisme.
- Les seuils de 10 000 EUR font référence aux obligations de déclaration de transactions suspectes.

### Q104. Quels types de clients utilisent BankMatch ?
**Réponse** :
- Entreprises qui ont plusieurs comptes bancaires.
- Entreprises qui font beaucoup de transactions.
- Entreprises soumises à des obligations de conformité (AML, KYC).
- Je n'ai pas eu accès à la liste des clients réels.

### Q105. Comment BankMatch se différencie de la concurrence ?
**Réponse** :
- Approche hybride règles + ML avec explicabilité SHAP.
- Support multi-format (CSV, CAMT.053, MT940).
- Architecture microservices moderne et scalable.
- Dashboard configurable pour les seuils.
- Je n'ai pas fait d'analyse comparative détaillée avec la concurrence.

### Q106. Quel est le modèle économique de BankMatch ?
**Réponse** :
- Plateforme SaaS (Software as a Service).
- Probablement abonnement mensuel/annuel.
- Je n'ai pas eu accès aux détails du modèle économique.

### Q107. Comment mesurez-vous le succès de BankMatch ?
**Réponse** :
- Réduction du temps de traitement des relevés.
- Nombre de fraudes détectées.
- Satisfaction des clients.
- Je n'ai pas eu accès aux métriques de succès réelles.

### Q108. Quels sont les risques pour ELITECOM avec ce projet ?
**Réponse** :
- Risque technique : intégration complexe, performance.
- Risque métier : fausses alertes, détection manquée.
- Risque sécurité : données bancaires sensibles.
- Risque conformité : respect des réglementations.

### Q109. Comment BankMatch gère-t-il la confidentialité des données ?
**Réponse** :
- HTTPS pour les transmissions.
- Supabase pour le stockage sécurisé.
- Variables d'environnement pour les secrets.
- Je n'ai pas implémenté de chiffrement spécifique.
- C'est une piste d'amélioration pour la production.

### Q110. Quelles sont les prochaines étapes pour BankMatch ?
**Réponse** :
- Finaliser l'intégration BankMatch.
- Tests E2E avec les vrais services.
- Déploiement en production.
- Améliorer la sécurité (JWT RS256, expiration).
- Monitoring et alertes avancées.

---

## 11. QUESTIONS PIÈGES / DIFFICILES

### Q111. Vous dites avoir "développé de zéro" mais le rapport mentionne des formats existants. Quelle est la vérité ?
**Réponse** :
- Multi-Banking (le module, les parsers, l'API, la validation) : développé de zéro par moi.
- Les formats bancaires (CSV, CAMT.053, MT940, PAIN.001) : ce sont des standards internationaux, ils existaient avant moi.
- J'ai développé les parsers pour lire ces formats et les transformer vers mon schéma pivot.
- La phrase est exacte : j'ai développé le module de zéro, pas les standards.

### Q112. Le rapport classe le Rules Engine en "étudié/existant" mais le deck dit "développé". Pourquoi la contradiction ?
**Réponse** :
- C'est une incohérence entre le rapport et le deck.
- La vérité : j'ai développé le Rules Engine (les 13 règles, la logique d'application, la sévérité).
- Les modèles ML (XGBoost, Random Forest, Isolation Forest) étaient existants.
- Je corrigerai le rapport pour aligner avec le deck, ou je dirai "j'ai travaillé sur le moteur de règles" pour éviter la contradiction.

### Q113. Vous parlez de "détecter la fraude" mais les modèles sont entraînés sur des données synthétiques. Est-ce crédible ?
**Réponse** :
- C'est une limite que j'assume.
- Les modèles détectent des patterns de fraude sur des données synthétiques qui simulent des scénarios réels.
- Pour une mise en production, un réentraînement sur des vraies transactions avec des cas de fraude confirmés est indispensable.
- Mon travail a consisté à intégrer ces modèles dans un pipeline fonctionnel, pas à les entraîner.

### Q114. Pourquoi utiliser une tolérance de 2 centimes alors que les montants financiers devraient être exacts ?
**Réponse** :
- C'est un compromis pragmatique pour gérer les écarts d'arrondi entre différentes sources.
- Je reconnais que ce n'est pas idéal pour un système financier de production.
- Une meilleure approche serait d'utiliser Decimal pour les montants et de traquer la source de chaque écart.
- C'est une constante arbitraire que j'identifie comme une limite.

### Q115. Vous dites avoir 260 tests mais seulement 134 sont documentés. Les autres sont-ils fiables ?
**Réponse** :
- Les 260 tests sont des fonctions de test dans le dépôt.
- Les 134 tests documentés sont une campagne exécutée et contrôlée que j'ai documentée dans le rapport.
- Les tests supplémentaires ont été ajoutés après la rédaction du rapport.
- Quelques tests d'intégration sont à réaligner (4 échouent en 404).
- Je suis transparent sur l'état : certains tests sont à corriger, d'autres sont fiables.

### Q116. Pourquoi float et pas Decimal pour les montants financiers ?
**Réponse** :
- Choix motivé par la compatibilité avec les bibliothèques de machine learning (scikit-learn, XGBoost) qui travaillent nativement avec des floats.
- Les petits écarts d'arrondi sont gérés par la tolérance de ±0.02 dans le validateur.
- Je reconnais qu'en production, Decimal serait plus adapté pour éviter les erreurs de précision sur les montants financiers. C'est une piste d'amélioration identifiée.

### Q117. Le secret JWT est affiché dans les logs au démarrage. Est-ce acceptable ?
**Réponse** :
- Non, ce n'est pas acceptable pour un environnement de production.
- C'est un problème identifié dans l'audit technique.
- Je vais supprimer ce log avant la soutenance.
- En production, un vault serait recommandé pour gérer les secrets.

### Q118. Pourquoi 4 tests d'intégration échouent-ils ? Ne devriez-vous pas les corriger ?
**Réponse** :
- Ils échouent en 404 à cause de chemins de routes périmés.
- C'est un problème identifié dans l'audit technique.
- Soit je les corrige avant la soutenance, soit je l'assume comme une limite connue.
- Les tests unitaires passent tous, donc le cœur fonctionnel est validé.

### Q119. Pourquoi le JWT interne n'a-t-il pas d'expiration ? N'est-ce pas un problème de sécurité ?
**Réponse** :
- Oui, c'est un problème de sécurité identifié dans le rapport (§6.1.1).
- C'est la première amélioration que je ferais.
- J'ai manqué de temps pour l'implémenter pendant le stage.
- Je l'assume comme une limite connue.

### Q120. Vous dites avoir travaillé 8 semaines mais l'intégration BankMatch n'est pas testée. Est-ce normal ?
**Réponse** :
- L'intégration BankMatch dépend de l'équipe qui finalise le contrat d'API.
- J'ai préparé l'architecture et les DTO, mais je ne peux pas tester sans leur finalisation.
- C'est une dépendance externe que je ne contrôle pas.
- Ma recommandation est claire : finaliser et tester avant mise en production.

### Q121. Pourquoi avoir choisi PaySim pour l'entraînement des modèles ?
**Réponse** :
- Je n'ai pas choisi PaySim - les modèles existaient déjà avant mon stage.
- PaySim est un simulateur de transactions mobile money utilisé pour générer des données synthétiques.
- C'est une limite : les modèles ne sont pas validés sur de vraies transactions bancaires.
- Un réentraînement sur des données réelles serait nécessaire avant mise en production.

### Q122. Vous dites que Neo4j est optionnel, mais est-ce vraiment pertinent sans lui ?
**Réponse** :
- Le système fonctionne sans Neo4j : détection de fraude par règles et ML.
- Neo4j apporte une valeur ajoutée pour l'analyse relationnelle (réseaux de fraude).
- C'est optionnel car l'infrastructure Neo4j n'est pas toujours disponible.
- Pour une production complète, Neo4j serait recommandé pour sa valeur ajoutée.

### Q123. Pourquoi avoir fait un stage de 8 semaines seulement ? N'est-ce pas trop court ?
**Réponse** :
- 8 semaines est la durée standard d'un stage d'été à l'ENSI.
- J'ai pu livrer deux modules fonctionnels dans ce temps.
- Certaines améliorations (E2E, sécurité avancée) nécessiteraient plus de temps.
- C'est un compromis réaliste entre ambition et contraintes.

### Q124. Vous n'avez pas fait de tests de charge. Comment pouvez-vous garantir la performance ?
**Réponse** :
- Je ne peux pas garantir la performance sans tests de charge.
- C'est une limite que j'assume.
- L'architecture (stateless, async) est propice à la scalabilité.
- Des tests de charge seraient nécessaires avant mise en production.

### Q125. Vous n'avez pas fait de tests de sécurité. Comment pouvez-vous garantir la sécurité ?
**Réponse** :
- Je ne peux pas garantir la sécurité sans tests de sécurité.
- C'est une limite que j'assume.
- J'ai mis en place des bonnes pratiques (JWT, HTTPS, variables d'environnement).
- Des tests de sécurité (penetration testing) seraient nécessaires avant mise en production.

---

## 12. QUESTIONS SUR LA DÉMONSTRATION

### Q126. Que montrez-vous dans la démo ?
**Réponse** :
- Import d'un petit CSV dans Multi-Banking et affichage du nombre de transactions valides.
- Ouverture de l'onglet "Détection hybride" et affichage d'un score.
- Ouverture de "Explicabilité SHAP" pour montrer les facteurs de décision.
- Ouverture de "Réseau & Graphe" pour montrer l'analyse relationnelle.
- Si la démo plante : je montre les captures d'écran de la chaîne complète.

### Q127. Que se passe-t-il si la démo plante ?
**Réponse** :
- J'ai des captures d'écran de la chaîne complète (Formats → PivotTransaction → Validation → Règles & IA → Neo4j → Risque).
- Je passe aux diapositives de synthèse visuelle (diapo 35) qui montrent le pipeline.
- Je continue avec les questions du jury.

### Q128. Pourquoi avoir choisi ce scénario de démo ?
**Réponse** :
- Montre le flux complet de bout en bout.
- Simple et rapide à présenter (1-2 minutes).
- Met en évidence les fonctionnalités clés (parsing, détection, explication).
- Utilise des données de test légères pour éviter les problèmes de performance.

### Q129. La démo utilise-t-elle des données réelles ?
**Réponse** :
- Non, la démo utilise des données de test synthétiques.
- Les données réelles des clients sont confidentielles.
- Les données de test simulent des scénarios réels.

### Q130. Comment avez-vous préparé la démo ?
**Réponse** :
- Script de démo avec les étapes à suivre.
- Données de test préparées à l'avance.
- Capture d'écran de secours en cas de problème.
- Répétition pour maîtriser le timing.

---

## 13. QUESTIONS D'OUVERTURE ET PERSPECTIVES

### Q131. Que feriez-vous si vous aviez 3 mois de plus ?
**Réponse** :
- Ajouter une expiration au JWT interne.
- Passer à RS256 avec rotation des clés.
- Validation d'IBAN complète par calcul mod-97.
- Tests de bout en bout avec les vrais services.
- CI/CD étendue avec tests automatiques.
- Monitoring et alertes (Prometheus, Grafana).
- Externaliser les caches (Redis) pour la scalabilité.
- Finaliser l'intégration PAIN.001.
- Tests de charge pour valider la scalabilité.
- Tests de sécurité (penetration testing).

### Q132. Quelles sont vos perspectives de carrière ?
**Réponse** :
- Intérêt renforcé pour le développement backend.
- Intérêt pour les systèmes distribués et les microservices.
- Intérêt pour l'intégration du ML dans des applications.
- Envie de continuer à travailler sur des projets concrets avec impact métier.

### Q133. Ce stage a-t-il confirmé votre orientation professionnelle ?
**Réponse** :
- Oui, il a confirmé mon intérêt pour le backend et les systèmes distribués.
- J'ai apprécié le travail sur des données financières et la détection de fraude.
- J'ai apprécié l'intégration de plusieurs technologies dans une même solution.
- Je me vois continuer dans cette direction.

### Q134. Qu'aimeriez-vous améliorer dans votre formation ?
**Réponse** :
- Plus de cours sur les systèmes distribués et les microservices.
- Plus de cours sur la sécurité et la devops.
- Plus de projets concrets avec des contraintes réelles.
- Plus d'accent sur les tests et la qualité du code.

### Q135. Quels conseils donneriez-vous à un futur stagiaire sur ce projet ?
**Réponse** :
- Comprendre bien les formats bancaires avant de commencer.
- Documenter chaque décision technique.
- Tester chaque détail, même les expressions régulières.
- Communiquer régulièrement avec l'équipe.
- Assumer les limites plutôt que de les cacher.

### Q136. Si vous pouviez refaire ce stage, que feriez-vous différemment ?
**Réponse** :
- Corriger plus tôt les incohérences rapport/deck.
- Implémenter l'expiration du JWT dès le début.
- Faire plus de tests d'intégration réels.
- Commencer plus tôt l'intégration avec BankMatch.
- Faire des tests de charge et de sécurité.

### Q137. Quelle est la chose dont vous êtes le plus fier ?
**Réponse** :
- La correction du bug MT940, car c'était une erreur silencieuse difficile à détecter.
- Le développement complet de Multi-Banking de zéro.
- L'intégration réussie des modèles ML dans un pipeline fonctionnel.
- La documentation de mon travail (ARCHITECTURE_DECISIONS.md).

### Q138. Quelle est la chose que vous feriez différemment ?
**Réponse** :
- Implémenter l'expiration du JWT dès le début.
- Faire plus de tests de bout en bout.
- Corriger plus tôt les incohérences de documentation.
- Communiquer plus tôt avec l'équipe BankMatch pour l'intégration.

### Q139. Comment ce stage vous a-t-il fait évoluer ?
**Réponse** :
- De l'approche académique à l'approche professionnelle.
- De l'étudiant autonome au développeur responsable.
- De la théorie à la pratique sur des projets réels.
- De l'apprentissage passif à l'apprentissage actif par la pratique.

### Q140. Quel est votre message final pour le jury ?
**Réponse** :
- En huit semaines, j'ai construit deux services de bout en bout qui transforment des relevés illisibles en décisions explicables.
- Je sais exactement ce qui reste à faire pour passer en production.
- Je remercie mon encadrant, l'équipe ELITECOM, l'ENSI et ma famille.
- Je suis à votre disposition pour vos questions.

---

## CONSEILS POUR RÉPONDRE

### Structure d'une bonne réponse
1. **Contexte** : 1 phrase pour cadrer
2. **Ce que j'ai fait** : précis et factuel
3. **Ce qui existait** : honnête sur les limites
4. **Limites** : assumez-les plutôt que de les défendre
5. **Pistes d'amélioration** : montrez que vous avez réfléchi

### Chiffres à connaître par cœur
- 13 règles principales + 3 règles de lot
- Seuils : REVIEW ≥ 40, BLOCKED ≥ 70
- 13 features du modèle
- Retry : 3 tentatives, délai 0.5s puis ×2
- JWT : HS256 ; 30 min vers BankMatch ; pas d'expiration interne
- Tests : 260 écrits ; 134 exécutés dans la campagne du rapport
- Tolérance : ±0.02 pour les doublons

### Points critiques à assumer ou corriger
1. Secret JWT affiché dans les logs → à corriger ou assumer
2. 4 tests d'intégration échouent → à corriger ou assumer
3. JWT interne sans expiration → à assumer comme limite
4. Incohérences rapport/deck → à corriger ou assumer
5. Texte de rédaction dans le rapport → à corriger

### Ce ne JAMAIS dire
- "J'ai entraîné les modèles"
- "J'ai créé les modèles XGBoost/Random Forest/Isolation Forest"
- "J'ai développé le reporting"
- "J'ai développé AI Copilot"
- "J'ai développé Trésorerie"
- "Le projet est terminé"
- "La scalabilité est validée"
- "La sécurité est garantie"

### Ce TOUJOURS dire
- "Multi-Banking, je l'ai développé de zéro"
- "Sur Fraud Detection, j'ai développé le service et intégré des modèles de machine learning qui existaient déjà"
- "BankMatch est préparé mais désactivé"
- "Je n'ai pas fait de tests de charge/sécurité"
- "C'est une piste d'amélioration"

### Attitude face au jury
- **Honnête** : assumez vos limites
- **Précis** : citez les chiffres exacts
- **Humble** : ne revendiquez pas ce que vous n'avez pas fait
- **Confiant** : défendez ce que vous avez fait
- **Ouvert** : écoutez les critiques et apprenez

---

## PRÉPARATION AVANT LA SOUTENANCE

### À corriger absolument
1. Supprimer le log du secret JWT au démarrage de MultiBanking
2. Corriger les 4 tests d'intégration (chemins périmés)
3. Corriger les incohérences rapport/deck (Rules Engine, tests)
4. Supprimer le texte de rédaction dans le rapport
5. Ajouter une légende sur la diapo 33 (260 vs 134 tests)
6. Corriger les diapos 11 et 12 (texte dupliqué)
7. Choisir une devise unique (€ ou TND)

### À préparer
1. Démo testée et répétée
2. Captures d'écran de secours
3. Architecture_DECISIONS.md à disposition
4. Code source accessible si nécessaire
5. Réponses aux questions pièges répétées

### À emporter
1. Ordinateur avec la démo
2. Rapport imprimé
3. Deck imprimé
4. Notes de réponses (ce document)
5. Stylo et papier pour prendre des notes

---

## BONNE CHANCE POUR LA SOUTENANCE !

Ce document couvre les questions les plus probables. Préparez-vous particulièrement aux questions sur :
- Votre contribution réelle (Q1-Q7)
- La fusion des scores (Q33-Q34)
- La sécurité JWT (Q47-Q50)
- Les tests (Q58-Q61)
- Les limites (Q83-Q90)

Soyez honnête, précis, et confiant. Vous avez fait un bon travail !
