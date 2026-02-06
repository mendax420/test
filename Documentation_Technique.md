# Documentation Technique
## BAdI ME_PROCESS_PO_CUST - Contrôle du seuil de commande d'achat

---

## Table des matières

1. [Introduction](#1-introduction)
2. [Architecture](#2-architecture)
3. [Implémentation technique](#3-implémentation-technique)
4. [Structure du code](#4-structure-du-code)
5. [Détails techniques des méthodes](#5-détails-techniques-des-méthodes)
6. [Types de données et interfaces](#6-types-de-données-et-interfaces)
7. [Gestion des messages](#7-gestion-des-messages)
8. [Tests et validation](#8-tests-et-validation)
9. [Déploiement](#9-déploiement)
10. [Maintenance et évolution](#10-maintenance-et-évolution)

---

## 1. Introduction

### 1.1 Objectif

Ce document décrit l'implémentation technique du contrôle de seuil pour les commandes d'achat de type NB du centre 1010 dans les transactions ME21N et ME22N.

### 1.2 Périmètre technique

- **Module** : MM (Materials Management)
- **Transactions** : ME21N, ME22N
- **Type de développement** : Enhancement via BAdI
- **Langage** : ABAP OO (Object-Oriented)

### 1.3 Prérequis techniques

- SAP ECC 6.0 ou S/4HANA
- Accès aux transactions ME21N, ME22N
- Droits de modification sur le package Z_MM
- Connaissance des BAdIs SAP standard

---

## 2. Architecture

### 2.1 Vue d'ensemble

```
┌─────────────────────────────────────────────────────────────┐
│                     Transaction ME21N/ME22N                  │
│                     (Commande d'achat)                       │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      │ Sauvegarde
                      ▼
┌─────────────────────────────────────────────────────────────┐
│              Framework BAdI Standard SAP                     │
│           Enhancement Spot: ME_PROCESS_PO_CUST               │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      │ Appel méthode CHECK
                      ▼
┌─────────────────────────────────────────────────────────────┐
│          Classe d'implémentation custom                      │
│          ZCL_IM_ME_PROCESS_PO_CUST                          │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  METHOD if_ex_me_process_po_cust~check               │  │
│  │                                                       │  │
│  │  1. Récupération données en-tête (type document)     │  │
│  │  2. Récupération données postes (centre, montant)    │  │
│  │  3. Calcul montant total                             │  │
│  │  4. Vérification conditions métier                   │  │
│  │  5. Déclenchement message erreur si nécessaire       │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      │ Si erreur
                      ▼
┌─────────────────────────────────────────────────────────────┐
│              Message E001(ZPO)                               │
│         Bloque la sauvegarde de la commande                  │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Pattern d'implémentation

**Pattern utilisé** : Enhancement Implementation via BAdI

- **Avantages** :
  - Non intrusif (pas de modification du standard SAP)
  - Supporté par SAP (upgrade safe)
  - Activation/désactivation possible sans modification de code
  - Traçabilité des modifications

---

## 3. Implémentation technique

### 3.1 Objets ABAP créés

#### 3.1.1 Classe d'implémentation

**Nom** : `ZCL_IM_ME_PROCESS_PO_CUST`

```abap
CLASS zcl_im_me_process_po_cust DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES if_ex_me_process_po_cust.

ENDCLASS.
```

**Caractéristiques** :
- **PUBLIC** : Accessible depuis l'extérieur
- **FINAL** : Ne peut pas être héritée
- **CREATE PUBLIC** : Instanciation possible depuis l'extérieur

### 3.2 Interface implémentée

**Interface** : `IF_EX_ME_PROCESS_PO_CUST`

**Méthodes disponibles** :
- `INITIALIZE` : Initialisation
- `OPEN` : Ouverture commande
- `PROCESS_HEADER` : Traitement en-tête
- `PROCESS_ITEM` : Traitement poste
- `CHECK` : **Contrôles avant sauvegarde** ⭐ (méthode implémentée)
- `POST` : Post-traitement
- `CLOSE` : Fermeture

### 3.3 Paramètres de la méthode CHECK

```abap
METHOD if_ex_me_process_po_cust~check.
  IMPORTING
    im_header TYPE REF TO if_purchase_order_header
  CHANGING
    ...
ENDMETHOD.
```

**Paramètre d'entrée** :
- `im_header` : Référence à l'objet en-tête de la commande

---

## 4. Structure du code

### 4.1 Organisation du code

```abap
METHOD if_ex_me_process_po_cust~check.

  "=== 1. DÉCLARATIONS ===
  " Variables standard (existantes)
  DATA: lo_header TYPE REF TO if_purchase_order_header,
        lt_items  TYPE mepoitem_t,
        ls_item   TYPE mepoitem,
        lv_total  TYPE ekpo-netwr.

  " Variables métier (nouvelles)
  DATA: lv_doc_type TYPE ekko-bsart,
        lv_plant    TYPE ekpo-werks,
        lv_threshold TYPE ekpo-netwr VALUE 10000,
        lc_order_type_nb TYPE ekko-bsart VALUE 'NB',
        lc_plant_1010 TYPE ekpo-werks VALUE '1010'.

  CONSTANTS: lc_msg_class TYPE sy-msgid VALUE 'ZPO',
             lc_msg_number TYPE sy-msgno VALUE '001'.

  "=== 2. RÉCUPÉRATION EN-TÊTE ===
  lo_header = im_header.
  IF lo_header IS BOUND.

    "=== 3. LECTURE TYPE DOCUMENT ===
    lv_doc_type = lo_header->get_doc_type( ).

    "=== 4. RÉCUPÉRATION POSTES ===
    lo_header->get_items( IMPORTING ex_items = lt_items ).

    "=== 5. CALCUL MONTANT TOTAL ===
    CLEAR lv_total.
    LOOP AT lt_items INTO ls_item.
      lv_total = lv_total + ls_item-netwr.
      
      " Récupération centre du 1er poste
      IF sy-tabix = 1.
        lv_plant = ls_item-werks.
      ENDIF.
    ENDLOOP.

    "=== 6. CONTRÔLE MÉTIER ===
    IF lv_doc_type = lc_order_type_nb AND lv_plant = lc_plant_1010.
      IF lv_total > lv_threshold.
        MESSAGE e001(zpo).
      ENDIF.
    ENDIF.

  ENDIF.

ENDMETHOD.
```

### 4.2 Principes de codage appliqués

✅ **Clean ABAP respecté** :
- Variables descriptives
- Commentaires fonctionnels
- Séparation des responsabilités
- Code lisible et maintenable

✅ **ABAP Guidelines respectées** :
- Utilisation des types de données SAP standard (EKKO-BSART, EKPO-WERKS)
- Pas de SELECT direct (données déjà en mémoire)
- Gestion via classe de message SE91
- Naming convention SAP (ZCL_, lv_, lc_)

---

## 5. Détails techniques des méthodes

### 5.1 Méthode GET_DOC_TYPE()

**Interface** : `IF_PURCHASE_ORDER_HEADER`

```abap
lv_doc_type = lo_header->get_doc_type( ).
```

**Retour** :
- Type : `EKKO-BSART`
- Valeur : Type de document (ex: 'NB', 'FO', 'ZNB')

### 5.2 Méthode GET_ITEMS()

**Interface** : `IF_PURCHASE_ORDER_HEADER`

```abap
lo_header->get_items( IMPORTING ex_items = lt_items ).
```

**Paramètres** :
- `ex_items` : Table de type `MEPOITEM_T`

**Structure MEPOITEM** :
```abap
TYPES: BEGIN OF mepoitem,
         ebelp TYPE ekpo-ebelp,  " Numéro de poste
         matnr TYPE ekpo-matnr,  " Article
         werks TYPE ekpo-werks,  " Centre
         netwr TYPE ekpo-netwr,  " Montant net
         menge TYPE ekpo-menge,  " Quantité
         ...
       END OF mepoitem.
```

### 5.3 Calcul du montant total

```abap
CLEAR lv_total.
LOOP AT lt_items INTO ls_item.
  lv_total = lv_total + ls_item-netwr.  " Accumulation
  
  IF sy-tabix = 1.                       " Premier poste uniquement
    lv_plant = ls_item-werks.
  ENDIF.
ENDLOOP.
```

**Logique** :
- Parcourt tous les postes de la commande
- Accumule les montants nets (NETWR)
- Récupère le centre (WERKS) du premier poste

**Note** : Le centre pourrait être différent selon les postes. Actuellement, seul le centre du premier poste est contrôlé.

---

## 6. Types de données et interfaces

### 6.1 Tables SAP utilisées

#### EKKO - En-tête commande d'achat

| Champ | Type | Description |
|-------|------|-------------|
| BSART | CHAR(4) | Type de document d'achat |
| EBELN | CHAR(10) | Numéro de commande |
| BUKRS | CHAR(4) | Société |

#### EKPO - Poste commande d'achat

| Champ | Type | Description |
|-------|------|-------------|
| EBELN | CHAR(10) | Numéro de commande |
| EBELP | NUMC(5) | Numéro de poste |
| WERKS | CHAR(4) | Centre |
| NETWR | CURR(15,2) | Montant net poste |

### 6.2 Types ABAP utilisés

```abap
TYPES: mepoitem_t TYPE STANDARD TABLE OF mepoitem.
```

### 6.3 Interfaces système

```abap
IF_PURCHASE_ORDER_HEADER
  METHODS:
    - get_doc_type    RETURNING VALUE(re_bsart) TYPE ekko-bsart
    - get_items       EXPORTING ex_items TYPE mepoitem_t
    - get_data        EXPORTING re_data TYPE mepoheader
```

---

## 7. Gestion des messages

### 7.1 Classe de message ZPO

**Transaction** : SE91

**Création** :
```
Classe de message : ZPO
Description : Messages pour achats (Purchasing)
```

### 7.2 Message 001

**Définition** :
```
Numéro : 001
Texte court : Seuil commande dépassé
Texte long : La valeur totale dépasse le seuil autorisé de 10 000 EUR 
             pour une commande NB du centre 1010.
Type : E (Error)
```

### 7.3 Déclenchement du message

```abap
MESSAGE e001(zpo).
```

**Comportement** :
- Type E → Message d'erreur
- Bloque la transaction
- Affiche le message en rouge
- Retour au mode modification

---

## 8. Tests et validation

### 8.1 Tests unitaires

**Framework** : ABAP Unit (optionnel)

**Scénarios de test** :

| # | Type | Centre | Montant | Attendu |
|---|------|--------|---------|---------|
| 1 | NB | 1010 | 15000 | ❌ Erreur |
| 2 | NB | 1010 | 9999 | ✅ OK |
| 3 | NB | 1010 | 10000 | ✅ OK |
| 4 | ZNB | 1010 | 15000 | ✅ OK |
| 5 | NB | 2020 | 15000 | ✅ OK |

### 8.2 Tests d'intégration

**Transactions** :
1. ME21N - Créer une commande
2. ME22N - Modifier une commande

**Procédure** :
1. Ouvrir ME21N
2. Saisir :
   - Type de commande : NB
   - Centre : 1010
   - Postes avec montant total > 10000 EUR
3. Cliquer sur "Sauvegarder"
4. Vérifier : Message E001(ZPO) affiché
5. Vérifier : Commande non sauvegardée

### 8.3 Tests de non-régression

- Créer commande type FO → doit fonctionner normalement
- Créer commande NB centre 2020 → doit fonctionner normalement
- Créer commande NB centre 1010 < 10000 → doit fonctionner normalement

---

## 9. Déploiement

### 9.1 Prérequis

✅ Créer la classe de message ZPO (SE91)  
✅ Créer le message 001  
✅ Créer la classe ZCL_IM_ME_PROCESS_PO_CUST (SE24)  
✅ Créer l'implémentation BAdI (SE19)  

### 9.2 Activation BAdI

**Transaction SE19** - Business Add-In: Builder

1. **Créer une implémentation** :
   - Enhancement Spot : `ME_PROCESS_PO_CUST`
   - Nom implémentation : `Z_PO_THRESHOLD_CHECK`
   - Description : Contrôle seuil commande NB centre 1010

2. **Interface Tab** :
   - BAdI : `IF_EX_ME_PROCESS_PO_CUST`
   - Classe : `ZCL_IM_ME_PROCESS_PO_CUST`

3. **Activer** l'implémentation

### 9.3 Transport

**Package** : Z_MM

**Ordre de transport** : Créer un ordre de transport incluant :
- Classe ZCL_IM_ME_PROCESS_PO_CUST
- Implémentation BAdI Z_PO_THRESHOLD_CHECK
- Classe de message ZPO
- Message 001

---

## 10. Maintenance et évolution

### 10.1 Monitoring

**Transaction SAINT** : Gestion des implémentations BAdI
- Vérifier que l'implémentation est active
- Consulter les logs d'exécution si disponibles

### 10.2 Debug

**Breakpoint** :
```abap
METHOD if_ex_me_process_po_cust~check.
  BREAK-POINT.  " Point d'arrêt pour debug
  ...
```

**Transaction** : /h (Mode debug)

### 10.3 Évolutions possibles

#### 10.3.1 Externalisation du seuil

**Actuel** : Seuil codé en dur (10000)

**Évolution** : Table de configuration

```abap
" Lecture table ZTPO_THRESHOLD
SELECT SINGLE threshold
  FROM ztpo_threshold
  INTO @lv_threshold
  WHERE doc_type = @lv_doc_type
    AND plant = @lv_plant.
```

#### 10.3.2 Contrôle multi-centres

**Actuel** : Vérifie uniquement le centre du 1er poste

**Évolution** : Vérifier tous les postes

```abap
DATA lv_all_plants_match TYPE abap_bool VALUE abap_true.

LOOP AT lt_items INTO ls_item.
  IF ls_item-werks NE lc_plant_1010.
    lv_all_plants_match = abap_false.
    EXIT.
  ENDIF.
ENDLOOP.

IF lv_all_plants_match = abap_true.
  " Contrôle du seuil
ENDIF.
```

#### 10.3.3 Autorisation de dépassement

**Évolution** : Autorisation spécifique pour outrepasser

```abap
AUTHORITY-CHECK OBJECT 'Z_PO_THRS'
  ID 'ACTVT' FIELD '01'.

IF sy-subrc = 0.
  " Utilisateur autorisé, pas de contrôle
ELSE.
  " Contrôle du seuil
ENDIF.
```

### 10.4 Points d'attention

⚠️ **Performance** :
- Le code s'exécute à chaque sauvegarde
- Éviter les SELECT dans cette méthode
- Privilégier les données déjà en mémoire

⚠️ **Multi-centre** :
- Actuellement, seul le premier poste est vérifié
- Si commande avec plusieurs centres, le contrôle n'est pas exhaustif

⚠️ **Devise** :
- Le contrôle ne vérifie pas la devise
- Hypothèse : Toutes les commandes sont en EUR

---

## Annexes

### A.1 Ressources SAP

- Note SAP sur BAdI ME_PROCESS_PO_CUST
- Documentation IF_PURCHASE_ORDER_HEADER
- Guide des enhancements MM

### A.2 Contacts

- **Développeur** : [Nom]
- **Responsable fonctionnel** : [Nom]
- **Key User** : [Nom]

---

**Document créé le** : 06/02/2026  
**Dernière mise à jour** : 06/02/2026  
**Version** : 1.0
