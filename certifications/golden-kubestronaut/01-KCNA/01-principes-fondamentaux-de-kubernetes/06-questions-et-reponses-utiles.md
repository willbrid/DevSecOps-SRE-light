# Questions et réponses utiles

Voici quelques points clés à retenir, organisés par thème.

### Conteneurs et conteneurisation

- **Conteneurisation** : exécuter des microservices dans leur propre conteneur.
- **Technologie sous-jacente de Docker** : Docker s'appuyait historiquement sur **LXC** ; il utilise aujourd'hui **containerd** et **runc** (fonctions du noyau Linux : namespaces et cgroups).
- **Conteneurs vs VM (noyau)** : les conteneurs **partagent le même noyau OS que le système hôte**, tandis que les VM possèdent leur propre noyau indépendant.

### Orchestration de conteneurs

- **Orchestration de conteneurs** : processus automatisé de déploiement et de gestion des conteneurs, incluant la gestion de la connectivité et le scaling selon la charge de travail.
- **Kubernetes** : technologie d'orchestration réputée un peu difficile à installer et démarrer, mais offrant de nombreuses possibilités de personnalisation du déploiement.

### Architecture Kubernetes

- **Controllers** : composant responsable des décisions pour créer de nouveaux conteneurs en réponse aux défaillances de nœuds, conteneurs ou endpoints.
- **Rôle d'etcd** :
  - assure le stockage distribué des informations sur tous les nœuds du cluster ;
  - implémente des verrous (locks) pour éviter les conflits entre les masters ;
  - stocke toutes les données utilisées pour gérer le cluster.

### CRI (Container Runtime Interface)

- **Définition du CRI** : une interface de plugin qui permet à n'importe quel fournisseur de conteneurs de fonctionner comme runtime pour Kubernetes.
- **Bénéfice des runtimes compatibles CRI** : meilleure compatibilité et standardisation entre les runtimes de conteneurs.
- **Compatibilité des images Docker** : les images Docker continuent de fonctionner car elles respectent le standard **OCI (Open Container Initiative)**.
- **Suppression du dockershim en 1.24** : pour encourager l'usage de runtimes supportant le CRI.

### Outils CLI

- **ctr** : conçu **uniquement pour le débogage** de ContainerD, avec un ensemble de fonctionnalités limité.
- **nerdctl** :
  - fonctionnalités **absentes de Docker** : distribution d'images **P2P**, **images de conteneurs chiffrées**, **lazy pulling** (téléchargement paresseux) ;
  - **avantage sur ctr** : donne accès aux fonctionnalités les plus récentes de ContainerD.
- **crictl** :
  - utilisé pour **inspecter et déboguer** les runtimes de conteneurs ;
  - maintenu et développé par la **communauté Kubernetes** ;
  - spécifier un endpoint runtime : via l'option `--runtime-endpoint` **ou** la variable d'environnement `CONTAINER_RUNTIME_ENDPOINT`.

### Cloud Native

- **Cloud Native** : approche moderne du développement et du déploiement d'applications qui exploite les avantages du cloud computing, tirant parti de ses capacités de calcul distribué pour construire et exécuter efficacement les applications.
- **Non-bénéfice du cloud computing** : une **dépendance accrue à l'infrastructure physique** (au contraire, le cloud la réduit).

### Mises à jour par rapport à la documentation officielle

- **Docker et LXC** : la réponse « Docker utilise principalement LXC » est **historique**. Le pilote LXC a été retiré de Docker en 2016 ; Docker utilise aujourd'hui **containerd** et **runc**. La question peut encore apparaître dans d'anciens quiz (la réponse attendue était alors « LXC »).
- **Dockershim** : supprimé en **v1.24**. Depuis la v1.36, Kubernetes exige aussi **containerd 2.x** (fin du support de containerd 1.x).
- **Runtimes CRI actuels** : containerd et CRI-O (rkt est abandonné). Docker Engine reste utilisable via **cri-dockerd**.
- **crictl** : en plus de `--runtime-endpoint` et `CONTAINER_RUNTIME_ENDPOINT`, on peut (et il est recommandé de) configurer l'endpoint dans **`/etc/crictl.yaml`**.
- **etcd** : les données restent la « source de vérité » du cluster ; en haute disponibilité, prévoir un **nombre impair** de membres (3 ou 5) pour conserver le quorum (algorithme **Raft**).
- **Terminologie** : les « masters » sont désormais appelés **nœuds du plan de contrôle** (*control plane nodes*) dans la documentation officielle.
