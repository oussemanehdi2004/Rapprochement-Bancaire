# 📋 PLAN PRÉSENTATION CANVA - STAGE ELITECOM (2 MOIS)

## 🎯 STRUCTURE GLOBALE (16 SLIDES - 10 MINUTES)

---

## **SLIDE 1 : PAGE DE GARDE**
**Titre** : "Conception et développement de modules intelligents pour une plateforme SaaS d'Intelligence Financière"

**Éléments visuels** :
- Logo ENSI (en haut gauche)
- Logo ELITECOM (en haut droite) 
- Photo professionnelle
- Nom : Oussema NEHDI
- Encadrant : Hedi ZOUARI
- Période : 7 juillet - 7 septembre 2026
- Organisme : ELITECOM

**Temps** : 20 secondes

---

## **SLIDE 2 : CONTEXTE & ENTREPRISE**
**Titre** : "ELITECOM : L'innovation au service de la finance"

**Message clé** : Un stage de 2 mois dans une entreprise innovante du secteur financier

**Contenu** :
- **Entreprise ELITECOM** : Solutions numériques pour le secteur financier
- **Projet BankMatch** : Plateforme SaaS d'intelligence financière
- **Mon périmètre** : Développement from scratch de 2 modules clés
- **Durée** : 8 semaines de développement intensif

**Visuel** : Capture du dashboard BankMatch ou logo ELITECOM

**Temps** : 40 secondes

---

## **SLIDE 3 : PROBLÉMATIQUE + OBJECTIFS**
**Titre** : "Du besoin technique à la solution"

**Message clé** : Normaliser des formats disparates pour automatiser la détection de fraude

**Contenu** :
- **Problème** : Entreprises reçoivent relevés en CSV, CAMT.053, MT940 (structures différentes)
- **Besoin** : Normaliser vers schéma pivot unique
- **Objectifs** : Parsing multi-format, validation stricte, analyse de risque automatisée
- **Contrainte** : Transmission sécurisée entre services

**Visuel** : 3 captures d'écran montrant les différents formats côte à côte

**Temps** : 50 secondes

---

## **SLIDE 4 : ARCHITECTURE GLOBALE + PÉRIMÈTRE**
**Titre** : "Architecture microservices : mon périmètre de développement"

**Message clé** : Deux services autonomes développés from scratch

**Contenu** :
- **Multi-Banking** (port 8010) : Parsing, normalisation, validation ✓ développé
- **Fraud Detection** (port 8005) : Intégration ML existant + règles métier ✓ développé
- **Frontend Angular** (port 4200) : Interface utilisateur (hors périmètre principal)
- **Communication** : JWT + retry exponentiel
- **Bases de données** : Supabase + Neo4j
- **Périmètre BankMatch** : Matching engine (responsabilité équipe BankMatch)

**Visuel** : Schéma d'architecture avec périmètre de développement délimité

**Temps** : 1 minute

---

## **SLIDE 5 : MA CONTRIBUTION PERSONNELLE**
**Titre** : "Ce que j'ai réellement développé"

**Message clé** : Un développement complet from scratch sur 8 semaines

**Contenu** :
**Multi-Banking (from scratch)** :
- Parsers CSV / CAMT.053 / MT940 développés
- Parser PAIN.001 → intégration partielle
- Normalisation PivotTransaction
- Validation + détection des doublons
- API Multi-Banking FastAPI

**Fraud Detection (intégration)** :
- Service Fraud Detection FastAPI
- Intégration des modèles ML existants
- Rules Engine développé
- SHAP intégré
- JWT + retry implémenté
- Tests unitaires et d'intégration

**Visuel** : Tableau à deux colonnes "Développé" vs "Intégré/Existant"

**Temps** : 50 secondes

---

## **SLIDE 6 : MULTI-BANKING : PARSERS + PIVOT**
**Titre** : "Multi-Banking : ingestion multi-format et normalisation"

**Message clé** : 3 formats principaux pleinement opérationnels + modèle pivot commun

**Contenu** :
**Formats opérationnels** :
- CSV ✓ Développé
- CAMT.053 ✓ Développé
- MT940 ✓ Développé + bug fix regex
- PAIN.001 Développé, intégration partielle à valider

