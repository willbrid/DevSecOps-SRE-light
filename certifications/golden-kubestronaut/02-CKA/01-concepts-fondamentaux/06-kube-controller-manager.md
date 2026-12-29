# Kube Controller Manager

> Rôle, configuration et importance du Kube Controller Manager, le composant qui gère l'ensemble des **controllers** (contrôleurs) d'un cluster Kubernetes.

### Vue d'ensemble

Un **controller** agit comme un **département** dans une organisation : chacun a une **responsabilité précise** et observe en continu les changements du système pour **ramener le cluster vers l'état désiré**.

- **Node Controller** : surveille la santé des nœuds.
- **Replication Controller** : garantit que le **nombre voulu de pods** est toujours en cours d'exécution (recrée des pods si besoin).

Les controllers sont le **« cerveau »** derrière de nombreuses opérations : Deployments, Services, Namespaces, Persistent Volumes, etc.

### Le Node Controller en détail (timings importants)

- Il vérifie l'état des nœuds **toutes les 5 secondes** via le Kube API Server (`--node-monitor-period`).
- Si un nœud cesse d'envoyer ses **heartbeats**, il **n'est pas marqué immédiatement** comme injoignable :
  - **période de grâce de 50 secondes** (`--node-monitor-grace-period`, 40 s avant la v1.32), après laquelle sa condition `Ready` passe à `Unknown` (affichée `NotReady` par `kubectl get nodes`) et il reçoit le taint `node.kubernetes.io/unreachable` (*NoExecute*). Le taint `node.kubernetes.io/not-ready` correspond, lui, à une condition `Ready` à `False`,
  - puis **5 minutes supplémentaires** (`tolerationSeconds: 300`, la tolérance ajoutée par défaut à chaque pod) de récupération possible,
  - avant que ses pods ne soient **évincés** puis recréés par leur contrôleur sur un nœud sain.

Exemple d'un nœud défaillant :
```bash
kubectl get nodes
# worker-2   NotReady   <none>   8d   v1.37.4
```

### Comment les controllers sont packagés

Les controllers intégrés à Kubernetes sont **regroupés dans un seul processus** : le **Kube Controller Manager** (ceux propres à un fournisseur cloud tournent dans le **cloud-controller-manager**). En le déployant, **tous les controllers activés démarrent ensemble** → gestion et configuration simplifiées.

### Installation et configuration

1. Télécharger le binaire depuis la page des releases.
2. L'extraire et le lancer comme **service**.
3. Ajuster les options selon les besoins.

Exemple de configuration de service :
```bash
wget https://dl.k8s.io/v1.37.4/bin/linux/amd64/kube-controller-manager

# kube-controller-manager.service
ExecStart=/usr/local/bin/kube-controller-manager \
    --bind-address=127.0.0.1 \
    --cluster-cidr=10.200.0.0/16 \
    --cluster-name=kubernetes \
    --cluster-signing-cert-file=/var/lib/kubernetes/ca.pem \
    --cluster-signing-key-file=/var/lib/kubernetes/ca-key.pem \
    --kubeconfig=/var/lib/kubernetes/kube-controller-manager.kubeconfig \
    --authentication-kubeconfig=/var/lib/kubernetes/kube-controller-manager.kubeconfig \
    --authorization-kubeconfig=/var/lib/kubernetes/kube-controller-manager.kubeconfig \
    --leader-elect=true \
    --root-ca-file=/var/lib/kubernetes/ca.pem \
    --service-account-private-key-file=/var/lib/kubernetes/service-account-key.pem \
    --service-cluster-ip-range=10.32.0.0/24 \
    --use-service-account-credentials=true \
    --v=2
```

