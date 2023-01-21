Voici les ports à connaitre pour pouvoir executer certains scripts lié au firewalls, aws et azure en particulier.
## A-PORT PRINCIPALEMENT UTILISE

|   Numéro du port |   Nom du port | Protocole | 
|:-:    |:-:    |:-:    
|   80   |   ```HTTP``` |   ```TCP``` |  
|   443  |   ```HTTPS``` |   ```TCP``` |  
|   53   |   ```DNS``` |   ```UDP``` |   
|   139   |   ```SMB``` |   ```UDP``` |
|   3389   |   ```Bureau à  distance``` |   ```UDP``` |
|   389   |   ```LDAP``` |   ```UDP``` |
|   445   |   ```SMB``` |   ```UDP``` |
|   88   |   ```Authentification Kerberos``` |   ```UDP``` |
|   464   |   ```Authentification Kerberos``` |   ```UDP``` |
|   9465   |   ```SERVICENAV``` |   ```TCP``` |   
|   3306   |   ```MARIADB``` |   ```TCP``` |   
|   22   |   ```SSH``` |   ```TCP``` |   
|   222   |   ```SSHD ou autre``` |   ```TCP``` |   
|   5089   |   ```RDP``` |   ```TCP``` |  
|   161   |   ```SNMP``` |   ```UDP``` |  
|   162   |   ```SNMP TAPS``` |   ```UDP``` |  
|   137   |   ```NETBIOS-NS``` |   ```TCP``` | 
|   138   |   ```NETBIOS-DGM``` |   ```TCP``` | 
|   138   |   ```NETBIOS-DGM``` |   ```TCP``` | 
|   5353   |   ```MDNS``` |   ```UDP``` | 
|   1900   |   ```SSDP``` |   ```UDP``` |
|   110   |   ```---``` |   ```TCP``` |
|   995   |   ```---``` |   ```TCP``` |
|   143   |   ```---``` |   ```TCP``` |
|   993   |   ```---``` |   ```TCP``` |
|   2525   |   ```SMTP``` |   ```TCP``` |
|   465   |   ```Authentification SMTP over SSL Port``` |   ```TCP``` |
|   587   |   ```Email Message Submission``` |   ```TCP``` |
|   25   |   ```SMTP/TLS``` |   ```TCP``` |


*239.255.255.250 pour ssdp*

En multicast, le protocole IP utilise les adresses de 224.0.0.0 à 239.255.255.255

Même dans le protocole IPv4, on a une plage d'adresses qui est réservée à l'unicast de type lien-local : 169.254.0.0/16.


IPv4 address 224.0.0.251 or IPv6 address ff02::fb pour dns



## C-PORT RESEAU ACTIVE DIRECTORY


## B-PORT A BLOQUER DES QUE POSSIBLE


## C-PORT DE LOGICIEL METIER


## D-PORT LIE AU STREAMING VIDEO



## E-PORT LIE AU GAMING

|   Numero du port |   Nom du port | Protocole | 
|:-:    |:-:    |:-:   
|   27015-27030   |   ```STEAM-CSGO-PC``` |   ```TCP``` |  
|   27036-27037   |   ```STEAM-CSGO-PC``` |   ```TCP``` |  
|   4380   |   ```STEAM-CSGO-PC``` |   ```UDP``` |  
|   27036   |   ```STEAM-CSGO-PC``` |   ```UDP``` |  
|   3478-3480   |   ```CSGO-PS3``` |   ```TCP``` | 
|   5223   |   ```CSGO-PS3``` |   ```TCP``` | 
|   8080   |   ```CSGO-PS3``` |   ```TCP``` |
|   3074   |   ```CSGO-PS3``` |   ```UDP``` |
|   3478-3479   |   ```CSGO-PS3``` |   ```UDP``` |
|   3658   |   ```CSGO-PS3``` |   ```UDP``` |
|   3074   |   ```CSGO-XBOX360``` |   ```TCP``` |
|  88   |   ```CSGO-XBOX360``` |   ```TCP``` |
|  3074   |   ```CSGO-XBOX360``` |   ```UDP``` |



sources : https://www.purevpn.com/port-forwarding/counter-strike-global-offensive



|   Numero du port LOL |   Nom du port | Protocole | 
|:-:    |:-:    |:-:   
|   80   |   ```Connection HTTP``` |   ```TCP``` |  
|   443   |   ```Connexion HTTPS``` |   ```TCP``` |  
|   2099   |   ```PVP.net``` |   ```TCP``` |  
|   5222   |   ```PVP.net``` |   ```TCP``` |  
|   5223   |   ```PVP.net``` |   ```TCP``` | 
|   5000 - 5200   |   ```Client du jeu LoL``` |   ```UDP``` | 
|   8393   |   ```PVP.net/Maestro``` |   ```TCP``` |

sources : https://www.jeuxvideo.com/forums/42-19163-46154061-1-0-1-0-les-ports-de-lol.htm

|   Numero du port MINECRAFT |   Nom du port | Protocole | 
|:-:    |:-:    |:-:   
|   25565   |   ```SERVEUR MINECRAFT``` |   ```TCP et UDP``` |  


sources : https://www.jeuxvideo.com/forums/42-19163-46154061-1-0-1-0-les-ports-de-lol.htm














## F-TCP


## G-UDP

## H-EXEMPLE D'AJOUT DE REGLE