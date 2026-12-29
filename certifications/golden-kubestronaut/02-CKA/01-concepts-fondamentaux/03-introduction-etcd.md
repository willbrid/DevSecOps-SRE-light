# Introduction ETCD

> Introduction à etcd — un magasin de données clé-valeur distribué, fiable, simple et rapide : son fonctionnement, son installation, et la transition de l'API v2 vers v3.

### Qu'est-ce qu'un magasin clé-valeur (key-value store) ?

**Bases de données relationnelles (SQL)** : les données sont stockées dans des **tables** (lignes + colonnes).
- Chaque **ligne** = une entité (ex. une personne).
- Chaque **colonne** = un détail (nom, âge…).
- **Limite** : pour ajouter une info (salaire, note…), il faut **ajouter une colonne** qui ne s'applique pas forcément à toutes les lignes → rigidité.

**Magasin clé-valeur** : chaque **clé** unique est associée à une **valeur**, sans schéma imposé → structures **flexibles et dynamiques**.
- La valeur associée à un employé peut contenir un salaire.
- La valeur associée à un étudiant peut contenir une note.

Pour des données structurées, la valeur peut être sérialisée dans un format comme **JSON ou YAML** :
```json
{
  "name": "John Doe",
  "age": 45,
  "location": "New York",
  "salary": 5000
}
```

### Installation et démarrage d'etcd

Étapes : télécharger le **binaire** adapté à l'OS depuis la page *GitHub releases*, extraire l'archive, puis exécuter etcd. Par défaut, **etcd écoute les clients sur le port `2379`**, et l'on utilise le client **`etcdctl`** pour stocker et récupérer des paires clé-valeur.

Téléchargement :
```bash
ETCD_VER=v3.7.2

curl -L https://github.com/etcd-io/etcd/releases/download/${ETCD_VER}/etcd-${ETCD_VER}-linux-amd64.tar.gz -o etcd-${ETCD_VER}-linux-amd64.tar.gz


tar xzvf etcd-${ETCD_VER}-linux-amd64.tar.gz --strip-components=1 --no-same-owner

./etcd
```

> A partir de la version v3.6 l'etcd n'expose plus l'api v2.

Opérations de base avec l'**API v3** :
```bash
./etcdctl put key1 value1   # stocker
./etcdctl get key1          # récupérer
```

Lancé sans argument, `./etcdctl` affiche la liste des commandes disponibles (`get`, `put`, `del`, `snapshot`, `compaction`,…).

> **Historique des versions** (utile pour comprendre les différences de commandes) :
> - **v0.1** — août 2013
> - **v2.0** — janvier 2015
> - **v3.0** — juin 2016 → nouvelle **API v3** (gRPC)
> - **Incubation à la CNCF** — décembre 2018

### Transition de l'API v2 vers v3 pour les versions etcd < v3.6

Un changement **critique** entre les versions est l'**API utilisée par etcdctl**. `etcdctl` utilise l'**API v2** par défaut jusqu'à la v3.3, et l'**API v3** à partir de la v3.4.

Vérifier la version :
```bash
./etcdctl --version
# etcdctl version: 3.3.11
# API version: 2
```

Deux façons de basculer en **API v3** :
```bash
# 1) Variable préfixée à la commande
ETCDCTL_API=3 ./etcdctl version

# 2) Variable exportée pour la session
export ETCDCTL_API=3
./etcdctl version
```

> **Différences clés en API v3 :**
> - La commande pour définir une clé passe de **`set`** (v2) à **`put`** (v3).
> - La récupération reste **`get`** dans les deux.
> - `version` devient une **sous-commande** (et non plus une option).

Opérations en **API v3** :
```bash
export ETCDCTL_API=3
./etcdctl put key1 value1   # → OK
./etcdctl get key1          # → key1 / value1
```

> A partir de la version v3.6 l'etcd n'expose plus l'api v2.

### Mises à jour par rapport à la documentation officielle

- **Suppression de l'API v2** : etcd **v3.5 est la dernière version** qui supporte l'API v2. En v3.6, le flag `--enable-v2` a été **supprimé** et le *v2store* ne peut plus être activé.
- **`ETCDCTL_API=3` n'est plus nécessaire** : l'API v3 est la valeur **par défaut** d'etcdctl depuis la **v3.4**. La variable reste utile seulement sur les anciennes installations (≤ v3.3, encore présentes dans certains environnements de lab ou d'examen), d'où la section sur la transition v2 → v3.
- **Commande `set`** : elle n'existe qu'en API v2 et n'est donc plus disponible avec un etcd ≥ v3.6.
- **Statut CNCF** : etcd est un projet **gradué** (*graduated*) de la CNCF depuis **novembre 2020** (incubé en décembre 2018).
- **etcdutl** : depuis la v3.5, les opérations **hors ligne** (restauration de snapshot, défragmentation hors ligne, statut d'un snapshot) passent par **`etcdutl`**. Dans etcdctl, `snapshot restore` et `snapshot status` sont dépréciés depuis la v3.5 et **supprimés en v3.6** : utiliser `etcdutl snapshot restore|status`.
- **Versions** : les branches maintenues sont v3.5, v3.6 et v3.7 (ex. v3.7.2, v3.6.15, v3.5.34 en septembre 2026).

### À retenir

- **etcd** = magasin clé-valeur **distribué, fiable, simple et rapide** ; cœur du stockage d'état dans Kubernetes.
- **Clé-valeur vs relationnel** : valeurs indépendantes et sans schéma imposé vs tables rigides à colonnes fixes.
- Port par défaut : **`2379`** ; client en ligne de commande : **`etcdctl`**.
- **Raft** = algorithme de consensus d'etcd (essentiel pour la haute disponibilité, détaillé plus loin dans le cours).
- **Piège d'examen** — commande selon l'API :
  - API **v2** → `set` pour écrire
  - API **v3** → `put` pour écrire (et `get` pour lire dans les deux)
- Sur une ancienne installation (etcdctl ≤ v3.3), **vérifier/fixer** `ETCDCTL_API=3` avant de manipuler etcd ; depuis la v3.4, l'API v3 est utilisée par défaut.
- etcd est un projet **CNCF** (incubé en décembre 2018, gradué en novembre 2020).

### Liens utiles

- Page des releases etcd (GitHub) : https://github.com/etcd-io/etcd/releases
