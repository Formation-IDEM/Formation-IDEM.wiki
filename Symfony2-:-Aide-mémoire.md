### Commandes php (cd /var/www/mizty/symfony  su www-data)

cd /var/www/mizty/symfony && su www-data

### Créer un nouveau bundle :

php app/console generate:bundle

### Créer un nouvel objet:

php app/console generate:doctrine:entity

### Créer un nouveau Type de formulaire:

php app/console doctrine:generate:form MiztyMainBundle:Forms

### Générer les getter et setter d’un objet:

php app/console doctrine:generate:entities MiztyMainBundle

### Générer les tables de la BDD à partir des objets:

php app/console doctrine:schema:update --force
 
### Vider le cache :

php app/console cache:clear ( --env=prod )
 
### Afficher les routes disponibles :

php app/console router:debug
 
## Twig fonctions
### Déclarer un bloc :

{% block main %}
{% endblock %}

            	||

{% block main '' %}
 
### Inclure un fichier twig :

{% include "MiztyMainBundle:Components:header.html.twig" %}
 
### Heritage d’un layout twig :

{% extends "MiztyMainBundle:Layouts:main.html.twig" %}
 
### Afficher une variable :

{{ account.username }}