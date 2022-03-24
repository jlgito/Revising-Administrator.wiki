Voici les ports à connaitre pour pouvoir executer certains scripts lié au firewalls, aws et azure en particulier.
## A-PORT PRINCIPALEMENT UTILISE

|   Numero du port |   Nom du port | Protocole | 
|:-:    |:-:    |:-:    
|   80   |   ```HTTP``` |   ```TCP``` |  
|   443  |   ```HTTPS``` |   ```TCP``` |  
|   53   |   ```DNS``` |   ```UDP``` |   
|   139   |   ```SMB``` |   ```UDP``` |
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
|   587   |   ```---``` |   ```TCP``` |
|   25   |   ```SMTP/TLS``` |   ```TCP``` |


*239.255.255.250 pour ssdp*

En multicast, le protocole IP utilise les adresses de 224.0.0.0 à 239.255.255.255

Même dans le protocole IPv4, on a une plage d'adresses qui est réservée à l'unicast de type lien-local : 169.254.0.0/16.


IPv4 address 224.0.0.251 or IPv6 address ff02::fb pour dns



## B-PORT A BLOQUER DES QUE POSSIBLE


## C-PORT DE LOGICIEL METIER


## D-PORT LIE AU STREAMING VIDEO



## E-PORT LIE AU GAMING


## F-TCP


## G-UDP

## H-EXEMPLE D'AJOUT DE REGLE