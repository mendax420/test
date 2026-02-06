# TSD - Technical Specification Document
## Contrôle du montant total dans ME21N/ME22N

---

### 1. Vue d'ensemble du projet

**Nom du développement** : Contrôle du seuil de commande d'achat  
**ID RICEFW** : PO_001  
**Module SAP** : MM (Materials Management)  
**Sous-module** : Purchasing  
**Type de développement** : Enhancement (BAdI Implementation)  

---

### 2. Architecture technique

#### 2.1 Point d'implémentation

**Enhancement Spot** : `ME_PROCESS_PO_CUST`  
**BAdI** : `IF_EX_ME_PROCESS_PO_CUST`  
**Méthode implémentée** : `CHECK`  

#### 2.2 Classe d'implémentation

**Nom de la classe** : `ZCL_IM_ME_PROCESS_PO_CUST`  
**Type** : Classe d'implémentation BAdI  
**Visibilité** : PUBLIC, FINAL  

---

### 3. Objets ABAP concernés

#### 3.1 Tables lues

| Table | Description | Utilisation |
|-------|-------------|-------------|
| EKKO | En-tête de commande d'achat | Type de document (BSART) |
| EKPO | Poste de commande d'achat | Centre (WERKS), Montant net (NETWR) |

#### 3.2 Structures utilisées

| Structure | Description |
|-----------|-------------|
| MEPOHEADER | Structure d'en-tête pour objets ME |
| MEPOITEM | Structure de poste pour objets ME |
| MEPOITEM_T | Table des postes de commande |

#### 3.3 Interfaces

| Interface | Description |
|-----------|-------------|
| IF_PURCHASE_ORDER_HEADER | Interface standard pour accès à l'en-tête |
| IF_EX_ME_PROCESS_PO_CUST | Interface BAdI pour processus PO |

---

### 4. Flux détaillé

#### 4.1 Diagramme de flux

```
START (Sauvegarde ME21N/ME22N)
  ↓
Appel BAdI ME_PROCESS_PO_CUST~CHECK
  ↓
Récupération de l'en-tête de commande
  ↓
Lecture du type de document (BSART)
  ↓
Récupération de la liste des postes
  ↓
Boucle sur les postes :
  - Accumulation du montant total (NETWR)
  - Récupération du centre (WERKS) du 1er poste
  ↓
Vérification des conditions :
  Type document = 'NB' ?
  ET
  Centre = '1010' ?
  ↓
  OUI → Vérification montant total > 10000 ?
    ↓
    OUI → MESSAGE E001(ZPO)
          STOP (Commande bloquée)
    ↓
    NON → Continuer
  ↓
  NON → Continuer
  ↓
END (Sauvegarde autorisée)
```

#### 4.2 Séquence d'exécution

1. L'utilisateur saisit une commande d'achat dans ME21N ou ME22N
2. L'utilisateur clique sur "Sauvegarder"
3. Le système déclenche les contrôles de validation
4. La BAdI `ME_PROCESS_PO_CUST` méthode `CHECK` est appelée
5. Le code custom vérifie les conditions métier
6. Si les conditions sont remplies et le seuil dépassé :
   - Un message d'erreur est affiché
   - La sauvegarde est bloquée
7. Sinon, la sauvegarde continue normalement

---

### 5. Design détaillé

#### 5.1 Méthode CHECK - Pseudo-code

```abap
METHOD if_ex_me_process_po_cust~check

  DECLARE variables:
    - lo_header: référence à l'en-tête
    - lt_items: table des postes
    - lv_total: montant total
    - lv_doc_type: type de document
    - lv_plant: centre
    - lv_threshold: seuil (10000)
    
  GET header object from im_header
  
  IF header IS BOUND THEN
    GET document type from header
    GET items list from header
    
    CLEAR total amount
    LOOP AT items
      ADD item net value to total
      IF first item THEN
        GET plant from item
      ENDIF
    ENDLOOP
    
    IF doc_type = 'NB' AND plant = '1010' THEN
      IF total > threshold THEN
        RAISE error message E001(ZPO)
      ENDIF
    ENDIF
  ENDIF
  
ENDMETHOD
```

#### 5.2 Variables et constantes

| Variable | Type | Description | Valeur initiale |
|----------|------|-------------|-----------------|
| lv_doc_type | EKKO-BSART | Type de document | - |
| lv_plant | EKPO-WERKS | Centre | - |
| lv_total | EKPO-NETWR | Montant total calculé | 0 |
| lv_threshold | EKPO-NETWR | Seuil autorisé | 10000 |
| lc_order_type_nb | EKKO-BSART | Type commande NB (constante) | 'NB' |
| lc_plant_1010 | EKPO-WERKS | Centre 1010 (constante) | '1010' |

---

### 6. Mapping des données

#### 6.1 Données d'entrée

