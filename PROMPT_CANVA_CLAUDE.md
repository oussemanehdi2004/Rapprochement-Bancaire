# 🎨 PROMPT DÉTAILLÉ POUR CLAUDE - MODIFICATION PRÉSENTATION CANVA

## ⚠️ INSTRUCTION IMPORTANTE

**LIEN DE LA PRÉSENTATION EXISTANTE** : https://canva.link/d1s6xfg8141rndu

🔴 **NE CRÉE PAS UNE NOUVELLE PRÉSENTATION**
🟢 **MODIFIE L'EXISTANTE** en appliquant les changements ci-dessous

Ouvre le lien, puis applique systématiquement les modifications de design et de contenu à chaque slide existante.

---

## 📋 INSTRUCTIONS GÉNÉRALES

MODIFIE la présentation existante à ce lien : https://canva.link/d1s6xfg8141rndu

Ne crée PAS une nouvelle présentation. Applique les modifications de design et de contenu suivantes à la présentation existante pour une soutenance de stage de 2 mois chez ELITECOM. La présentation doit être visuellement impressionnante, artistique et innovante tout en restant claire et lisible.

**Style global** : Minimaliste moderne avec éléments organiques, dégradés sophistiqués, typographie hiérarchique et espaces généreux.

---

## 🎨 SPÉCIFICATIONS DESIGN

### **Palette de couleurs**
```css
--primary-dark: #1a365d (bleu profond)
--primary: #2980b9 (bleu ELITECOM)
--primary-light: #3498db (bleu clair)
--accent: #e67e22 (orange vibrant)
--accent-light: #f39c12 (orange clair)
--success: #27ae60 (vert émeraude)
--danger: #c0392b (rouge corail)
--neutral: #4a5568 (gris ardoise)
--neutral-light: #718096 (gris clair)
--bg-light: #f7fafc (blanc cassé)
--bg-white: #ffffff (blanc pur)
```

### **Typographie**
- **Titres principaux** : Montserrat Bold, 48-56pt
- **Sous-titres** : Montserrat Semi-Bold, 32-36pt
- **Corps de texte** : Open Sans Regular, 18-22pt
- **Légendes** : Open Sans Light, 14-16pt
- **Code/technique** : Fira Code Mono, 16-18pt

### **Éléments visuels**
- **Dégradés** : Utiliser des dégradés subtils bleu-violet-orange
- **Ombres** : Soft shadows pour profondeur (box-shadow: 0 4px 6px rgba(0,0,0,0.1))
- **Bordures** : Subtles borders avec radius (border-radius: 8px)
- **Espacement** : Generous whitespace (padding: 24px, margin: 16px)
- **Icônes** : FontAwesome ou Material Icons (consistance)
- **Formes** : Organic shapes pour innovation

### **Mise en page**
- **Grille** : 12 colonnes pour alignement
- **Espacement** : 8px grid system
- **Contraste** : Ratio minimum 4.5:1 pour accessibilité
- **Hiérarchie** : Taille progressive des éléments

---

## 📊 STRUCTURE DES 16 SLIDES

### **SLIDE 1 : PAGE DE GARDE**
**Design** : Fond dégradé diagonal bleu-violet avec éléments géométriques abstraits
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
**Éléments** : Logo ENSI (haut gauche), Logo ELITECOM (haut droite), Photo professionnelle (cercle), Formes géométriques abstraites

---

### **SLIDE 2 : LE CONTEXTE INNOVANT**
**Design** : Layout asymétrique moderne, grande capture dashboard (60% droite)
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
**Capture** : Utiliser `images/saas_platform_overview.png` ou `images/dashboard_visualisation.png`

---

### **SLIDE 3 : LA PROBLÉMATIQUE TECHNIQUE**
**Design** : Schéma visuel avant/après, 3 mini-captures formats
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
**Captures** : `images/multibanking_upload.png` + mini-captures formats

---

### **SLIDE 4 : ARCHITECTURE MICROSERVICES**
**Design** : Diagramme architecture avec périmètre coloré, badges "Développé" vs "Existant"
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

---

### **SLIDE 5 : MA CONTRIBUTION RÉELLE**
**Design** : Deux colonnes avec bordure visuelle, barres de progression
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

---

### **SLIDE 6 : MULTI-BANKING - PARSING INTELLIGENT**
**Design** : Schéma convergence formats→pivot, code snippet stylisé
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
**Captures** : `images/multibanking_interface.png`, `images/multibanking_upload.png`

---

### **SLIDE 7 : VALIDATION INTELLIGENTE**
**Design** : Diagramme validation cascade, formule mathématique stylisée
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

---

### **SLIDE 8 : FRAUD DETECTION - APPROCHE HYBRIDE**
**Design** : Diagramme hybride 3 branches, flux animé fusion scores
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
**Captures** : `images/frauddetection_hybride.png`, `images/frauddetection_SHAP.png`

---

### **SLIDE 9 : RULES ENGINE - LOGIQUE MÉTIER**
**Design** : Tableau règles avec poids visuels, badges de couleur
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
**Capture** : `images/frauddetection_regles.png`

---

### **SLIDE 10 : NEO4J - ANALYSE RELATIONNELLE**
**Design** : Graphe Neo4j stylisé, nœuds colorés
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
**Capture** : `images/frauddetection_graphe.png`

---

### **SLIDE 11 : SÉCURITÉ & INTÉGRATION**
**Design** : Diagramme séquence JWT animé, icônes sécurité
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

---

### **SLIDE 12 : TESTS & RÉSULTATS**
**Design** : Graphique circulaire tests, tableau réalisé/limites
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

---

### **SLIDE 13 : DÉMONSTRATION VISUELLE**
**Design** : 3 captures en grille, annotations explicatives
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
**Captures** : `images/multibanking_interface.png`, `images/frauddetection_hybride.png`, `images/frauddetection_graphe.png`

---

### **SLIDE 14 : BILAN & PERSPECTIVES**
**Design** : Mindmap compétences, roadmap visuelle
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

---

### **SLIDE 15 : REMERCIEMENTS**
**Design** : Layout centré élégant, photos/logos stylisés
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

---

### **SLIDE 16 : QUESTIONS & RÉPONSES**
**Design** : Layout minimaliste, QR code stylisé
**Contenu** :
```
QUESTIONS & RÉPONSES

📧 Contact
oussema.nehdi@ensi.tn

🔗 GitHub
github.com/oussemanehdi2004/Rapprochement-Bancaire

❓ Espace pour questions du jury
```

---

## 🖼️ CAPTURES D'ÉCRAN À UTILISER

### **Fichiers disponibles dans `images/`**
- `multibanking_interface.png` - Interface Multi-Banking
- `multibanking_upload.png` - Upload de fichier
- `frauddetection_hybride.png` - Approche hybride
- `frauddetection_SHAP.png` - Explicabilité SHAP
- `frauddetection_graphe.png` - Analyse Neo4j
- `frauddetection_regles.png` - Règles métier
- `frauddetection_analyze.png` - Analyse en cours
- `dashboard_visualisation.png` - Vue d'ensemble
- `saas_platform_overview.png` - Plateforme SaaS

### **Placement recommandé**
- **Slide 2** : `dashboard_visualisation.png` ou `saas_platform_overview.png` (60% slide)
- **Slide 3** : `multibanking_upload.png` + mini-captures formats
- **Slide 6** : `multibanking_interface.png` ou `multibanking_upload.png` (40% slide)
- **Slide 8** : `frauddetection_hybride.png` + `frauddetection_SHAP.png` (50% slide)
- **Slide 9** : `frauddetection_regles.png` (60% slide)
- **Slide 10** : `frauddetection_graphe.png` (70% slide)
- **Slide 13** : 3 captures en grille équilibrée

---

## 🎯 CONSIGNES SPÉCIFIQUES

### **Taille du texte**
- **Titres** : GRAND et BOLD pour impact visuel
- **Sous-titres** : Visible mais pas dominant
- **Corps** : Lisible (18-22pt minimum)
- **Code** : Monospace, fond coloré subtil

### **Hiérarchie visuelle**
1. **Titre principal** - Plus grand élément
2. **Sous-titres** - Deuxième niveau
3. **Points clés** - Icônes + texte
4. **Détails** - Plus petit, grisé si nécessaire

### **Animations**
- Utiliser des transitions subtiles
- Éviter les animations distrayantes
- Faire apparaître les éléments progressivement si possible

### **Accessibilité**
- Contraste minimum 4.5:1
- Polices lisibles
- Espaces suffisants
- Icônes avec texte alternatif

---

## 📝 INSTRUCTIONS FINALES

1. **Ouvrir la présentation** : Accéder à https://canva.link/d1s6xfg8141rndu
2. **Appliquer la palette** : Modifier les couleurs existantes avec les codes spécifiés
3. **Modifier les 16 slides** : Remplacer le contenu existant par le nouveau contenu exact
4. **Améliorer le design** : Appliquer les recommandations de design (typographie, espacements, dégradés)
5. **Intégrer les captures** : Remplacer les images existantes par les nouvelles captures aux endroits indiqués
6. **Vérifier la lisibilité** : S'assurer que tout est lisible (18pt+)
7. **Tester l'export** : Exporter en PDF et vérifier la qualité
8. **Ajuster si nécessaire** : Faire les corrections finales

**Objectif** : Transformer la présentation existante en une version visuellement impressionnante, techniquement précise, et prête pour une soutenance professionnelle de 10 minutes.

---

**Document créé le :** 28 septembre 2026  
**Version** : 1.0  
**Auteur** : Oussema NEHDI  
**Projet** : Rapprochement Bancaire - ELITECOM