# Stockage dans Docker

Ce contenu explore le **stockage des conteneurs** et la **gestion du système de fichiers** dans Docker : les **pilotes de stockage**, l'**architecture en couches** et les différences entre données **persistantes** et **éphémères**.

### La structure de répertoires de Docker

À l'installation, Docker crée une arborescence sous **`/var/lib/docker`** avec des sous-répertoires :
- **`overlay2`** ;
- **`containers`** : fichiers liés aux conteneurs ;
- **`image`** : données des images ;
- **`volumes`** : données persistantes des conteneurs.

### Architecture en couches de Docker

Docker construit les images selon une **structure en couches** : **chaque instruction** d'un Dockerfile crée une **nouvelle couche** contenant **uniquement les changements** par rapport à la précédente.

Exemple de Dockerfile :
```dockerfile
FROM ubuntu
RUN apt-get update && apt-get -y install python
RUN pip install flask flask-mysql
COPY . /opt/source-code
ENTRYPOINT ["flask", "run"]
```

```bash
docker build -t willbrid/my-custom-app .
```

Les couches créées :
- **Base Layer** : l'image officielle Ubuntu ;
- **Packages Layer** : paquets APT installés ;
- **Dependencies Layer** : bibliothèques Python via pip (Flask, flask-mysql) ;
- **Application Code Layer** : le code source copié dans l'image ;
- **Entry Point Layer** : la commande de démarrage.

> Comme les couches ne stockent que les **changements**, la taille de l'image dépend de ces modifications incrémentales (ex. Ubuntu ≈ 120 Mo, tandis que les couches de code restent petites).

#### Réutilisation des couches

Deux applications partageant la plupart des couches du Dockerfile **réutilisent** les couches communes.

**Dockerfile 2** (2ᵉ app, seul le code diffère) :
```dockerfile
FROM ubuntu
RUN apt-get update && apt-get -y install python
RUN pip install flask flask-mysql
COPY app2.py /opt/source-code
ENTRYPOINT ["flask", "run"]
```

```bash
docker build -t willbrid/my-custom-app-2 -f Dockerfile2 .
```

