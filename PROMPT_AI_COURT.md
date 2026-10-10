# PROMPT COURT POUR OUTIL AI (Canva/PPT/etc)

Crée une présentation de 40 slides pour soutenance de stage. Style: glassmorphism, dégradés bleu-violet-rose-or, typographie hiérarchique, 12-15 minutes.

## SLIDES (numérotées 1-40 en bas à droite)

**1. Page de Garde**
Titre: "Conception & Développement de Modules Intelligents"
Sous-titre: "Plateforme SaaS d'Intelligence Financière"
Info: Oussema NEHDI | Encadrant: Hedi ZOUARI | 7 juil-7 sept 2026 | ELITECOM
Design: logos ENSI/ELITECOM, photo professionnelle, timeline 8 semaines

**2. Contexte - Entreprise**
Titre: "ELITECOM : L'Innovation Financière au Service des Banques"
Contenu: Solutions numériques pour secteur financier, expertise IA/cybersécurité, projet BankMatch
Image: saas_platform_overview.png

**3. Contexte - Périmètre**
Titre: "Mon Périmètre de Développement"
Contenu: 2 modules from scratch, intégration ML + analyse relationnelle, 8 semaines intensives

**4. Problématique - Problème**
Titre: "Du Chaos à l'Harmonie : Le Défi de l'Hétérogénéité"
Contenu: Formats disparates (CSV, CAMT.053, MT940, PAIN.001), structures différentes, traitement manuel sujet aux erreurs

**5. Problématique - Solution**
Titre: "Ma Solution : Normalisation Intelligente"
Contenu: Schéma pivot unique, parsing multi-format automatisé, validation stricte, traçabilité complète

**6. Architecture Microservices**
Titre: "Architecture Microservices : Mon Périmètre"
Contenu: Multi-Banking (port 8010, from scratch), Fraud Detection (port 8005, intégration+extension), Frontend Angular (hors périmètre)
Design: diagramme avec périmètre délimité

**7. Ma Contribution - Multi-Banking**
Titre: "Multi-Banking : Développement From Scratch"
Contenu: Parsers CSV/CAMT/MT940, PAIN.001 partiel, normalisation PivotTransaction, validation SHA-256, API FastAPI, 28 tests

**8. Ma Contribution - Fraud Detection**
Titre: "Fraud Detection : Intégration & Extension"
Contenu: Service FastAPI, intégration modèles ML, Rules Engine 9+ règles, SHAP explicabilité, JWT+retry, 71 tests

**9. Résultats Chiffrés**
Titre: "Résultats Chiffrés : 8 Semaines d'Innovation"
Contenu: 134 tests PASSED, 2 modules fonctionnels, pipeline opérationnel, 4 formats supportés
Design: graphique circulaire

**10. Multi-Banking - Formats**
Titre: "Ingestion Multi-Format"
Contenu: CSV✓, CAMT.053✓, MT940✓, PAIN.001~, schéma PivotTransaction avec fields
Image: multibanking_upload.png

**11. Multi-Banking - Traçabilité**
Titre: "Traçabilité avec Hash SHA-256"
Contenu: Identifiant unique, déduplication intra/inter-fichiers, tolérance ±0.02€, bug fix regex

**12. Validation - 4 Niveaux**
Titre: "Validation en 4 Niveaux"
Contenu: Cascade IBAN→Date→Montant→Doublon, contrôles: IBAN SEPA, date ISO, montant non nul, doublon exact, historique
Design: diagramme cascade

**13. Fraud Detection - Approche Hybride**
Titre: "Détection de Fraude : Approche Hybride"
Contenu: ML (XGBoost, Random Forest, Isolation Forest, SHAP), Rules Engine (9+ règles), Neo4j (analyse relationnelle)
Design: diagramme 3 branches

**14. Rules Engine - Règles**
Titre: "Rules Engine : Règles Métier"
Contenu: Tableau avec règles et poids: SEUIL_REGLEMENTAIRE(100), MOTCLE_SENSIBLE(100), FRACTIONNEMENT_SUSPECT(90), CHANGEMENT_GEOLOC(85), RETRAIT_CASH(80), etc.
Design: barres de poids colorées

**15. Rules Engine - Indicateurs**
Titre: "Rules Engine : Indicateurs Comportementaux"
Contenu: Compte dormant, nouvel IBAN, paiements répétitifs
Image: frauddetection_regles.png

**16. Neo4j - Analyse Relationnelle**
Titre: "Neo4j : Analyse Relationnelle"
Contenu: Transaction isolée=normale, réseau=fraude, exemple graphe, use cases: réseaux organisés, paiements circulaires, collusion, comptes mules
Image: frauddetection_graphe.png

**17. Module Reporting - Capacités**
Titre: "Module Reporting : Capacités Analytics"
Contenu: Distribution par risque, évolution temporelle, top 10 comptes, analyse géographique, graphiques: histogrammes, courbes, pie charts, heatmaps
Image: modulereporting.png

**18. Module Reporting - Export**
Titre: "Module Reporting : Export Multi-Format"
Contenu: Export CSV (données brutes), Export PDF (rapports formatés), Export Synthèse (résumé exécutif 1 page)
Images: frauddetection_exportcsv.png, frauddetection_exportpdf.png

**19. Module Reporting - API**
Titre: "Module Reporting : Endpoints API"
Contenu: GET /api/reports, /api/reports/pdf, /api/reports/csv, /api/reports/categories, /api/reports/timeseries