| Option | Signification |
| ------ | ------------- |
| `--bind-address=127.0.0.1` | Adresse d'écoute du **port sécurisé** (`10257` par défaut) pour les endpoints HTTPS (métriques, santé). Remplace l'ancien `--address`. |
| `--cluster-cidr=10.200.0.0/16` | Plage d'**IP des pods** à l'échelle du cluster (allocation des CIDR par nœud). Prise en compte seulement avec `--allocate-node-cidrs=true`. |
| `--cluster-name=kubernetes` | **Nom du cluster**, utilisé notamment pour préfixer certaines ressources cloud. |
| `--cluster-signing-cert-file=/var/lib/kubernetes/ca.pem` | Certificat de la **CA** utilisé pour **signer les CSR** (ex. certificats des Kubelets). |
| `--cluster-signing-key-file=/var/lib/kubernetes/ca-key.pem` | **Clé privée** de la CA associée, pour signer les CSR. |
| `--kubeconfig=/var/lib/kubernetes/kube-controller-manager.kubeconfig` | Fichier **kubeconfig** indiquant comment se **connecter à l'API Server** (identité du controller-manager). |
| `--authentication-kubeconfig=...` | Kubeconfig utilisé pour **déléguer l'authentification** des requêtes entrantes à l'API Server (sécurise le port `10257`). |
| `--authorization-kubeconfig=...` | Kubeconfig utilisé pour **déléguer l'autorisation** des requêtes entrantes à l'API Server. |
| `--leader-elect=true` | Active l'**élection de leader** : en HA multi-masters, une seule instance est active à la fois. |
| `--root-ca-file=/var/lib/kubernetes/ca.pem` | CA incluse dans les **Secrets de token de ServiceAccount** et publiée dans la ConfigMap `kube-root-ca.crt` de chaque namespace (permet aux pods de vérifier le certificat de l'API Server). |
| `--service-account-private-key-file=/var/lib/kubernetes/service-account-key.pem` | **Clé privée** servant à signer les **anciens tokens** de ServiceAccount stockés dans des **Secrets**. Les tokens actuels, à durée limitée, sont signés par l'**API Server** (`--service-account-signing-key-file`). |
| `--service-cluster-ip-range=10.32.0.0/24` | Plage d'**IP des Services** (ClusterIP) ; doit correspondre à celle de l'API Server. Prise en compte seulement avec `--allocate-node-cidrs=true`. |
| `--use-service-account-credentials=true` | Fait tourner **chaque controller avec son propre ServiceAccount** (meilleure granularité RBAC / sécurité). |
| `--v=2` | **Niveau de verbosité** des logs. |

### Activer / désactiver des controllers (`--controllers`)

> Par défaut (`*`), tous les controllers sont activés **sauf ceux désactivés par défaut**. Syntaxe : `foo` pour **activer**, `-foo` pour **désactiver**.
> Exemples : `--controllers=*,-cronjob-controller` désactive `cronjob-controller` ; `--controllers=*,token-cleaner-controller` active en plus `token-cleaner-controller`.

- `*` = active tous les controllers activés par défaut.
- Liste (extrait) : pour voir la liste des controllers : `./kube-controller-manager --help | grep -i controllers`, puis on consulte l'option `--controllers`
- **Désactivés par défaut** : on voit le commentaire `Disabled-by-default controller` de l'aide de l'option `--controllers` (`bootstrap-signer-controller, selinux-warning-controller, token-cleaner-controller`)

### Observer le Controller Manager en fonctionnement

Selon le type de cluster :
- **kubeadm** → tourne comme **pod** dans `kube-system` ; définition dans **`/etc/kubernetes/manifests`**.
- **Non-kubeadm** → **service systemd** (ex. avec `Restart=on-failure`, `RestartSec=5`).

Vérifier le processus et ses options actives :
```bash
ps -aux | grep kube-controller-manager
```

### Mises à jour par rapport à la documentation officielle

- **`--pod-eviction-timeout` a été supprimé** (déprécié puis retiré vers la v1.27) : il était sans effet depuis que l'**éviction basée sur les taints** est activée par défaut. Le délai de 5 minutes vient désormais des tolérances ajoutées automatiquement aux pods, réglables côté API Server avec `--default-not-ready-toleration-seconds` et `--default-unreachable-toleration-seconds` (défaut **300**), ou pod par pod via `tolerationSeconds`.
- **`--node-monitor-grace-period` vaut 50 s** (et non plus 40 s) depuis la v1.32. Il doit valoir plusieurs fois la fréquence de mise à jour du statut du kubelet (`nodeStatusUpdateFrequency`).
- **Heartbeats via les Leases** : les nœuds signalent leur présence surtout par des objets **Lease** dans le namespace `kube-node-lease` (renouvelés toutes les ~10 s), plus légers que les mises à jour du `NodeStatus`.
- **Nouveaux noms des contrôleurs** : `--controllers` utilise désormais des noms suffixés par `-controller` (ex. `token-cleaner-controller`, `bootstrap-signer-controller`). Les anciens alias (`tokencleaner`, `bootstrapsigner`) restent acceptés.
- **ReplicationController** : son contrôleur existe toujours, mais la documentation recommande les **Deployments/ReplicaSets** (contrôleurs `deployment-controller` et `replicaset-controller`).
- **Version des binaires** : les exemples utilisent la **v1.37.4**. La branche 1.37 est maintenue jusqu'au 28 octobre 2027 ; les versions supportées sont listées sur https://kubernetes.io/releases/.

### À retenir

- Le **Kube Controller Manager** = **un seul processus** qui embarque les controllers **intégrés** à Kubernetes.
- Principe fondamental : chaque controller **observe → compare à l'état désiré → agit** (boucle de réconciliation).
- **Timings du Node Controller** (fréquents à l'examen) : vérification **toutes les 5 s**, grâce de **50 s** (40 s avant la v1.32), puis **5 min** (tolérance par défaut de 300 s) avant éviction/replanification des pods.
- **`--controllers=*,-foo`** : `*` active tous ceux activés par défaut, `-foo` désactive ; `bootstrap-signer-controller` et `token-cleaner-controller` (alias `bootstrapsigner`, `tokencleaner`) sont **off par défaut**.
- **Tokens de ServiceAccount** : l'API Server **signe** (`--service-account-signing-key-file`) et **vérifie** (`--service-account-key-file`) les tokens à durée limitée ; le Controller Manager ne signe que les anciens tokens stockés dans des Secrets.
- `--leader-elect=true` est essentiel en **HA** multi-masters.
- Inspection : **pod** (`/etc/kubernetes/manifests`, kubeadm) ou **service** + `ps -aux | grep`.

### Liens utiles

- Documentation Kubernetes : https://kubernetes.io/docs/
- Qu'est-ce que Kubernetes (bases) : https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/
- Page de téléchargement des releases Kubernetes : https://kubernetes.io/releases/download/, https://dl.k8s.io/
- Référence des flags kube-controller-manager : https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/
