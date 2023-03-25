# Documentation de la classe PDU

La classe PDU permet de gérer les PDU (Protocol Data Unit) à travers des structures et des fonctions dédiées.

## Structure de la classe

La classe PDU est représentée par une structure `PDUClass` qui contient :

- des pointeurs vers des fonctions associées aux PDU (voir ci-dessous)
- une structure `ClassPDUStruct` permettant le stockage des PDU

## Fonctions associées aux PDU

- `void (*Free)(struct PDUClass*)` : Cette fonction permet de libérer la mémoire allouée pour la structure `PDUClass`.

- `void (*SetRecept)(struct PDUClass*, int)` : Cette fonction permet de définir un PDU récepteur. Elle prend en paramètre :

  - un pointeur vers la structure `PDUClass`
  - un entier `dest` représentant le numéro du récepteur associé

- `void (*SetMode)(struct PDUClass*, int,char)` : Cette fonction permet de définir le mode du PDU (Emetteur ou Récepteur) ainsi que le numéro du récepteur associé. Elle prend en paramètre :

  - un pointeur vers la structure `PDUClass`
  - un entier `dest` représentant le numéro du récepteur associé
  - un caractère `mode` représentant le mode du PDU : 'e' pour Emetteur, 'r' pour Récepteur

- `void (*SetLength)(struct PDUClass*, int)` : Cette fonction permet de définir le nombre de messages à envoyer dans le PDU. Elle prend en paramètre :

  - un pointeur vers la structure `PDUClass`
  - un entier `nb` représentant le nombre de messages à envoyer dans le PDU

- `void (*SetSize)(struct PDUClass*, int)` : Cette fonction permet de définir la taille des messages à envoyer dans le PDU. Elle prend en paramètre :

  - un pointeur vers la structure `PDUClass`
  - un entier `lg` représentant la taille des messages à envoyer dans le PDU

## Fonctions de création et de destruction

- `PDUClass* New_PDU()` : Cette fonction permet de créer une nouvelle instance de la classe `PDUClass`. Elle retourne un pointeur vers cette instance, ou NULL en cas d'échec.

- `void PDUClass_New_Free(PDUClass *This)` : Cette fonction permet de libérer la mémoire allouée pour une instance de la classe `PDUClass`. Elle prend en paramètre un pointeur vers l'instance à libérer. Cette fonction pourrait être supprimée car elle n'est jamais appelée dans ce code, mais elle est conservée dans le cas où elle pourrait servir s'il faut libérer l'espace mémoire.
