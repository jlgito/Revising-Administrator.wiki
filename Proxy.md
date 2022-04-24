# Note sur les proxy 



Un proxy en francais aussi appelé serveur mandataire est connu principamlment pour filtrer des requetes.

## PROXY SUR OPNSENSE

** Au préalable je conseil de creer un 
1/Creer les laias suivants sur le firewall 

| Nom de l'alias | Types d'allias |  Informations à ajouter  |
|-----------|-----------|-----------|
| MainsComputers  | Hosts| 192.168.1.0/24 |  
| MainPorts  | Ports | 80 , 443 ,53 |  




2/
| Tache à faire |Protocole | Sources | Destination | Destination Ports|
|-----------|-----------|-----------|-----------|-----------|
| Regle de base a desactivé  |  IPV4 avec tous les protocoles | Tous |     Tous      | Tous |
| Regle de base 2 à desactivé  |         IPV6 avec tous les protocoles  |     Tous      |     Tous      |     Tous |     
| Première regle à creer  |  IPV4 tous les protocoles  |      tous ou le serveur proxy(donc routeur)     |     MainsComputers      |   MainPorts        |        
| Seconde regle à creer  |  IPV4 tous les protocoles  |      MainPorts    |       tous ou le serveur proxy(donc routeur)    |      tous ou le serveur proxy(donc routeur)      | 
| Seconde regle à creer  |  IPV6 tous les protocoles  |      MainPorts    |       tous ou le serveur proxy(donc routeur)    |      tous ou le serveur proxy(donc routeur)      | 
  

Sur opensense la docuementtation specifie les choses suivantes :  

3/ Se rednre dans Service -> WEB PROXY 
4/ Rendre actif le cache si necessaire avec la fleche en dessous de general proxy setting ( Par default la taille du Cache est en megabytes est de 256.

5/Dans forward -> Utilsier la fleche partant vers le bas -> Access control list -> Deifnir les ip autorisé a utiliser notre réseau . ->  
Blacklist les domaines suspect tel youXXX.com ou autre inderessirable.

6/Configurer son navigateur via ses paramatre pour tester le fonctionnement du proxy 





7/ VBerification facultative : Utiliser la commande netstat -a pour voir la connectio nactive sur le port 3128.


https://docs.opnsense.org/manual/how-tos/cachingproxy.html  
**Ne pas oublier d'appliquer chaques changements obtenu.**





### 





















## PROXY SUR PFSENSE















## PROXY AVEC SQUID