| Source | Méthode/Champ | Variable cible | Type |
|--------|---------------|----------------|------|
| IM_HEADER | GET_DOC_TYPE() | lv_doc_type | EKKO-BSART |
| IM_HEADER | GET_ITEMS() | lt_items | MEPOITEM_T |
| ls_item | WERKS | lv_plant | EKPO-WERKS |
| ls_item | NETWR | lv_total (accumulé) | EKPO-NETWR |

#### 6.2 Données de sortie

| Type | ID | Description |
|------|-----|-------------|
| Message | E001(ZPO) | Message d'erreur bloquant la sauvegarde |

---

### 7. Messages

#### 7.1 Message d'erreur

**Classe de message** : `ZPO`  
**Numéro** : `001`  
**Type** : E (Error)  
**Texte** : "La valeur totale dépasse le seuil autorisé de 10 000 EUR pour une commande NB du centre 1010."  

**Comportement** : 
- Bloque la sauvegarde de la commande
- Affiche le message en rouge à l'utilisateur
- L'utilisateur doit modifier la commande pour pouvoir sauvegarder

---

### 8. Gestion des erreurs

#### 8.1 Erreurs fonctionnelles

| Condition | Action | Message |
|-----------|--------|---------|
| Type='NB' ET Centre='1010' ET Montant>10000 | Bloquer sauvegarde | E001(ZPO) |

#### 8.2 Erreurs techniques

| Erreur | Traitement |
|--------|------------|
| Header non lié (NOT BOUND) | Pas de contrôle, traitement continue |
| Liste de postes vide | Total = 0, pas d'erreur |
| Poste sans centre | Centre initial, pas de contrôle |

---

### 9. Performances

#### 9.1 Optimisations

- Utilisation de références d'objets (évite la copie de données)
- Lecture unique de la liste des postes via GET_ITEMS
- Calcul du total en une seule boucle
- Pas d'accès base de données supplémentaire (données déjà en mémoire)

#### 9.2 Estimation de charge

- Temps d'exécution estimé : < 10ms pour une commande de 100 postes
- Impact sur performance : Négligeable
- Déclenchement : Uniquement à la sauvegarde

---

### 10. Tests unitaires

#### 10.1 Cas de test

| Cas | Type doc | Centre | Montant | Résultat attendu |
|-----|----------|--------|---------|------------------|
| 1 | NB | 1010 | 15000 | ERREUR E001(ZPO) |
| 2 | NB | 1010 | 9999 | OK - Sauvegarde autorisée |
| 3 | NB | 1010 | 10000 | OK - Sauvegarde autorisée (seuil exact) |
| 4 | ZNB | 1010 | 15000 | OK - Type différent |
| 5 | NB | 2020 | 15000 | OK - Centre différent |
| 6 | ZNB | 2020 | 15000 | OK - Type et centre différents |
| 7 | NB | 1010 | 10001 | ERREUR E001(ZPO) |

---

### 11. Prérequis techniques

#### 11.1 Objets à créer avant activation

| Objet | Type | Nom | Description |
|-------|------|-----|-------------|
| Classe de message | SE91 | ZPO | Classe de messages pour Purchasing |
| Message | SE91 | 001 | Message d'erreur seuil dépassé |

#### 11.2 Activation BAdI

1. Transaction SE19 - Créer une implémentation de BAdI
2. Spot d'amélioration : ME_PROCESS_PO_CUST
3. Définition BAdI : IF_EX_ME_PROCESS_PO_CUST
4. Classe d'implémentation : ZCL_IM_ME_PROCESS_PO_CUST
5. Activer l'implémentation

---

### 12. Transport

**Package** : Z_MM  
**Ordre de transport** : [À définir]  
**Objets inclus** :
- Classe ZCL_IM_ME_PROCESS_PO_CUST
- Implémentation BAdI
- Classe de message ZPO
- Message 001

---

### 13. Documentation de maintenance

#### 13.1 Points d'attention

- La vérification utilise le centre du premier poste uniquement
- Si besoin de vérifier tous les centres : modifier la logique de récupération
- Le seuil est codé en dur (10000) - peut être externalisé dans une table de configuration

#### 13.2 Évolutions possibles

- Externaliser le seuil dans une table de paramétrage (TVARVC)
- Ajouter différents seuils selon le type de commande et/ou centre
- Vérifier le centre de tous les postes au lieu du premier uniquement
- Ajouter une autorisation pour outrepasser le contrôle

---

### 14. Références

**Transactions concernées** :
- ME21N : Création de commande d'achat
- ME22N : Modification de commande d'achat
- SE19 : Business Add-In (BAdI)
- SE91 : Maintenance des messages

**Documentation SAP** :
- BAdI ME_PROCESS_PO_CUST
- Interface IF_PURCHASE_ORDER_HEADER

---

**Date de création** : 06/02/2026  
**Version** : 1.0  
**Statut** : En cours de développement
