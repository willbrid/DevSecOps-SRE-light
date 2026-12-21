# Docker vs ContainerD

> Relation entre Docker et ContainerD, leurs différences, et les outils CLI pour interagir avec les *container runtimes* (CTR, NerdCTL, crictl).

### L'évolution des container runtimes

Aux débuts des conteneurs, **Docker dominait** grâce à son interface intuitive. Kubernetes a d'abord été conçu pour orchestrer des conteneurs Docker, créant un **fort couplage** entre les deux. D'autres runtimes (comme **Rocket/rkt**, aujourd'hui abandonné) ont ensuite cherché à s'intégrer.

Pour répondre à ce besoin, Kubernetes a introduit la **CRI (Container Runtime Interface)**. La CRI standardise les runtimes en imposant la conformité aux standards **OCI (Open Container Initiative)** :
- **Image specification** → pour la construction des images
- **Runtime specification** → pour l'exécution des conteneurs

Comme Docker a été créé **avant** la CRI, il n'était pas compatible. Une solution temporaire, le **Docker Shim**, a permis de faire fonctionner Docker avec Kubernetes. Puis des runtimes nativement compatibles CRI comme **ContainerD** sont apparus.

**ContainerD** :
- Compatible CRI → s'intègre **directement** à Kubernetes, sans Docker Shim.
- À l'origine intégré à Docker, il est devenu un **projet indépendant** sous la **Cloud Native Computing Foundation (CNCF)**.
- Peut être installé **seul**, sans tout l'écosystème Docker, si l'on veut uniquement le runtime.

Composants internes de Docker :
- Docker CLI et API
- Outils de construction d'images
- Support des volumes, de l'authentification et de la sécurité
- Le runtime de conteneur (**runc**), géré par containerd

> À partir de **Kubernetes 1.24**, le support de Docker comme runtime a été **retiré** (complexité de maintenance du Docker Shim). **Mais** les images Docker restent **conformes OCI** et fonctionnent parfaitement avec ContainerD.

### Approfondissement de ContainerD

Si l'on n'a pas besoin des fonctionnalités additionnelles de Docker, on peut installer **ContainerD** seul. Il introduit ses propres outils CLI (à la place de `docker run`).

Exemple d'installation :
```bash
wget https://github.com/containerd/containerd/releases/download/v2.3.5/containerd-2.3.5-linux-amd64.tar.gz
$ tar -C /usr/local -zxvf containerd-2.3.5-linux-amd64.tar.gz
# fournit notamment : bin/ctr, bin/containerd
```

#### CTR
- Livré **avec ContainerD**.
- Permet de puller des images et d'effectuer des opérations de base.
- **Orienté débogage**, fonctionnalités limitées → **non recommandé** pour la gestion quotidienne.

```bash
$ ctr images pull docker.io/library/redis:alpine
$ ctr run docker.io/library/redis:alpine redis
```

#### NerdCTL
- Offre une expérience CLI **similaire à Docker** + des fonctionnalités propres à ContainerD.
- Fonctionnalités clés : **images chiffrées**, **lazy pulling** (téléchargement paresseux), **distribution peer-to-peer** des images, **signature et vérification** d'images dans les namespaces Kubernetes.
- Migration simple : il suffit de remplacer `docker` par `nerdctl` dans les commandes.

```bash
# Docker
$ docker run --name redis redis:alpine
$ docker run --name webserver -p 80:80 -d nginx
# Équivalent : remplacer "docker" par "nerdctl"
```

### Les outils CRI : la perspective Kubernetes

**crictl (CRI CTL)** :
- Interagit avec **n'importe quel runtime compatible CRI** (ContainerD, CRI-O, etc.).
- Maintenu par la **communauté Kubernetes** (contrairement à CTR et NerdCTL, développés par la communauté ContainerD).
- Destiné au **débogage et à l'inspection**.

Usages principaux :
- Puller des images
- Lister les images et les conteneurs
- Inspecter les logs et exécuter des commandes dans les conteneurs (`-i`, `-t`)
- **Lister les pods** (fonctionnalité absente des commandes Docker)

```bash
$ crictl pull busybox
$ crictl images
$ crictl ps -a
```

> Les conteneurs créés manuellement avec crictl peuvent être **supprimés par le Kubelet**, car ils ne sont pas enregistrés comme faisant partie d'un Pod Kubernetes.

**Docker CLI vs crictl** : nombreuses commandes communes (`attach`, `exec`, `images`, `info`, `inspect`, `logs`, `ps`, `stats`, `version`), avec des différences dans la création et la gestion des conteneurs.

### Changements des endpoints de runtime dans Kubernetes

Ordre des endpoints par défaut du kubelet dans les versions antérieures :
```text
unix:///var/run/dockershim.sock
unix:///run/containerd/containerd.sock
unix:///run/crio/crio.sock
unix:///var/run/cri-dockerd.sock
```

Avec **Kubernetes 1.24** : le docker-socket est remplacé par **`cri-dockerd.sock`** et les endpoints par défaut sont mis à jour. Il est désormais recommandé de définir manuellement l'endpoint :
```bash
$ crictl --runtime-endpoint <endpoint>
$ export CONTAINER_RUNTIME_ENDPOINT=<endpoint>
```

### Note sur la dépréciation de Docker

> Clarification sur la dépréciation de Docker dans Kubernetes, et pourquoi Docker reste pertinent malgré ce statut, notamment pour le développement et la gestion de conteneurs.

#### Contexte

À l'origine, **Docker était le seul runtime de conteneur supporté** par Kubernetes. Pour permettre la compatibilité avec d'autres runtimes, la **CRI (Container Runtime Interface)** a été introduite.

Docker, en tant que **plateforme complète**, regroupe plusieurs outils :
- La **CLI Docker**
- L'**API**
- Les **outils de build** (création d'images)
- Le **support des volumes**
- Les **configurations de sécurité**
- Le **runtime de conteneur** (`runc`)
- Le **daemon** (`containerd`) qui gère le runtime

**containerd** est désormais **compatible CRI** et fonctionne comme un composant **autonome** qui interagit directement avec Kubernetes. Grâce à cela, Kubernetes **ne dépend plus** des outils additionnels de Docker : il gère les opérations de conteneurs **nativement**.

#### Le rôle de Docker dans le développement moderne

Même si Kubernetes a **officiellement déprécié Docker** comme runtime, Docker reste la **solution de conteneur la plus populaire** pour le développement et les processus de build au quotidien. Kubernetes s'appuie simplement sur **containerd** pour l'orchestration, mais de nombreuses pratiques de développement continuent de bénéficier de la riche palette d'outils de Docker.

> Bien que Kubernetes n'exige pas Docker pour l'orchestration, **utiliser Docker pour comprendre les fondamentaux des conteneurs reste précieux**. Une fois ces bases maîtrisées, le passage vers Kubernetes et containerd devient plus intuitif.

> Si Docker n'est pas installé ou si l'on préfère containerd, on peut convertir les commandes Docker en leurs équivalents **`kubectl`**.

### Mises à jour par rapport à la documentation officielle

- **rkt (Rocket) a été abandonné** (projet archivé en 2020) : il n'est plus un runtime utilisable avec Kubernetes ni avec crictl. Les runtimes CRI de référence sont **containerd** et **CRI-O**.
- **Fin du support de containerd 1.x** : la v1.35 est la dernière version de Kubernetes à supporter containerd 1.x. Depuis la **v1.36**, il faut **containerd 2.x** (la métrique kubelet `kubelet_cri_losing_support` signale les nœuds concernés).
- **Driver cgroup détecté via le CRI** : depuis la v1.34 (GA), le kubelet récupère automatiquement le driver cgroup (`systemd`/`cgroupfs`) auprès du runtime (containerd ≥ 2.0, CRI-O ≥ 1.28). En **v1.38**, l'ancien mécanisme de configuration du driver cgroup côté kubelet n'est plus autorisé par défaut.
- **cgroup v1 déprécié** (v1.35) : par défaut, le kubelet **refuse de démarrer** sur un nœud en cgroup v1 ; **cgroup v2** est la norme.
- **Endpoints par défaut de crictl** : le socket `dockershim.sock` n'existe plus. crictl a déprécié la détection automatique des endpoints : il faut les déclarer dans `/etc/crictl.yaml` (`runtime-endpoint`, `image-endpoint`) ou via `--runtime-endpoint` / `CONTAINER_RUNTIME_ENDPOINT`.
- **Docker Engine reste utilisable comme runtime**, mais uniquement via l'adaptateur externe **cri-dockerd** (maintenu par Mirantis, hors projet Kubernetes). Kubernetes n'a jamais « déprécié Docker » en tant qu'outil de build : seul le *dockershim* intégré a été supprimé.

### À retenir

- **CRI** = interface qui standardise les runtimes pour Kubernetes ; s'appuie sur les standards **OCI** (image + runtime).
- La **CRI** a permis d'ouvrir Kubernetes à d'autres runtimes que Docker.
- **Docker Shim** = solution temporaire pour brancher Docker (non-CRI) sur Kubernetes → supprimée en **1.24**.
- Les **images Docker sont OCI** → toujours compatibles avec ContainerD, même sans Docker.
- **ContainerD** = runtime CRI indépendant (CNCF), installable seul.
- Les 3 outils CLI à ne pas confondre :

| Outil | Communauté | Rôle principal |
| ----- | ---------- | -------------- |
| **ctr** | ContainerD | Débogage uniquement, fonctionnalités limitées |
| **nerdctl** | ContainerD | Gestion **courante** des conteneurs (CLI façon Docker) + fonctions avancées → **recommandé** |
| **crictl** | Kubernetes | Débogage/inspection de **tous** les runtimes compatibles CRI |

- **Piège** : un conteneur créé à la main via crictl peut être nettoyé par le Kubelet.
- **Déprécié ≠ inutilisable** : Docker est déprécié comme *runtime* dans Kubernetes, mais reste parfaitement pertinent pour le développement.
- Les **images Docker restent standard** : ce qui est produit avec Docker fonctionne avec containerd.

### Liens utiles

- Dépôt Kubernetes (voir PR 869 et issue 868) : https://github.com/kubernetes/kubernetes
- Référence des commandes `kubectl` : https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands
