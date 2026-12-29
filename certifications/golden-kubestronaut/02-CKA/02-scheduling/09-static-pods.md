# Static Pods

> Les **static pods** : des Pods créés **directement par le kubelet** à partir de fichiers manifestes sur le nœud, sans passer par l'API server — usage classique : bootstrapper les composants du control-plane.

### Contexte : kubelet vs control-plane

Le **kubelet** (agent présent sur chaque nœud) reçoit normalement les specs de Pods depuis le control-plane (kube-apiserver → etcd). Mais il peut aussi **créer et gérer des Pods localement**, même **sans connexion à l'API server** : il surveille un **répertoire sur disque** et crée les Pods à partir des manifestes qui s'y trouvent.

### Qu'est-ce qu'un static pod ?

- Créé **directement par le kubelet** depuis des fichiers manifestes posés sur le nœud.
- Le kubelet **surveille** le répertoire : fichier **ajouté** → Pod créé ; fichier **modifié** → Pod recréé ; fichier **supprimé** → Pod supprimé.
- **Node-local** et géré **uniquement au niveau Pod**.

> **Limite fondamentale** : on ne peut créer **que des Pods**. Impossible de créer un ReplicaSet, un Deployment ou un Service en déposant leur manifeste → ces objets exigent l'API server et les controllers.

### Configurer le répertoire des manifestes

