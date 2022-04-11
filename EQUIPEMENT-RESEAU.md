# FORTIGATE 

## Configuration de base FORTIGATEVM (2022)
![](https://gfx.senetic.com/i/gallery/36933999_9171377030.jpg)
Etape 1 se connecter avec le compte admin sans mot de passe  
Etape 2 changer la langue du fortigate comme ceci :  
Config system global  
Set languauge french  
End  
Etape 3 changer le mot de passe du compte admin :   
Config system admin  
	Edit admin  
		Set password « je tape mon pot de passe sans guillemet »  
	End  
Exit  
Etape 4 Changement de la langue du clavier indisponible pour le moment ..sz  


Etape 5 Changer la configuration réseau  
Exécuter la commande config system interface  
Edit port1  
Set mode static  
Set ip 192.168.56.250 255.255.255.0  
Set allowaccess https ssh ping config system  


Etape 6 changer les paramatres de la route par default ( peu varier en fonction des versions )  
config router static  
edit 1  
set device port1  
set gateway <class_ip>  
next  
end  


Etapes 7 Changer le serveur dns par default. 
config system dns
 set primary 65.39.139.52
 set secondary 65.39.139.62
end



Etape 8 Changer le nom d’hôte de mon poste .
config system global
    set hostname <hostname>
end

Etape 9 Créer des vlan sur un fortigate .
config system interface
    edit "My_VLAN_100"
        set vdom "<vdom name>" -> essaye « root » pour configurer le vlan car je n’ai pas encore trouvé une meilleur valeur 
        set ip a.b.c.d  e.f.g.h
        set interface "port1"
        set vlanid 100
    next
end
 exemple pour vérifier la config uration 
fortigate # config system interface

fortigate (interface) # edit "VLAN1"

fortigate (VLAN1) # show
config system interface
    edit "VLAN1"
        set vdom "root"
        set status down
        set device-identification enable
        set role lan
        set snmp-index 9
        set interface "port1"
        set vlanid 1
    next
end

Fortinet Knowledge Base


## Switch NETGEAR

![](https://cdn-reichelt.de/bilder/web/artikel_ws/E910/NETGEAR_GS724TP_01.jpg)





## BARRACUDA FIREWALL

#####Un code entier



## ARUBA AP




## ARUBA SWITCH




   







