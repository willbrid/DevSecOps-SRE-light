# Questions et réponses utiles

Voici quelques points clés à retenir, organisés par thème.

### Unités de mesure

- **Différence entre Gigaoctet (GB) et Gibioctet (GiB)** : un **Gigaoctet (GB)** correspond à **1000 Mégaoctets**, tandis qu'un **Gibioctet (GiB)** correspond à **1024 Mébioctets**.

### Static Pods vs DaemonSets

- **Distinctions clés entre static pods et DaemonSets** :
  - les **static pods** sont créés par le **kubelet**, tandis que les **DaemonSets** utilisent le **kube-apiserver** ;
  - les deux (static pods et DaemonSets) sont **ignorés par le service de scheduling** (le scheduler) — réponse **historique** : depuis la v1.12, les Pods des DaemonSets sont planifiés par le scheduler par défaut ; seuls les static pods le contournent encore ;
  - les **static pods** servent à déployer les nœuds du **control plane**, tandis que les **DaemonSets** conviennent au déploiement d'agents de **monitoring ou de logging** sur chaque nœud.

### Ressources CPU et mémoire

- **Comment modifier les resource requests d'un pod** : spécifier les nouvelles valeurs dans le fichier de définition du pod ou du deployment, sous la section **`resources`**.

- **Définition d'1 unité de CPU (1 CPU) dans Kubernetes** :
  - elle correspond à **1 hyperthread** ;
  - elle correspond à **1 vCPU** dans AWS ;
  - elle correspond à **1 cœur (core)** dans GCP ou Azure.

- **Valeur minimale pour une resource request CPU** : **1m CPU** (un milli-CPU).

- **Hypothèse par défaut de Kubernetes concernant la resource request d'un conteneur** : **aucune resource request n'est définie** (No resource request is set).

### Node Affinity

- **Ce que définit le type de node affinity** : le **comportement du scheduler** vis-à-vis de la node affinity et des **étapes du cycle de vie du pod** (scheduling et execution).

### Mises à jour par rapport à la documentation officielle

- **DaemonSets et scheduler** : la réponse « les deux sont ignorés par le scheduler » est **historique**. Depuis la v1.12 (GA en v1.17), les Pods des DaemonSets sont placés par le **scheduler par défaut** ; seuls les **static pods** le contournent encore. L'ancienne réponse peut toutefois apparaître dans d'anciens quiz.
- **Static pods** : ils servent à déployer les **composants du plan de contrôle** (kube-apiserver, etcd…), et non « les nœuds du plan de contrôle ».
- **Modifier les ressources d'un Pod** : depuis l'**in-place resize** (GA), on peut modifier `requests`/`limits` CPU et mémoire d'un Pod en cours d'exécution, sans le recréer (`kubectl patch pod … --subresource resize`). Pour un Deployment, la modification du template crée de nouveaux Pods.
- **Requests par défaut** : sans `requests`, un conteneur obtient la **QoS `BestEffort`** ; si seule une `limit` est définie, la `request` prend la même valeur. Un **LimitRange** peut fixer des valeurs par défaut par namespace.
- **Types de node affinity** : seuls `requiredDuringSchedulingIgnoredDuringExecution` et `preferredDuringSchedulingIgnoredDuringExecution` existent ; le type `…RequiredDuringExecution` n'a jamais été implémenté.
