# 🎨 PLAN PRÉSENTATION CANVA V3 - DESIGN ARTISTIQUE & INNOVANT
## Stage ELITECOM (2 mois) - Présentation Soutenance

---

## 🎯 PHILOSOPHIE DE DESIGN

### **Approche Visuelle**
- **Style minimaliste & moderne** : Clean design avec espaces négatifs généreux
- **Gradient sophistiqué** : Dégradés subtils bleu-violet-orange pour dynamisme
- **Typographie hiérarchique** : Tailles progressives pour guider l'œil
- **Éléments visuels organiques** : Formes fluides et courbes pour innovation
- **Palette cohérente** : Couleurs ELITECOM avec accents modernes

### **Tailles de police**
- **Titres principaux** : 48-56pt (Montserrat Bold)
- **Sous-titres** : 32-36pt (Montserrat Semi-Bold)
- **Corps de texte** : 18-22pt (Open Sans Regular)
- **Légendes** : 14-16pt (Open Sans Light)
- **Code/technique** : 16-18pt (Fira Code Mono)

### **Palette de couleurs**
- **Principal** : Bleu profond (#1a365d → #2980b9)
- **Accent** : Orange vibrant (#e67e22 → #f39c12)
- **Succès** : Émeraude (#27ae60)
- **Attention** : Rouge corail (#c0392b)
- **Neutre** : Gris ardoise (#4a5568)
- **Fond** : Blanc cassé (#f7fafc) ou léger dégradé

---

## 📊 STRUCTURE GLOBALE (14 SLIDES - 10 MINUTES)

---

## **SLIDE 1 : PAGE DE GARDE IMPACTANTE**

**Design** :
- Fond dégradé diagonal bleu-violet avec éléments géométriques abstraits
- Logo ENSI (en haut gauche, 15% taille) + Logo ELITECOM (en haut droite, 15%)
- Photo professionnelle centrée (cercle avec bordure subtile)
- Titre en grand typographie : "Conception & Développement de Modules Intelligents"
- Sous-titre : "Plateforme SaaS d'Intelligence Financière"
- Informations en bas : Nom, Encadrant, Période, Organisme

**Contenu** :
```
CONCEPTION & DÉVELOPPEMENT
DE MODULES INTELLIGENTS

Plateforme SaaS d'Intelligence Financière

Oussema NEHDI
Encadrant : Hedi ZOUARI
7 juillet - 7 septembre 2026
ELITECOM
```

**Éléments visuels** :
- Formes géométriques abstraites en arrière-plan
- Icônes subtils (code, AI, security)
- Timeline visuelle des 8 semaines

**Temps** : 15 secondes

---

## **SLIDE 2 : LE CONTEXTE INNOVANT**

**Design** :
- Layout asymétrique moderne
- Grande capture du dashboard BankMatch (60% droite)
- Texte structuré (40% gauche)
- Icônes pour chaque point clé

**Contenu** :
```
ELITECOM : L'innovation financière

🏢 Entreprise
Solutions numériques pour le secteur financier

🚀 Projet BankMatch
Plateforme SaaS d'intelligence financière

💼 Mon périmètre
Développement from scratch de 2 modules clés

⏱️ Durée
8 semaines de développement intensif
```

**Capture d'écran** : `images/saas_platform_overview.png` ou `images/dashboard_visualisation.png`

**Temps** : 35 secondes

---

## **SLIDE 3 : LA PROBLÉMATIQUE TECHNIQUE**

**Design** :
- Schéma visuel du problème (avant/après)
- 3 mini-captures côte à côte des formats
- Flèches animées montrant la complexité
- Icônes "challenge" vs "solution"

**Contenu** :
```
DU CHAOS À L'HARMONIE

❌ LE PROBLÈME
Formats disparates : CSV, CAMT.053, MT940
Structures différentes pour mêmes données
Traitement manuel et complexe

✅ LA SOLUTION
Normalisation vers schéma pivot unique
Parsing multi-format automatisé
Validation stricte + analyse de risque
```

**Captures d'écran** :
- `images/multibanking_upload.png` (import)
- Mini-captures formats CSV, CAMT, MT940

**Temps** : 45 secondes

---

## **SLIDE 4 : ARCHITECTURE MICROSERVICES**

**Design** :
- Diagramme d'architecture élégant avec icônes
- Zone colorée pour montrer périmètre développé
- Flèches de communication animées
- Badges "Développé" vs "Existant"

**Contenu** :
```
ARCHITECTURE : MON PÉRIMÈTRE

🔵 Multi-Banking (Port 8010)
✓ Parsing, normalisation, validation
✓ Développé from scratch

🟠 Fraud Detection (Port 8005)  
✓ Intégration ML existant
✓ Rules Engine développé
✓ JWT + retry implémenté

⚪ Frontend Angular (Port 4200)
Interface utilisateur (hors périmètre)

🔐 Communication
JWT + retry exponentiel
```

**Visuel** : Schéma d'architecture avec périmètre délimité

**Temps** : 50 secondes

---

## **SLIDE 5 : MA CONTRIBUTION RÉELLE**

**Design** :
- Layout en deux colonnes avec bordure visuelle
- Icônes checkmark pour éléments développés
- Barres de progression visuelles
- Statistiques chiffrées en grand

**Contenu** :
```
CE QUE J'AI RÉELLEMENT DÉVELOPPÉ

📊 Multi-Banking (FROM SCRATCH)
✓ Parsers CSV / CAMT.053 / MT940
✓ Parser PAIN.001 (intégration partielle)
✓ Normalisation PivotTransaction
✓ Validation + détection doublons
✓ API Multi-Banking FastAPI
✓ 28 tests unitaires

🤖 Fraud Detection (INTÉGRATION)
✓ Service Fraud Detection FastAPI
✓ Intégration modèles ML existants
✓ Rules Engine développé (9+ règles)
✓ SHAP intégré
✓ JWT + retry implémenté
✓ 71 tests unitaires

📈 Résultats
134 tests PASSED
2 modules fonctionnels
Pipeline complet opérationnel
```

**Visuel** : Tableau comparatif avec barres de progression

**Temps** : 50 secondes

---

## **SLIDE 6 : MULTI-BANKING - PARSING INTELLIGENT**

**Design** :
- Schéma de convergence visuel (formats → pivot)
- Icônes pour chaque format
- Code snippet stylisé du modèle pivot
- Capture d'écran de l'interface

**Contenu** :
```
INGESTION MULTI-FORMAT & NORMALISATION

🔄 Formats opérationnels
CSV ✓ | CAMT.053 ✓ | MT940 ✓ | PAIN.001 ~

🎯 Schéma PivotTransaction
account_iban, value_date, amount, currency
reference, source_format, balance_before/after

🔒 Hash SHA-256
Traçabilité unique par transaction
Déduplication intra-batch + inter-fichiers
Tolérance ±0.02€ (arrondi bancaire)

🐛 Bug fix MT940
Regex \w → [A-Za-z] (évite perte premier chiffre)
```

**Captures d'écran** :
- `images/multibanking_interface.png`
- `images/multibanking_upload.png`

**Temps** : 1 minute

---

## **SLIDE 7 : VALIDATION INTELLIGENTE**

**Design** :
- Diagramme de validation en cascade
- Formule mathématique stylisée
- Icônes de sécurité
- Animation de validation

**Contenu** :
```
VALIDATION EN 4 NIVEAUX AVEC TRAÇABILITÉ

🔍 Validation en cascade
IBAN → Date → Montant → Doublon

🔐 Hash SHA-256
Traçabilité : Identifiant unique par transaction
Déduplication : Détection intra-batch et inter-fichiers
Tolérance : ±0.02 EUR pour erreurs d'arrondi bancaire

✅ Contrôles implémentés
IBAN obligatoire
Date ISO valide
Montant non nul
Doublon exact + historique avec tolérance
```

**Visuel** : Diagramme de validation + formule de tolérance

**Temps** : 35 secondes

---

## **SLIDE 8 : FRAUD DETECTION - APPROCHE HYBRIDE**

**Design** :
- Diagramme hybride avec 3 branches (Rules, ML, Graph)
- Icônes pour chaque composant
- Flux animé de fusion des scores
- Capture du dashboard hybride

**Contenu** :
```
DÉTECTION DE FRAUDE : APPROCHE HYBRIDE

🧠 Composants ML (intégration)
XGBoost calibré ✓
Random Forest (benchmark) ✓
Isolation Forest (anomalies) ✓
SHAP (explicabilité) ✓

⚖️ Rules Engine (développé)
9+ règles métier avec scoring pondéré
Indicateurs comportementaux

🕸️ Neo4j (intégration)
Analyse relationnelle des transactions

🎯 Fusion des scores
Rules → ML → Neo4j → Score final
```

**Captures d'écran** :
- `images/frauddetection_hybride.png`
- `images/frauddetection_SHAP.png`

**Temps** : 1 minute

---

## **SLIDE 9 : RULES ENGINE - LOGIQUE MÉTIER**

**Design** :
- Tableau des règles avec poids visuels
- Badges de poids (100 = rouge, 50 = orange, 25 = vert)
- Capture du dashboard avec règles déclenchées
- Icônes pour chaque catégorie

**Contenu** :
```
RULES ENGINE : RÈGLES MÉTIER & SCORING

🎯 Règles développées avec poids

SEUIL_REGLEMENTAIRE >10 000€ [██████████] 100
MOTCLE_SENSIBLE Casino, Paris, Poker [██████████] 100
FRACTIONNEMENT_SUSPECT Structuring [█████████░] 90
CHANGEMENT_GEOLOC Nouveau pays [████████░░] 85
RETRAIT_CASH_IMPORTANT >5 000€ [████████░░] 80
CHANGEMENT_DEVICE Nouveau device [███████░░░] 70
MONTANT_ANORMAL Ratio inhabituel [███████░░░] 75
MONTANT_EXCEPTIONNEL x8 moyenne [██████░░░░] 60
PAIEMENT_REPETITIF Doublons [██████░░░░] 60
VELOCITE_ANORMALE >3 tx/15min [████░░░░░░] 40
HORAIRE_ATYPIQUE 1h-5h [███░░░░░░░] 25

📊 Indicateurs comportementaux
Compte dormant (>90 jours)
Nouvel IBAN bénéficiaire
Paiements répétitifs
```

**Capture d'écran** : `images/frauddetection_regles.png`

**Temps** : 45 secondes

---

## **SLIDE 10 : NEO4J - ANALYSE RELATIONNELLE**

**Design** :
- Graphe Neo4j stylisé avec nœuds colorés
- Exemple de réseau de fraude
- Icônes de réseau
- Texte explicatif avec mise en évidence

**Contenu** :
```
NEO4J : UNE TRANSACTION ISOLÉE PEUT SEMBLER NORMALE

SON RÉSEAU DE RELATIONS PEUT RÉVÉLER UNE ANOMALIE

🕸️ Pourquoi une base graphe ?
Transaction isolée = normale ✅
Réseau de relations = fraude détectée ❌

📊 Exemple de réseau
Compte A → Transaction → Compte B → Transaction → Compte C

🔍 Nœuds & Relations
Nœuds : Account, Transaction, Alert
Relations : SENT, RECEIVED_BY, FLAGS

🎯 Use cases
Réseaux de fraude
Paiements circulaires
Collusion
Comptes mules
```

**Capture d'écran** : `images/frauddetection_graphe.png`

**Temps** : 40 secondes

---

## **SLIDE 11 : SÉCURITÉ & INTÉGRATION**

**Design** :
- Diagramme de séquence JWT animé
- Icônes de sécurité
- Badges de configuration
- Timeline de retry

**Contenu** :
```
SÉCURITÉ JWT & RÉSILIENCE

🔐 Authentification inter-services
JWT HS256 avec secret partagé
Tokens internes : 30 minutes expiration
FRAUD_INTERNAL_SECRET sécurisé

🔄 Retry exponentiel
3 tentatives maximum
Délai initial : 0.5s
Backoff : x2 à chaque tentative

📊 Logging structuré
JSON avec request_id (UUID)
Traçabilité cross-service
X-Request-ID dans responses

✅ Health checks
Docker HEALTHCHECK configuré
Monitoring actif
```

**Visuel** : Diagramme de séquence d'authentification JWT

**Temps** : 40 secondes

---

## **SLIDE 12 : TESTS & RÉSULTATS**

**Design** :
- Graphique circulaire des tests
- Tableau réalisé vs limites
- Badges de statut
- Captures des résultats

**Contenu** :
```
134 TESTS AUTOMATISÉS : VALIDATION RIGOUREUSE

📊 Répartition des tests
Multi-Banking : 28 tests (parsers, validation, integration)
Fraud Detection : 71 tests (règles, ML, API, auth, 2FA, graphe)
Frontend-Backend : 35 tests

✅ Réalisé
3 formats principaux opérationnels
134 tests PASSED
Pipeline Multi-Banking → Fraud Detection
JWT + ML + règles + graphes + SHAP

⚠️ Limites
PAIN.001 partiellement intégré
E2E réel non couvert (tests avec mocks)
Retry/backoff partiellement testé
BankMatch désactivé (contrat API en cours)
```

**Visuel** : Graphique camembert + tableau réalisé/limites

**Temps** : 50 secondes

---

## **SLIDE 13 : DÉMONSTRATION VISUELLE**

**Design** :
- 3 captures d'écran en grille
- Annotations et flèches explicatives
- Labels pour chaque capture
- Mise en page équilibrée

**Contenu** :
```
DE LA THÉORIE À LA PRATIQUE

📷 Capture 1 : Multi-Banking
Interface d'import et parsing multi-format
Validation en temps réel

📷 Capture 2 : Fraud Detection
Dashboard hybride avec scoring
Analyse SHAP et explicabilité

📷 Capture 3 : Neo4j Graph
Visualisation des réseaux relationnels
Détection de patterns de fraude
```

**Captures d'écran** :
- `images/multibanking_interface.png`
- `images/frauddetection_hybride.png`
- `images/frauddetection_graphe.png`

**Temps** : 45 secondes

---

## **SLIDE 14 : BILAN & PERSPECTIVES**

**Design** :
- Mindmap des compétences
- Roadmap visuelle des améliorations
- Icônes pour chaque compétence
- Timeline future

**Contenu** :
```
COMPÉTENCES ACQUISES & PISTES D'ÉVOLUTION

🎓 Compétences techniques
Python/FastAPI, Parsing multi-format
Intégration ML, Tests automatisés
JWT, Neo4j, SHAP

📋 Compétences méthodologiques
Autonomie, Interopérabilité services
Documentation technique, Architecture microservices

🚀 Perspectives
Sécurité JWT (RS256 pour production)
CI/CD automatisé
Tests E2E avec services réels
Finalisation intégration BankMatch
Configuration monitoring complète
```

**Visuel** : Mindmap compétences + roadmap améliorations

**Temps** : 35 secondes

---

## **SLIDE 15 : REMERCIEMENTS**

**Design** :
- Layout centré et élégant
- Photos/logos stylisés
- Typographie gracieuse
- Fond subtil

**Contenu** :
```
REMERCIEMENTS

🙏 Hedi ZOUARI
Encadrant professionnel ELITECOM

👥 Équipe technique ELITECOM
Accueil chaleureux et disponibilité

🎓 ENSI
Enseignements et formation de qualité

❤️ Famille et proches
Soutien et encouragement
```

**Visuel** : Photo équipe ou logos ENSI + ELITECOM

**Temps** : 15 secondes

---

## **SLIDE 16 : QUESTIONS & RÉPONSES**

**Design** :
- Layout minimaliste
- QR code stylisé
- Contact information claire
- Icônes de communication

**Contenu** :
```
QUESTIONS & RÉPONSES

📧 Contact
oussema.nehdi@ensi.tn

🔗 GitHub
github.com/oussemanehdi2004/Rapprochement-Bancaire

❓ Espace pour questions du jury
```

**Visuel** : QR code vers repository GitHub

**Temps** : Selon questions

---

## 🎨 RECOMMANDATIONS DESIGN CANVA

### **Éléments visuels à utiliser**
- **Dégradés** : Bleu (#1a365d → #2980b9), Orange (#e67e22 → #f39c12)
- **Ombres** : Soft shadows pour profondeur (box-shadow: 0 4px 6px rgba(0,0,0,0.1))
- **Bordures** : Subtles borders avec radius (border-radius: 8px)
- **Espacement** : Generous whitespace (padding: 24px, margin: 16px)
- **Icônes** : FontAwesome ou Material Icons (consistency)
- **Formes** : Organic shapes pour innovation

### **Typographie**
- **Titres** : Montserrat Bold (Google Fonts)
- **Sous-titres** : Montserrat Semi-Bold
- **Corps** : Open Sans Regular
- **Code** : Fira Code Mono
- **Légendes** : Open Sans Light

### **Palette de couleurs**
```css
--primary-dark: #1a365d;
--primary: #2980b9;
--primary-light: #3498db;
--accent: #e67e22;
--accent-light: #f39c12;
--success: #27ae60;
--danger: #c0392b;
--neutral: #4a5568;
--neutral-light: #718096;
--bg-light: #f7fafc;
--bg-white: #ffffff;
```

### **Captures d'écran à intégrer**
**Multi-Banking** :
- `images/multibanking_interface.png` - Interface principale
- `images/multibanking_upload.png` - Upload de fichier

**Fraud Detection** :
- `images/frauddetection_hybride.png` - Approche hybride
- `images/frauddetection_SHAP.png` - Explicabilité SHAP
- `images/frauddetection_graphe.png` - Analyse Neo4j
- `images/frauddetection_regles.png` - Règles métier
- `images/frauddetection_analyze.png` - Analyse en cours

**Dashboard** :
- `images/dashboard_visualisation.png` - Vue d'ensemble
- `images/saas_platform_overview.png` - Plateforme SaaS

### **Mise en page recommandée**
- **Grille** : 12 colonnes pour alignement
- **Espacement** : 8px grid system
- **Contraste** : Ratio minimum 4.5:1 pour accessibilité
- **Hiérarchie** : Taille progressive des éléments
- **Animation** : Subtle transitions pour modernité

---

## 📝 NOTES POUR L'ORATEUR

### **Gestion du temps (10 minutes)**
- **Slide 1** : 15 secondes (titre)
- **Slide 2** : 35 secondes (contexte)
- **Slide 3** : 45 secondes (problématique)
- **Slide 4** : 50 secondes (architecture)
- **Slide 5** : 50 secondes (contribution)
- **Slide 6** : 1 minute (Multi-Banking)
- **Slide 7** : 35 secondes (validation)
- **Slide 8** : 1 minute (Fraud Detection)
- **Slide 9** : 45 secondes (Rules Engine)
- **Slide 10** : 40 secondes (Neo4j)
- **Slide 11** : 40 secondes (sécurité)
- **Slide 12** : 50 secondes (tests)
- **Slide 13** : 45 secondes (démonstration)
- **Slide 14** : 35 secondes (bilan)
- **Slide 15** : 15 secondes (remerciements)
- **Slide 16** : selon questions (Q&A)

**Total** : ≈ 10 minutes

### **Points clés à souligner**
- **From scratch** : Développement complet from zéro des 2 modules
- **Bug fix MT940** : Correction regex importante (histoire technique)
- **134 tests** : Validation rigoureuse mais avec mocks (pas E2E réel)
- **Approche hybride** : Combinaison règles + ML + graphe
- **Explicabilité SHAP** : Pas de boîte noire
- **Intégration vs développement** : Distinction claire
- **Limites assumées** : Honnêteté sur ce qui n'est pas encore fait

### **Formulations précises**
- ✅ "3 formats principaux opérationnels + PAIN.001 partiellement intégré"
- ✅ "Ensemble de règles métier et indicateurs de risque"
- ✅ "Pipeline complet : de l'import à l'analyse"
- ✅ "Fonctionnel, testé et prêt pour une intégration progressive"

### **Questions anticipées**
1. **Qu'est-ce que VOUS avez réellement fait ?**
   - Slide 5 dédiée à ma contribution personnelle

2. **Pourquoi Float vs Decimal pour les montants ?**
   - Compatibilité ML, tolérance ±0.02 EUR gère les erreurs d'arrondi

3. **Pourquoi HS256 vs RS256 pour JWT ?**
   - Simplicité développement, RS256 recommandé en production

4. **Pourquoi intégration BankMatch désactivée ?**
   - Contrat API en cours de finalisation

5. **Comment gérer la montée en charge ?**
   - Docker Compose prêt, scaling horizontal possible

---

## 🎯 STRATÉGIE D'INTÉGRATION DES CAPTURES D'ÉCRAN

### **Approche recommandée**
1. **Slide dédiée pour démonstration** (Slide 13) avec 3 captures en grille
2. **Intégration contextuelle** dans les slides techniques :
   - Slide 2 : Dashboard overview
   - Slide 6 : Multi-Banking interface
   - Slide 8 : Fraud Detection hybride + SHAP
   - Slide 9 : Rules Engine dashboard
   - Slide 10 : Neo4j graph

### **Taille et placement**
- **Grande** : Slide dédiée (60-70% de la slide)
- **Moyenne** : Intégration contextuelle (40-50% de la slide)
- **Petite** : Illustrations (20-30% de la slide)

### **Annotations**
- Ajouter des flèches et labels explicatifs
- Encadrer les éléments importants
- Utiliser des badges pour les statuts

---

**Document créé le :** 28 septembre 2026  
**Version** : 3.0 (Design artistique & innovant)  
**Auteur** : Oussema NEHDI  
**Projet** : Rapprochement Bancaire - ELITECOM