## A-PRINCIPE SERVEUR DNS

Le dns est unservice réseau qui permet de traduire des nom d'hote en addresse ip . On peu retrouver l'utilisation du dns dans deux scénario en gernerale .

Dans le scenario 1 : 'utilisateur à besoin de communiquer avec un site n'etant pas hebergé dans son réseau. 
Celan 'est pas un souci car notre utilisateur dispoe d'une box internet founi par son FAI qui sert à la fois de passerelle et dns.
Bien sur la box sera configuré pour interrogé un autre serveur dns qui dispose de redirecteur et d'autres enregistreent en interne 
qui lui permette de bien faire fonctionner leurs applications chez les clients.


Dans le scneario 2 : attention , le serveur dns uniquement est redirigé vers un windows serveur ou bind modifié par l'equipe informatique. Lorsqu'une requete sera faite , cela ira d'abord vers le serveur dns de l'entreprise qui verra qu'il ne peu traiter la requete et qu'en plus de cela , la requete n'a jamais été faite avant. De ce faite , les administrateurs ont pensé à tous maissurtout mettre en place des redirecteurs vers google ( 8.8.8.8) ou bien cloudflare (9.9.9.9) ses deux addresses sont rattaché à des serveurs dns publiques bien connu par tous.


## A-PRINCIPE REVERSE DNS

A contrario, Le reverse dns va tradurie les ip en nom d'hote mais aura les mems problématique en terme de resolution . Il est donc inutile de reprendre les deux scneario ctité 

ATTENTION ,des eenregistrements PTR minum seront requis afin que cela fonctionne bien , d'ou l'importance de l'exemple que j'ai pris .

Ex: IPv4 : 11.80.92.81.in-addr.arpa. IN PTR capp.perf1.com.

sources : https://blog.nameshield.com/fr/2020/06/18/importance-du-dns-inverse-reverse-dns/







## B-SERVEURS RACINES
|   HOSTNAME |   IP ADDRESSES | OPERATOR | 
|:-:    |:-:    |:-:    
|   a.root-servers.net	   |   ```198.41.0.4, 2001:503:ba3e::2:30	``` |   ```Verisign, Inc.``` |  
|   b.root-servers.net	  |   ```HTTPS``` |   ```TCP``` |  
|   c.root-servers.net	   |   ```DNS``` |   ```UDP``` |   
|   d.root-servers.net	   |   ```SMB``` |   ```UDP``` |
|   e.root-servers.net	   |   ```LDAP``` |   ```UDP``` |
|   f.root-servers.net	   |   ```LDAP``` |   ```UDP``` |
|   g.root-servers.net	   |   ```LDAP``` |   ```UDP``` |
|   h.root-servers.net	   |   ```LDAP``` |   ```UDP``` |
|   i.root-servers.net	   |   ```LDAP``` |   ```UDP``` |
|   j.root-servers.net	   |   ```LDAP``` |   ```UDP``` |
|   k.root-servers.net	   |   ```LDAP``` |   ```UDP``` |
|   l.root-servers.net	   |   ```LDAP``` |   ```UDP``` |
|   m.root-servers.net	   |   ```LDAP``` |   ```UDP``` |

source  -> https://www.iana.org/domains/root/servers



## C-DNS PUBLIQUE


## D-TYPE D'ENREGISTRMENT DNS

## E-SERVEUR AUTORITAIRE ET NON AUTORITAIRE