**Schéma PivotTransaction** :
```
CSV ────────┐
CAMT.053 ───┤
MT940 ──────┤ → PivotTransaction → Validation → Fraud Detection
PAIN.001 ───┘
```

**Champs clés** : account_iban, value_date, amount, currency, reference, source_format

**Visuel** : Schéma de convergence vers PivotTransaction + exemples de champs

**Temps** : 1 minute 20 secondes

---

## **SLIDE 7 : VALIDATION + HASH SHA-256**
**Titre** : "Validation en 4 niveaux avec traçabilité"

**Message clé** : Hash SHA-256 pour déduplication et tolérance intelligente

**Contenu** :
**Validation en cascade** :
```
IBAN → Date → Montant → Doublon
```

**Hash SHA-256** :
- **Traçabilité** : Identifiant unique par transaction
- **Déduplication** : Détection intra-batch et inter-fichiers
- **Tolérance** : ±0.02 EUR pour erreurs d'arrondi bancaire

**Bug MT940 corrigé** : Regex `\w` → `[A-Za-z]` (évite perte premier chiffre montant)

**Visuel** : Diagramme de validation + formule de tolérance

**Temps** : 40 secondes (intégré à slide 6)

---

## **SLIDE 8 : FRAUD DETECTION : INTÉGRATION ML**
**Titre** : "Fraud Detection : intégration d'une chaîne ML existante"

**Message clé** : J'ai intégré et exploité une chaîne ML existante dans le moteur de fraude

**Contenu** :
**Composants ML (intégration)** :
- XGBoost calibré → Intégré/exploité
- Random Forest → Benchmark
- Isolation Forest → Détection d'anomalies
- SHAP → Explicabilité
- Rules Engine → Logique métier développée
- Neo4j → Analyse relationnelle intégrée

**13 features utilisées** : amount, balances, ratios, vélocité, etc.

**Fusion des scores** :
```
Transaction
↓
Rules Engine → score règles
XGBoost / Random Forest → score ML
Isolation Forest → score anomalie
Neo4j → contexte relationnel
↓
Score de risque final
```

**Visuel** : Tableau statut composants + animation fusion des scores

**Temps** : 1 minute 20 secondes

---

## **SLIDE 9 : RULES ENGINE : LOGIQUE MÉTIER**
**Titre** : "Rules Engine : ensemble de règles métier et indicateurs de risque"

**Message clé** : Règles déterministes pour détecter les patterns suspects

**Contenu** :
**Règles développées** :
- **SEUIL_REGLEMENTAIRE** : >10 000€ (poids 100)
- **MOTCLE_SENSIBLE** : CASINO, PARIS, POKER (poids 100)
- **RETRAIT_CASH_IMPORTANT** : >5 000€ (poids 80)
- **FRACTIONNEMENT_SUSPECT** : Structuring (poids 90)
- **MONTANT_EXCEPTIONNEL** : Ratio x8 moyenne (poids 60)
- **HORAIRE_ATYPIQUE** : 1h-5h (poids 25)
- **VELOCITE_ANORMALE** : >3 tx/15min (poids 40)
- **CHANGEMENT_DEVICE** : Nouveau device (poids 70)
- **CHANGEMENT_GEOLOC** : Nouveau pays (poids 85)

**Indicateurs comportementaux** :
- Compte dormant (>90 jours)
- Nouvel IBAN bénéficiaire
- Paiements répétitifs/doublons

**Visuel** : Capture du dashboard Fraud Detection avec règles déclenchées + tableau des poids

**Temps** : 45 secondes

---

## **SLIDE 10 : NEO4J : ANALYSE RELATIONNELLE**
**Titre** : "Neo4j : une transaction isolée peut sembler normale"

**Message clé** : Son réseau de relations peut révéler une anomalie

**Contenu** :
**Pourquoi une base graphe ?**
Une transaction isolée peut sembler normale ; son réseau de relations peut révéler une anomalie.

**Exemple de réseau** :
```
Compte A
   ↓
Transaction
   ↓
Compte B
   ↓
Transaction
   ↓
Compte C
```

**Nœuds** : Account, Transaction, Alert
**Relations** : SENT, RECEIVED_BY, FLAGS
**Use cases** : Réseaux de fraude, paiements circulaires, collusion, comptes mules

