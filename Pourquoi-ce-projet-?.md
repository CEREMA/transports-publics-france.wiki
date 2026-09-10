# Contexte
Le [Point d'Accès National aux données de transport](https://transport.data.gouv.fr/) est une plateforme mettant en relation les producteurs et les réutilisateurs de données, dont la mission d'améliorer la qualité de l'information fournies dans les service numériques d'aide au déplacement, notamment en lien avec les obligations définies dans la [réglementation européenne](https://doc.transport.data.gouv.fr/le-point-d-acces-national/cadre-juridique). 

L'objectif est ce projet est de fournir, à partir des données publiées par transport.data.gouv, des données d'offre de transport plus facilement utilisables pour les cas d'usage d'analyse et d'étude de la mobilité. Le projet est ciblé sur les données de transport public (là où transport.data.gouv.fr couvre l'ensemble des services de mobilité).

Le format GTFS est le standard mondial de description. Il existe une norme européenne Netex, obligatoire dans le cadre sur les services d'information. Netex décrit plus finement, ce qui est utile pour répondre aux besoins des services d'information aux usagers, mais pas forcément pour les besoins d'étude et d'analyse, en tout cas le format GTFS est le seul utilisé pour les études, avec un écosystème d'outils s'appuyant sur ce format (calculateur d'itinéraire et d'isochrones, logiciels de modélisation...).


# données produites, et modules python

3 jeux de données sont proposés

* une liste des données disponibles 

l'idée que pour produire, un utilisateur

l'autre idée est de pouvoir fournir cette donnée périodiquement par exemple chaque année, pour faciliter les comparaisons dans la durée

* la description des arrêts
* la description des tronçons 

Les cas d'usage envisagés ;

* production de cartes décrivant par des services technique de collectivités ou services publics ; les grandes collectivités ont le savoir de produire, ce n'est pas forcément le cas des petites et moyennes collectivités
* publication d'une couche transport public sur [[cartes.gouv.fr](https://cartes.gouv.fr/)](https://cartes.gouv.fr) 

Le projet s'appuie sur des discussions avec l'équipe du PAN transport et l'équipe du tableau de bord des mobilités durables, qui produit notamment des indicateurs. Nous avons largement réutilisé le code du TDB .



L'approche technique est de proposer des logiciels open source permettant de produire cette donnée.

L'idée est que les données produites ne répondront pas forcément au besoin d'un utilisateur donné,  : l'ouverture du code produisant les données permet à un utilisateur d'adapter le traitement pour produire exactement les données dont il a besoin.

Pour faciliter l'utilisation et l'adaptation du code, le code est publié sous forme de package python, qui , et python étant le langage le plus répandu parmi les chargés d'étude, les modélisateurs et les géomaticiens.





D'autres fonctionnalités sont envisagées (et donc d'autres modules)
