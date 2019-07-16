Environnement d'exploitation
VM Linux 
RAM : 4 GB,
Stockage : 32 GB,
Processeur : 1 cœur ;

Installation 
# apt-get update
# apt-get install mysql-server libmysqlclient-dev gettext python-dev python-pip python-lxml git libxml2-dev libxslt1-dev libz-dev nginx
Configuration de la base de données MySQL
Création des utilisateurs dans la base de données
# mysql –uroot –p ; 
>  CREATE DATABASE fir ;
> CREATE USER ‘fir’@<@IP_ServeurLinux> IDENTIFIED BY ‘Mot_de_passe’ ;
> GRANT ALL PRIVILEGES on ‘fir’.* TO ‘fir’@’<@IP_ServeurLinux>’ ;

•	Installation de FIR
On peut utiliser un environnement virtuel, suivre les étapes suivantes :
# sudo pip install virtualenv
# virtualenv env-FIR
# source env-FIR/bin/activate       #Aller dans l’environnement virtuel
Si on est dans l’environnement virtuel, il faut recupérer les sources Github avec 
# git clone https://github.com/certsocietegenerale/FIR.git
# cd FIR
# sudo pip install –r requirement.txt
# sudo pip install mysql-python

Créer un fichier de configuration en copiant le fichier
# cp fir/config/production.py.sample fir/config/production.py

Changer les paramètres dans le fichier de configuration. Cela inclut les directives ALLOWED_HOSTS, et ne pas oublier de changer le timezone dans base.py
Activer les plugins en copiant le fichier fir/config/installed_apps.txt.sample en fir/config/installed_apps.txt

# cp fir/config/installed_apps.txt.sample fir/config/installed_apps.txt      

Exécuter la commande suivante :
# ./manage.py migrate

# ./manage.py migrate –setting fir.config.production 
# ./manage.py createsuperuser --settings fir.config.production 
# ./manage.py loaddata incidents/fixtures/seed_data.json --settings fir.config.production

Collecter les fichiers statiques 
$ ./manage.py collectstatic --settings fir.config.production
Changer les permissions dans l’ordre pour www-data afin de pouvoir accéder aux fichiers logs et écrire dans le dossier uploads :
# chown www-data /logs/errors.log uploads
# chmod 750 logs/errors.log uploads

•	Démarrage de FIR
# service nginx reload 
cd  ~/FIR

./manage.py runserver <@IP_ServeurLinux>
Accéder à l’interface via le port 8000
Accéder sur l’interface de FIR avec admin/admin
Puis modifier les paramètres du compte 
Ajouter des utilisateurs et attribuer un mot de passe sur l’interface d’administration de Django 

•	Mettre à jour FIR 
Se mettre dans le répertoire 
# git pull
# ./manage.py migrate --settings fir.config.production
Mettre à jour les fichiers statiques si nécessaire: 
# ./manage.py collectstatic --settings fir.config.production
Redémarrer le serveur
# fir restart
