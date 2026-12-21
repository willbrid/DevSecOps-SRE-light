# Introduction au Stockage Docker

Ce contenu aborde le fonctionnement du **stockage** dans les plateformes d'orchestration de conteneurs comme Kubernetes, en partant des concepts fondamentaux du **stockage Docker**.

### Pourquoi commencer par Docker ?

Une bonne compréhension des mécanismes de stockage de **Docker** est **cruciale**, car elle **facilite la transition** vers les concepts utilisés dans Kubernetes.

### Les deux éléments fondamentaux du stockage Docker

Le stockage **Docker** s'articule autour de **deux éléments** :

| Élément | Rôle |
|---------|------|
| **pilotes de stockage** (Storage Drivers) | Gèrent la manière dont Docker stocke et gère les couches d'images et les données des conteneurs |
| **plugins de pilotes de volume** (Volume Driver Plugins) | Gèrent les **volumes** (stockage persistant) attachés aux conteneurs |

### Mises à jour par rapport à la documentation officielle

- **Kubernetes n'utilise plus Docker comme runtime** : depuis la v1.24, les nœuds utilisent containerd ou CRI-O. Les notions de couches d'images et de copy-on-write restent valables, mais elles sont gérées par les **snapshotters** de containerd (ex. `overlayfs`) et non par les pilotes de stockage de Docker.
- **Les plugins de volume Docker ne servent pas à Kubernetes** : Kubernetes s'appuie sur ses propres types de volumes et sur les pilotes **CSI** (*Container Storage Interface*).
- **Où trouver les données sur un nœud Kubernetes** : `/var/lib/containerd` (images et couches) et `/var/lib/kubelet/pods/<uid>/volumes` (volumes montés dans les Pods).

### À retenir

- Comprendre le **stockage Docker** est un prérequis pour aborder le stockage dans **Kubernetes**.
- Deux notions clés : les **pilotes de stockage** (gestion des couches d'images et données de conteneurs) et les **plugins de volumes** (gestion des volumes / stockage persistant).
