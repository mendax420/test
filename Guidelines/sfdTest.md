Contexte

Lors de la création d'une commande d’achat (ME21N), si :

le type de commande = NB

le centre = 1010

Alors le système doit bloquer la commande si la valeur totale dépasse 10 000 EUR.

Le message doit être :

ZPO_001 – “La valeur totale dépasse le seuil autorisé de 10 000 EUR pour une commande NB du centre 1010.”

La validation doit être implémentée dans la BAdI standard :
➡️ ME_PROCESS_PO_CUST → méthode CHECK



📄 3. SFD (Spécification Fonctionnelle Détaillée)

(Tu peux directement donner cette SFD à Copilot dans Eclipse pour générer/modifier le code.)



SFD – Contrôle du montant total dans ME21N

1. Objectif

Ajouter un contrôle métier lors de la création ou modification d'une commande d’achat afin d’empêcher la sauvegarde si un seuil financier est dépassé.

2. Processus impacté

ME21N (Création commande d’achat)

ME22N (Modification commande d’achat)

3. Règle métier

4. Message d’erreur

ID : ZPO

Numéro : 001

Texte : "La valeur totale dépasse le seuil autorisé de 10 000 EUR pour une commande NB du centre 1010."

5. Point d’implémentation

BAdI standard :

Enhancement Spot:   ME_PROCESS_PO_CUST

BAdI:               ME_PROCESS_PO_CUST

Méthode :           CHECK

6. Données nécessaires

Type de commande : IM_HEADER->GET_DOC_TYPE()

Centre : ITEM->GET_PLANT()

Montant total : somme de ITEM->GET_NET_VALUE()

7. Comportement attendu

L’utilisateur saisit les postes de la commande.

Lors du check de sauvegarde, la BADI s’exécute.

Si les conditions sont remplies et le seuil dépassé : 

la commande n’est pas sauvegardée

un message d'erreur est affiché

8.prompt

A. Modifier le code

“Voici une SFD. Analyse-la et corrige le code ABAP pour être conforme. Optimise les performances et améliore la lisibilité.”

B. Créer la TSD

“Rédige la TSD technique correspondant à cette SFD : architecture, objets ABAP concernés, tables lues, flux, design détaillé, mapping, messages, gestion des erreurs.”

C. Générer la documentation du code

“Rédige la documentation inline ABAP Doc pour ce code selon les bonnes pratiques SAP.”

D. Générer des tests unitaires ABAP Unit

“Génère un programme de test ABAP Unit pour valider les conditions métier définies dans la SFD.”

E. Proposer une revue de code

“Fais une revue de code complète : syntaxe, performance, robustesse, exceptions, conformité Clean ABAP.”

F. Générer un pseudo-code ou un diagramme

“Produis un diagramme logique du fonctionnement de la règle métier.”