**Visuel** : Capture du graphe Neo4j avec réseau de transactions

**Temps** : 45 secondes

---

## **SLIDE 11 : SÉCURITÉ + INTÉGRATION**
**Titre** : "Sécurité JWT et résilience des communications"

**Message clé** : Authentification inter-services avec retry exponentiel

**Contenu** :
- **JWT HS256** : Secret partagé FRAUD_INTERNAL_SECRET
- **Tokens internes** : 30 minutes expiration
- **Retry exponentiel** : 3 tentatives, délai initial 0.5s
- **Logging structuré** : JSON avec request_id (UUID)
- **Health checks** : Docker HEALTHCHECK configuré
- **BankMatch integration** : Préparée mais désactivée (contrat API en cours)

**Visuel** : Diagramme de séquence d'authentification JWT

**Temps** : 45 secondes

---

## **SLIDE 12 : TESTS + RÉSULTATS + LIMITES**
**Titre** : "134 tests automatisés : une validation à plusieurs niveaux"

**Message clé** : Un pipeline fonctionnel, testé et prêt pour une intégration progressive

**Contenu** :
**Tests (134 PASSED)** :
- Multi-Banking : 28 tests (parsers, validation, integration)
- Fraud Detection : 71 tests (règles, ML, API, auth, 2FA, graphe)
- Frontend-Backend Integration : 35 tests

**Réalisé** :
- 3 formats principaux opérationnels
- 134 tests réussis
- Pipeline Multi-Banking → Fraud Detection
- JWT + ML + règles + graphes + SHAP

**Limites** :
- PAIN.001 partiellement intégré
- E2E réel non couvert (tests avec mocks)
- Retry/backoff partiellement testé
- BankMatch désactivé en attente du contrat API

**Visuel** : Graphique camembert répartition des tests + tableau réalisé/limites

**Temps** : 1 minute

---

## **SLIDE 13 : AVANT → APRÈS + DÉMONSTRATION**
**Titre** : "De formats hétérogènes à une analyse intelligente"

**Message clé** : Un pipeline complet transformant la complexité en analyse automatisée

**Contenu** :
**AVANT** :
```
CSV     CAMT.053     MT940
 │          │           │
 └──────────┴───────────┘
       formats différents
              ↓
       traitement complexe
```

**APRÈS** :
```
CSV ────────┐
CAMT.053 ───┤
MT940 ──────┤ → PivotTransaction
PAIN.001 ───┘
                  ↓
             Validation
                  ↓
          Fraud Detection
        ┌────────┼────────┐
      Rules      ML      Neo4j
        └────────┼────────┘
                  ↓
           Risk Score
                  ↓
              SHAP
```

**Démonstration** : 3 captures (Multi-Banking, Fraud Detection/SHAP, Neo4j)

**Visuel** : Schéma Avant→Après + captures d'écran

**Temps** : 50 secondes

---

## **SLIDE 14 : BILAN PERSONNEL + PERSPECTIVES**
**Titre** : "Compétences acquises et pistes d'évolution"

**Message clé** : Un stage riche en apprentissage technique et méthodologique

**Contenu** :
**Compétences techniques** : Python/FastAPI, parsing multi-format, intégration ML, tests automatisés, JWT
**Compétences méthodologiques** : Autonomie, interopérabilité services, documentation technique

**Perspectives** :
- Sécurité JWT (RS256 pour production)
- CI/CD automatisé
- Tests E2E avec services réels
- Finalisation intégration BankMatch
- Configuration monitoring complète

**Visuel** : Mindmap compétences + roadmap améliorations

**Temps** : 40 secondes

---

## **SLIDE 15 : REMERCIEMENTS**
**Titre** : "Remerciements"

**Contenu** :
- **Hedi ZOUARI** : Encadrant professionnel ELITECOM
- **Équipe technique ELITECOM** : Accueil chaleureux et disponibilité
- **ENSI** : Enseignements et formation de qualité
- **Famille et proches** : Soutien et encouragement

**Visuel** : Photo de l'équipe ou logo ENSI + ELITECOM

**Temps** : 20 secondes

---

## **SLIDE 16 : QUESTIONS/RÉPONSES**
**Titre** : "Questions & Réponses"

