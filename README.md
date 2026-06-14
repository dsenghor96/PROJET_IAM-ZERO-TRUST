# 🔐 IAM Zero Trust Architecture - AWS

![IAM Basique vs Zero Trust](./IAM%20BASIQUE%20VS%20ZERO%20TRUST.png)

## 📋 Vue d'ensemble

Implémentation complète d'un modèle **IAM Zero Trust** sur AWS, passant d'une gestion basique des identités à une architecture sécurisée, automatisée et conforme aux principes Zero Trust.

Ce projet démontre la différence entre :
- **IAM Basique** : Créer un user, attacher une policy, terminé
- **IAM Zero Trust** : Construire un système qui se défend tout seul

## ❌ Le problème

Dans un environnement de production réel, l'approche IAM basique présente des risques critiques :
- Pas de structure multi-comptes
- Pas de MFA obligatoire
- Pas de rotation des credentials
- **Une seule clé compromise = toute l'infrastructure exposée**

## ✅ La solution

### Architecture Zero Trust complète

**1. AWS Organizations - Structure multi-comptes**
- Isolation dev/staging/production
- Séparation des responsabilités par OU (Organizational Units)
- Gestion centralisée des politiques de sécurité

**2. Service Control Policies (SCP)**
- Blocage de toute action sans MFA actif
- Application au niveau organisation
- Impossible de contourner, même pour les admins

**3. IAM Access Analyzer**
- Déploiement sur toute l'organisation
- Détection automatique des permissions trop larges
- Analyse des accès externes non autorisés
- Alertes en temps réel

**4. Rotation automatique des credentials**
- Lambda déclenchée automatiquement
- Désactivation des access keys expirées
- Aucune intervention manuelle requise

**5. Détection des sur-privilèges**
- Script Boto3 personnalisé
- Analyse des permissions en excès
- Génération de rapports automatiques
- Recommandations de least privilege

## 📊 Résultats quantifiés

| Métrique | Valeur |
|----------|--------|
| **Access key désactivée automatiquement** | 2,7 secondes |
| **Détection de sur-privilèges** | 1/2 users analysés |
| **Intervention manuelle post-déploiement** | 0 |
| **Couverture MFA** | 100% (enforcement via SCP) |

## 🏗️ Architecture

### IAM Basique
```
Utilisateur → Authentification manuelle → Ressource AWS
❌ Pas de contrôles continus
❌ Pas de surveillance automatique
❌ Risqué en production
```

### IAM Zero Trust
```
Utilisateur → Multi-facteurs + IP Restrict → Validation continue → Audit automatique → Ressource AWS
✅ MFA obligatoire
✅ Access Analyzer actif
✅ Audit automatisé
✅ Rotation des credentials
✅ Principe du moindre privilège
✅ CloudTrail/Audit
```

## 🛠️ Stack technique

**Services AWS**
- AWS Organizations
- IAM Access Analyzer
- Service Control Policies (SCP)
- AWS Lambda
- CloudWatch Events
- CloudTrail

**Développement**
- Python 3.x
- Boto3 (AWS SDK)
- Infrastructure as Code

## 🔑 Composants clés

### 1. Enforcement MFA via SCP
Policy qui refuse toute action AWS si MFA n'est pas actif sur la session.

### 2. Lambda de rotation automatique
Fonction déclenchée périodiquement qui :
- Détecte les access keys > 90 jours
- Les désactive automatiquement
- Notifie les utilisateurs concernés

### 3. Script d'analyse des privilèges
Outil Boto3 qui :
- Scanne tous les users/roles IAM
- Compare permissions accordées vs utilisées
- Génère un rapport de sur-privilèges
- Propose des policies optimisées

### 4. Access Analyzer
Configuration organisation-wide pour :
- Détecter les ressources partagées publiquement
- Identifier les accès cross-account non validés
- Générer des findings de sécurité

## 📈 Principes Zero Trust appliqués

| Principe | Implémentation |
|----------|----------------|
| **Never Trust, Always Verify** | MFA obligatoire + conditions IP |
| **Least Privilege Access** | Access Analyzer + rapport automatisé |
| **Assume Breach** | Isolation multi-compte + rotation credentials |
| **Verify Explicitly** | Audit continu via CloudTrail |
| **Minimize Blast Radius** | SCPs + permission boundaries |

## 🧠 Leçons apprises

> **IAM basique** c'est créer des users.  
> **IAM Zero Trust** c'est construire un système qui se défend tout seul.

La sécurité cloud ne se configure pas une fois - elle s'automatise.

### Différences clés

**Avant (IAM Basique)**
- Configuration manuelle
- Pas de contrôles continus
- Réaction aux incidents
- Credentials statiques
- Permissions trop larges

**Après (Zero Trust)**
- Automatisation complète
- Surveillance en temps réel
- Prévention proactive
- Rotation automatique
- Principe du moindre privilège

## 🎯 Cas d'usage

Ce modèle est adapté pour :
- Environnements de production avec multiples comptes AWS
- Organisations soumises à des normes de conformité (ISO 27001, SOC 2)
- Équipes nécessitant une séparation stricte dev/staging/prod
- Architectures nécessitant un audit de sécurité continu

## 📦 Fichiers du projet

- `IAM BASIQUE VS ZERO TRUST.png` - Diagramme d'architecture comparatif
- `POST LINKEDIN.txt` - Description complète du projet
- `Présentation - IAM Basique vs IAM Zero Trust.pdf` - Documentation détaillée

## 🚀 Prochaines améliorations possibles

- [ ] Just-in-Time Access avec approbation automatisée
- [ ] Break-glass procedure pour urgences
- [ ] Intégration AWS SSO pour federation
- [ ] Permission Boundaries pour les développeurs
- [ ] Dashboard CloudWatch custom pour métriques de sécurité

## 👤 Auteur

Projet réalisé dans le cadre de la formation **AWS re/Start** à **Orange Digital Center**.

---

**#AWS #IAM #ZeroTrust #CloudSecurity #Boto3 #Lambda #AWSOrganizations**