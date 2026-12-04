# Portail du campus : Docker Compose (Groupe 05)

## Membres
- Jean-Jorest
- Tsafac Teufac Belvira
- Ngankak Dzukou Louis-Georges

## Architecture

                    127.0.0.1:8080
                          |
                     [ gateway ]  (Nginx : routage + répartition)
                     /    |     \
              web_net  web_net  admin_net
                 |        |        |
             [ web-a ] [ web-b ] [ adminer ]
                                   |
                               data_net
                                   |
                                [ db ]  --  volume db_data

| Réseau | Services connectés |
| --- | --- |
| web_net | gateway, web-a, web-b |
| admin_net | gateway, adminer |
| data_net | adminer, db |

- gateway : seul service qui publie un port (`127.0.0.1:8080:80`). Il route selon le nom d'hôte et répartit le portail entre web-a et web-b.
- web-a et web-b : deux conteneurs de la même image `portail-campus:1.0`, chacun avec son nom d'hôte, repris dans l'en-tête `X-Served-By`.
- adminer : interface web vers MariaDB (serveur `db`).
- db : MariaDB, données dans le volume nommé `db_data`.

## Prérequis
- Docker et Docker Compose (`docker compose version`).
- Le port 8080 libre sur la machine. Vérification : `sudo ss -ltnp | grep 8080` (aucune ligne attendue).
- Si Docker tourne dans une VM sans navigateur : ouvrir un tunnel depuis le PC avec `ssh -L 8081:127.0.0.1:8080 utilisateur@adresse_vm`, puis utiliser `http://db.localhost:8081` pour Adminer.

## Démarrage
Depuis un clone du dépôt :

    git clone https://github.com/Jean-Jorest/portail-campus-groupe05.git
    cd portail-campus-groupe05
    cp .env.example .env
    docker compose config
    docker compose build web-a
    docker compose up -d
    docker compose ps
    docker compose exec gateway nginx -t

Adresses :
- `http://localhost:8080/` : le portail (en-tête `X-Served-By` : web-a ou web-b)
- `http://db.localhost:8080/` : Adminer (serveur `db`, utilisateur, mot de passe et base du fichier `.env`)
- `http://localhost:8080/sante` : code 200 et texte OK, renvoyés par gateway

Arrêt : `docker compose down` (sans `-v`, qui supprimerait la base).

## Tests
Chaque test se lance depuis le dossier du projet. Les noms de réseaux et de conteneurs commencent par le nom du dossier : la variable `P` ci-dessous le récupère.

    P=$(basename "$PWD")

### Test A : construction et accès
Commandes :

    docker compose ps
    curl -i http://localhost:8080/sante
    curl -i http://localhost:8080/
    curl -i -H 'Host: db.localhost' http://127.0.0.1:8080/
    docker compose images web-a web-b

Résultat attendu : cinq services `Up`, db `healthy` ; `/sante` renvoie 200 et OK ; `/` renvoie la page « Groupe 05 » avec `X-Served-By` ; la troisième commande renvoie « Login - Adminer » ; les deux lignes de `images` ont le même ID d'image.

Résultat observé : À COMPLÉTER (coller la sortie ou référencer la capture)

Ce que ça prouve (proposition, à reformuler) : le projet démarre depuis un clone avec un simple `.env` copié depuis `.env.example`, les trois adresses fonctionnent, et web-a et web-b sont deux conteneurs d'une même image construite une seule fois.

### Test B : répartition
Commandes :

    for i in $(seq 1 10); do curl -si http://localhost:8080/ | grep X-Served-By; done
    docker compose logs gateway | grep upstream | tail -n 10
    docker inspect ${P}-web-a-1 ${P}-web-b-1 --format '{{.Name}} {{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'

Résultat attendu : `web-a` et `web-b` en alternance dans les en-têtes ; dans les logs, deux adresses `upstream=` qui alternent ; la dernière commande associe chaque adresse à son conteneur.

Résultat observé : À COMPLÉTER

Ce que ça prouve (proposition) : gateway répartit les requêtes du portail à tour de rôle entre les deux serveurs, et les adresses des logs correspondent bien à web-a et web-b.

### Test C : réseaux et ports
Commandes :

    docker network inspect ${P}_web_net ${P}_admin_net ${P}_data_net --format '{{.Name}}: {{range .Containers}}{{.Name}} {{end}}'
    docker ps --format 'table {{.Names}}\t{{.Ports}}'
    for c in gateway db; do echo -n "$c: "; docker inspect ${P}-$c-1 --format '{{range $n,$_ := .NetworkSettings.Networks}}{{$n}} {{end}}'; done

Résultat attendu : les membres de chaque réseau correspondent au tableau d'architecture ; seul gateway affiche un port publié (`127.0.0.1:8080->80/tcp`) ; gateway est sur `web_net` et `admin_net`, db seulement sur `data_net`.

Résultat observé : À COMPLÉTER

Ce que ça prouve (proposition) : seul gateway est joignable depuis l'extérieur, et gateway et db n'ont aucun réseau en commun, donc aucun chemin direct. Adminer, présent sur `admin_net` et `data_net`, est le seul pont vers la base.
