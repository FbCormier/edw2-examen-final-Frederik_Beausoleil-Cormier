## Section 1 Identification

- Prénom Frédérik 
- Nom Beausoleil-Cormier
- Groupe 25630
## Section 2 Liens publics

- [Dépôt GitHub](https://github.com/FbCormier/edw2-examen-final-Frederik_Beausoleil-Cormier.git)
- [Site déployé sur N0C](http://edw2-examen-final-frederik-cormier.e2596279.webdevmaisonneuve.ca/)

## Section 3 Étapes réalisées
### 1. Récupération du projet fourni

J'ai cloné le projet fourni par l'enseignante avec la commande suivante :

```bash
git clone https://github.com/H26-EDW2/examen-final.git
```

Ensuite, j'ai ouvert le projet dans Visual Studio Code afin de commencer les modifications.
### 2. Modification de la page d'accueil

J'ai ouvert le fichier `index.php` et j'ai modifié la variable `$nomEtudiant` afin d'y inscrire mon nom complet.

```php
$nomEtudiant = "Frédérik Beausoleil-Cormier";
```

Cette modification permet d'identifier clairement que le projet déployé est ma version.
### 3. Création d'un dépôt GitHub public

Depuis GitHub, j'ai créé un nouveau dépôt public nommé : `edw2-examen-final-Frederik_Beausoleil-Cormier`

Lien du dépôt : https://github.com/FbCormier/edw2-examen-final-Frederik_Beausoleil-Cormier
### 4. Ajout du remote `rendu`

Le projet fourni contenait déjà le remote `origin`. J'ai ajouté un second remote nommé `rendu` qui pointe vers mon dépôt GitHub.

```bash
git remote add rendu https://github.com/FbCormier/edw2-examen-final-Frederik_Beausoleil-Cormier.git
```

J'ai ensuite vérifié les remotes avec : `git remote -v`

Résultat :

```text
origin  https://github.com/H26-EDW2/examen-final.git
rendu   https://github.com/FbCormier/edw2-examen-final-Frederik_Beausoleil-Cormier.git
```
### 5. Création des commits et envoi vers GitHub

Avant chaque commit, j'ai vérifié l'état du dépôt avec : `git status`

J'ai ensuite effectué deux commits significatifs :

```bash
git commit -m "Ajout de mon nom sur la page d'accueil"
```

```bash
git commit -m "Ajout du rapport d'examen et mise à jour du .gitignore"
```

Une fois les commits terminés, j'ai envoyé le projet sur mon dépôt GitHub public `git push -u rendu main` .

Finalement, j'ai vérifié sur GitHub que :

- le projet était présent ;
- les deux commits avaient bien été envoyés ;
- le fichier `rapport-examen.md` était présent.
### 6. Déploiement sur N0C

Je me suis connecté au serveur N0C avec SSH. `ssh bzynersegp@node13-ca.webdevmaisonneuve.ca`

Je me suis ensuite déplacé dans le dossier correspondant à mon sous-domaine : `cd ~/edw2-examen-final/public_html`
J'y ai récupéré mon dépôt GitHub public avec : `git clone https://github.com/FbCormier/edw2-examen-final-Frederik_Beausoleil-Cormier.git`
### 7. Vérification du site

Une fois le projet récupéré sur N0C, j'ai ouvert le site dans mon navigateur afin de vérifier que :

- le projet était accessible ;
- mon nom apparaissait bien sur la page d'accueil ;
- le déploiement avait été effectué correctement.

## Section 4 Commandes Git utilisées

| Commande                 | Rôle                                                                                                           |
| ------------------------ | -------------------------------------------------------------------------------------------------------------- |
| `git clone`              | Récupérer une copie du projet distant sur mon ordinateur afin de pouvoir y travailler.                         |
| `git remote add rendu`   | Ajouter un nouveau dépôt distant nommé `rendu` pointant vers mon dépôt GitHub personnel.                       |
| `git remote -v`          | Vérifier les dépôts distants (`origin` et `rendu`) ainsi que leurs URL.                                        |
| `git status`             | Vérifier l'état actuel du dépôt, les fichiers modifiés, ajoutés ou non suivis avant un commit.                 |
| `git add`                | Ajouter les fichiers modifiés à la zone de préparation (staging) avant de créer un commit.                     |
| `git commit -m ""`       | Enregistrer une nouvelle version du projet avec un message décrivant les modifications apportées.              |
| `git push -u rendu main` | Envoyer les commits vers le dépôt GitHub personnel et associer la branche locale à la branche distante `main`. |
## Section 5 Déploiement sur N0C

1. Afin de mettre le projet en ligne, je me suis d'abord connecté à mon serveur N0C à l'aide du protocole SSH. `ssh bzynersegp@node13-ca.webdevmaisonneuve.ca`
2. Une fois connecté, je me suis déplacé dans le répertoire de mon sous-domaine : `cd ~/edw2-examen-final/public_html`
3. J'ai ensuite récupéré mon dépôt GitHub public directement sur le serveur avec la commande suivante : `git clone https://github.com/FbCormier/edw2-examen-final-Frederik_Beausoleil-Cormier.git`
4. Une fois le projet récupéré, j'ai déplacé son contenu dans le répertoire racine du site afin qu'il soit accessible directement depuis le sous-domaine.
5. J'ai ensuite vérifié le bon fonctionnement du déploiement en ouvrant le site dans mon navigateur à l'adresse suivante :
   http://edw2-examen-final-frederik-cormier.e2596279.webdevmaisonneuve.ca
6. Finalement, j'ai confirmé que la page d'accueil affichait correctement mon nom
## Réponses théoriques

### Question 1 Client et serveur

Le **client** est l'ordinateur de l'utilisateur qui utilise un navigateur pour accéder à un site web.
Le **serveur** est l'ordinateur qui héberge le site et qui envoie les pages et les fichiers demandés au navigateur.
### Question 2 Adresse IP, domaine et sous-domaine

Une **adresse IP** est un numéro qui permet d'identifier un ordinateur ou un serveur sur un réseau.
Un **nom de domaine** est un nom plus facile à retenir qu'une adresse IP et qui permet d'accéder à un site web.
Un **sous-domaine** est une partie d'un nom de domaine qui permet d'accéder à un site ou à une section précise d'un site.

| Élément | Description | Exemple |
| -------- | ----------- | -------- |
| Adresse IP | Adresse numérique d'un serveur sur le réseau. | `192.168.1.10` ou `142.251.40.78` |
| Domaine | Nom permettant d'accéder à un site web. | `google.com` |
| Sous-domaine | Partie située avant le nom de domaine. | `edw2-examen-final-frederik-cormier.e2596279.webdevmaisonneuve.ca` |
### Question 3 Ports réseau

Un **port réseau** permet d'identifier le service auquel un client souhaite se connecter sur un serveur. Plusieurs services peuvent fonctionner sur une même machine en utilisant des ports différents.

| Port | Service associé | Utilité |
| ---: | --------------- | ------- |
| 22 | SSH | Permet de se connecter à distance de façon sécurisée à un serveur. |
| 80 | HTTP | Permet d'accéder à un site web sans chiffrement. |
| 443 | HTTPS | Permet d'accéder à un site web avec une connexion sécurisée et chiffrée grâce au protocole TLS/SSL. |
### Question 4 HTTP et HTTPS

**HTTP** est un protocole permettant l'échange de données entre un navigateur et un serveur web, mais les données sont transmises sans chiffrement.
**HTTPS** est la version sécurisée de HTTP. Les communications sont chiffrées grâce à un certificat SSL/TLS, ce qui protège les informations échangées entre le client et le serveur.
HTTPS est important pour un site public puisqu'il protège les données des utilisateurs, garantit l'authenticité du site et évite que les informations soient interceptées pendant leur transmission.
### Question 5 SSH et N0C

**SSH (Secure Shell)** est un protocole permettant d'établir une connexion sécurisée à un serveur distant à l'aide d'un terminal.
Dans le cadre du déploiement sur **N0C**, SSH permet de se connecter au serveur afin d'y exécuter des commandes, récupérer le projet depuis GitHub, gérer les fichiers et mettre le site web en ligne.
### Question 6 Dépôt GitHub public

L'utilisation d'un dépôt GitHub public facilite le déploiement sur N0C puisqu'il est possible de récupérer directement le projet avec la commande `git clone` sans avoir à transférer les fichiers manuellement.
Cela permet également à l'enseignante de vérifier facilement le contenu du dépôt, l'historique des commits et les modifications effectuées pendant l'examen.

## Difficultés rencontrées

Je n'ai rencontré aucune difficulté majeure pendant l'examen. J'ai vérifié que mon dépôt GitHub était public, que mon projet était bien déployé sur N0C et que mon nom apparaissait correctement sur la page d'accueil.