**20. Module Trésorerie - Introduction** (TRAVAIL COLLABORATIF)
Titre: "Module Trésorerie (Travail Collaboratif)"
Contenu: Module développé en équipe, gestion financière intelligente, contribution de l'équipe: interface frontend, intégration dashboard
NOTE: Mentionner clairement travail des collègues
Image: moduletresorie.jpeg

**21. Module Trésorerie - Flux**
Titre: "Module Trésorerie : Flux de Trésorerie"
Contenu: Visualisation entrées/sorties, prévisions, alertes solde bas
Image: moduletresorie(1).jpeg

**22. Module Trésorerie - KPIS**
Titre: "Module Trésorerie : KPIs Financiers"
Contenu: Solde temps réel, variations journalières, tendances 30/60/90 jours

**23. Scénarios de Détection - Introduction**
Titre: "Scénarios de Détection (Rules Engine)"
Contenu: Scénarios illustratifs détectés par Rules Engine, PAS un module séparé, mais capacités du système
NOTE: Clarifier que ce ne sont PAS des modules

**24. Scénario 1 - Fraude Structurée**
Titre: "Scénario 1 : Détection de Fraude Structurée"
Contenu: Fractionnement montants, transactions multiples vers même bénéficiaire, alerte automatique, règle: FRACTIONNEMENT_SUSPECT

**25. Scénario 2 - Changement Géographique**
Titre: "Scénario 2 : Changement Géographique Suspect"
Contenu: Transaction nouveau pays, vérification device+IP, score élevé si non habituel, règle: CHANGEMENT_GEOLOC

**26. Scénario 3 - Retrait Cash**
Titre: "Scénario 3 : Retrait Cash Important"
Contenu: Montant > seuil, vérification historique, alerte si hors habitudes, règle: RETRAIT_CASH_IMPORTANT

**27. Scénario 4 - Activité Nocturne**
Titre: "Scénario 4 : Activité Nocturne Atypique"
Contenu: Transactions 1h-5h, score modéré, vérification recommandée, règle: HORAIRE_ATYPIQUE

**28. Sécurité - Authentification**
Titre: "Sécurité : Authentification Inter-Services"
Contenu: JWT HS256 secret partagé, tokens internes 30min expiration, FRAUD_INTERNAL_SECRET sécurisé
Design: diagramme séquence JWT

**29. Sécurité - Retry**
Titre: "Sécurité : Résilience Opérationnelle"
Contenu: Retry exponentiel: 3 tentatives, délai initial 0.5s, backoff x2, délai max 2s
Design: timeline retry

**30. Sécurité - Logging**
Titre: "Sécurité : Logging Structuré"
Contenu: JSON avec request_id UUID, traçabilité cross-service, X-Request-ID dans responses

**31. Sécurité - Monitoring**
Titre: "Sécurité : Health Checks & Monitoring"
Contenu: Docker HEALTHCHECK configuré, monitoring actif, alertes automatiques

**32. Tests - Répartition**
Titre: "Tests : Répartition et Couverture"
Contenu: Multi-Banking: 28 tests, Fraud Detection: 71 tests, Frontend-Backend: 35 tests, TOTAL: 134 tests
Design: graphique camembert

**33. Tests - Réalisé**
Titre: "Tests : Ce qui a été Réalisé"
Contenu: 3 formats opérationnels, 134 tests PASSED, pipeline Multi-Banking→Fraud Detection, JWT+ML+règles+graphes+SHAP, reporting fonctionnel

**34. Tests - Limites**
Titre: "Tests : Limites Acknowledgées"
Contenu: PAIN.001 partiel, E2E non couvert (mocks), retry/backoff partiellement testé, BankMatch désactivé (contrat API en cours)

**35. Démonstration - Multi-Banking**
Titre: "Démonstration : Multi-Banking"
Contenu: Interface import parsing multi-format, validation temps réel
Image: multibanking_interface.png

**36. Démonstration - Fraud Detection**
Titre: "Démonstration : Fraud Detection"
Contenu: Dashboard hybride scoring intelligent, analyse SHAP explicabilité
Image: frauddetection_hybride.png

**37. Démonstration - Neo4j**
Titre: "Démonstration : Neo4j Graph"
Contenu: Visualisation réseaux relationnels, détection patterns fraude complexes
Image: frauddetection_graphe.png

**38. Démonstration - Reporting**
Titre: "Démonstration : Reporting & Analytics"
Contenu: Tableaux bord graphiques dynamiques, export multi-format (CSV/PDF/Synthèse)
Image: rapports_charts.png

**39. Compétences Acquises**
Titre: "Compétences Techniques Acquises"
Contenu: Backend (Python, FastAPI, Docker, microservices, JWT), ML (XGBoost, Isolation Forest, SHAP, Neo4j), DevOps (Docker Compose, pytest, structured logging)
Design: mindmap compétences

**40. Bilan & Perspectives**
Titre: "Bilan & Perspectives"
Contenu: Réussites (2 modules, 134 tests, architecture robuste), Pistes (compléter PAIN.001, tests E2E, intégration BankMatch, sécurité RS256), Remerciements (Hedi ZOUARI, équipe ELITECOM)
Design: roadmap visuelle

## DESIGN INSTRUCTIONS
- Numéroter slides 1-40 en bas à droite
- Palette: Primary #1e40af, Accent #f59e0b, Secondary #8b5cf6, Success #10b981, Danger #ef4444
- Style: glassmorphism, dégradés, typographie hiérarchique
- Transitions: cohérentes par section
- Images: utiliser captures mentionnées dans dossier images/