**Contenu** :
- Espace pour questions du jury
- Contact : oussema.nehdi@ensi.tn
- GitHub : github.com/oussemanehdi2004/Rapprochement-Bancaire

**Visuel** : QR code vers repository GitHub

**Temps** : Selon questions

---

## 🎨 RECOMMANDATIONS DESIGN CANVA

### **Palette de couleurs**
- **Principal** : Bleu ELITECOM (#2980b9)
- **Secondaire** : Orange accent (#e67e22)
- **Succès** : Vert (#27ae60)
- **Attention** : Rouge (#c0392b)
- **Neutre** : Gris (#7f8c8d)

### **Typographie**
- **Titres** : Montserrat Bold (32-48pt)
- **Sous-titres** : Open Sans Semi-Bold (24-28pt)
- **Corps** : Open Sans Regular (14-18pt)
- **Code** : Fira Code Mono (12-14pt)

### **Éléments visuels**
- **Icônes** : FontAwesome ou Material Icons
- **Schémas** : Diagrammes créés avec draw.io ou Lucidchart
- **Captures** : Screenshots des interfaces réelles
- **Graphiques** : Chart.js ou Excel pour les métriques

### **Mise en page**
- **Grille** : 12 colonnes pour alignement
- **Espacement** : 8px grid system
- **Contraste** : Ratio minimum 4.5:1 pour accessibilité
- **Hiérarchie** : Taille progressive des éléments

---

## 📝 NOTES POUR L'ORATEUR

### **Gestion du temps (10 minutes)**
- **Slide 1** : 20 secondes (titre)
- **Slide 2** : 40 secondes (contexte)
- **Slide 3** : 50 secondes (problématique)
- **Slide 4** : 1 minute (architecture)
- **Slide 5** : 50 secondes (contribution)
- **Slide 6** : 1 minute 20 secondes (Multi-Banking)
- **Slide 7** : 40 secondes (validation - intégrée)
- **Slide 8** : 1 minute 20 secondes (Fraud Detection ML)
- **Slide 9** : 45 secondes (Rules Engine)
- **Slide 10** : 45 secondes (Neo4j)
- **Slide 11** : 45 secondes (sécurité)
- **Slide 12** : 1 minute (tests + limites)
- **Slide 13** : 50 secondes (démonstration)
- **Slide 14** : 40 secondes (bilan)
- **Slide 15** : 20 secondes (remerciements)
- **Slide 16** : selon questions (Q&A)

**Total** : ≈ 10 minutes

### **Points clés à souligner**
- **From scratch** : Développement complet from zéro des 2 modules
- **Bug fix MT940** : Correction regex importante (histoire technique intéressante)
- **134 tests** : Validation rigoureuse mais avec mocks (pas E2E réel)
- **Approche hybride** : Combinaison règles + ML + graphe
- **Explicabilité SHAP** : Pas de boîte noire
- **Intégration vs développement** : Distinction claire entre ce qui a été développé et ce qui a été intégré
- **Limites assumées** : Honnêteté sur ce qui n'est pas encore fait (E2E, BankMatch)

### **Formulations à utiliser (corrigées)**
- ❌ "4 parsers développés from scratch pour tous les formats bancaires"
- ✅ "3 formats principaux opérationnels + PAIN.001 partiellement intégré"

- ❌ "14+ règles réglementaires conformes TRACFIN"
- ✅ "Ensemble de règles métier et indicateurs de risque"

- ❌ "Pipeline end-to-end testé et validé"
- ✅ "Pipeline complet : de l'import à l'analyse"

- ❌ "Production-ready"
- ✅ "Fonctionnel, testé et prêt pour une intégration progressive"

### **Questions anticipées**
1. **Qu'est-ce que VOUS avez réellement fait ?**
   - Réponse : Slide 5 dédiée à ma contribution personnelle - développement from scratch de Multi-Banking, intégration de ML existant dans Fraud Detection, développement du Rules Engine, etc.

2. **Pourquoi Float vs Decimal pour les montants ?**
   - Réponse : Compatibilité ML, tolérance ±0.02 EUR gère les erreurs d'arrondi bancaire

3. **Pourquoi HS256 vs RS256 pour JWT ?**
   - Réponse : Simplicité développement, RS256 recommandé en production pour meilleure gestion des clés

4. **Pourquoi intégration BankMatch désactivée ?**
   - Réponse : Contrat API en cours de finalisation par équipe BankMatch, intégration préparée mais activée plus tard

5. **Comment gérer la montée en charge ?**
   - Réponse : Docker Compose prêt, scaling horizontal possible, mais configuration production à finaliser

6. **Pourquoi pas de tests E2E complets ?**
   - Réponse : Perspective d'amélioration, tests actuels utilisent mocks pour l'intégration, valident bien les composants individuels

---

## 📊 RÉFÉRENCES TECHNIQUES

### **Fichiers source clés**
- `multi-banking/main.py` : Service Multi-Banking FastAPI développé
- `multi-banking/parsers/csv_bank.py` : Parser CSV développé
- `multi-banking/parsers/camt053.py` : Parser CAMT.053 développé
- `multi-banking/parsers/mt940.py` : Parser MT940 développé + bug fix
- `multi-banking/parsers/pain001.py` : Parser PAIN.001 développé (intégration partielle)
- `multi-banking/validators.py` : Validation avec tolérance ±0.02 EUR développée
- `multi-banking/models.py` : PivotTransaction développé
- `fraud-detection/backend/main.py` : Service Fraud Detection FastAPI développé
- `fraud-detection/backend/rules_engine.py` : Rules Engine développé
- `fraud-detection/backend/features.py` : 13 features ML (intégration)
- `fraud-detection/backend/graph_engine.py` : Analyse Neo4j (intégration)

### **Documentation**
- `main.tex` : Rapport de stage complet
- `ARCHITECTURE_DECISIONS.md` : Décisions architecture
- `TESTING_REPORT.md` : Résultats tests
- `DIAGRAMME_ARCHITECTURE.md` : Schémas architecture
- `Document_de_Synthese_Integration_Modules_IA.md` : Synthèse intégration

### **Captures d'écran disponibles**
- `images/frauddetection_hybride.png` : Approche hybride
- `images/frauddetection_SHAP.png` : Explicabilité SHAP
- `images/frauddetection_graphe.png` : Analyse Neo4j
- `images/frauddetection_regles.png` : Règles métier
- `images/multibanking.png` : Interface Multi-Banking
- `images/moduletresorie.jpeg` : Module trésorerie (hors périmètre)
- `images/modulereporting.png` : Module reporting (hors périmètre)

---

## 🎯 RÉSUMÉ DES CORRECTIONS APPORTÉES

### **Modifications majeures**
1. **Slide dédiée à la contribution personnelle** (Slide 5) - répond à "Qu'est-ce que TOI tu as fait ?"
2. **Correction formulation parsers** : "3 formats principaux opérationnels + PAIN.001 partiellement intégré"
3. **Ajout schéma PivotTransaction** avec convergence visuelle des formats
4. **Explicitation du rôle du hash SHA-256** : traçabilité + déduplication
5. **Distinction claire développé vs intégré** pour Fraud Detection (ML existant)
6. **Animation fusion des scores** plus parlante que hyperparamètres
7. **Explicitation du "pourquoi" Neo4j** : transaction isolée vs réseau
8. **Correction "end-to-end"** : "pipeline complet" + mention limites
9. **Retrait "production-ready"** : "prêt pour intégration progressive"
10. **Ajout section limites** dans slide tests pour honnêteté
11. **Réduction à 12 slides** pour respecter 10 minutes
12. **Slide Avant→Après** pour raconter l'histoire en 20 secondes
13. **Frontend intégré à démonstration** (pas slide entière)

### **Formulations corrigées**
- "4 parsers développés from scratch" → "3 formats principaux opérationnels + PAIN.001 partiellement intégré"
- "14+ règles réglementaires conformes TRACFIN" → "Ensemble de règles métier et indicateurs de risque"
- "Pipeline end-to-end testé et validé" → "Pipeline complet : de l'import à l'analyse"
- "Production-ready" → "Fonctionnel, testé et prêt pour une intégration progressive"

---

**Document créé le :** 27 septembre 2026  
**Version** : 2.0 (corrigée selon analyse du rapport)  
**Auteur** : Oussema NEHDI  
**Projet** : Rapprochement Bancaire - ELITECOM