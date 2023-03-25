# Documentation de la classe BALClass
## Liste des membres de la structure BALClass

La structure BALClass définit une classe qui permet de gérer les boîtes aux lettres (BAL). Elle possède les membres suivants :

- `void(*Free)(struct BALClass*)` : un pointeur de fonction pour libérer la mémoire associée à une instance de la classe BALClass.
- `void(*AddMessage)(struct BALClass*, char**)` : un pointeur de fonction pour ajouter un message à une BAL.
- `void(*SetTempPDU)(struct BALClass*, struct ClassPDUStruct)` : un pointeur de fonction pour définir la structure temporaire temp_PDU associée à la classe.
- `BALStruct*(*Find)(struct BALClass*)` : un pointeur de fonction pour trouver la BAL associée à un destinataire.
- `void(*Flush)(struct BALClass*)` : un pointeur de fonction pour vider la BAL actuelle.

De plus, la classe possède les membres suivants :

- `BALStruct *Current_BAL` : la BAL courante.
- `BALStruct *BAL` : la première BAL.
- `Courrier *Current_Courrier` : le courrier courant.
- `ClassPDUStruct temp_PDU` : une structure temporaire pour stocker les informations d'un message.

## Fonctions de la classe BALClass

La classe BALClass expose les fonctions suivantes :

### BALClass_Flush
La fonction BALClass_Flush permet de vider la BAL "actuelle". Elle prend en argument un pointeur vers une instance de la classe BALClass.

### BALClass_getLastCourrier
La fonction BALClass_getLastCourrier retourne le dernier courrier de la BAL "actuelle", ou NULL s'il n'y a pas de courrier. Elle prend en argument un pointeur vers une instance de la classe BALClass.

### BALClass_getLastBAL
La fonction BALClass_getLastBAL retourne la dernière BAL, ou NULL s'il n'y a pas de BAL. Elle prend en argument un pointeur vers une instance de la classe BALClass.

### BALClass_Find
La fonction BALClass_Find permet de trouver la BAL associée à un récepteur, ou NULL si aucune BAL n'est trouvée. Elle prend en argument un pointeur vers une instance de la classe BALClass.

### BALClass_AddMessage
La fonction BALClass_AddMessage permet d'ajouter un message à une BAL et si elle n'existe pas, de la créer. Elle prend en argument un pointeur vers une instance de la classe BALClass et un pointeur vers le message à ajouter.

## Fonctions privées de la classe BALClass

Les fonctions `BALClass_createCourrier` et `BALClass_createBAL` sont des fonctions privées, qui sont utilisées pour ajouter les données associées à un courrier ou une BAL, respectivement. Elles ne sont pas accessibles à l'extérieur de la classe.
