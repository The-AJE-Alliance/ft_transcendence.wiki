# Django
[Tutorial](https://www.djangoproject.com/start/)

[Django REST](https://www.django-rest-framework.org/)

## MVC (Model View Controler)
C'est le principe dans lequel la plupart des frameworks webs sont basés, dont Django (même s'il y a une différence dont on parlera après).
Ce principe régit le fonctionnement d'un backend dans un pdv fullstack. En gros, on a : 
- **Model** : représente les structures de données de l'application, chaque model étant associé à une chose précise.
Un client est un modèle, un produit est un modèle, un sujet d'un forum est un modèle. Chaque modèle a des données associées à celui-ci, comme le nom d'utilisateur, le mot de passe, l'email, pour un client. On peut faire une analogie entre un modèle et une classe en C++. Tous les modèles sont liés à une **base de donnée** (**Postgresql** par exemple). Dans les faits, on écrit les modèles comme on écrirait une sorte de classe dans le langage de programmation associé au framework (**Python** pour _Django_, **PHP** pour _Symphony_, etc..) et le framework va automatiquement relier celui-ci à la base de données. On a pas besoin de penser en terme de requêtes sql ou autre, le framework s'occupe de tout (ou presque). Il est possible de lier des modèles entre eux, donc d'avoir une varible dans le modèle client associé à une liste de modèles produits, qui correspondraient à son historique d'achat.
- **View** : C'est le **frontend**, la partie visible par les utilisateurs qui interagissent avec l'application. Les view sont générées par le backend en se basant sur du **html templaté** (en gros du html à trou, rempli via des variables qui changent en fonction de l'utilisateur), ou par des requêtes **REST**.
- **Controller** : C'est la partie représentant la **logique** du code, c'est elle qui va repérer que l'url du site est `http://bonjour.fr/forum`, et se dire : "ok je vais appeler la fonction forum, qui va faire des choses précises, interragir avec les modèles et produire une view". Pour continuer dans l'exemple, cela serait lister tous les sujets du forum dans la base de données, si et seulement si l'utilisateur a le droit d'y accéder, puis transformer cette liste dans une page html utilisée par le frontend.

### Particularités Django
Pour une raison mystique, Django fait les choses un peu différement dans la nomenclature, ce qui peut prêter à confusion : 
- Model = Model, cela ne change pas
- View = Template, on parle donc ici du contenu frontend, de ce qui est offert aux utilisateurs
- Controller = View, on parle ici de la logique, des requêtes web et de comment on agit et traite les données

Basiquement, view est un faux-ami dans Django.

## Django REST
On utilise ça, avec fetch de javascript ?

# Javascript
[Tutorial](https://javascript.info/)