L'automatisation consite à rendre automatique certaiens actions complexe . On retrouve ce cas de figure pour la recolte d'information , l'automatisation de taches reduisant au maximum les erreur humaineect...  L'automatisation est souvent associé à la planification des taches avec des outils tel que cron sous liux ou ple planificateur de tache .

On notera toutefois que l'automatisation possède principalement comme point faibles les éléments suivants tel que : 

- Changement de la technologies et command let dans les 5 qui arrive .
- Script non commenté peu faire perdre du temps en production.

'A creuser , il est recommandé de e renseigner sur l'utilisation de workflow egalement puisque les deux termes y sont souvent associé)


## A-POWERSHELL

![image](https://user-images.githubusercontent.com/66388277/160280379-181f5f1f-b982-4627-88f8-87c30e526a0f.png)


OS pouvant accueillir Powershell

WINDOWS -> https://docs.microsoft.com/fr-fr/powershell/scripting/install/installing-powershell-on-windows

MAC OS -> https://docs.microsoft.com/fr-fr/powershell/scripting/install/installing-powershell-on-linux

LINUX -> https://docs.microsoft.com/fr-fr/powershell/scripting/install/installing-powershell-on-macos




## B-SHELL LINUX
![image](https://user-images.githubusercontent.com/66388277/160280479-ef727b7a-a164-4772-a3bf-bf8e0943ba43.png)

L'installation sous windows via le wsl 

Explication générale -> https://docs.microsoft.com/fr-fr/windows/wsl/install

Explication bash linux -> https://www.gnu.org/software/bash/




## C-SHELL WINDOWS

![image](https://user-images.githubusercontent.com/66388277/160280507-cf88ac98-4782-40a5-8856-0e09b95ed8f3.png)


Explication générale -> https://docs.microsoft.com/fr-fr/windows-server/administration/windows-commands/windows-commands

## D-PLANIFICATION TACHES (WIINDOWS) 

![image](https://user-images.githubusercontent.com/66388277/160280279-ec3807f1-49fe-473a-8418-58e91ff61106.png)

Le planificateur est utilisé pour automatiser tout action et script principalement .
syntaxe de base 

schtasks change -> 

schtasks create ->

schtasks delete -> 

schtasks end -> 

schtasks query -> 

schtasks run -> 


Exemple plus concret avec scénario : 

#Pour planifier l’exécution du programme MonApp toutes les cinq heures, à partir du premier jour du 2002 mars, tapez :


schtasks /create /sc hourly /mo 5 /sd 03/01/2002 /tn My App /tr c:\apps\myapp.exe



Je me susi permis de prendre cetteexemple ci car il est interessant de voir que meme la creation de ces taches peu etre fait avec moin de clique 
mais plutot de la lecture par exeple .
Source : https://docs.microsoft.com/fr-fr/windows-server/administration/windows-commands/schtasks
Source 2 : https://docs.microsoft.com/fr-fr/windows-server/administration/windows-commands/schtasks-create




## E-PLANIFICATION TACHES (Linux)

## F-PLANIFICATION TACHES (MAC OS)



## MULTIPASS

 