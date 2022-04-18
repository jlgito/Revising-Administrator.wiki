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



# Exemple avec bind9

## Scenario 1 : serveur dns classique 


## Senario 2 : Serveur dns avec slaves 



## Scenario 3 : Serveur repositorylocal avec debarchiver 
```Bash
!#\bin\bash
#Creation d'un repository avec debarchiver , apachd et bind9
sudo apt install apache2 -y 
sudo apt install bind9 -y
sudo apt install debarchiver -y 
sudo apt install devscripts -y
sudo apt isntall openssh-server -y 
sudo hostnamectl ubunturepojlo
systemctl start apache2.service
systemctl enable apache2.service
systemctl start bind9.service
systemctl enable bind9.service

 
$destdir = "/var/www/ubunturepojlo/dists";
$inputdir = "/var/www/ubunturepojlo/_incoming";
@distributions = ('trusty');
@sections = ('main', 'universe', 'multiverse');


sudo mkdir -p /var/www/ubunturepojlo
sudo mkdir /var/www/ubunturepojlo/dists/
sudo mkdir /var/www/ubunturepojlo/_incoming/

sudo debarchiver
ls -lR /var/www/ubunturepojlo/dists/

cat > ubunturepojlo.votredomaine.com << 'EOF'
  <VirtualHost *:80>
    ServerName ubunturepojlo.votredomaine.com
    ServerAlias ubunturepojlo.votredomaine.com
    
    ServerAdmin webmaster@votredomaine.com
    DocumentRoot /var/www/ubunturepojl
    ErrorLog /var/log/apache2/ubuntu-error.log
    CustomLog /var/log/apache2/ubuntu-access.log combined
  </VirtualHost> 
   
  <Directory "/var/www/ubunturepojlo">
    Options Indexes Includes FollowSymLinks MultiViews
    IndexOptions FancyIndexing SuppressHTMLPreamble NameWidth=*
    IndexIgnore _incoming _style
    HeaderName /_style/HEADER.html
    ReadmeName /_style/README.html
  </Directory>
EOF

#Declaratino de la zone dns 
mv /etc/bind/named.conf.local namedold.conf.local
cd /etc/bind/
sudo cat > named.conf.local << 'EOF'
zone "mondomaine.local" {
                         type master;
                         file "/etc/bind/db.mondomaine.local";
                         allow-transfer { 192.168.0.2; };
};
EOF
sudo named-checkconf /etc/bind/named.conf.local








cp /etc/bind/db.local /etc/bind/db.votredomaine.com
nano /etc/bind/db.votredomaine.com

cat > ubunturepojlo.votredomaine.com << 'EOF'
$TTL    604800 ; 1 semaine
@       IN      SOA     ubunturepojlo.com admin.mondomaine.com. (
                        2013020905   ; Serial
                        3600         ; Refresh
                        3000         ; Retry
                        4619200      ; Expire

                        604800 ; minimum

@       IN      NS      ubunturepojlo.domaine.com.
@       IN      NS      ubunturepojlo       
@       IN      MX      10 mx1
@       IN      MX      20 mx2
ubunturepojlo   IN      A  10.0.2.108
ubunturepojlo2  IN      A  10.0.2.109
EOF


#Edition de la configfuration réseau 

```

