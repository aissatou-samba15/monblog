# Projet Examen : monblog

## Auteur
**Aissatou Samba**  
Email : aissatou.samba1@unchk.edu.sn  

## Description
Projet Django complet pour le module Langages et Frameworks Backend 2 (Master 2 MICDA).  
Ce blog permet de créer, lire, modifier et supprimer des articles via des vues basées sur les classes (CBV) avec gestion des images et CSS.
## Fonctionnalités
- CRUD complet des articles avec CBV :
  - `ListView` : Liste des articles
  - `DetailView` : Détail d’un article
  - `CreateView` : Créer un nouvel article
  - `UpdateView` : Modifier un article
  - `DeleteView` : Supprimer un article
- Interface d’administration Django personnalisée
- Upload et affichage d’images
- Style CSS intégré
- Base de données SQLite
## Installation et lancement
-Créer un environnement virtuel
python -m venv env
-Activer l'environnement
env\Scripts\activate  
-Installer les dépendances
pip install django pillow
-Appliquer les migrations
-python manage.py migrate
-Créer un super utilisateur pour accéder à l’admin
python manage.py createsuperuser
-Lancer le serveur
python manage.py runserver
