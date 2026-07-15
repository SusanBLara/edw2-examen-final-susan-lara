# Examen final EDW2

## Identification

- Prénom : Susan Barbara
- Nom : Lara Santana
- Groupe : H26

## Liens publics

- Dépôt GitHub :
  https://github.com/SusanBLara/edw2-examen-final-susan-lara

- Site déployé sur N0C :
  http://examen-final.e2595739.webdevmaisonneuve.ca 
  

## Étapes réalisées

1. J'ai cloné le projet fourni avec Git.
2. J'ai ouvert le projet dans Visual Studio Code.
3. J'ai modifié le fichier `index.php` pour remplacer le texte demandé par mon nom complet.
4. J'ai créé un dépôt GitHub public sur mon compte.
5. J'ai ajouté un nouveau remote nommé `rendu`.
6. J'ai effectué un premier commit pour enregistrer la modification.
7. J'ai envoyé mon projet vers GitHub avec `git push`.
8. J'ai récupéré le projet sur N0C.
9. J'ai vérifié que le site affichait bien mon nom.

## Commandes Git utilisées

| Commande | Rôle |
|----------|------|
| `git clone` | Récupérer une copie locale du projet fourni. |
| `git remote -v` | Vérifier les remotes configurés. |
| `git remote add rendu URL` | Ajouter mon dépôt GitHub personnel comme nouveau remote. |
| `git status` | Vérifier les modifications du projet. |
| `git add` | Préparer les fichiers avant le commit. |
| `git commit` | Enregistrer une nouvelle version du projet. |
| `git push` | Envoyer les commits vers GitHub. |

## Déploiement sur N0C
1. Je me suis connectée à mon espace N0C avec SSH.
2. J'ai cloné mon dépôt GitHub public dans le dossier `edw2-examen-final-susan-lara` à l'aide de la commande `git clone`.
3. Ensuite, j'ai créé un sous-domaine et j'ai configuré sa racine du document pour qu'elle pointe vers le dossier du projet.
4. J'ai vérifié dans le navigateur que le site était accessible et que mon nom apparaissait bien sur la page d'accueil.

## Commandes NOC utilisées
 | Commande | Rôle |
|----------|------|
| `ssh uxyacryuax@node6-ca.n0c.com -p 5022` | Se connecter au serveur N0C de façon sécurisée. |
| `git clone https://github.com/SusanBLara/edw2-examen-final-susan-lara.git` | Récupérer le projet GitHub sur le serveur N0C. |
| `cd edw2-examen-final-susan-lara` | Accéder au dossier du projet. |
| `ls` | Vérifier que le dossier du projet est présent sur le serveur. |
| `ls -la` | Vérifier les fichiers et les informations détaillées du projet. |
| `pwd` | Afficher le chemin du dossier courant pour vérifier l'emplacement du projet. |

## Réponses théoriques

### Question 1 — Client et serveur
Dans le contexte du web, le client est l'appareil ou le logiciel qui demande une ressource à un serveur. La plupart du temps, il s'agit du navigateur web, comme Chrome ou Firefox.

Le serveur, de son côté, reçoit cette demande, la traite et renvoie une réponse. Par exemple, il peut envoyer une page HTML, une image ou exécuter un fichier PHP avant d'afficher le résultat.
Le navigateur reçoit ensuite cette réponse et l'affiche à l'utilisateur.

### Question 2 — Adresse IP, domaine et sous-domaine

Une adresse IP est un numéro qui permet d'identifier un appareil ou un serveur sur un réseau.

Un domaine est un nom plus facile à retenir qui est associé à une adresse IP.

Un sous-domaine est une partie ajoutée devant un domaine principal pour accéder à un site ou à un projet précis.

| Élément | Exemple |
|---------|----------|
| Adresse IP | 192.168.1.10 |
| Domaine | webdevmaisonneuve.ca |
| Sous-domaine | examen-final.e2595739.webdevmaisonneuve.ca |

### Question 3 — Ports réseau
Un port réseau sert à diriger les connexions vers le bon service sur un ordinateur ou un serveur. Grâce aux ports, plusieurs services peuvent fonctionner sur la même machine sans se mélanger.

| Port | Service associé | Utilité |
|-----:|-----------------|---------|
| 22   |  SSH            | Connexion sécurisée au serveur. |
| 80   |  HTTP           | Accès à un site web non sécurisé. |
| 443  |  HTTPS          | Accès sécurisé à un site web. |

### Question 4 — HTTP et HTTPS
HTTP est le protocole utilisé pour échanger des informations entre un navigateur et un serveur web.

HTTPS fonctionne de la même manière, mais les données sont protégées grâce au chiffrement SSL/TLS.

Pour un site public, HTTPS est important parce qu'il protège les informations échangées entre l'utilisateur et le serveur et rend la navigation plus sécurisée.


### Question 5 — SSH et N0C
SSH est un protocole qui permet de se connecter à un serveur à distance de façon sécurisée.

Pendant ce projet, je l'ai utilisé pour accéder à mon espace N0C, récupérer mon projet avec git clone et vérifier que les fichiers étaient bien présents sur le serveur avant de mettre le site en ligne.

### Question 6 — Dépôt GitHub public
Un dépôt GitHub public facilite le déploiement, car le serveur N0C peut récupérer directement le projet avec git clone.

Il permet aussi de conserver l'historique des modifications, de partager le projet et de rendre le code accessible pour la correction de l'examen.

## Difficultés rencontrées
Au début, j'avais configuré une mauvaise racine du document pour mon sous-domaine sur N0C. J'ai vérifié le nom du dossier contenant mon projet, puis j'ai corrigé la configuration pour qu'elle pointe vers le bon emplacement.

Après cette correction, j'ai testé le lien du site dans le navigateur et j'ai confirmé que le projet était bien accessible et que mon nom apparaissait sur la page d'accueil.