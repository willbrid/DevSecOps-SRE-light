# Authentification

Ce contenu couvre les **mécanismes d'authentification** dans Kubernetes pour sécuriser l'**accès de gestion** au cluster.

### Contexte : qui accède au cluster ?

Plusieurs types d'utilisateurs accèdent au cluster :
- **Administrateurs** (tâches système) ;
- **Développeurs** (déploiement, tests) ;
- **Utilisateurs finaux** (interaction avec les applications) ;
- **Processus tiers / bots** (intégrations).

### Point crucial : comment Kubernetes gère les comptes

- Toutes les requêtes (via `kubectl` ou appels API directs) passent par le **kube-apiserver**, qui les **authentifie** avant tout traitement.
- Kubernetes **ne gère PAS nativement les comptes d'utilisateurs humains** : il s'appuie sur des solutions **externes** (fichiers statiques, autorités de certification, LDAP…).
- En revanche, il **gère les service accounts** via son API (pour les processus automatisés).
- La sécurité des utilisateurs **au niveau applicatif** est gérée par l'application elle-même.

### Les méthodes d'authentification du kube-apiserver

- Fichiers **statiques de tokens** (usernames + tokens) ;
- Authentification par **certificats** clients X.509 ;
- Intégration avec des fournisseurs d'identité tiers via **OIDC** ou **webhook** (qui peuvent eux-mêmes s'appuyer sur **LDAP** ou Kerberos).

### Authentification par fichier de tokens statique

Créer un fichier **CSV** avec au moins 3 colonnes : **token, username, user ID** (et une 4ᵉ colonne optionnelle pour les **groupes**).

```csv
token1,user1,u0001,group1
token2,user2,u0002,group2
...
```

Référencer avec l'option :

```
...
--token-auth-file=user-details.csv
...
```

Exemple de contenu du fichier :

```csv
KpjCvBI7rCFAHYPKByTlzRb7gulcUc4B,user10,u0010,group1
rJjncHmvtXHc6M1WQddhtvNyhgTdxSC,user11,u0011,group1
mjpOFEiFokLgtoikaRNTt59ePtczZSq,user12,u0012,group2
PG411Xhs7qjwWkmBkvG7g9lOyUqZj,user13,u0013,group2
```

> Il faut **redémarrer le kube-apiserver** pour appliquer les changements (avec **kubeadm**, la modification du manifeste du pod statique déclenche un redémarrage automatique).

Lors des requêtes, passer le token comme **bearer token** dans l'en-tête :

```bash
curl -v -k https://master-node-ip:6443/api/v1/pods --header "Authorization: Bearer KpjCvBI7rCFAHYPKByTlzRb7gulcUc4B"
```

### Avertissement de sécurité

> Stocker des tokens **en clair** dans des fichiers statiques est **acceptable en apprentissage** mais **déconseillé en production** (risque de sécurité).
→ En production, privilégier l'**authentification par certificats** ou l'intégration avec des **fournisseurs d'identité externes**.

### Considération kubeadm

Avec **kubeadm**, il faut fournir correctement le fichier d'authentification au **kube-apiserver** via des **volume mounts** appropriés dans la configuration du pod — étape critique pour que le mécanisme fonctionne.

### Mises à jour par rapport à la documentation officielle

- **`--basic-auth-file` a été supprimé** (déprécié en v1.16, **retiré en v1.19**) : l'authentification par fichier statique de mots de passe n'existe plus. La section correspondante a été retirée du cours.
- **`--token-auth-file`** reste supporté, mais les tokens sont **valables indéfiniment** et non révocables sans redémarrage de l'API Server ; à réserver aux tests.
- **Méthodes recommandées** par la documentation : **certificats clients X.509**, **OIDC** (configuration structurée via `--authentication-config`, GA en v1.34, qui permet plusieurs émetteurs et des règles CEL), **webhook** d'authentification, et **tokens de ServiceAccount** liés (Token Request API) pour les applications.
- **Requêtes anonymes** : activées par défaut (utilisateur `system:anonymous`, groupe `system:unauthenticated`). Depuis la v1.34 (GA), la configuration structurée permet de les limiter à certains chemins (ex. `/livez`, `/readyz`, `/healthz`).
- **Vérifier son identité** : `kubectl auth whoami` (GA en v1.28) affiche l'utilisateur et les groupes vus par l'API Server.
- **kubeadm** : le chemin du fichier doit être monté dans le Pod statique `kube-apiserver` (`/etc/kubernetes/manifests/kube-apiserver.yaml`) via `volumes`/`volumeMounts`.

### À retenir

- Le **kube-apiserver** authentifie **toutes** les requêtes.
- Kubernetes ne gère **pas** les utilisateurs humains nativement (solutions externes) mais gère les **service accounts**.
- Méthodes : fichier statique de tokens, **certificats**, **OIDC/webhook** (LDAP/Kerberos en arrière-plan).
- Option CLI : **`--token-auth-file`** (tokens). L'ancienne option `--basic-auth-file` (mots de passe) a été **supprimée** en v1.19.
- Une **4ᵉ colonne** optionnelle définit le **groupe**.
- Les fichiers statiques en clair sont **à proscrire en production** → certificats ou fournisseurs externes.

### Liens utiles

- Documentation officielle Kubernetes : https://kubernetes.io/docs/
