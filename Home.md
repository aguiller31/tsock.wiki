## Lexique :

- POO : Programation Orientée Objet
- BAL : Boîte(s) aux lettres
- PDU : Protocol Data Unit

## Informations : 
> Pour plus de lisibilité, on considère que les `printf` permettent de décrire le code auxquels ils correspondent (sauf précision par un commentaire) et ne seront donc pas commentés.
> Pour plus de lisibilité, pour faciliter le codage et la maintenance (théorique), le code a été séparé en 6 fichiers distincts :
> - `tsock.c` correspond au code "principal" appelé par la commande `./tsock [paramètres]`.
> - `modesFunctions.c` correspond au code des fonctions décrivant le code spécifique à chaque mode (émetteur, récepteur, boîte aux lettres).
> - `usefulFunctions.c` correspond à des fonctions dites "utiles" appelées régulièrement et non spécifiques à une classe ou un mode.

> Enfin 3 classes se trouvent dans 3 fichiers `nomClass.c` :
> - `PDUClass.c` correspond à une classe en "POO" pour gérer les PDU.
> - `balClass.c` correspond à une classe en "POO" pour gérer les boîtes aux lettres.
> - `SocketManagerClass.c` correspond à une classe en "POO" pour gérer les sockets.

## Informations sur la Programation Orientée Objet dans ce programme :
Le langage C n'étant pas un langage orienté objet, il a fallu établir des règles de programmation afin d'obtenir une POO proche de la POO traditionnelle.
Pour ce faire, j'ai suivi la norme proposée par le site [developpez.com](https://chgi.developpez.com/c/objet/).
Bien sûr, cette norme ne fait qu'approcher la "vraie" POO, mais ce choix a été fait pour faciliter le développement, la lisibilité et la maintenance (théorique) de ce code.

## Documentation des classes
* [BALClass](https://github.com/aguiller31/tsock/wiki/BALCLass)
* [SocketManagerClass](https://github.com/aguiller31/tsock/wiki/SocketManagerClass)
* [PDUClass](https://github.com/aguiller31/tsock/wiki/PDUClass)