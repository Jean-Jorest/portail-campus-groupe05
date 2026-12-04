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
Les tests ont été réalisés depuis un clone du dépôt (dossier `campus-clone`, donc conteneurs et réseaux préfixés `campus-clone`). Les captures sont dans le dossier `preuves/`. Pour rejouer les tests, récupérer le préfixe du projet :

    P=$(basename "$PWD")

### Test A : construction et accès
Commandes :

    docker compose ps
    curl -i http://localhost:8080/sante
    curl -i http://localhost:8080/
    curl -i -H 'Host: db.localhost' http://127.0.0.1:8080/
    docker compose images web-a web-b

Résultat observé :
- Les cinq services sont `Up` et db est `healthy`.
- `/sante` renvoie `200 OK` avec le texte `OK`.
- `/` renvoie la page « Portail du campus » (Groupe 05) avec `X-Served-By: web-a`.
- La requête avec `Host: db.localhost` renvoie la page « Login - Adminer ».
- web-a et web-b ont le même ID d'image : `f61b27057eaa`.

Captures : `preuves/test-a-1-sante.png`, `test-a-2-portail.png`, `test-a-3-adminer-via-host.png`, `test-a-4-compose-ps.png`, `test-a-5-images-meme-id.png`.

![Test A : /sante](preuves/test-a-1-sante.png)
![Test A : portail](preuves/test-a-2-portail.png)
![Test A : Adminer via Host](preuves/test-a-3-adminer-via-host.png)
![Test A : compose ps](preuves/test-a-4-compose-ps.png)
![Test A : même ID d'image](preuves/test-a-5-images-meme-id.png)

Ce que ça prouve (proposition, à reformuler avec vos mots) : le projet démarre depuis un clone avec un simple `.env` copié depuis `.env.example`, les trois adresses fonctionnent, et web-a et web-b sont deux conteneurs d'une même image construite une seule fois.

### Test B : répartition
Commandes :

    for i in $(seq 1 10); do curl -si http://localhost:8080/ | grep X-Served-By; done
    docker compose logs gateway | grep upstream | tail -n 10
    docker inspect ${P}-web-a-1 ${P}-web-b-1 --format '{{.Name}} {{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'

Résultat observé :
- Les dix requêtes alternent strictement : `web-a`, `web-b`, `web-a`, `web-b`, etc.
- Dans les logs de gateway, les adresses `upstream` alternent entre `172.20.0.2:80` et `172.20.0.3:80`.
- `docker inspect` associe `172.20.0.2` à web-a et `172.20.0.3` à web-b.

Captures : `preuves/test-b-1-boucle-alternance.png`, `test-b-2-logs-upstream.png`, `test-b-3-adresses-conteneurs.png`.

![Test B : alternance](preuves/test-b-1-boucle-alternance.png)
![Test B : logs upstream](preuves/test-b-2-logs-upstream.png)
![Test B : adresses des conteneurs](preuves/test-b-3-adresses-conteneurs.png)

Ce que ça prouve (proposition, à reformuler) : gateway répartit les requêtes du portail à tour de rôle entre les deux serveurs, et les adresses des logs correspondent bien à web-a et web-b.

### Test C : réseaux et ports
Commandes :

    docker network inspect ${P}_web_net ${P}_admin_net ${P}_data_net --format '{{.Name}}: {{range .Containers}}{{.Name}} {{end}}'
    docker ps --format 'table {{.Names}}\t{{.Ports}}'
    for c in gateway db; do echo -n "$c: "; docker inspect ${P}-$c-1 --format '{{range $n,$_ := .NetworkSettings.Networks}}{{$n}} {{end}}'; done

Résultat observé :
- `web_net` contient gateway, web-a et web-b ; `admin_net` contient gateway et adminer ; `data_net` contient db et adminer.
- Seul gateway affiche un port publié : `127.0.0.1:8080->80/tcp`. Les autres n'ont que des ports internes (`80/tcp`, `8080/tcp`, `3306/tcp`).
- gateway est sur `admin_net` et `web_net` ; db est seulement sur `data_net`.

Captures : `preuves/test-c-1-membres-reseaux.png`, `test-c-2-ports-publies.png`, `test-c-3-reseaux-gateway-db.png`.

![Test C : membres des réseaux](preuves/test-c-1-membres-reseaux.png)
![Test C : ports publiés](preuves/test-c-2-ports-publies.png)
![Test C : réseaux de gateway et db](preuves/test-c-3-reseaux-gateway-db.png)

Ce que ça prouve (proposition, à reformuler) : seul gateway est joignable depuis l'extérieur, et gateway et db n'ont aucun réseau en commun, donc aucun chemin direct. Adminer, présent sur `admin_net` et `data_net`, est le seul pont vers la base.

### Test D : panne d'un serveur web
Commandes :

    docker compose stop web-a
    for i in $(seq 1 5); do curl -si http://localhost:8080/ | grep -E 'HTTP/|X-Served-By'; done
    docker compose logs gateway | grep upstream | tail -n 6
    docker compose start web-a
    sleep 3
    for i in $(seq 1 6); do curl -si http://localhost:8080/ | grep X-Served-By; done

Résultat observé :
- Pendant la panne, les cinq requêtes renvoient `200 OK` avec `X-Served-By: web-b`.
- Dans les logs, gateway signale `connect() failed (113: Host is unreachable)` vers l'adresse du serveur arrêté, puis `upstream server temporarily disabled`.
- La première requête après l'arrêt affiche deux adresses (`upstream=172.18.0.3:80, 172.18.0.2:80`) : elle a d'abord visé le serveur arrêté, puis a été renvoyée à l'autre. Les requêtes suivantes ne visent plus que `172.18.0.2:80`.
- Après `start web-a`, web-a réapparaît dans les réponses (les deux premières vont encore à web-b), sans redémarrage de gateway.

Captures : `preuves/test-d-1-stop-web-a-requetes.png`, `test-d-2-logs-gateway.png`, `test-d-3-start-web-a-requetes.png`.

![Test D : web-a arrêté](preuves/test-d-1-stop-web-a-requetes.png)
![Test D : logs de gateway](preuves/test-d-2-logs-gateway.png)
![Test D : web-a redémarré](preuves/test-d-3-start-web-a-requetes.png)

Ce que ça prouve (proposition, à reformuler) : le groupe de deux serveurs et la nouvelle tentative sur erreur de connexion (`proxy_next_upstream`) rendent la panne d'un serveur invisible pour le visiteur. Seule la première requête touchée subit le délai de connexion (2 secondes). Nginx laisse ensuite le serveur en échec de côté pendant un délai (10 secondes par défaut), d'où le retour tardif de web-a dans la rotation.

### Test E : panne de la base
Commandes :

    docker compose stop db
    docker compose ps
    curl -i http://localhost:8080/sante

Puis, dans Adminer, se déconnecter et tenter de se reconnecter. Ensuite :

    docker compose start db
    docker compose ps

Attendre que db soit `healthy`, puis se reconnecter dans Adminer.

Résultat observé :
- Après `stop db`, db a disparu de la liste ; adminer, gateway, web-a et web-b restent `Up`.
- `/sante` répond toujours `200 OK`.
- La connexion à Adminer échoue avec `php_network_getaddresses: getaddrinfo failed: Temporary failure in name resolution` : le nom `db` n'est plus résolu.
- Après `start db`, db repasse `Up (healthy)` et les autres services n'ont pas bougé.
- La reconnexion dans Adminer fonctionne, et la table `verification` contient toujours la ligne `Groupe 05`.

Captures : `preuves/test-e-1-adminer-avant.png`, `test-e-2-stop-db-sante.png`, `test-e-3-erreur-adminer.png`, `test-e-4-db-healthy.png`, `test-e-5-adminer-apres.png`, `test-e-6-donnees-apres-panne.png`.

![Test E : Adminer avant](preuves/test-e-1-adminer-avant.png)
![Test E : db arrêtée, /sante répond](preuves/test-e-2-stop-db-sante.png)
![Test E : erreur Adminer](preuves/test-e-3-erreur-adminer.png)
![Test E : db healthy](preuves/test-e-4-db-healthy.png)
![Test E : Adminer après](preuves/test-e-5-adminer-apres.png)
![Test E : données conservées](preuves/test-e-6-donnees-apres-panne.png)

Ce que ça prouve (proposition, à reformuler) : la base n'est reliée qu'à Adminer, donc son arrêt ne coupe que la consultation de la base ; le portail et `/sante` n'en dépendent pas.

### Test F : persistance
Dans Adminer, base `campus`, onglet « Requête SQL » :

    CREATE TABLE verification (message VARCHAR(80));
    INSERT INTO verification VALUES ('Groupe 05');

Puis, dans le terminal (sans `-v`) :

    docker compose down
    docker volume ls | grep db_data
    docker compose up -d
    docker compose ps
    docker compose exec db mariadb -ucampus_user -p"MOT_DE_PASSE_DU_ENV" campus -e "SELECT * FROM verification;"

Résultat observé :
- `CREATE TABLE` et `INSERT` s'exécutent avec succès (1 ligne modifiée).
- `docker compose down` supprime les cinq conteneurs et les trois réseaux, mais le volume `campus-clone_db_data` figure toujours dans `docker volume ls`.
- Après `up -d`, les cinq services sont `Up` et db est `healthy`.
- La requête `SELECT * FROM verification;` renvoie la ligne `Groupe 05`, de même que Adminer (« Sélectionner: verification », 1 ligne).

Captures : `preuves/test-f-1-create-insert.png`, `test-f-2-down-volume-up.png`, `test-f-3-select-terminal.png`, `test-f-4-adminer-select.png`.

![Test F : création et insertion](preuves/test-f-1-create-insert.png)
![Test F : down, volume, up](preuves/test-f-2-down-volume-up.png)
![Test F : SELECT dans le terminal](preuves/test-f-3-select-terminal.png)
![Test F : SELECT dans Adminer](preuves/test-f-4-adminer-select.png)

Ce que ça prouve (proposition, à reformuler) : les conteneurs sont jetables, mais les données de MariaDB vivent dans le volume nommé, qui survit à `down`. Avec l'option `-v`, `docker compose down -v` supprimerait aussi le volume `db_data` : la table et sa ligne disparaîtraient, et MariaDB repartirait d'une base vide.

## Limites et améliorations (propositions, à adapter avec vos mots)
- Si gateway s'arrête : le portail et Adminer deviennent inaccessibles, même si web-a, web-b et db tournent encore, car gateway est le point d'entrée unique.
- Si le poste hôte s'arrête : tout s'arrête (les cinq services), et rien ne redémarre tout seul au retour de la machine.
- Une modification possible : ajouter `restart: unless-stopped` aux services, pour qu'ils redémarrent après un plantage ou un redémarrage de Docker. Si le groupe l'ajoute, il faut le tester et le noter ici.

## Un problème rencontré (exemple, à reformuler)
Au premier `docker compose up -d`, gateway ne démarrait pas : « address already in use » sur le port 8080. La commande `sudo ss -ltnp | grep 8080` a montré qu'un processus `ssh` (un tunnel `ssh -L` lancé par erreur dans la VM) occupait le port ; `ps -fp <pid>` l'a confirmé, et l'arrêter a libéré le port.

## Liste de contrôle avant remise
- [x] Noms des membres complétés
- [x] Schéma d'architecture présent
- [x] Les six tests ont chacun leur résultat observé et leurs captures
- [ ] Phrases « Ce que ça prouve » reformulées avec les mots du groupe
- [ ] Sections « Limites » et « Problème rencontré » adaptées
- [x] `.env` absent du dépôt, `.env.example` présent
