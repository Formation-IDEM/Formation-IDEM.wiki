# Installer une machine virtuelle

Comme j'ai constaté sur vous aviez tous des soucis à travailler chez vous en utilisant les composants et les librairies que nous utilisons tous en cours. Je me permet de rédiger un petit tutoriel vous permettant d'installer une machine virtuelle sur vos machines pour pouvoir travailler chez vous.

## Prérequis 

Pour commencer vous allez avoir besoin d'installer **VirtualBox** et **Vagrant**

https://www.virtualbox.org/

https://www.vagrantup.com/

Téléchargez et installez les versions correspondantes à vos environnements de travail (Mac, Windows, Linux).

## Créez votre première machine virtuelle

Pour commencez rendez vous dans votre dossier où vous avez l'habitude de travailler et créez un nouveau répertoire. Une fois celui-ci crée, ouvrez la ligne de commande et rendez vous dans le dit dossier avec la commande 

`cd /monRepertoireDeTravail/RepertoireQueJaiCree`

Une fois dans ce répertoire, initialisez Vagrant de la manière suivante : 

`vagrant init`

Ensuite il vous suffira d'éditer le fichier de configuration de Vagrant en tapant : 

`sudo nano VagrantFile`

> Pour les utilisateurs de Windows ne possédant pas ces outils en ligne de commande, n'importe quel éditeur de texte vous permettra d'éditer ce fichier se trouvant à la racine du répertoire que vous venez de créer.

Une fois ce fichier ouvert, **cherchez** : 

`config.vm.box = "base"`

et **remplacez** là par : 

`config.vm.box = "ubuntu/trusty64"`

Ensuite cherchez : 

`# config.vm.network "forwarded_port", guest: 80, host:8080`

et supprimez le diez # de sorte d'avoir : 

`config.vm.network "forwarded_port", guest: 80, host:8080`

Une fois ces modifications effectuez, sauvegardez et fermer le fichier pour retourner dans la ligne de commande. Une fois fait, entrez : 

`vagrant up`

Et laissez les lignes de commandes se dérouler, la machine virtuelle va importer et installer ubuntu. 

## Installer apache et php

Maintenant que votre machine virtuelle est créée nous allons avoir besoin d'installer apache et php pour pouvoir travailler avec.
En effet si vous tentez de vous rendez à l'url 

http://localhost:8080/

Vous constaterez que la page ne se charge pas, pas de panique, il vous suffit simplement de vous connecter à votre machine virtuelle et de lancer quelques installations en ligne de commande. Pour vous connecter à votre machine virtuelle, tapez simplement dans la ligne de commande : 

`vagrant ssh`

> Notez que si jamais vagrant vous demande un nom d'utilisateur et/ou un mot de passe, par défaut il s'agit de vagrant et vagrant.

Maintenant que vous êtes connectés à votre machine virtuelle vous allez simplement faire une mise à jour de votre système pour préparer l'installation de vos futurs outils. Tapez simplement : 

`sudo apt-get update`

Une fois les mises à jours effectuées, nous allons installer apache et php : 

`sudo apt-get install apache2 php5 libapache2-mod-php5`

Si maintenant vous vous rendez sur l'url http://localhost:8080/ vous remarquerez que vous êtes sur la page d'accueil par défaut d'apache pour ubuntu. Apache et PHP 5.9 (par défaut sur ubuntu 14.04) sont maintenant installés.

## Installer Mysql et PostgreSQL

Pour travailler nous allons également avoir besoin de Mysql (optionnel mais utile pour vos propres projets) et de PostgreSQL. pour cela Il vous suffira simplement de taper les lignes de commandes suivantes : 

> Lors de l'installation de mysql, l'installateur vous demandera un mot de passe, afin d'éviter les soucis entrez **root** comme mot de passe

`sudo apt-get install mysql-server mysql-client php5-mysql`

Pour vous connecter à mysql il vous suffira de rentrer : 

`mysql -u root -p`

et de rentrer root comme mot de passe

et

`sudo apt-get install postgresql postgresql-contrib postgresql-client php5-pgsql`

Pour configurer PostgreSQL avec les utilisateurs par défaut tapez : 

`sudo -i -u postgres`

postgres étant le nom d'utilisateur par défaut et le mot de passe par défaut

> A noter qu'il vous faudra modifier votre php.ini pour activer postgresql ;)

## Configurer notre répertoire de travail

Par défaut apache va pointer sur un répertoire de défaut propre à ubuntu. Afin de pouvoir travailler dans le répertoire que nous avons créée au tout début de ce tutoriel, nous allons devoir faire des modifications dans la configuration d'apache. Pour cela tapez la ligne de commande suivante : 

`sudo nano /etc/apache2/sites-enabled/000-default.conf`

**Cherchez** la ligne : 

`DocumentRoot /var/www/html`

et **remplacez** là par : 

`DocumentRoot /vagrant`

Enfin en dessous de cette ligne, **rajoutez** : 

    <Directory /vagrant> 
        Options -Indexes +FollowSymLinks +MultiViews
        AllowOverride all
        Require all granted
    </Directory>

Pour finir, n'oubliez pas de redémarrer apache : 

`sudo service apache2 restart`

Vous constaterez que désormais l'accès à http://localhost:8080 est impossible (accès interdit), pas de panique, nous allons remédier à cela ;)

Rendez vous dans votre répertoire vagrant : 

`cd /vagrant`

et créez un petit fichier index.php

`sudo nano index.php`

et dedans rentrez simplement : 

    <?php
    
    echo 'Hello World';

    ?>

Actualisez la page, et vous verrez apparaître la phrase mythique de php "Hello World". De plus, si vous retournez dans votre répertoire de travail, vous devriez voir une arborescence semblable à celle-ci : 

- .vagrant.
- index.php
- VagrantFile

Vous venez de créer votre fichier index.php dans votre répertoire de travail. Maintenant vous pouvez commencer à créer vos sous répertoires et commencer à travailler ;)

Voilà j'espère que ce petit tutoriel vous a plus et si vous avez des soucis n'hésitez pas à laisser des commentaires ;)

PS : Si vous souhaitez profiter de la toute dernière version de PHP (la 5.6) et profiter de nombreuses extensions installées par défaut. Je vous propose de réaliser une petite mise à jour : 

    sudo add-apt-repository ppa:ondrej/php5-5.6
    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install php5

Enjoy ;)