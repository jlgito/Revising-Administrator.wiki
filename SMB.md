# PLAN

# FONCTIONNEMENT

Le smb veut dire server message bloc est un protocoel  qui permet de partager des fichiers et dossiers.





# SMB WINDOWS GUI
![image](https://user-images.githubusercontent.com/66388277/162626678-b38e6153-0bca-4799-852a-901aa9d2edcd.png)

Voici un exempel de connection au partage smpbd'un poste distant . Cela est accessible via l'explorateur de fichier en fesant un clic dorit sur l'
icone se pc par exemple.


# SMB WINDOWS CLI(CMD)

Le cmd de windows permet de joindre un serveur smlb distant via les commandes suivantes  



## Conenction au partage smb

>> rem voila comment je peu monter un partage smb 

>> net use Y: \\ipoufqdncomplet\partage /permanente

>> net use Y: /delete 

En egenerale , se sont les types de commandes utilsi&é dans la plupart des infrastructure par rapport a leurs qequivalent sur powershell 
pour le moement.

sources : 

# SMB WINDOWS CLI(POWERSHELL)


## Creation,Connection du SMB d'un partage smb

#
New-Item -ItemType Directory -Path "C:\Partage"
#Creer le partage 
New-SmbShare -Name Partage$ -Path "C:\Partage\" -FullAccess "Administrateurs" -ReadAccess "Utilisateurs"
#Copnenction au partage smb
New-PSDrive -Name P -Root \\ipoufqdncomplet\Partage -PSProvider FileSystem -Persist -Credential Administrateur@doamine.local



# PORTS RESEAUX SMB WINDOWS


Les port réseau necesaire sont les suivants : 

|   Numero du port |   Nom du port | Protocole | 
|:-:    |:-:    |:-:    
|   139   |   ```SMB``` |   ```UDP``` |
|   445   |   ```SMB``` |   ```UDP``` |



# SMB LINUX GUI





# SMB LINUX CLI

## Connection à faire sur en ligne de commande manuellement
> sudo mount -t cifs //MACHINEDISTANTE/Multimedia /media/MédiasPartagés -o  guest,rw,nosetuids,sec=ntlmv2

## Mise en place d'un accès permanent 
Modification à faire sur le fichier /etc/fstab . Accès au partage smb de manière pernente en utilisant un ficheir 

Sur le fichier credential.txt

username=comptedepartage

password=iiii

sur le fichier /etc/fstab
> //MACHINEDISTANTE/Multimedia     /media/MédiasPartagés     cifs     _netdev,credentials=/root/.smbcredentials     0     0
