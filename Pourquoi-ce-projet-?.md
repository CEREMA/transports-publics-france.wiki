# Contexte

Les données d’offre de transport public sont collectées par le [Point d'Accès National transport.data.gouv.fr](https://transport.data.gouv.fr/). Elles sont d’abord utilisées par les fournisseurs de services numériques d’aide au déplacement : c’est la mission prioritaire du PAN.

Elles peuvent être aussi utilisées pour répondre aux besoins d’analyse des mobilités et d’évaluation des politiques publiques par les services techniques des collectivités et services, les opérateurs, bureaux d’études et chercheurs, avec de multiples cas d’usage : Analyse de l'accessibilité territoriale, Planification et évaluation des politiques publiques de mobilité, Cartographie et visualisation de l'offre de transport, Urbanisme et aménagement du territoire, Analyse de l'emploi et de l'inclusion sociale, Modélisation environnementale et bilan carbone, Intégration dans des SIG et outils métier des collectivités, Recherche académique et modélisation des réseaux.
Ce projet initié par le Cerema se positionne sur ce besoin : **faciliter la réutilisation des données de transport public pour les études**.
La donnée GTFS reflète la complexité du transport public, dès qu'on rentre dans les détails. Les réutilisateurs, chargés d'étude en collectivité ou en bureau d'études, ne sont pas forcément des spécialistes de cette donnée. L'intention est de fournir des données plus facilement réutilisables, et de faire gagner du temps aux réutilisateurs en leur évitant d'avoir à traiter certains détails techniques.

Nous avons identifié 3 où nous proposons de publier des données dérivées de transports.data.gouv.fr :

- [liste des réseaux et données d'offre France entière](https://github.com/CEREMA/transports-publics-france/wiki/Liste-des-r%C3%A9seaux)

- [arrêts](https://github.com/CEREMA/transports-publics-france/wiki/Arr%C3%AAts)

- [tronçons de ligne](https://github.com/CEREMA/transports-publics-france/wiki/Tron%C3%A7ons)

Le projet est en cours, avec des résultats attendus d'ici fin 2026. La version initiale est issue de discussions ont eu lieu avec [l'équipe du PAN transport](https://beta.gouv.fr/startups/transport.html), le bureau Stratégie et Prospective de la DGITM, l'équipe du [tableau de bord des mobilités durables de la DRIEAT](https://mobilites-durables.transports.gouv.fr/indicateurs/transports-collectifs/#reseau-tc) (dont nous avons largement réutilisé le code R), ainsi qu'avec [l'IGN](https://fabrique-de-la-donnee-territoriale.beta.gouv.fr/).

Dès que possible, nous communiquerons sur les 1ers résultats afin de prendre en compte les attentes (par exemple, fréquence de mise à jour des données, nouveaux indicateurs...), bugs identifiés et suggestions d'amélioration, par exemple via le [site Données de mobilité du Cerema](https://www.expertises-territoires.fr/jcms/pl1_424299/fr/donnees-de-mobilite). Tous vos retours sont les bienvenus, merci d'avance pour vos retours, n'hésitez pas à créer des _issues_ !
L'objectif sera. , 

## choix du format GTFS

Le format [GTFS](https://gtfs.org/) est le standard mondial de description des données de transport public. Le PAN transport publie également les données au format de la norme européenne Netex, obligatoire dans le cadre sur les services d'information. Netex décrit plus finement, ce qui est utile pour répondre aux besoins des services d'information aux usagers, mais pas forcément pour les besoins d'étude et d'analyse. En pratique, le format GTFS est le seul utilisé pour les études, avec un écosystème d'outils s'appuyant sur ce format (calculateur d'itinéraire et d'isochrones, visualisation, logiciels de modélisation...).

## publication sur data.gouv.fr

Les données seront publiées en tant que jeux de données sur data.gouv.fr, et régulièrement mises à jour.

## rôle clé de l'open source

Il nous semble essentiel de publier, en même temps que les données, le code source qui permet de les produire. En effet, pour les besoins d'une analyse en particulier, les données publiées ici ne seront probablement pas exactement celles souhaitées. Par exemple, l'analyse doit porter sur un jour de l'année particulier, sur un territoire particulier, ou alors, les indicateurs associés aux données peuvent différer de ceux que nous proposons dans les données publier. L'ouverture du code source produisant les données permet à un utilisateur d'adapter le traitement pour produire exactement les données dont il a besoin.

Les scripts de traitement des données sont écrit en python, le langage le plus répandu parmi les chargés d'étude, les modélisateurs et les géomaticiens.
Pour faciliter la réutilisation, nous publierons le code source sous forme d'un package python comprenant plusieurs modules (installable par pip ou uv).

L'idée est que les données produites ne répondront pas forcément au besoin d'un utilisateur donné,  : l'ouverture du code produisant les données permet à un utilisateur d'adapter le traitement pour produire exactement les données dont il a besoin.

Pour faciliter l'utilisation et l'adaptation du code, le code est publié sous forme de package python, qui , et python étant le langage le plus répandu parmi les chargés d'étude, les modélisateurs et les géomaticiens.







D'autres fonctionnalités sont envisagées (et donc d'autres modules)
