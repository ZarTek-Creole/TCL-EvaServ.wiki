
# Listes des commandes
* Les information entre des crochets [...] sont facultatif et ceux entre <> sont obligatoire, il doivent etre taper sans les crochets
* Toutes les commandes d'authentification devront être faites en privé comme ceci : /msg EvaServ <commande> [option]
>`Exemple : /msg EvaServ auth Zartek monsupermotdepasse`

* Les autres commandes pourront être tapées en public en mettant un ! devant la commande voulue par exemple !help ou en privé avec /msg EvaServ <commande>
> `Exemple :`

> `Privé: /msg EvaServ help`

> `Salon: !help`	

## auth
### syntaxe


`[Pseudonyme] <Mot-De-Passe>`

### Description

`Permet de vous authentifier aux services.`

***

			
## copyright
### Syntaxe


`Aucune`

### Description

`Permet de voir l'auteur de EvaServ.`

***


## deauth
### Syntaxe


`Aucune`

### description

`Permet de vous déauthentifier sur EvaServ`

***


## Seen
### Syntaxe


`<Pseudonyme>`

### Description

`Permet de voir la dernière authentification du pseudo.`

***


## showcommands
### Syntaxe


`Aucune`

### Description

`Permet de voir la liste des commandes de EvaServ`

***


## map
### Syntaxe


`Aucune`

### Description

`Permet de voir la liste des serveurs.`

***


## whois
### Syntaxe


`<Pseudonyme>`

### Description

`Permet de voir le whois d'un utilisateur.`

***


## access
### Syntaxe


`<Pseudonyme>`

### Description

`Permet de voir l'accès du pseudo.`

***


## ban
### Syntaxe


`<#Salon> <Mask>`

### Description

`Permet de bannir un mask d'un salon.`

***


## clearallmodes
### Syntaxe


`<#Salon>`

### Description

`Permet de retirer tous les modes, tous les accès et tous les bans d'un salon.`

***


## clearbans
### Syntaxe


`<#Salon>`

### Description

`Permet de débannir tous les masks d'un salon.`

***