Deux façons :
- **Option de démarrage directe** : `--pod-manifest-path=/etc/kubernetes/manifests`
- **Fichier de config externe** : `--config=/path/to/kubelet-config.yaml` + champ `staticPodPath`.

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
staticPodPath: /etc/kubernetes/manifests
```

**Trouver le chemin sur un nœud existant :**
1. Inspecter l'unité systemd du kubelet pour `--pod-manifest-path=…`.
2. Sinon, chercher `--config=…` et ouvrir ce fichier pour y lire `staticPodPath` (avec kubeadm : `/var/lib/kubelet/config.yaml`).

### Visualiser les static pods (sans API server)

Quand l'API server est absent ou injoignable, `kubectl` ne peut pas les montrer. On inspecte alors via le **runtime**, sur le nœud :
```bash
docker ps      # Docker Engine (via cri-dockerd)
crictl ps      # runtimes compatibles CRI (containerd…)
```

### Static pods + Pods gérés par l'API : les mirror pods

Sur un nœud rattaché à un cluster fonctionnel, le kubelet accepte **deux sources** concurremment : les **manifestes sur disque** et le **kube-apiserver**.

> Pour chaque static pod, le kubelet crée un **mirror pod** dans l'API server : une **réflexion en lecture seule** permettant aux outils (`kubectl`) de le lister. Son nom est suffixé par le **nom d'hôte du nœud** (ex. `static-web-node01`).

```console
$ kubectl get pods
NAME                READY   STATUS              RESTARTS   AGE
static-web-node01   0/1     ContainerCreating   0          29s
```

### Usage : composants du control-plane

Comme ils **ne dépendent pas du control-plane**, les static pods servent à faire tourner **kube-apiserver, kube-controller-manager, kube-scheduler, etcd** sur les nœuds master. Flux de bootstrap :
1. Installer et activer le **kubelet** sur les masters.
2. Placer les manifestes (`kube-apiserver.yaml`, `etcd.yaml`…) dans le répertoire (souvent `/etc/kubernetes/manifests`).
3. Le kubelet démarre et **maintient** ces conteneurs ; si l'un crashe, il le **redémarre**.

→ C'est exactement **l'approche de kubeadm**.
```console
$ kubectl get pods -n kube-system
kube-apiserver-master01            1/1   Running   0   2m
kube-controller-manager-master01   1/1   Running   0   2m
etcd-master01                      1/1   Running   0   2m
```

### Static Pods vs DaemonSets

| Critère | Static Pods | DaemonSets |
| ------- | ----------- | ---------- |
| Création | Par le **kubelet** depuis des fichiers locaux | Par le **controller** via l'API server |
| Usage typique | Bootstrap du control-plane, singletons node-local | Services node-level (monitoring, logs, réseau) sur de nombreux nœuds |
| Scheduling | **Pas** par le kube-scheduler ; placé là où le manifeste existe | Via le scheduler (nodeSelector, nodeAffinity) |
| Visibilité API | **Mirror pod** en lecture seule | Entièrement géré par l'API (éditable/supprimable) |

**Bonnes pratiques** : static pods pour le bootstrap du control-plane ou des charges node-local permanentes ; **pas** pour des apps nécessitant scaling, rolling updates ou replanification sur un autre nœud → Deployments/DaemonSets ; gérer les manifestes via un process sûr (config management) ; pour débugger, regarder les logs kubelet, le runtime (`crictl`) et le YAML.

### Mises à jour par rapport à la documentation officielle

- **`--pod-manifest-path` est déprécié** : la méthode officielle est **`staticPodPath`** dans le fichier `KubeletConfiguration`. L'ancien flag **fonctionne encore** mais ne devrait plus être utilisé.
- **Précédence** : si les deux sont présents, --pod-manifest-path a précédence sur le fichier de config, et une valeur **vide** (via l'un ou l'autre) **désactive** les static pods.
- **Anciens flags runtime** : `--network-plugin` (v1.24) et `--container-runtime` (v1.27) ont été **supprimés** ; le socket CRI se définit par `containerRuntimeEndpoint` dans la configuration du kubelet.
- **Manifeste web-hosted** : en plus du répertoire local, le kubelet peut télécharger un manifeste depuis une URL via l'argument --manifest-url=&lt;URL&gt;, revérifié périodiquement — flag déprécié au profit du champ `staticPodURL` du fichier de configuration.
- **Enjeu de sécurité (STIG)** : quiconque peut écrire dans le répertoire `staticPodPath` d'un nœud (y compris un conteneur qui le monte en `hostPath`) peut y lancer des Pods, sans passer par l'admission control de l'API server. D'où la recommandation de **désactiver `staticPodPath` sur les nœuds worker** qui n'en ont pas besoin.
- **`kubectl delete` sur un mirror pod ne tue pas le static pod** : supprimer le mirror pod via l'API « réussit » mais le kubelet le **recrée** aussitôt depuis le manifeste → pour supprimer réellement un static pod, il faut **retirer/déplacer le fichier** du répertoire sur le nœud.

### À retenir

- **Static pod = créé par le kubelet** depuis un manifeste sur disque, **sans** API server → d'où son rôle pour **bootstrapper le control-plane** (kubeadm).
- **Pods uniquement** : pas de Deployment/ReplicaSet/Service par ce biais.
- Le kubelet réagit au **fichier** : ajout → crée, modif → recrée, suppression → supprime. **Supprimer le fichier** est la seule vraie façon de l'arrêter (un `kubectl delete` du mirror pod ne suffit pas).
- **Mirror pod** = reflet **lecture seule** dans l'API (nommé `…-<node>`).
- **vs DaemonSet** : static pod = kubelet, node-local, pas de scheduler ; DaemonSet = controller + API + scheduler, sur N nœuds.
- **Nouveautés vs leçon** : `--pod-manifest-path` **déprécié** → utiliser **`staticPodPath`** dans la config kubelet ; `--container-runtime`/`--network-plugin` **supprimés** ; manifeste distant via `staticPodURL` ; enjeu **sécurité** → désactiver `staticPodPath` sur les workers.

### Liens utiles

- Concepts Kubernetes (accueil) : https://kubernetes.io/docs/concepts
- Static Pods (doc officielle) : https://kubernetes.io/docs/tasks/configure-pod-container/static-pod/
- Configurer le kubelet via un fichier : https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/
- Référence KubeletConfiguration : https://kubernetes.io/docs/reference/config-api/kubelet-config.v1beta1/
