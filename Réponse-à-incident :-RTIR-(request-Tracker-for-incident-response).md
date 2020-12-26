---




Request Tracker est un outil de gestion des incidents, il repose sur un serveur web et est codé en perl et nécessite une adresse mail dédiée pour être pleinement exploitable.
On peut récupérer les sources RT sur le lien de téléchargement de bestpractical avec la commande suivante : 
#wget http://download.bestpractical.com/pub/rt/release/rt.tar.gz
Puis on décompresse le fichier et on se positionne sur le répertoire de rt
#tar –zxvf rt.tar.gz && cd rt-4.2.2/
Installation de Mysql, apache2 et php ainsi que des paquets pour la gestion des mails :
Apt-get install apache2 mysql-server mysql-client exim4-daemon-light eximon4 mailutils libcurl4-openssl-dev postfix openssl-dev libexpat1-dev openssl-dev libyaml libyaml-appconfig-perl
Dans cette étape il faut procéder à l'installation de toutes les dépendances dont on aura besoin
#apt-get install build-essential openssl libyaml-0–2 libyaml-libyaml-perl libyaml-appconfig-perl libexpat1-dev \
#apt-get install build-essential openssl libyaml-0–2 libyaml-libyaml-perl libyaml-appconfig-perl libexpat1-dev
#apt-get install make apache2 libapache2-mod-fcgid libssl-dev libyaml-perl libgd-dev libgd-gd2-perl libgraphviz-perl
#apt-get install libwww-perl libcss-squish-perl libmodule-versions-report-perl libcatalyst-plugin-log-dispatch-perl libregexp-common-perl libuniversal-require-perl libtext-wrapper-perl libtext-password-pronounceable-perl libtime-modules-perl liblist-moreutils-perl libscalar-util-numeric-perl libdatetime-locale-perl libtext-template-perl libhtml-scrubber-perl libcache-simple-timedexpiry-perl liblocale-maketext-lexicon-perl libdigest-whirlpool-perl libregexp-common-net-cidr-perl libtext-quoted-perl libmime-tools-perl libdevel-globaldestruction-perl liblocale-maketext-lexicon-perl libregexp-common-net-cidr-perl libdbix-searchbuilder-perl libdevel-stacktrace-perl libhtml-rewriteattributes-perl libgnupg-interface-perl libperlio-eol-perl libdata-ical-perl libtext-wikiformat-perl libhtml-mason-perl libapache-session-browseable-perl libcgi-psgi-perl libhtml-mason-psgihandler-perl libcgi-emulate-psgi-perl libconvert-color-perl liblocale-maketext-fuzzy-perl libhtml-quoted-perl libdatetime-perl libnet-cidr-perl libregexp-ipv6-perl libregexp-common-email-address-perl libipc-run3-perl libxml-rss-perl libconfig-json-perl starlet libgd-text-perl libgd-graph-perl
#./configure
#make testdeps
S'il y'a des dépendances manquantes, un lien cadeau :) ci-dessous https://tr23.net/2011/08/02/install-request-tracker-4-rt-4-0-1-on-ubuntu-11-04/
Après l'installation des dépendances, on passe à la configuration de RT :
# /usr/bin/perl –MCPAN –e shell
Répondre par yes à toutes les questions posées
Mettre à jour CPAN avec ses commandes internes avant de continuer
cpan[1]> install CPAN
cpan[2]> reload CPAN
cpan[3]> quit
Avec CPAN mise à jour et configuré, on peut exécuter la commande fixdeps pour télécharger et installer les dépendances perl. 
Boire un peu de café ou attaya ☕️ pendant l'exécution ☺
#make fixdeps
#make testdeps
Lorsque l'on voit tout en bas en ligne précisant All dependencies have been found
A partir de ce moment, on peut installer
# make install
# make initialize-database
Puis nous passons à la configuration de Apache
Configurer Apache avec FastCGI
# apt-get install libapache2-mod-fastcgi
# a2enmod fastcgi
# service apache2 restart
# nano –w /etc/apache2/site-available/001-requesttracker.conf
# Tell FastCGI to put its temporary files somewhere sane; this may
# be necessary if your distribution doesn't already set it
#FastCgiIpcDir /tmp
FastCgiServer /opt/rt4/sbin/rt-server.fcgi -processes 5 -idle-timeout 300
<VirtualHost *:80>
### Optional apache logs for RT
# Ensure that your log rotation scripts know about these files
# ErrorLog /opt/rt4/var/log/apache2.error
# TransferLog /opt/rt4/var/log/apache2.access
# LogLevel debug
ServerName rt4.example.com
AddDefaultCharset UTF-8
ScriptAlias / /opt/rt4/sbin/rt-server.fcgi/
DocumentRoot "/opt/rt4/share/html"
<Location />
#Order allow,deny
#Allow from all
Require all granted
Options +ExecCGI
AddHandler fastcgi-script fcgi
</Location>
</VirtualHost>
Une fois le paramétrage du fichier de configuration de apache est terminé, passer au fichier
/opt/rt4/etc/RT_SiteConfig.pm
On ajoute les lignes suivantes :
Set( $rtname, '<Nom_Entité>') ;
Set( $Organisation, '<Nom_Organisation>') ;
Set( $CorrespondAddress, '<email_ticket_incident>') ;
Set( $CommentAddress, 'email_ticket_incident') ;
Set( $WebDomain, 'Entity_Client.com') ;
Pour pouvoir créer des utilisateurs et des groupes sur RT on doit éviter ce message d'erreur signalé sur l'interface
RT has detected a possible cross-site request forgery for this request, because the Referrer header supplied by your browser (@IP_RT:80) is not allowed by RT's configured hostname (DomaineName:80). A malicious attacker may be trying to modify RT's configuration on your behalf. If you did not initiate this request, then you should alert your security team. If you really intended to visit http://<@IP_RT>/Admin/Users/Modify.html and modify RT's configuration, then click here to resume your request.
Pour pallier à ce genre de problème très récurrent à cette étape , ajoutez la ligne suivante sur le fichier /opt/rt4/etc/RT_SiteConfig.pm
Set( @ReferrerWhitelist, qw(@IP_RT :80)) ; #@IP_RT sera l'adresse IP du serveur name
La création des utilisateurs de Request Tracker
Configuration de la réception des Tickets
Pour la réception des mails au niveau de Request Tracker, nous lui attribuons les adresses mail du serveur imap de suricate suivantes :
incidents@example.com qui va nous servir à la création des tickets
incidents-comment@example.com qui nous servira pour les commentaires
Pour cela nous allons utiliser fetchmail qui est un client IMAP et POP complet qui nous offre la recupération automatique des courriers au niveau du serveur de courrier d'un serveur de mail (par exemple pour une entité ayant hébergé sa messagerie chez un fournisseur de messagerie comme o2switch, utiliser le mail o2switch mail.test.com)
Request Tracker est en mesure de gérer plusieurs files de tickets. Chacune pouvant être affiliée à une adresse email (ce sera dans ce cas comme les mailing lists)
Installation et paramétrage de fetchmail
sudo apt-get install fetchmail
Puis il faut le rendre actif en tant que Daemon, on édite le fichier /etc/default/fetchmailrc
et on remplace
Set START_DAEMON=no
en
Set START_DAEMON=yes
Puis on édite le fichier /etc/fetchmailrc et on y ajoute les paramètres suivants :
Set daemon 60
Set invisible
Set no bouncemail
Set no syslog
Set logfile /var/log/fetchmail.log
# incidents@example.com pour la création des tickets
poll mail.example.com
protocol imap
username "incidents@example.com" password "***"
mda "/opt/rt4/bin/rt-mailgate - queue General - action correspond - url http://@RT"
no keep
# incidents-comment@example.com pour les commentaires
poll mail.example.com
protocol imap
username "incidents-comment@example.com" password "***"
mda "/opt/rt4/bin/rt-mailgate - queue General - action comment - url http://@RT"
no keep
Ne pas oublier de changer les droits du fichier /etc/fetchmailrc
chmod 600 /etc/fetchmailrc
puis relancer le service
/etc/init.d/fetchmail restart
Pour la configuration de postfix
Postfix est un serveur de messagerie électronique libre, il se charge de la livraison de courriers électroniques.
Dans la configuration de postfix, on édite le fichier /etc/postfix/main.cf
myhostname = douanes.com
alias_maps = hash:/etc/aliases
alias_database = hash:/etc/aliases
myorigin = /etc/mailname
mydestination = mail.example.com
mynetworks = 10.X.X.0/24
mailbox_size_limit = 0
message_size_limit = 51200000
Installation du Module RT for Incident Response
cd /usr/src/ ;
récupérer les sources de RTIR avec la commande wget
wget https://download.bestpractical.com/pub/RT-IR-3.0.4.tar.gz ;
tar xzvf RT-IR-3.0.4.tar.gz
cd /usr/src/RT-IR-3.0.4
apt-get install libhook-lexwrap-perl libnet-whois-ripe-perl
perl Makefile.PL
make
perl Makefile.PL
Installation de RTIR et Mise à jour du schéma de la Base de Donnée
make install
make initdb (Avant de lancer cette commande il faudra d'abord ajouter la ligne ci-dessous dans la configuration de RT)
Activer l'extension RTIR dans le fichier /opt/rt4/etc/RT_SiteConfig.pm
Set(@Plugins, 'RT::IR');
Comme précisé après l'ajout de cette dans le fichier RT_SiteConfig.pm
Exécuter la commande make initidb pour réinitialiser la base de données
Redémarrer le service apache
Configuration des SLAs
On peut trouver les paquets sur les extensions de RTIR sur le lien suivant :
https://cpan.metacpan.org/authors/id/A/AL/ALEXMV/


---

Exploitation de RTIR
Objectif



Ce document est un canevas de toutes les procédures d'exploitation de l'outil de gestion d'incidents RTIR ainsi que de sa configuration. Cet outil permet de pouvoir effectuer une classification et un traitement des incidents de sécurité. A travers son système de messagerie, il pourra interagir avec le client, et aussi recevoir tous les incidents détectés au niveau des SIEM dans le SOC.
Comptes utilisateurs



Il y'a deux types de comptes utilisateur en utilisation :
Le premier type sera les comptes connus sous l'appellation « Unprivileged ». Ces utilisateurs doivent avoir la lecture sur l'activité sur les tickets,


Le deuxième type de compte utilisateur sera connu sous le nom de Privileged.



Ce type de compte sera dédié à l'équipe technique du SOC, il requiert des permissions sur les processus effectives sur les tickets. Chaque utilisateur se voit attribuer un username et un mot de passe et les privilèges nécessaires pour améliorer ces fonctions. En plus de ces comptes, il existe un compte administrateur qui détient tous les privilèges pour maintenir et personnaliser l'environnement de Request Tracker.
Ajout d'utilisateurs



2.2.1. Procédure d'ajout d'utilisateur
Pour ajouter un utilisateur dans Request Tracker, il faut suivre les points suivants :
Dans le menu Request Tracker : Configuration -> Users
Revoir la liste des utilisateurs existants et vérifier si l'utilisateur que l'on veut créer existe
Si l'utilisateur n'existe pas, aller dans l'option de recherche d'utilisateur et cliquer sur Go
Si le nom d'utilisateur n'existe pas (Utiliser la première initiale du prénom suivi du nom) alors cliquer sur le menu New User
Renseigner dans les champs appropriés les paramètres User Name, l'adresse Email de l'utilisateur, et le Nom complet
Ensuite, renseigner le mot de passe dans le champ password
Cocher la case let this user access RT et Let this user be granted rights is checked
Cliquer sur le bouton Saves Changes
Supprimer Utilisateurs
Procédure pour supprimer un utilisateur

La procédure est la suivante :
Dans le menu Request Tracker : Configuration -> Users
Cliquer sur the nom d'utilisateur cible
Décocher les cases suivantes Let this user access RT et Let this user be granted rights
Cliquer sur Save Changes.
Supprimer l'utilisateur du Group
Renommer Utilisateur
Procédure pour renommer un utilisateur

Comme request Tracker utilise une indexation numérique, il n'y a pas d'impact de renommer un compte utilisateur.
Dans le menu Request Tracker : Configuration -> Users
Revoir la liste des utilisateurs existants
Dans le champ User Name, entrer le nouveau nom d'utilisateur
Dans le champ E-mail, changer le nom d'utilisateur du champ de l'adresse email approprié
Dans le champ Real Name, entrer le nom de l'utilisateur approprié
Cliquer sur Save Changes.
Groupes

Quand les utilisateurs sont créés, ils seront affectés à un groupe à des fins d'autorisation.
Configuration générale

Request Tracker et Request Tracker for Incident Response sauvegardent leurs fichiers de configurations dans le répertoire /etc. Le fichier de configuration RT_SiteConfig.pm est spécialement fourni pour stocker les principales configurations au cœur du système de ticketing. On crée séparément le fichier de configuration RTIR_SiteConfig.pm afin de pouvoir personnaliser les configurations définies dans le fichier
RTIR_Config.pm. Le fichier RTIR_SiteConfig.pm est créé dans le fichier /opt/rt4/etc/
Les procédés d'installation et de configuration sont joints dans la procédure d'installation de RTIR.
Paramétrage
Classification

On va configurer RTIR afin de pouvoir classifier les différents incidents le paramétrer comme suit :
Administration - Champs personnalisés - Classification
Rajouter les différents cas d'incidents :
Scam (web), Phishing, Malware, Dataleak, Cybersquatting, Stolen data, Scam (msg), Unavailability, Integrity, Fraud, Compromise, Repudiation, Vulnerability, Spam, Social Eng, Consulting, Threat Intel, Inside, Blackmail, Dos, Scam (tel), Scam (social), Security Access, Ransomware
Custumer

Il faut modifier ce champ personnalisé à chaque fois qu'il y'a un nouveau client en rajoutant le nom du client en charge.
Effectuer les étapes suivantes :
Administration - Champs personnalisés - Custumer
Status

On crée un nouveau champ personnalisé nommé Status, puis on attribue les valeurs
Open, Closed, Blocked
Puis on choisit les objets auxquels seront appliqués le champ personnalisé, pour le champ Status, il sera affecté aux files Incident Reports, Incidents, Investigations
Confidentialité

Ce nouveau champ personnalisé créé va permettre d'évaluer le niveau de confidentialité de l'incident en traitement, On va lui attribuer les valeurs suivantes :
C0 : le niveau de confidentialité est très faible 
C1 : le niveau de confidentialité est faible
C2 : le niveau de confidentialité est élevé
C3 : le niveau de confidentialité est critique
Exploitation

Dans l'exploitation de l'outil de gestion d'incident RTIR nous allons suivre les workflows de traitement de tickets d'incidents ouvert par les clients ou par les équipes du SOC. Cette analyse des incidents qui va débuter de la phase de Reporting d'incident à la phase de l'investigation de la menace :
Pour la création manuelle de tickets dans la file Incident Reports, elle se fera de la manière suivante :
La création automatique d'un ticket par envoi de mail au Système RTIR :

Ce mail peut être envoyé par un client du SOC directement qui ouvre un ticket ou par un système qui renvoi une alerte par mail. Dans le cadre de notre supervision d'incident de sécurité le SIEM QRadar envoi ses offenses par mail suite à la création d'une offense.
La création manuelle d'un ticket dans la file Incident Reports qui est déroulée de la manière suivante : Créer un ticket dans la file Incident Reports

Fournir le mail du correspondant dans le text area correspondents. On peut mettre en Cc d'autres correspondants dans cette phase de création de
L'Incident Reports. 
Cocher la case Don't send any emails to correspondents pour ne pas envoyer le mail au correspondant.
Renseigner le sujet du ticket et une description de l'incident renseigné, dans la mesure du possible joindre tous le(s) fichiers contenant toutes informations en rapport avec le reporting de l'incident.
Comme modélisé dans le workflow, l'analyste charger de créer l'IR peut effectuer la liaison de cet incident avec un incident déjà existant et possédant un ID que l'on renseigne dans le champ Incident
Indiquer le statut de l'incident qui correspond à l'un des cas suivants :

Nouveau, ouvert, résolu, Préciser l'intervenant et le SLA de l'incident,
Renseigner dans le champ Networking toutes les adresses IP en rapport avec l'incident.
Renseigner les différents détails sur l'incident (Le canal de reporting de l'incident, la fonction du reporter, Le client, La classification de l'incident, la description de l'incident de l'incident)
Renseigner les dates de début et l'échéance pour le traitement de l'incident et donner le temps estimé, passés et restant pour la qualification de l'incident reporté.

Puis en cliquant que le bouton Ajouter, le ticket de la file Incident Reports est créé avec un ID incrémenté de 1 par rapport au ticket précédent de la file Incident Reports.
Pour la création automatique de tickets, on peut envoyer un mail à l'adresse suivante :

incidents@example.com
Pour les offenses crées par les systèmes de supervision du centre de supervision, le RTIR va créer un ticket automatique dans la file General. Il faut attribuer le cycle de vie incident_reports à cette file. De ce fait les tickets créés par les systèmes de supervision seront directement classés dans la file Incident Reports de RTIR
Pour le traitement des offenses, les alertes des outils de gestion des menaces de type SIEM peuvent interagir avec ce système de gestion d'incident à travers son serveur de mail.
A la réception de l'offense dans RTIR, nous allons appliquer le workflow de traitement d'incident suivant :
Scrip
Dans le paramétrage des scrip
Il faudra veiller à la désactivation des Champs suivants :
On Create Autoreply To Requestors : qui effectue une réponse automatique au demandeur
Décocher la case pour désactiver ce scrip
On Create Notify Other Recipients : Ce scrip va permettre d'avertir les destinataires
Procédure d'exploitation de RTIR


Objectif

Ce document est un canevas de toutes les procédures d'exploitation de l'outil de gestion d'incidents RTIR ainsi que de sa configuration. Cet outil permet de pouvoir effectuer une classification et un traitement des incidents de sécurité. A travers son système de messagerie, il pourra interagir avec le client, et aussi recevoir tous les incidents détectés au niveau des SIEM dans le SOC.
Comptes utilisateurs

Il y'a deux types de comptes utilisateur en utilisation :
Le premier type sera les comptes connus sous l'appellation « Unprivileged ». Ces utilisateurs doivent avoir la lecture sur l'activité sur les tickets,


Le deuxième type de compte utilisateur sera connu sous le nom de Privileged.



Ce type de compte sera dédié à une équipe technique dans  un centre de sécurité de type CSIRT ou SOC, il requiert des permissions sur les processus effectives sur les tickets. Chaque utilisateur se voit attribuer un username et un mot de passe et les privilèges nécessaires pour améliorer ces fonctions. En plus de ces comptes, il existe un compte administrateur qui détient tous les privilèges pour maintenir et personnaliser l'environnement de Request Tracker.
Ajout d'utilisateurs

2.2.1. Procédure d'ajout d'utilisateur
Pour ajouter un utilisateur dans Request Tracker, il faut suivre les points suivants :
Dans le menu Request Tracker : Configuration -> Users
Revoir la liste des utilisateurs existants et vérifier si l'utilisateur que l'on veut créer existe
Si l'utilisateur n'existe pas, aller dans l'option de recherche d'utilisateur et cliquer sur Go
Si le nom d'utilisateur n'existe pas (Utiliser la première initiale du prénom suivi du nom) alors cliquer sur le menu New User
Renseigner dans les champs appropriés les paramètres User Name, l'adresse Email de l'utilisateur, et le Nom complet
Ensuite, renseigner le mot de passe dans le champ password
Cocher la case let this user access RT et Let this user be granted rights is checked
Cliquer sur le bouton Saves Changes
Supprimer Utilisateurs
Procédure pour supprimer un utilisateur

La procédure est la suivante :
Dans le menu Request Tracker : Configuration -> Users
Cliquer sur the nom d'utilisateur cible
Décocher les cases suivantes Let this user access RT et Let this user be granted rights
Cliquer sur Save Changes.
Supprimer l'utilisateur du Group
Renommer Utilisateur
Procédure pour renommer un utilisateur

Comme request Tracker utilise une indexation numérique, il n'y a pas d'impact de renommer un compte utilisateur.
Dans le menu Request Tracker : Configuration -> Users
Revoir la liste des utilisateurs existants
Dans le champ User Name, entrer le nouveau nom d'utilisateur
Dans le champ E-mail, changer le nom d'utilisateur du champ de l'adresse email approprié
Dans le champ Real Name, entrer le nom de l'utilisateur approprié
Cliquer sur Save Changes.
Groupes

Quand les utilisateurs sont créés, ils seront affectés à un groupe à des fins d'autorisation.
Configuration générale

Request Tracker et Request Tracker for Incident Response sauvegardent leurs fichiers de configurations dans le répertoire /etc. Le fichier de configuration RT_SiteConfig.pm est spécialement fourni pour stocker les principales configurations au cœur du système de ticketing. On crée séparément le fichier de configuration RTIR_SiteConfig.pm afin de pouvoir personnaliser les configurations définies dans le fichier
RTIR_Config.pm. Le fichier RTIR_SiteConfig.pm est créé dans le fichier /opt/rt4/etc/
Les procédés d'installation et de configuration sont joints dans la procédure d'installation de RTIR.
Paramétrage
Classification

On va configurer RTIR afin de pouvoir classifier les différents incidents le paramétrer comme suit :
Administration - Champs personnalisés - Classification
Rajouter les différents cas d'incidents :
Scam (web), Phishing, Malware, Dataleak, Cybersquatting, Stolen data, Scam (msg), Unavailability, Integrity, Fraud, Compromise, Repudiation, Vulnerability, Spam, Social Eng, Consulting, Threat Intel, Inside, Blackmail, Dos, Scam (tel), Scam (social), Security Access, Ransomware
Custumer

Il faut modifier ce champ personnalisé à chaque fois qu'il y'a un nouveau client en rajoutant le nom du client en charge.
Effectuer les étapes suivantes :
Administration - Champs personnalisés - Costumer


Status

On crée un nouveau champ personnalisé nommé Status, puis on attribue les valeurs
Open, Closed, Blocked
Puis on choisit les objets auxquels seront appliqués le champ personnalisé, pour le champ Status, il sera affecté aux files Incident Reports, Incidents, Investigations
Confidentialité

Ce nouveau champ personnalisé créé va permettre d'évaluer le niveau de confidentialité de l'incident en traitement, On va lui attribuer les valeurs suivantes :
C0 : 
C1 :
C2 :
C3 :
Exploitation

Dans l'exploitation de l'outil de gestion d'incident RTIR nous allons suivre les workflows de traitement de tickets d'incidents ouvert par les clients ou par les équipes du SOC. Cette analyse des incidents qui va débuter de la phase de Reporting d'incident à la phase de l'investigation de la menace :
Pour la création manuelle de tickets dans la file Incident Reports, elle se fera de la manière suivante :
La création automatique d'un ticket par envoi de mail au Système RTIR :

Ce mail peut être envoyé par un client du SOC directement qui ouvre un ticket ou par un système qui renvoi une alerte par mail. Dans le cadre de notre supervision d'incident de sécurité le SIEM QRadar envoi ses offenses par mail suite à la création d'une offense.
La création manuelle d'un ticket dans la file Incident Reports qui est déroulée de la manière suivante : Créer un ticket dans - Incident Reports

Fournir le mail du correspondant dans le text area Correspondents. On peut mettre en Cc d'autres correspondants dans cette phase de création de
L'Incident Reports. Cocher la case Don't send any emails to correspondents pour ne pas envoyer le mail au correspondant.
Renseigner le sujet du ticket et une description de l'incident renseigné, dans la mesure du possible joindre tous le(s) fichiers contenant toutes informations en rapport avec le reporting de l'incident.
Comme modélisé dans le workflow, l'analyste charger de créer l'IR peut effectuer la liaison de cet incident avec un incident déjà existant et possédant un ID que l'on renseigne dans le champ Incident
Indiquer le statut de l'incident qui correspond à l'un des cas suivants :

Nouveau, ouvert, résolu, Préciser l'intervenant et le SLA de l'incident,
Renseigner dans le champ Networking toutes les adresses IP en rapport avec l'incident.
Renseigner les différents détails sur l'incident (Le canal de reporting de l'incident, la fonction du reporter, Le client, La classification de l'incident, la description de l'incident de l'incident)
Renseigner les dates de début et l'échéance pour le traitement de l'incident et donner le temps estimé, passés et restant pour la qualification de l'incident reporté.



Puis en cliquant que le bouton Ajouter, le ticket de la file Incident Reports est créé avec un ID incrémenté de 1 par rapport au ticket précédent de la file Incident Reports.
Pour la création automatique de tickets, on peut envoyer un mail à l'adresse suivante :

incidents@example.com
Pour les offenses crées par les systèmes de supervision du SOC, le RTIR va créer un ticket automatique dans la file General. On attribue le cycle de vie incident_reports à cette file. De ce fait les tickets créés par les systèmes de supervision seront directement classés dans la file Incident Reports de RTIR


Pour le traitement des offenses dans les environnements SIEM, les alertes peuvent être transféré au système de gestion d'incident à travers via une configuration de la messagerie.
A la réception de l'offense dans RTIR, nous allons appliquer le workflow de traitement d'incident suivant :
Scrip
Dans le paramétrage des scrip
Il faudra veiller à la désactivation des Champs suivants :
On Create Autoreply To Requestors : qui effectue une réponse automatique au demandeur
Décocher la case pour désactiver ce scrip
On Create Notify Other Recipients : Ce scrip va permettre d'avertir les destinataires