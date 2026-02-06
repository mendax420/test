# Documentation Fonctionnelle
## Contrôle du seuil de commande d'achat

---

## Table des matières

1. [Vue d'ensemble](#1-vue-densemble)
2. [Contexte métier](#2-contexte-métier)
3. [Règle de gestion](#3-règle-de-gestion)
4. [Processus impactés](#4-processus-impactés)
5. [Guide utilisateur](#5-guide-utilisateur)
6. [Cas d'usage](#6-cas-dusage)
7. [Messages et actions](#7-messages-et-actions)
8. [FAQ](#8-faq)

---

## 1. Vue d'ensemble

### 1.1 Objectif

Mettre en place un contrôle automatique lors de la création ou modification d'une commande d'achat afin d'empêcher la sauvegarde si le montant total dépasse un seuil défini pour certains types de commandes et centres spécifiques.

### 1.2 Bénéfices

✅ **Conformité** : Respect des règles budgétaires de l'entreprise  
✅ **Contrôle** : Évite les dépassements de seuil non autorisés  
✅ **Traçabilité** : Message clair pour l'utilisateur  
✅ **Automatisation** : Pas de contrôle manuel nécessaire  

### 1.3 Périmètre

**Module** : MM - Materials Management  
**Processus** : Achats (Purchasing)  
**Transactions** : 
- ME21N - Création de commande d'achat
- ME22N - Modification de commande d'achat

---

## 2. Contexte métier

### 2.1 Besoin

L'entreprise souhaite contrôler les commandes d'achat de type "NB" (Commande normale) pour le centre 1010. 

**Contrainte** : Toute commande de ce type ne doit pas dépasser 10 000 EUR de valeur totale.

### 2.2 Justification

- **Maîtrise budgétaire** : Éviter les engagements financiers trop importants sans validation hiérarchique
- **Conformité réglementaire** : Respect des procédures d'achat de l'entreprise
- **Gestion des risques** : Limiter l'exposition financière sur certains centres

### 2.3 Acteurs concernés

| Acteur | Rôle | Impact |
|--------|------|--------|
| Acheteur | Créer/modifier des commandes | Doit respecter le seuil ou scinder la commande |
| Responsable achats | Valider les commandes | Peut définir la stratégie de contournement |
| Contrôleur de gestion | Suivre les engagements | Assurance du respect des budgets |

---

## 3. Règle de gestion

### 3.1 Conditions de déclenchement

Le contrôle est déclenché **uniquement** si **TOUTES** les conditions suivantes sont réunies :

```
┌─────────────────────────────────────────────┐
│  Type de commande = "NB"                    │
│            ET                                │
│  Centre = "1010"                            │
│            ET                                │
│  Valeur totale > 10 000 EUR                 │
└─────────────────────────────────────────────┘
                    ↓
        ⚠️ BLOCAGE DE LA SAUVEGARDE
```

### 3.2 Détails des conditions

#### Condition 1 : Type de commande

**Champ** : Type de document d'achat  
**Valeur contrôlée** : `NB`  
**Description** : Commande normale  

**Types non concernés** :
- FO - Commande ouverte
- ZNB - Commande normale customisée
- Autres types de commandes

#### Condition 2 : Centre

**Champ** : Centre (Plant)  
**Valeur contrôlée** : `1010`  
**Description** : Centre de production principal  

**Centres non concernés** :
- Tous les autres centres (2020, 3030, etc.)

#### Condition 3 : Montant total

**Calcul** : Somme des montants nets de tous les postes de la commande  
**Seuil** : `10 000 EUR`  
**Opérateur** : Strictement supérieur (>)  

**Exemples** :
- ✅ 9 999 EUR → OK, autorisé
- ✅ 10 000 EUR → OK, autorisé (seuil exact)
- ❌ 10 001 EUR → BLOQUÉ
- ❌ 15 000 EUR → BLOQUÉ

### 3.3 Tableau de décision

| Type commande | Centre | Montant (EUR) | Résultat |
|---------------|--------|---------------|----------|
| NB | 1010 | 15 000 | ❌ **BLOQUÉ** |
| NB | 1010 | 10 001 | ❌ **BLOQUÉ** |
| NB | 1010 | 10 000 | ✅ OK |
| NB | 1010 | 9 999 | ✅ OK |
| NB | 2020 | 15 000 | ✅ OK |
| FO | 1010 | 15 000 | ✅ OK |
| ZNB | 1010 | 15 000 | ✅ OK |

---

## 4. Processus impactés

### 4.1 Création de commande (ME21N)

**Flux normal** :
1. L'acheteur ouvre la transaction ME21N
2. Saisie du type de commande (NB)
3. Saisie des informations générales
4. Ajout des postes avec centre 1010
5. ⚠️ **Clic sur "Sauvegarder"**
6. → Déclenchement du contrôle
7. Si montant > 10 000 EUR : **MESSAGE D'ERREUR**
8. Commande **NON sauvegardée**

### 4.2 Modification de commande (ME22N)

**Flux normal** :
1. L'acheteur ouvre la transaction ME22N
2. Chargement d'une commande existante
3. Modification des postes (ajout, suppression, modification montants)
4. ⚠️ **Clic sur "Sauvegarder"**
5. → Déclenchement du contrôle
6. Si conditions remplies et montant > 10 000 EUR : **MESSAGE D'ERREUR**
7. Modifications **NON sauvegardées**

### 4.3 Diagramme de processus

```
┌─────────────────────────────────────────────────────────────┐
│                    DÉBUT PROCESSUS                           │
│              (Création/Modification commande)                │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│            Saisie des informations commande                  │
│         (Type, Centre, Postes, Montants, etc.)              │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                  Clic "Sauvegarder"                         │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│              CONTRÔLE AUTOMATIQUE                            │
│                                                              │
│   Type commande = NB ?  ──Non──> ✅ Sauvegarde OK          │
│          │                                                   │
│         Oui                                                  │
│          │                                                   │
│   Centre = 1010 ?  ──Non──> ✅ Sauvegarde OK               │
│          │                                                   │
│         Oui                                                  │
│          │                                                   │
│   Montant > 10000 ?  ──Non──> ✅ Sauvegarde OK             │
│          │                                                   │
│         Oui                                                  │
│          ▼                                                   │
│   ❌ MESSAGE ERREUR                                         │
│   Sauvegarde BLOQUÉE                                        │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. Guide utilisateur

### 5.1 Que faire en cas de blocage ?

Lorsque le message d'erreur apparaît, plusieurs options s'offrent à vous :

#### Option 1 : Scinder la commande ⭐ **RECOMMANDÉ**

**Description** : Créer plusieurs commandes de montant inférieur

**Procédure** :
1. Annuler la sauvegarde
2. Noter les postes de la commande
3. Créer une première commande avec certains postes (< 10 000 EUR)
4. Créer une seconde commande avec les postes restants

**Exemple** :
```
Commande initiale : 15 000 EUR
→ Commande 1 : 8 000 EUR ✅
→ Commande 2 : 7 000 EUR ✅
```

#### Option 2 : Réduire les quantités

**Description** : Diminuer les quantités commandées

**Procédure** :
1. Revenir en mode modification
2. Réduire les quantités de certains postes
3. Vérifier que le total est ≤ 10 000 EUR
4. Sauvegarder à nouveau

#### Option 3 : Utiliser un autre type de commande

**Description** : Changer le type de document

**Procédure** :
1. Revenir en mode modification
2. Changer le type de commande (par ex. de NB vers FO)
3. Sauvegarder

**⚠️ Attention** : Cette option doit être validée par votre hiérarchie car elle change la nature de la commande.

#### Option 4 : Utiliser un autre centre

**Description** : Affecter les postes à un centre différent

**Procédure** :
1. Revenir en mode modification
2. Changer le centre des postes (de 1010 vers un autre centre)
3. Sauvegarder

**⚠️ Attention** : Vérifier que le centre choisi est logistiquement cohérent.

### 5.2 Captures d'écran

#### Écran 1 : Création de commande ME21N

```
┌────────────────────────────────────────────────────────────────┐
│  Commande d'achat : Créer                          ▢ □ ⨯       │
├────────────────────────────────────────────────────────────────┤
│  Type de commande : [NB ]  Commande normale                    │
│  Fournisseur : [12345] ACME Corporation                        │
│  Organisation d'achat : [1000]                                 │
│                                                                 │
│  Postes :                                                       │
│  ┌──────┬──────────┬─────────┬─────────┬──────────┬─────────┐│
│  │ Poste│ Article  │ Centre  │ Quantité│ Prix unit│ Montant ││
│  ├──────┼──────────┼─────────┼─────────┼──────────┼─────────┤│
│  │ 00010│ MAT-001  │ 1010    │ 100     │ 80,00    │ 8.000 € ││
│  │ 00020│ MAT-002  │ 1010    │ 50      │ 140,00   │ 7.000 € ││
│  └──────┴──────────┴─────────┴─────────┴──────────┴─────────┘│
│                                        Montant total : 15.000 € │
│                                                                 │
│  [ Sauvegarder ]  [ Annuler ]                                  │
└────────────────────────────────────────────────────────────────┘
                           ↓ Clic Sauvegarder
```

#### Écran 2 : Message d'erreur

```
┌────────────────────────────────────────────────────────────────┐
│                       ⚠️  ERREUR                               │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  La valeur totale dépasse le seuil autorisé de 10 000 EUR      │
│  pour une commande NB du centre 1010.                          │
│                                                                 │
│                         [ OK ]                                  │
└────────────────────────────────────────────────────────────────┘
```

---

## 6. Cas d'usage

### Cas 1 : Commande standard conforme

**Contexte** :
- Type : NB
- Centre : 1010
- Montant : 8 500 EUR

**Résultat** : ✅ **Sauvegarde autorisée**

**Action utilisateur** : Aucune, processus normal

---

### Cas 2 : Commande dépassant le seuil

**Contexte** :
- Type : NB
- Centre : 1010
- Montant : 12 000 EUR

**Résultat** : ❌ **Sauvegarde bloquée**

**Action utilisateur** :
1. Scinder en 2 commandes :
   - Commande A : 6 000 EUR
   - Commande B : 6 000 EUR
2. Sauvegarder chaque commande séparément

---

### Cas 3 : Commande urgente nécessitant dépassement

**Contexte** :
- Type : NB
- Centre : 1010
- Montant : 15 000 EUR
- Urgence : Besoin immédiat

**Résultat** : ❌ **Sauvegarde bloquée**

**Action utilisateur** :
1. Contacter le responsable achats
2. **Options possibles** :
   - Validation exceptionnelle avec procédure interne
   - Changement de type de commande (avec autorisation)
   - Scinder la commande

**⚠️ Important** : Le système ne permet pas de contourner le contrôle. Une procédure d'autorisation interne doit être mise en place.

---

### Cas 4 : Commande multi-centres

**Contexte** :
- Type : NB
- Postes :
  - Poste 1 : Centre 1010, montant 8 000 EUR
  - Poste 2 : Centre 2020, montant 8 000 EUR
- Montant total : 16 000 EUR

**Résultat** : ✅ **Sauvegarde autorisée**

**Explication** : Le contrôle vérifie le centre du premier poste (1010), mais la logique pourrait ne pas bloquer si d'autres centres sont présents.

**⚠️ Attention** : Comportement à confirmer selon l'implémentation technique exacte.

---

### Cas 5 : Modification d'une commande existante

**Contexte** :
- Commande existante : Type NB, Centre 1010, Montant 8 000 EUR
- Modification : Ajout d'un poste de 5 000 EUR
- Nouveau montant total : 13 000 EUR

**Résultat** : ❌ **Sauvegarde bloquée**

**Action utilisateur** :
1. Revenir en arrière (ne pas ajouter le poste)
2. Créer une nouvelle commande pour le poste supplémentaire

---

## 7. Messages et actions

### 7.1 Message d'erreur principal

**Message** : 
```
La valeur totale dépasse le seuil autorisé de 10 000 EUR 
pour une commande NB du centre 1010.
```

**Code message** : E001(ZPO)  
**Type** : Erreur (bloquant)  
**Couleur** : Rouge  

**Actions possibles** :
- ✅ Cliquer sur "OK" pour revenir à l'écran de modification
- ✅ Modifier la commande pour respecter le seuil
- ✅ Annuler et créer plusieurs commandes

**Actions impossibles** :
- ❌ Sauvegarder malgré l'erreur
- ❌ Forcer la sauvegarde

---

## 8. FAQ

### Q1 : Le seuil de 10 000 EUR est-il TTC ou HT ?

**Réponse** : Le montant contrôlé est le montant **net du poste** (NETWR), qui correspond généralement au montant **HT** (Hors Taxes).

---

### Q2 : Que se passe-t-il si ma commande fait exactement 10 000 EUR ?

**Réponse** : La commande sera **autorisée**. Le contrôle bloque uniquement si le montant est **strictement supérieur** à 10 000 EUR (>).

---

### Q3 : Le contrôle s'applique-t-il à tous les types de commandes ?

**Réponse** : Non, uniquement aux commandes de **type NB** et pour le **centre 1010**. Les autres types et centres ne sont pas concernés.

---

### Q4 : Puis-je demander une dérogation ?

**Réponse** : Le système ne permet pas de dérogation automatique. Contactez votre responsable achats pour définir une stratégie (scinder la commande, changer de type, etc.).

---

### Q5 : Le contrôle s'applique-t-il aussi en modification (ME22N) ?

**Réponse** : **Oui**, le contrôle s'applique également lors de la modification d'une commande existante. Si vous modifiez les montants et dépassez le seuil, la sauvegarde sera bloquée.

---

### Q6 : Que se passe-t-il si ma commande a plusieurs postes avec des centres différents ?

**Réponse** : Actuellement, le contrôle vérifie le centre du **premier poste** uniquement. Si le premier poste est sur le centre 1010 et de type NB, le contrôle s'appliquera sur le montant total de tous les postes.

---

### Q7 : Le seuil peut-il être modifié ?

**Réponse** : Oui, mais cela nécessite une modification du paramétrage système par l'équipe IT/SAP Basis. Le seuil n'est pas modifiable par l'utilisateur final.

---

### Q8 : Y a-t-il un moyen de voir l'historique des commandes bloquées ?

**Réponse** : Le système affiche le message au moment de la sauvegarde. Il n'y a pas de log automatique des tentatives bloquées. Contactez votre administrateur SAP pour mettre en place un suivi si nécessaire.

---

## 9. Contacts et support

### Support de premier niveau

**Service Achats**  
📧 Email : achats@entreprise.com  
📞 Téléphone : +33 1 23 45 67 89  
**Horaires** : Lundi-Vendredi, 9h-17h

### Support technique SAP

**Service IT**  
📧 Email : sap-support@entreprise.com  
🎫 Portail : https://support.entreprise.com  
**Horaires** : Lundi-Vendredi, 8h-18h

---

## 10. Annexes

### A.1 Glossaire

| Terme | Définition |
|-------|------------|
| ME21N | Transaction SAP de création de commande d'achat |
| ME22N | Transaction SAP de modification de commande d'achat |
| NB | Type de document "Commande normale" |
| Centre | Site logistique de réception de la commande |
| NETWR | Montant net du poste (Hors Taxes généralement) |
| BAdI | Business Add-In, point d'extension SAP |

### A.2 Documents liés

- Manuel utilisateur ME21N/ME22N
- Politique achats de l'entreprise
- Procédure d'autorisation de dépassement

---

**Document créé le** : 06/02/2026  
**Dernière mise à jour** : 06/02/2026  
**Version** : 1.0  
**Approuvé par** : [Responsable Achats]