Les **3 premières couches étant identiques**, Docker **réutilise le cache** et ne reconstruit que les couches différentes (le code + l'entry point) → **builds plus rapides** et **économie de disque**.

> Si l'on modifie **seulement le code** (ex. `app.py`), Docker utilise le cache pour les couches inchangées et ne reconstruit que la couche de code mise à jour.

#### Couches d'image et de conteneur

Une image Docker est composée de **couches immuables (read-only -> couche en lecture seule)**, empilées.

**Exemple relatif au dockerfile:**
1. **Base Layer** (Ubuntu) ;
2. **Packages Layer** (paquets APT) ;
3. **Dependencies Layer** (paquets pip) ;
4. **Application Code Layer** (code source) ;
5. **Entry Point Layer** (commande de démarrage).

**Point essentiel** : au lancement d'un conteneur, Docker ajoute une **couche en écriture** au-dessus des couches **immuables**. Cette couche capture les changements runtime (logs, données temporaires, modifications). 

Exemple : créer un fichier `temp.txt` dans un conteneur : il est stocké dans cette `couche en écriture`.

**Copy-on-Write** : le mécanisme `copy-on-write` fait que toute modification d'un fichier **provenant de l'image** est d'abord **copiée dans la couche en écriture** avant d'être modifiée et l'image originale reste intacte.

### Persistance des données avec les volumes et les montages liés (bind mounts)

La **couche en écriture** étant **temporaire**, persister les données importantes (surtout pour les applications **stateful** comme les bases de données) est **critique**. Docker offre **deux méthodes** : les **volumes** et les **montages liés**.

#### Volumes (gérés par Docker)

Créer un volume :
```bash
docker volume create data_volume
```

→ crée un répertoire sous `/var/lib/docker/volumes/data_volume`.

Monter le volume dans un conteneur (ex. persistance MySQL) :

```bash
docker run -v data_volume:/var/lib/mysql mysql
```

> Docker **crée automatiquement** le volume s'il n'existe pas :

```bash
docker run -v data_volume2:/var/lib/mysql mysql
```

#### Montages liés (Bind Mounts)

Utilise un répertoire **existant** du système hôte (ex. `/data/mysql`) :

```bash
docker run -v /data/mysql:/var/lib/mysql mysql
```

#### L'option --mount (syntaxe explicite)

Syntaxe plus verbeuse mais équivalente. Exemple pour un bind mount :
```bash
docker run \
  --mount type=bind,source=/data/mysql,target=/var/lib/mysql \
  mysql
```

Les deux (`-v` et `--mount`) permettent de mapper un répertoire hôte au conteneur, assurant la **persistance des données au-delà de la vie du conteneur**.

#### Volume vs Bind Mount (distinction clé)

| Méthode | Emplacement | Géré par |
|---------|-------------|----------|
| **Volume** | `/var/lib/docker/volumes/...` | **Docker** |
| **montage lié** | N'importe quel répertoire de l'**hôte** | L'**utilisateur** |

### Pilotes de stockage Docker

Les **pilotes de stockage** sont essentiels pour implémenter le **système de fichiers en couches** et gérer la **couche en écriture**. Ils gèrent la **création des couches** et le mécanisme **copy-on-write**.

Pilotes de stockage Docker courants :
- **Overlay2** (pilote par défaut et recommandé sur toutes les distributions Linux actuelles)
- **fuse-overlayfs** (mode rootless sur d'anciens noyaux)
- **ZFS**
- **Btrfs**
- **vfs** (tests uniquement)
- **containerd snapshotters** (image store de containerd, par défaut dans les versions récentes de Docker Engine)

> Les pilotes **AUFS**, **Device Mapper** et **overlay** (v1) ont été **supprimés** de Docker Engine (versions 24 et 25).

**Choix du pilote** : dépend du **système d'exploitation**. 

**Exemple :** aujourd'hui, Ubuntu, Debian, Fedora et RHEL utilisent **overlay2** (historiquement, Ubuntu utilisait AUFS et CentOS Device Mapper). Docker **choisit automatiquement** le pilote optimal selon le système, chacun ayant ses caractéristiques de **performance et stabilité**.

### Mises à jour par rapport à la documentation officielle

- **Pilotes supprimés** : **AUFS** (retiré dans Docker Engine 24) et **Device Mapper** / **overlay** v1 (retirés dans Docker Engine 25) n'existent plus. **overlay2** est le pilote par défaut sur toutes les distributions Linux actuelles (la liste et l'exemple ont été corrigés).
- **containerd image store** : les versions récentes de Docker Engine utilisent par défaut le magasin d'images de **containerd** et ses **snapshotters** (ex. `overlayfs`) ; les données se trouvent alors aussi sous `/var/lib/containerd`.
- **Dockerfile moderne** : la commande `apt-get install python` n'installe plus Python sur les versions récentes d'Ubuntu (paquet `python3`), et `pip install` au niveau système est bloqué par défaut (PEP 668) ; l'exemple reste valable pour illustrer les couches.
- **BuildKit** est le moteur de build par défaut de Docker (depuis Docker 23) : cache plus fin, builds multi-étapes et multi-plateformes (`docker buildx`).
- **Liens** : la documentation Docker sur le stockage a été déplacée vers `https://docs.docker.com/engine/storage/`.

### À retenir

- Docker stocke ses données sous **`/var/lib/docker`** (`overlay2`, `containers`, `images`, `volumes`).
- **Architecture en couches** : chaque instruction du Dockerfile = une couche de **changements** ; les couches communes sont **réutilisées via le cache** (builds rapides).
- Les couches d'**image sont lecture seule** ; au runtime, Docker ajoute une **couche en écriture** avec le mécanisme **copy-on-write** (l'image reste intacte).
- La **couche en écriture** étant **temporaire**, on persiste via **volumes** (gérés par Docker, `/var/lib/docker/volumes`) ou **montages liés** (répertoire hôte existant), avec `-v` ou `--mount`.
- Les **pilotes de stockage** (overlay2 par défaut, ZFS, Btrfs… ; AUFS et Device Mapper supprimés) implémentent les **couches** et le **copy-on-write** ; le choix dépend de l'OS.

### Liens utiles

- Documentation Docker – Storage Drivers : https://docs.docker.com/storage/storagedriver/
- Documentation Docker : https://docs.docker.com/
- Vue d'ensemble du stockage Docker : https://docs.docker.com/storage/
- Bonnes pratiques des applications conteneurisées : https://www.docker.com/resources/what-container
