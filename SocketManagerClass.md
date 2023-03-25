# Documentation de la classe SocketManager
La classe SocketManagerClass une structure de classe permettant de stocker les pointeurs vers les fonctions associées aux sockets, les différents paramètres associés aux communications et temp_PDU permettant de réduire le nombre de paramètres à envoyer à chaque fonction. Voici la documentation de chaque fonction :

## Fonctions de la classe SocketManagerClass 

- `SetHostname` : permet de définir l'hostname de la BAL. Les paramètres sont un pointeur vers l'instance de la classe et hostname, une chaîne de caractères représentant le nom de l'hôte.

- `SetPort` : permet de définir le port de la BAL. Les paramètres sont un pointeur vers l'instance de la classe et port, un entier représentant le numéro de port à utiliser. Si port est nul ou inférieur à 8000, un message d'erreur sera affiché et le programme s'arrêtera.

- `SwapSocket` : permet d'échanger Sock et Sockbis pour passer de lecture à écriture sur le socket et réciproquement. Le paramètre est un pointeur vers l'instance de la classe.

- `GetMessages` : permet de récupérer les messages. Les paramètres sont un pointeur vers l'instance de la classe, messagereceived, un tableau de pointeurs vers des chaînes de caractères où les messages seront stockés et lg_recu, un pointeur vers un entier où la taille des messages reçus sera stockée.

- `GetPDU` : permet de récupérer un PDU. Le paramètre est un pointeur vers l'instance de classe.

- `Accept` : permet d'accepter une requête. Le paramètre est un pointeur vers l'instance de la classe.

- `Adress` : permet l'adressage d'un socket. Le paramètre est un pointeur vers l'instance de la classe.

- `SendMessages` : permet d'envoyer un message. Les paramètres sont un pointeur vers l'instance de la classe et messagesent, un tableau de pointeurs vers des chaînes de caractères contenant les messages à envoyer.

## Les membres de la classe sont :

- `Sock` : un entier représentant le descripteur de fichier du socket.

- `SockBis` : un entier représentant le descripteur de fichier du socket bis.

- `Port` : un entier représentant le numéro de port à utiliser.

- `Hostname` : une chaîne de caractères représentant le nom de l'hôte.

- `temp_PDU` : une structure PDUClass permettant de réduire le nombre de paramètres à envoyer à chaque fonction.