dict lappend cmdhelp cmd 	clearmodes	[list 																					\
											{syntaxe}			<#Salon>														\
											{description_text}	{Permet de retirer tous les modes d'un salon.}					\
											{description_val}	{}																\
										];
## dehalfop
### Syntaxe


`<#Salon> <Pseudonyme>`

### Description

`Permet de déhalfoper un utilisateur d'un salon.`

***


## dehalfopall
### Syntaxe


`<#Salon>`

### Description

`Permet de déhalfoper tous les utilisateurs d'un salon.`

***


## deop
### Syntaxe


`<#Salon> <Pseudonyme>`

### Description

`Permet de déoper un utilisateur d'un salon.`

***


## deopall
### Syntaxe


`<#Salon> <Pseudonyme>`

### Description

`Permet de déoper tous les utilisateurs d'un salon.`

***


## deowner
### Syntaxe


`<#Salon> <Pseudonyme>`

### Description

`Permet de retirer un utilisateur owner d'un salon.`

***


## deownerall
### Syntaxe


`<#Salon>`

### Description

`Permet de retirer tous les utilisateurs owner d'un salon.`

***


## deprotect
### Syntaxe


`<#Salon> <Pseudonyme>`

### Description

`Permet de retirer un utilisateur protect d'un salon.`

***


## deprotectall
### Syntaxe


`<#Salon> <Pseudonyme>`

### Description

`Permet de retirer tous les utilisateurs protect d'un salon.`

***


## devoice
### Syntaxe


`<#Salon> <Pseudonyme>`

### Description

`Permet de dévoicer un utilisateur d'un salon.`

***


## devoiceall
### Syntaxe


`<#Salon>`

### Description

`Permet de dévoicer tous les utilisateurs d'un salon.`

***


## gline
### Syntaxe


`<Pseudonyme-ou-IP> <Raison>`

### Description

`Permet de gline un utilisateur du serveur.`

***


## glinelist
### Syntaxe


`Aucune`

### Description

`Permet de voir la liste des glines.`

***


## shunlist
### Syntaxe


`Aucune`

### Description

`Permet de voir la liste des shuns.`

***


## globops
### Syntaxe


`<Message>`

### Description

`Permet d'envoyer un message en globops à tous les ircops et admins.`

***


## halfop
### Syntaxe


`<#Salon> <Pseudonyme>`

### Description

`Permet d'halfoper un utilisateur d'un salon.`

***


## halfopall
### Syntaxe


`<#Salon>`

### Description

`Permet d'halfoper tous les utilisateurs d'un salon.`

***


## invite
### Syntaxe


`<#Salon> <Pseudonyme>`

### Description

`Permet d'inviter un utilisateur sur un salon.`

***


## inviteme
### Syntaxe


`Aucune`

### Description

`Permet de s'inviter sur EvaServ`

***


## kick
### Syntaxe


`<#Salon> <Pseudonyme> <Raison>`

### Description

`Permet de kicker un utilisateur d'un salon.`

***


## kickall
### Syntaxe


`<#Salon>`

### Description

`Permet de kicker tous les utilisateurs d'un salon.`

***


## kickban
### Syntaxe


`<#Salon> <Pseudonyme> <Raison>`

### Description

`Permet de bannir et kicker un utilisateur d'un salon.`

***


## kill
### Syntaxe


`<Pseudonyme> <Raison>`

### Description

`Permet de killer un utilisateur du serveur.`

***


## kline
### Syntaxe


`<Pseudonyme-ou-IP> <Raison>`

### Description

`Permet de kline un utilisateur du serveur.`

***


## klinelist
### Syntaxe


`Aucune`

### Description

`Permet de voir la liste des klines.`

***


## mode
### Syntaxe


`<Mot-De-Passe>`

### Description

`Permet de changer les modes d'un salon.`

***


## newpass
### Syntaxe


`<Mot-De-Passe>`

### Description

`Permet de changer le mot de passe de votre accès.`

***


## nickban
### Syntaxe


`<#Salon> <Pseudonyme> <Raison>`

### Description

`Permet de bannir et kicker un utilisateur d'un salon en fonction de son pseudo.`

***


## op
### Syntaxe


`<#Salon> <Pseudonyme>`

### Description

`Permet d'oper un utilisateur d'un salon.`

***


## opall
### Syntaxe


`<#Salon>`

### Description

`Permet d'oper tous les utilisateurs d'un salon.`

***


## owner
### Syntaxe


`<#Salon> <Pseudonyme>`

### Description

`Permet de mêttre un utilisateur owner d'un salon.`

***


## ownerall
### Syntaxe


`<#Salon>`

### Description

`Permet de mêttre tous les utilisateurs owner d'un salon.`

***


## protect
### Syntaxe


`<#Salon> <Pseudonyme>`

### Description

`Permet de mêttre un utilisateur protect d'un salon.`

***


## protectall
### Syntaxe


`<#Salon>`

### Description

`Permet de mêttre tous les utilisateurs protect d'un salon.`

***


## topic
### Syntaxe


`<#Salon> <Message>`

### Description

`Permet de changer le topic d'un salon.`

***


## unban
### Syntaxe


`<#Salon> <Mask>`

### Description

`Permet de débannir un mask d'un salon.`

***


## ungline
### Syntaxe


`<Ident@HostName-or-IP>`

### Description

`Permet de supprimer un mask de la liste des glines.`

***


## unshun
### Syntaxe


`<Pseudonyme> <Raison>`

### Description

`Permet de unshun un utilisateur du serveur.`

***


## unkline
### Syntaxe


`<Ident@HostName-or-IP>`

### Description

`Permet de supprimer un mask de la liste des klines.`

***


## voice
### Syntaxe


`<#Salon> <Pseudonyme>`

### Description

`Permet de voicer un utilisateur d'un salon.`

***


## voiceall
### Syntaxe


`<#Salon>`

### Description

`Permet de voicer tous les utilisateurs d'un salon.`

***


## wallops
### Syntaxe


`<Message>`

### Description

`Permet d'envoyer un message en wallops à tous les utilisateurs.`

***


## changline
### Syntaxe


`<#Salon>`

### Description

`Permet de gline tous les utilisateurs d'un salon.`

***


## chankill
### Syntaxe


`<#Salon>`

### Description

`Permet de killer tous les utilisateurs d'un salon.`

***


## chanlist
### Syntaxe


`Aucune`

### Description

`Permet de voir la liste des salons interdits.`

***


## closeclear
### Syntaxe


`Aucune`

### Description

`Permet de vider la liste des salons fermés.`

***


## cleargline
### Syntaxe


`Aucune`

### Description

`Permet de retirer tous les glines du serveur.`

***


## clearkline
### Syntaxe


`Aucune`

### Description

`Permet de retirer tous les klines du serveur.`

***


## clientlist
### Syntaxe


`Aucune`

### Description

`Permet de voir la liste des clients IRC interdits.`

***


## closeadd
### Syntaxe


`<#Salon>`

### Description

`Permet de fermer un salon.`

***


## closelist
### Syntaxe


`Aucune`

### Description

`Permet de voir la liste des salons fermés.`

***


## hostlist
### Syntaxe


`Aucune`

### Description

`Permet de voir la liste des hostnames interdites.`

***


## identlist
### Syntaxe


`Aucune`

### Description

`Permet de voir la liste des idents interdits.`

***


## join
### Syntaxe


`<#Salon>`

### Description

`Permet de faire joindre EvaServ sur un salon.`

***


## list
### Syntaxe


`Aucune`

### Description

`Permet de voir les autojoin salons.`

***


## nicklist
### Syntaxe


`Aucune`

### Description

`Permet de voir la liste des pseudos interdits.`

***


## notice
### Syntaxe


`<Message>`

### Description

`Permet d'envoyer une notice à tous les utilisateurs.`

***


## part
### Syntaxe


`<#Salon>`

### Description

`Permet de faire partir EvaServ d'un salon.`

***


## reallist
### Syntaxe


`Aucune`

### Description

`Permet de voir la liste des realnames interdits.`

***


## say
### Syntaxe


`<#Salon> <Message>`

### Description

`Permet d'envoyer un message sur un salon.`

***


## status
### Syntaxe


`Aucune`

### Description

`Permet de voir les informations de EvaServ`

***


## svsjoin
### Syntaxe


`<#Salon> <Pseudonyme>`

### Description

`Permet de forcer un utilisateur à joindre un salon.`

***


## svsnick
### Syntaxe


`<Ancien-Pseudonyme> <Nouveau-Pseudonyme>`

### Description

`Permet de changer le pseudo d'un utilisateur.`

***


## svspart
### Syntaxe


`<#Salon> <Pseudonyme>`

### Description

`Permet de forcer un utilisateur à partir d'un salon.`

***


## trustlist
### Syntaxe


`Aucune`

### Description

`Permet de voir la liste des trusts.`

***


## closedel
### Syntaxe


`<#Salon>`

### Description

`Permet d'ouvrir un salon fermé.`

***


## accessadd
### Syntaxe


`<Pseudonyme> <Mot-De-Passe> <level>`

### Description

`Permet d'ajouter un accès sur EvaServ`

***


## chanadd
### Syntaxe


`<#Salon>`

### Description

`Permet d'ajouter un salon interdit.`

***


## clientadd
### Syntaxe


`<Version>`

### Description

`Permet d'ajouter un client IRC interdit.`

***


## hostadd
### Syntaxe


`<HostName>`

### Description

`Permet d'ajouter une hostname interdite.`

***


## identadd
### Syntaxe


`<ident>`

### Description

`Permet d'ajouter un ident interdit.`

***


## nickadd
### Syntaxe


`<Pseudonyme>`

### Description

`Permet d'ajouter un pseudo interdit.`

***


## realadd
### Syntaxe


`<realname>`

### Description

`Permet d'ajouter un realname interdit.`

***


## trustadd
### Syntaxe


`<Mask>`

### Description

`Permet d'ajouter un trust sur un mask.`

***


## backup
### Syntaxe


`Aucune`

### Description

`Permet de créer une sauvegarde des databases.`

***


## chanlog
### Syntaxe


`<#Salon>`

### Description

`Permet de changer le salon de log de EvaServ`

***


## client
### Syntaxe


`<On/Off>`

### Description

`Permet d'activer ou désactiver les clients IRC interdits.`

***


## console
### Syntaxe


`<0/1/2/3>`

### Description

`Permet d'activer la console des logs en fonction du level.`

***


## accessdel
### Syntaxe


`<Pseudonyme>`

### Description

`Permet de supprimer un accès de EvaServ`

***


## chandel
### Syntaxe


`<#Salon>`

### Description

`Permet de supprimer un salon interdit.`

***


## clientdel
### Syntaxe


`<Version>`

### Description

`Permet de supprimer un client IRC interdit.`

***


## hostdel
### Syntaxe


`<hostname>`

### Description

`Permet de supprimer une hostname interdite.`

***


## identdel
### Syntaxe


`<ident>`

### Description

`Permet de supprimer un ident interdit.`

***


## nickdel
### Syntaxe


`<Pseudonyme>`

### Description

`Permet de supprimer un pseudo interdit.`

***


## realdel
### Syntaxe


`<realname>`

### Description

`Permet de supprimer un realname interdit.`

***


## trustdel
### Syntaxe


`<Mask>`

### Description

`Permet de supprimer le trust d'un mask.`

***


## die
### Syntaxe


`Aucune`

### Description

`Permet d'arrêter EvaServ`

***


## maxlogin
### Syntaxe


`<On/Off>`

### Description

`Permet d'activer où désactiver la protection max login.`

***


## accessmod
### Syntaxe


`pass <Pseudonyme> <Mot-De-Passe>\nlevel <Pseudonyme> <Niveau>`

### Description

`Permet de modifier un accès de EvaServ`

***


## protection
### Syntaxe


`<0/1/2/3/4>`

### Description

`Permet d'activer la protection en fonction du level.`

***


## restart
### Syntaxe


`Aucune`

### Description

`Permet de redémarrer EvaServ`

***


## shun
### Syntaxe


`<Pseudonyme-ou-IP> <Raison>`

### Description

`Permet de shun un utilisateur du serveur.`

***


